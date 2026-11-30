# WorldQuant BRAIN 个人量化研究实施方案

> 目标：在 BRAIN 平台用 Fast Expression 构建可提交的 alpha，从普通用户（User）走到 Gold（10,000 分）并争取 Research Consultant 身份；同时系统学习量化研究。
> 现状：已有/即将注册账号，尚未成为研究员；需要在网页上逐步带练。
> 原则：一人一号、不共享、不抄袭；报酬不保底，本方案是研究训练路径，不构成投资建议。

---

## 一、先对齐关键事实（决定路径，不决定热情）

| 项目 | 事实（以平台当期页面为准） |
| --- | --- |
| 升级路径 | 注册 → 学习/模拟 → 提交合格 alpha 攒积分 → 10,000 分升 Gold → 可能收到顾问邀请 → 申请 + 审核 + 签约 |
| 积分上限 | 有每日上限（社区口径约 2,000 分/天），所以到 Gold 至少需要数天到数周的实际产出 |
| 提交门槛 | 美国 Delay-1 社区口径：Sharpe > 1.25、Fitness > 1.0、Turnover 1%–70%、单票权重 ≤10%；另有子样本、自相关、生产相关性检查 |
| 报酬 | 按 alpha 质量与采用情况按季度发放；Master 级别 $2,000+/季度、Grandmaster $8,000+/季度（"有机会"，非工资） |
| 地区 | 顾问计划已覆盖中国大陆、香港、台湾、韩国、新加坡、英国、美国等约 17 个地区 |
| 竞赛 | IQC 每年约 3–9 月；2026 届已结束，下一届预计 2027 年 3 月启动 |

**结论**：这是一条"用研究产出换积分、用积分换资格、用被采用 alpha 换报酬"的漏斗。前 3 个月的目标不是赚钱，而是**稳定产出过检 alpha 的能力**。

---

## 二、阶段路线图

### 阶段 0：环境校准（第 1 天，2 小时）
- 登录 `platform.worldquantbrain.com`，记录：当前积分/等级、已完成课程、可用 Region/Universe/Delay。
- 打开任意一次模拟结果，读懂右侧 **Submission Checks** 面板的每一项。
- 核对顾问计划地区与当期提交标准，写入 `docs/baseline.md` 作为基线快照。
- 产出：`docs/baseline.md`（现状 + 规则快照）。

### 阶段 1：平台与语言基础（第 1–2 周）
- 平台地图：Simulate / Data / Alphas / Learn / Competitions / Performance。
- 搞懂 8 个模拟设置：Region、Universe、Delay、Decay、Neutralization、Truncation、Pasteurization、NaN/Unit、Max Trade。
- Fast Expression 三类算子：
  - 横截面：`rank` `zscore` `scale` `winsorize` `group_rank` `group_neutralize`
  - 时序：`ts_delta` `ts_mean` `ts_std_dev` `ts_rank` `ts_corr` `ts_regression` `ts_backfill`
  - 组合/条件：`add` `multiply` `trade_when` `if_else` `bucket`
- 指标含义：Sharpe、Fitness、Turnover、Returns、Drawdown、Margin、Long/Short 数量。
- 产出：独立跑通 20 个官方示例 alpha，能解释每个算子为什么这样用。

### 阶段 2：单因子流水线（第 3–6 周）
固定五步工作流，形成肌肉记忆：
1. 假设（经济逻辑一句话）→ 2. 选字段与预处理 → 3. 写表达式 → 4. 模拟读指标 → 5. 调参与记录。
- 模板库：动量/反转、波动率、量价、基本面质量、分析师预期、情绪。
- 每天 3–5 个假设，全部写入 `research/alphas.csv`（含表达式、设置、指标、失败原因）。
- 目标：稳定产出 Sharpe > 1、Turnover 合理的候选因子。

### 阶段 3：过检与首次提交（第 7–9 周）
- 逐项攻破 Submission Checks：主指标 → 子样本稳健性 → 自相关/生产相关性。
- 降相关手段：换数据源、换 Region、换中性化层级、加 `trade_when` 降换手、做条件化。
- 目标：完成第一批正式提交，开始累积积分。

