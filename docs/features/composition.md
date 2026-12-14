# 模块：作文批改

> 代码：`ui/treasure_view/composition_view/`（菜单 / 预览 / 结果），相机与裁剪在 `ui/components/`。

## 1. 流程

```text
作文评分菜单
  ├ 拍照批改：CameraCaptureActivity → ThemeCropActivity → OCR 提取文字
  └ 手动输入：直接进入预览页
        ↓
   预览页（可编辑/修正 OCR 结果，自动存草稿）
        ↓ POST composition/correctText
   结果页：总分 / 错误分析 / 亮点 / 建议
        ↓
   历史记录（服务端每用户最多保留 10 条，新记录淘汰最旧）
```

## 2. 拍摄与裁剪

- 自定义相机 `CameraCaptureActivity`：CameraX 1.3.4，支持 4:3 / 16:9（持久化在 `UserSettingsManager`），网格线、对焦、曝光补偿、捏合缩放均为自研实现（详见 [开发约束](../development-conventions.md) §2.5）；
- 裁剪 `ThemeCropActivity` 使用**内置源码**的 CanHub Cropper（`app/src/main/java/com/canhub/cropper/`，Kotlin），不再依赖 uCrop 库；
- 输出统一 **JPEG 质量 85 / 最长边 1280**（`UcropHelper.MAX_CROP_RESULT_SIZE`）：服务端 OCR 检测阶段内部缩放到 960，1280 已覆盖并留余量。

## 3. OCR

- 客户端只做一件事：把裁剪输出 URI **流式原样上传** `POST /composition/extractText`（multipart 字段 `image`，`ApiBridge.filePart`）；
- **禁止**上传前再解码重编码（会掉精度、增耗时）；
- 请求带 `mode=essay` 显式声明作文整页场景（服务端据此选整页识别策略；不传时服务端按尺寸启发式兜底）；
- 服务端 OCR（远程 PP-OCRv6 为主、本地 Tesseract 兜底，细节以 MemoryServer / MemoryServerTTS 仓库为准）返回识别文本，客户端展示到预览页供用户修改。

## 4. AI 批改

- `POST /composition/correctText`（文本 + 用户身份），结果结构：`score`、`corrections[]`、`highlights[]`、`suggestions`；
- 批改由服务端 LLM 路由完成，客户端不持有任何模型或 API Key（AI 服务配置见 [extras.md](extras.md)）；
- 结果页支持查看历史批改与删除记录。

## 5. 本地草稿

`InnerSettingsManager.saveCompositionDraft(userId, text, time)`：按 userId 隔离，退出后再进入可恢复继续编辑。

## 6. 文件清单

| 文件 | 职责 |
|------|------|
| `CompositionMenuActivity` | 入口：拍照/输入/历史 |
| `CompositionPreviewActivity` | 文本预览与编辑、提交批改、草稿 |
| `CompositionResultActivity` | 结果展示 |
| `CompositionRecord` / `CompositionRecordAdapter` | 历史记录模型与列表 |
| `ui/components/CameraCaptureActivity` / `ThemeCropActivity` / `UcropHelper` | 拍摄与裁剪 |

## 7. 坑

1. 相机控件朝向**不做代码旋转**（横竖屏靠 Activity 重建 + layout-land 解决），历史传感器方案已整体移除。
2. 网格线必须基于预览真实渲染矩形绘制，否则会画到黑边/遮罩区。
3. 裁剪页缩放要用独立图片矩阵，不要靠移动裁剪框补偿。
4. 上传不要二次压缩；OCR 字段名固定 `image`。
