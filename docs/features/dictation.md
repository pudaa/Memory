# 模块：听写练习

> 代码：`ui/treasure_view/dictation_view/`（菜单 / 生成预览 / 作答 / 成绩）。

## 1. 三级听写

| level | 类型 | 上下文 | 目标 |
|:---:|------|--------|------|
| 1 | 单词 | 只给词性 | 听音写词 |
| 2 | 短语 | 短语中目标词挖空 `_________` | 语境中辨词 |
| 3 | 句子 | 句子中目标词挖空 | 跨句听辨与拼写 |

预期效果来自“生成效应 + 情境认知”：L2/L3 让词嵌入语境，避免孤立背词。

## 2. 全流程

```text
听写菜单（历史列表）
  → 生成今日听写（POST learning/dictation/generate）
  → 预览页：轮询 GET learning/dictation/{taskId} 直到所有 item.audioReady
  → 开始听写（全部音频就绪才可开始）
  → 逐词作答：自动播放 2 次 → 可手动重听 1 次 → 输入 / 拍照填入
  → 提交（POST learning/dictation/submit）
  → 成绩页：正确数 / 得分 / 错词 → 错词重练（retry-wrong）或返回
```

- 生成后音频由服务端（MemoryServerTTS）后台合成并缓存，`audioUrl` 随任务详情下发；
- `audioReady == false` 时预览页显示“生成中”，全部就绪才把“开始听写”点亮；
- 历史记录支持删除（卡在“生成音频”阶段的任务可移除）。

## 3. 音频播放

- 音频**不是**有道，而是服务端 TTS（详见 [audio-tts.md](../audio-tts.md)）；
- 服务端对音频资源强制 JWT，`MediaPlayer` 不能直接带头发请求，因此客户端：`downloadMediaFile(audioUrl)` 下载到本地 → `AudioPlaybackManager.playSpeaker`，并按 `audioUrl` 做进程内缓存；
- 播放状态机：自动播放 **最多 2 次**（间隔约 3s），手动重听 **最多 1 次**，总计最多 3 次；超出提示“已达到最大重听次数”。

## 4. 拍照填答案（OCR）

1. 点击拍照 → `CameraCaptureActivity` → `ThemeCropActivity`（自由比例，最长边 1280，JPEG 85）；
2. 裁剪结果 URI **原样流式上传**给 `POST /composition/extractText`（字段 `image`，另带 `mode=dictation` 声明听写单词场景），禁止二次 `Bitmap.compress`；
3. OCR 文本逐层过滤：先按行/模式提取候选词，再剔除**听写单上可见的提示词**（`headWord` 集合），最后取首个有效词填入当前输入框；
4. 用户可继续手改，OCR 只做“省打字”。

## 5. 评分（服务端）

| 分 | 含义 | 判定 |
|:--:|------|------|
| 4 | 完全掌握 | 拼写完全一致 |
| 3 | 基本掌握 | 编辑距离 = 1 |
| 2 | 模糊 | 编辑距离 = 2 且同音（DoubleMetaphone 相同） |
| 1 | 未掌握 | 空白 / 编辑距离 ≥ 3 / 写成同音异形词 |

服务端内置约 20 对高频同音异形词（bear↔bare、their↔there 等）防止虚假高分。错词重练会以 `retry-wrong` 生成只含错词的新任务。

## 6. 文件清单

| 文件 | 职责 |
|------|------|
| `DictationMenuActivity` | 入口 + 历史记录 + 删除 |
| `DictationGenerateActivity` | 生成/轮询音频、预览清单（隐藏目标词）、打印听写单 |
| `DictationExecutionActivity` | 作答、播放控制、OCR 填答案、提交 |
| `DictationResultActivity` | 成绩、错词、重练 |
| `DictationModels` | 任务/条目数据模型（`level`、`audioUrl`、`audioReady`） |

## 7. 坑

1. 听写音频只能来自服务端任务，不要在客户端自己调 `/tts/synthesize` 拼。
2. 开始按钮必须等 `allAudioReady`，否则会出现“点了没声音”。
3. 音频下载要带 Bearer；直接 `setDataSource(url)` 会 401。
4. OCR 过滤提示词别扩大范围：只剔除听写单上打印的 `headWord`，避免误伤合法答案。
5. 上传裁剪图不要重新解码压缩。