### 阶段 4：规模化与差异化（第 10–12 周及以后）
- 横向扩：多 Region（USA → EUR/ASI/GLB/CHN）、多数据集（fundamental/analyst/news/sentiment/option）。
- 纵向扩：维护 alpha 相关性矩阵，避免同质化；按主题管理因子族。
- 工程化：用 BRAIN API + Python 做批量模拟与参数扫描，本地只做"候选筛选"，最终提交仍在网页完成。
- 目标：评估距 Gold/顾问还差多少分，决定主攻方向或转 IQC。

---

## 三、每周固定节奏（建议 10 小时/周）

| 时间 | 动作 |
| --- | --- |
| 周一 | 复盘上周 alpha 日志，选出 1 个方向深挖 |
| 周二–周四 | 每天 3–5 个假设 → 模拟 → 记录（不追求当天成功） |
| 周五 | 挑选最优候选做稳健性检查（换 Universe/Decay/Region） |
| 周末 | 学习 1 个课程章节 + 写 200 字复盘（学到什么/踩了什么坑） |

---

## 四、我的协作方式（AI 角色与边界）

- **网页陪跑**：我给出逐步指令和检查点，你在浏览器操作并把结果（或截图）反馈给我；我不接触你的账号密码。
- **表达式协作**：想法 → 我帮你转成合法表达式，解释每个算子的作用；报错时定位语法/逻辑问题。
- **诊断复盘**：把结果表贴给我，我按"收益来源/风险暴露/是否过拟合"给诊断。
- **学习辅导**：概念讲解、论文带读（如 101 Formulaic Alphas）、错题式复盘。
- **后期自动化**：等你熟悉网页流程后，再写本地 Python 脚本调 API 批量模拟（凭据由你本地保管）。

---

## 五、目录与记录规范（项目内）

```
PLAN.md                 # 本方案
docs/baseline.md        # 阶段0 现状与规则快照
research/alphas.csv     # alpha 日志：日期/假设/表达式/设置/Sharpe/Fitness/Turnover/结论
research/snippets/      # 可复用表达式片段
research/notes/         # 每周复盘
scripts/                # 后期 API 脚本（阶段4 再建）
```

`alphas.csv` 字段：`date, idea, expression, region, universe, delay, decay, neut, sharpe, fitness, turnover, returns, drawdown, check_pass, reason`

---

## 六、学习清单

1. 平台内：Learn 课程 + Documentation（Fast Expression、Operators、Simulation、Alpha Examples）。
2. 论文：WorldQuant《101 Formulaic Alphas》——理解公式化因子的构造套路。
3. 统计：IC / 信息比率 / t 统计量 / 多重检验 / 过拟合与样本外。
4. 书（选读）：《Active Portfolio Management》(Grinold & Kahn) 前几章；《量化投资：策略与技术》。

---

## 七、风险与红线

- 一人一号，不共享、不买卖账号或 alpha；不抄袭社区 alpha 直接提交。
- 过拟合是头号敌人：少参数、要有经济逻辑、必须看样本外与子样本。
- 积分/报酬规则会变，所有阈值以平台当期页面为准。
- 时间预期管理：多数用户到不了 Gold；把它当"高强度量化训练营"更现实。

---

## 八、12 周里程碑

| 周 | 里程碑 | 验收标准 |
| --- | --- | --- |
| W1 | 环境校准 + 跑通示例 | baseline.md 完成；能解释 10 个算子 |
| W2–3 | 基础通关 | 20 个示例 alpha；模拟设置能随口解释 |
| W4–6 | 流水线成型 | 日志 ≥60 条假设；至少 10 个 Sharpe>1 候选 |
| W7–9 | 首次过检 | 至少 1 个 alpha 通过全部 Submission Checks 并提交 |
| W10–12 | 规模化 | 3 个 Region/3 类数据有产出；评估积分进度与顾问差距 |

---

## 九、立即下一步（阶段 0 清单）

1. 确认账号状态（是否已注册、当前积分/等级）。
2. 确认每周可投入时间与是否有 Python 环境。
3. 约一次 30 分钟"网页陪跑"：登录 → Profile → Learn → Simulate 设置 → Submission Checks 逐项过一遍。
