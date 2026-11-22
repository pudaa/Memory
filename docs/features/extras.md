# 模块：用户中心与扩展功能

> 代码：`ui/main_view/UserHomeFragment.java`、`ui/extra_view/`、`ui/init_view/`。

## 1. 用户中心（Tab3）

- 展示头像、昵称、用户名；
- 头像：`POST auth/uploadUserAvatar`（multipart）→ 服务端压缩/删旧，客户端用带鉴权方式加载 `auth/avatar/{userId}`；
- 昵称：`POST auth/updateUserNickname`；
- 入口：我的词书 / 学习计划 / 设置 / 退出登录。

## 2. 我的词书（`my_word_view/`）

- 词书列表与单词浏览（`LexiconBrowseAdapter` / `WordListAdapter`）；
- 点词发音走 **有道**（美/英）；
- 数据源：本地 `lexicon.db`（见 [data-and-storage.md](../data-and-storage.md)）。
- 三个 Tab（`WordBookPagerAdapter`）：收藏单词（`FavoriteWordsFragment`）/ 薄弱单词（`WeakWordsFragment`）/ 词书浏览（`LexiconBrowseFragment`）；
- 收藏/薄弱列表先读 `word_list_cache`（离线可用）再拉服务端覆盖；**空列表是正常结果**，页面显示空态提示，仅请求失败且无缓存时才提示重试；
- **薄弱单词 Tab 展示完整集合**（服务端 `learning/getWeakWords` 不截断，按可提取性升序）。这是用户查看自己全部薄弱词的唯一入口，客户端不做二次截断；每日一读、AI 上下文、发音跟读与学习报告的 Top-N 榜单才按 N 条截断。

## 3. 查词（`word_search_view/`）

四个 Tab（`SearchingActivity` + ViewPager2 + TabLayout）：

| Tab | 实现 | 说明 |
|-----|------|------|
| 本地词书 | SQLite（`WordSearchLocalFragment`） | 计划词书优先、全字段呈现、词形归一化、相关词下钻、切换词书 |
| 必应词典 | WebView | 在线 |
| 牛津词典 | WebView | 在线 |
| 剑桥词典 | WebView | 在线 |

搜索时四个 Tab 同时接收关键词；本地 Tab 的首个结果优先展示。

## 4. 学习计划（`plan_view/`、`init_view/`）

- 选书：`BookSelectActivity` → 计划：`PlanDevelopmentActivity` → `learning/planUpload`；
- 计划列表 `PlanListActivity`（`getUserAllLearningPlans`，带读缓存）、计划详情 `PlanCheckActivity`（`getLearningPlanDetails` / `getSchedulePreview`）；
- 切换计划后 `auth/setPlan` 并更新本地 `currentPlanId`（离线队列按 `(userId, planId)` 分桶，见 [data-and-storage.md](../data-and-storage.md)）。

## 5. 设置（`setting_view/`）

| 页面 | 内容 |
|------|------|
| `SettingActivity` | 学习模式、右滑返回、每日学习量（学习偏好推送 `auth/updateUserSettings` / `learning/updatePreference`）、主题模式、**AI 服务与模型**、**朗读与音频** |
| `AiProviderSettingsActivity` | 第三方模型 Provider 配置：名称、协议、Base URL、模型、API Key、授权确认；任务类型的主/备路由（`api/ai/providers/*`）。**Key 只提交服务端，不在客户端落盘** |
| `AudioSettingsActivity` | AI 回复是否自动朗读 |

- 主题：`ThemeHelper` + `UserSettingsManager.getThemeMode()`（跟随系统 / 浅色 / 深色），切换后重建 Activity；
- 主题与滑动方向等用户级设置会推送到服务端（跨设备同步），失败不影响本地生效。

## 6. 其他

- 新手手册：`res/raw/manual.md`（`ManualDialogFragment` 渲染）；
- 所有对话框统一 `MaterialAlertDialogBuilder`；
- 页面间跳转用显式 `Intent`；除 `LoginActivity` 外 Activity 均 `exported=false`。
