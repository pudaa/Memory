# 网络层与 API

> 唯一入口是 `network/` 包。任何页面都不得自建 OkHttpClient、HttpURLConnection 或拼接 URL。
> 相关：[架构](architecture.md)、[开发约束](development-conventions.md) §2.3。

## 1. 组成

| 类 | 职责 |
|----|------|
| `ApiConstants` | 环境唯一来源（DEV/TEST/PROD/LOCAL）；`getFullUrl(path)` 唯一拼接入口；共享网络线程池 `execute()` |
| `MemoryApiClient` | 网络层唯一入口：持有**单一共享 OkHttpClient** `client()`；Retrofit 域接口工厂；鉴权与 401 刷新；底层专用能力 |
| `ApiBridge` | Retrofit `Call` → `Handler/Message` 桥接（enqueue / filePart） |
| 域接口 | `AuthApi` / `LearningApi` / `CompositionApi` / `ConversationApi` / `EvaluationApi` / `PronunciationApi` / `MemoryApi`（AI 服务配置） |
| `TokenStore` | access / refresh token 的唯一存储（`AuthTokens` 文件，兼容迁移旧 `UserPrefs`） |
| `NetworkInitializer` | 进程级 `ContentProvider`，在 Application 之前注入 Context 并注册网络恢复回调 |

## 2. 环境

- 四个环境：**DEV**（局域网）、**TEST**（隧道）、**PROD**、**LOCAL**（`adb reverse` 真机 USB 调试）。
- 地址与默认环境全部来自 `local.properties` → `app/build.gradle` 写入 `BuildConfig`；代码中**不硬编码**地址与环境。
- `DEFAULT_ENVIRONMENT` 缺省或写错回退 **TEST**。
- 运行期 `ApiConstants.setEnvironment()` 立即生效：URL 在调用时解析，`MemoryApiClient` 检测到 baseUrl 变化会重建 Retrofit 单例。
- `network_security_config.xml` 是**构建期生成**的（按四个 URL 的 host + localhost），改地址必须重新构建。

## 3. 认证

- 登录/刷新成功后，`TokenStore.save(access, refresh)`，业务请求自动附 `Authorization: Bearer <access>`（multipart 与图片上传是例外：按历史语义不带）。
- 401 处理：OkHttp `Authenticator` 用 refresh_token 换新 access 后重放原请求；刷新用**单飞锁**（多请求并行 401 时只刷新一次）。
- 流式/下载路径不走 OkHttp Authenticator 的普通链路，需 401 时调用 `MemoryApiClient.refreshTokenBlocking()` 手动刷新（与 Authenticator 共用同一把锁）。
- `POST /auth/logout` 由服务端吊销当前刷新链；本地 `TokenStore.clear()` + `InnerSettingsManager.clear()`。

## 4. 回调语义（ApiBridge）

```java
ApiBridge.enqueue(MemoryApiClient.learning().getTodayTask(...), handler, SUCCESS, FAIL, "TodayTask");
```

- 2xx 且响应体非空 → `sendMessage(ok, body)`；否则按 **1s / 2s 指数退避重试 2 次**，仍失败才 `sendEmptyMessage(fail)`。
- 离线队列兜底的写操作传 `maxRetries = 1`（交给 Outbox 重试，不在两处同时重试）。
- multipart 上传用 `ApiBridge.filePart(context, uri, mime)`（流式文件体，避免整图进内存）。

## 5. 底层专用能力（Retrofit 不便表达的场景）

| 方法 | 用途 |
|------|------|
| `postStream(url, headers, form)` | SSE 流式（`/conversation/stream`） |
| `streamPcm(url, text, onResponse)` | 流式 TTS 朗读（`/tts/synthesize-stream`，读 `X-Audio-Sample-Rate`） |
| `downloadWav(url, json, context)` | POST JSON → wav 文件（欢迎语 TTS） |
| `downloadMediaFile(url, context)` | GET + Bearer → 下载听写/对话音频到 `externalFilesDir/Audio` |
| `streamingPart(context, uri, mime)` | multipart 流式文件体 |
| `fastFailClient()` / `learningFastFail()` | 仅连接超时 5s 的**派生**客户端（`newBuilder()`，与共享客户端同一连接池），供有出站队列兜底的写操作 |
| `refreshTokenBlocking()` | 手动刷新 token（流式/下载路径用） |

超时：共享客户端连接 15s、读写 120s（覆盖 OCR 上传与音频下载）。

## 6. API 端点清单（客户端实际使用）

> 路径相对 `ApiConstants.getFullUrl()`；服务端实现以 MemoryServer 仓库为准。

### 认证与用户
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `auth/login` | 登录（Header: phone, password） |
| POST | `auth/register` | 注册 |
| POST | `auth/refresh` | 刷新 token |
| POST | `auth/logout` | 登出（吊销刷新链） |
| GET | `auth/getUserInfo` | 用户信息 |
| GET | `auth/getCurrentPlan` | 当前计划 |
| POST | `auth/setPlan` | 切换计划 |
| GET | `auth/getUserSettings` / PUT `auth/updateUserSettings` | 跨设备用户偏好同步 |
| POST | `auth/uploadUserAvatar` | 上传头像（multipart） |
| POST | `auth/updateUserNickname` | 修改昵称 |
| GET | `auth/avatar/{userId}` | 头像文件（真机用 FileProvider/Glide 带鉴权加载） |

