# 模块：学习报告（评估）

> 代码：`ui/treasure_view/evaluation_view/EvaluationActivity.java`（单 Activity 内多页/多卡片，图表用 MPAndroidChart 3.1.0）。
> 入口：宝藏箱 → 学习报告。

## 1. 数据来源

全部指标来自服务端，客户端只负责解析与绘图：

| 区块 | 接口 |
|------|------|
| 概览（已学天数、连续打卡、累计词数、掌握率） | `GET evaluation/dashboard` |
| 学习趋势（近 N 日） | `GET evaluation/trend` |
| 周报 | `GET evaluation/weeklyReport` |
| AI 个性化建议 | `GET evaluation/aiSuggestion` |
| 深度分析（综合结论） | `GET evaluation/deepAnalysis` |
| 薄弱词（阈值集合，最多 topN 个） | `GET evaluation/weakWords` |
| 危急单词 | `GET evaluation/criticalWords` |
| 掌握度分布（饼图） | `GET evaluation/masteryDistribution` |
| FSRS 指标趋势 | `GET evaluation/fsrsTrend` |

## 2. FSRS 指标的含义（展示口径）

| 指标 | 含义 |
|------|------|
| 可提取性 R | 当前时刻能回忆起来的概率（0–1） |
| 稳定性 S | 记忆半衰期：S=10 表示 10 天后回忆概率约 50% |
| 难度 D | 单词固有难度（约 1–10） |

客户端只展示服务端下发的 S/D/R 与 due 信息，不自行推导。

### 2.1 薄弱词 / 危急词口径（服务端唯一定义）

服务端由 `WeaknessPolicy` 统一判定，客户端不参与筛选，只按返回顺序渲染：

- **薄弱词**：`难度 D > 7 ∨ 累计遗忘 lapses > 3 ∨ 提取率 R < 0.5`（且已进入 FSRS 调度）；
- **危急词**：薄弱词中 `R < 0.3 且连续失败 > 3` 的子集；
- 学习报告里的两个榜单按 N 条截断（薄弱 10 / 危急 20），**可能为空或不足 N 条**，空态文案由客户端兜底；**个人词书的薄弱词 Tab 例外，返回完整集合**（用户查看全部薄弱词的唯一入口）；
- 深度分析页的「薄弱单词 / 危急单词」副标题与条目（含危急词的 R、D、连续失败次数）只是把服务端判定依据摊开展示，不做二次计算。

## 3. 解析注意

- 数字字段可能以整数或小数返回，统一用 `optDouble` 读再决定格式；
- 数组可能为空：空数据要渲染“暂无数据”，不要显示 0 或无意义占位；
- 颜色语义统一用 `score_excellent` / `score_partial` 等颜色 token，不要写死十六进制。

## 4. 文件

| 文件 | 职责 |
|------|------|
| `EvaluationActivity` | 概览、趋势、分布、薄弱/危急词、AI 建议、深度分析 |

## 5. 坑

1. 一个 Activity 承载多页时，注意懒加载与失败重试，别在 onCreate 里串行阻塞所有请求。
2. 图表空数据/单点数据要能正常渲染。