### 学习（FSRS / 计划 / 收藏 / 听写）
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `learning/getTodayTask` | 今日任务（下发 `planId` / `planDate`） |
| GET | `learning/getLearningPlanDetails` | 计划详情 |
| GET | `learning/getUserAllLearningPlans` | 全部计划 |
| GET | `learning/getSchedulePreview` | 复习安排预览 |
| POST | `learning/planUpload` | 创建计划 |
| POST | `learning/submitAnswer` | 提交作答（带 `answeredAt`） |
| POST | `learning/updateLearningListCompletion` | 当日完成上报 |
| POST | `learning/updateWordStudyLog` | 单词学习日志（兼容层） |
| GET | `learning/getWeakWords` / `learning/getFavoriteWords` | 薄弱词 / 收藏词 |
| POST | `learning/setFavorite` | 收藏变更 |
| PUT | `learning/updatePreference` | 更新偏好 |
| POST | `learning/dictation/generate` | 生成听写任务 |
| GET | `learning/dictation/{taskId}` | 任务详情（轮询音频就绪） |
| POST | `learning/dictation/submit` | 提交听写 |
| GET | `learning/dictation/history` | 听写历史 |
| POST | `learning/dictation/delete` | 删除任务 |
| POST | `learning/dictation/retry-wrong` | 错词重练 |

### 作文与每日阅读
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `composition/extractText` | 拍照 OCR（multipart：`image` + 可选 `mode`=essay\|dictation） |
| POST | `composition/correctText` | AI 批改文本 |
| GET | `composition/records` | 批改历史 |
| GET | `composition/dailyReading` | 每日一读 |
| GET | `composition/generateArticle` | 按模式生成文章 |
| POST | `composition/dailyReading/favorite` | 收藏文章 |
| GET | `composition/favorites` / `composition/favorites/{id}` | 收藏列表 / 详情 |
| DELETE | `composition/favorites/{id}` | 取消收藏 |
| POST | `composition/favorites/{id}/view` | 阅读计数 |

### 对话与语音
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `conversation/start` | 开始会话 |
| POST | `conversation/message` | 发送消息（JSON 或 multipart 音频） |
| POST | `conversation/{sessionId}/mode` | 切换模式 |
| GET | `conversation/history` / `conversation/last` / `conversation/sessions` | 历史 / 最近 / 列表 |
| POST | `conversation/delete` | 删除会话 |
| GET | `conversation/scenarios` / `scenarios/recommended` | 场景 |
| GET | `conversation/topics/recommended` | 推荐话题 |
| POST | `conversation/start-scenario` / `start-topic` | 按场景/话题开始 |
| POST | `conversation/stream` | SSE 流式回复（Header `TTS-Stream: 1` 时同时下发 PCM） |
| GET | `conversation/audio/{messageId}` | 单条消息音频地址（轮询） |
| POST | `tts/synthesize` | 短文本合成 wav（欢迎语） |
| POST | `tts/synthesize-stream` | 流式朗读端点（PCM） |
| GET | `pronunciation/words` | 跟读词表 |
| POST | `pronunciation/correct` | 发音纠正（multipart 音频 + 参考文本） |

### 学习报告
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `evaluation/dashboard` | 仪表盘 |
| GET | `evaluation/trend` | 趋势 |
| GET | `evaluation/weeklyReport` | 周报 |
| GET | `evaluation/aiSuggestion` | AI 建议 |
| GET | `evaluation/deepAnalysis` | 深度分析 |
| GET | `evaluation/weakWords` / `evaluation/criticalWords` | 薄弱 / 危急词 |
| GET | `evaluation/masteryDistribution` / `evaluation/fsrsTrend` | 掌握度分布 / FSRS 趋势 |

### AI 服务配置
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `api/ai/providers/catalog` | 可用 Provider/模型目录 |
| GET/POST | `api/ai/providers/mine` | 我的 Provider 配置 |
| POST | `api/ai/providers/routes` | 任务类型的主/备路由 |

## 7. 约定与坑

1. URL 只能经 `ApiConstants.getFullUrl(path)`；禁止 `getBaseUrl() + "/xxx"`。
2. 网络任务禁止 `new Thread`，走 `ApiConstants.execute()` 或 Retrofit enqueue。
3. 响应是字符串，统一 `org.json` 解析并 `try-catch`；`code` 可能为数字或字符串，解析要容错。
4. 服务端返回 `localhost` 开头的音频 URL 属于服务端配置错误（`tts.audio.base.url`），客户端只打错误日志，不做静默替换。
5. 上传图片不要再二次 `Bitmap.compress`：`streamingPart` 直接流式上传裁剪输出。
6. 历史类 `HttpManager` / `GetDataByThread` 已于 2026-08 删除，勿再引用。
