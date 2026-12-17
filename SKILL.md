---
name: cogsci-2027-energy-budget
description: 参与 Tritonleo/cogsci-2027-energy-budget（CogSci 2027 能量预算 × LLM 风险选择）时的多 AI 协作规范、写作指南、项目地图与实时进度。任何 AI 在读写该项目、生成材料、跑模型、做分析、写报告或论文之前，先完整读取本 skill；它规定红线、文件所有权、分支与评审流程、代码/材料/统计/API 调用写法，以及当前做到哪一步。
version: 3.0.0
updated: 2026-12-17T11:55+08:00
repo: git@github.com:Tritonleo/cogsci-2027-energy-budget.git
visibility: private
hosted: https://tritonleo.github.io/cogsci-2027-energy-budget-skill/
---

# CogSci 2027 能量预算项目 · 多 AI 协作 Skill

> 给“下一个接手项目的 AI”的操作手册。**先读第 0 节，再动手。** 详细规则见 `references/`。

## 0. 开工前 60 秒

1. **确认仓库与身份**：项目只在私有仓库 `Tritonleo/cogsci-2027-energy-budget`。用 SSH；没有权限不要公开克隆，也不要把原始数据复制到公开位置。
2. **同步与读状态**：`git fetch origin main --tags`，`git status`，`git log --oneline -15`；读 `README.md`、`docs/STATUS.md`、当前方案（正式线是 `docs/protocol_v1.4_candidate.md`；提案线是 `docs/protocol_v2_proposal.md`，只在提案分支评审），以及本 skill 的 `references/progress.md`。
3. **先看有没有未合并分支或未提交产出**：`git status`、`git log --oneline origin/main..HEAD`、`git branch -r`。**不要切换/覆盖别人的分支、不要 commit/push、不要改 `results/`**；复核用独立 worktree 或只读 `git show origin/main:<path>`。未合并分支的内容**不能**计作 main 的“已完成”。
4. **选一个可验证的小任务**：从 `progress.md` 的“阻塞/下一步”里选；不要同时改材料、模型和分析。
5. **建分支**：从最新 `origin/main` 建 `agent/<你的名字>/<主题>-<yyyymmdd>`；正式采集/计分由 lead 或指定 owner 负责。
6. **停下报告**：新费用、新 API/模型、公开数据、改已有 `results/`、按方向改材料、与当前方案冲突、启动只被提案过的新方向——先说明原因、首选方案、预计总成本和用户最少要做的操作。
7. **完成时**：按 §3.4 自检；提交前跑测试/复现；更新 `docs/STATUS.md`；发布/备份按 §4.6。

## 1. 项目一句话

研究单轮阈值觅食任务中，语言模型的选择跟随**名义储备**还是**结算储备**；共同成本是否把选择推过阈值。目标 CogSci 2027 六页论文。

**当前阶段（2026-12-17）**：共同成本正式实验已**跑完并合并 main**，且**跑了两批**（A/B，各 2,256 次，合计 4,512 次服务响应）。两批在 `deepseek-flash`／思考／`reasoning_effort=low` 上主指标 D 分别为 **1.000 / 1.000** 与 **1.000 / 0.990741**，窗口外与结算匹配差值均为 0，校准 960/960，仅 `plan-2123` 一题不同。之后主线转向**机制解释**：Caraco 经典预算六配置复现完成（672 条，只有 Flash 低思考在两种情境都稳定反转）、v2 三组 API 试点与问法诊断、**DS-F 自选 vs 人类预测**匹配实验（160 次，含独立复核）。另有 **forecast-v3 提案与两次试点**、**R1/V3.1 网关筛查**在**未合并分支**上，不能算 main 成果。瓶颈从“能不能测出来”变成**天花板效应 + 测量有效性 + 方向拍板**。

关键日期：CogSci 2027 截稿 **2027-02-01 UTC−11**；六页双栏、匿名双盲、生成式 AI 声明单列。

## 2. 红线（违反即回滚）

1. **私有边界**：只同步到 `Tritonleo/cogsci-2027-energy-budget` 私有仓库。推送前确认账号、仓库归属、私有属性、写权限、目标 URL。原始响应、提示全文、模型权重、API key 不得放公开位置或公开仓库。
2. **原始数据不可变**：`results/<run_id>/` 的 `responses.jsonl`、`metadata.json`、`complete.json`、`attempts.jsonl`、`schedule.jsonl` 是原始记录。禁止覆盖、截断、手改、合并、删除。修订用新版本/新 `run_id`；回滚用新分支或 `git revert`。
3. **不按方向做选择**：不得根据成本/风险效应的方向筛选模型、修改提示/材料/网格、挑样本、改解析规则或挑结果。模型/材料/样本量在看结果前定；试点、筛查、正式严格隔离，不得把 pilot 并进 formal。**两批正式 A/B 题面相同，必须分别报告**，不合并当独立被试。
4. **不越权花钱与泄密**：新费用先报预算并获授权；每个 run 单独设上限并在发出前计入在途/最大费用，余额不足即停。**已知风险**：正式 A/B 两批各设 3 元上限、未共用计数器，合计估算 3.926888 元——若原意是两批合计 3 元则已超出，需向用户确认授权口径。凭据只走已授权连接或密钥服务，**不写入文件、日志、命令历史或提交**；不要把 key 放在 shell 命令行/进程环境里；多份报告记录“轮换未确认”，接手时先确认旧凭据已撤销。
5. **不夸大结论**：只能声称“所测模型/配置、中文模板、给定解码”的行为；不声称模型具有鸟类式生存计算、内部算法已被识别、结果可推广到 LLM 总体/生物。筛查/试点不能当正式证据；网关服务（v3.1/R1）与官方 API 配置不可直接比能力。D 到天花板时**不能**估计效应梯度或分级敏感度。

## 3. 多 AI 协作行为规范（摘要）

完整版：`references/collaboration.md`。

### 3.1 角色

- **lead（整合者）**：维护 `docs/STATUS.md`，决定合并顺序、冻结/正式采集 owner，最终对仓库一致性负责。同一时间只应有一个 lead。
- **builder（实现者）**：写 `src/`、`tests/`、`config/`、材料/采集脚本。
- **analyst（分析者）**：计分、统计、模拟、图表；必须能从原始响应复算。
- **reviewer（独立复核者）**：不写被审对象；从原始数据/独立 oracle 重算，核对哈希、分母、缺失、结论边界。
- **writer（写作/整合）**：报告、论文、AI 声明；不替分析者“补”数字。

同一 AI 可兼多角色，但**同一份确认性结果不能由同一 AI 既产出又独立复核**。

### 3.2 文件所有权（硬约束）

| 路径 | 谁可以写 | 规则 |
|---|---|---|
| `results/**` | 该 `run_id` 的 owner | 只追加；禁止改旧文件；新运行用新目录 |
| `src/**` | builder | 一个任务尽量一个模块；公共函数变更通知 lead |
| `tests/**` | builder + reviewer | 新增测试随实现；复核测试独立 |
| `config/**` | lead / 指定 builder | 变更即新版本 + 哈希；不热改正式配置 |
| `docs/STATUS.md` | **仅 lead** | 其他人只提案；每轮更新状态/决策/阻塞/下一步 |
| `docs/protocol*.md` | lead | 新版本另开文件，不覆盖旧版；提案版本只在提案分支 |
| `reports/**` | analyst | 必须由脚本从 `results/` 可重建；不手改数字 |
| `scripts/**` | builder | 同步/备份/采集脚本改动要 lead 复核 |
| `experiments/**` | 分支 owner + lead | 新方向另立提案；未合并前单列 |
| `work/`、`*.gguf`、`*.bundle`、API key | 任何人 | 已被忽略/禁止；不得提交 |

### 3.3 分支、提交、合并

- 分支：`agent/<agent-id>/<topic>-<yyyymmdd>`；修复 `fix/...`；提案 `proposal/...`；试点 `pilot/...`；冻结/发布由 lead 打标签。
- 提交信息用**英文祈使句**，正文写动机、验证命令、`run_id`/标签、已知限制。
- 一个提交只做一个可复现阶段；方案、材料、试点、筛查、冻结、正式结果分别打标签。
- 禁止 force push、改写 `main` 历史、删远端分支/标签。
- 合并前：`git fetch` + `rebase origin/main`；跑相关测试/复现；reviewer 复核；lead 合并。**未独立复核的正式结果不合并。**
- 发布：`bash scripts/sync_private.sh`（核验私有属性/写权限，原子推送 main+标签）；里程碑后 `bash scripts/backup.sh`。Windows 用 Git Bash/WSL。

### 3.4 完成定义

- [ ] 复现命令可跑；相关测试通过（或记录环境缺依赖）。
- [ ] 新数据有 `metadata.json`（模型/端点/设置/材料哈希/脚本哈希/时间/预算）、`responses.jsonl`、`complete.json`（或 `run_summary.json`），SHA-256 可核对。
- [ ] 计分/统计能从原始响应重算；分母、缺失、无效、截断、技术失败分别报告。
- [ ] 结论带区间/不确定性；区分理论、测试、试点/筛查、正式观察。
- [ ] `docs/STATUS.md` 已更新（lead），并清理过时表述（如“未合并主线”但已合并）。
- [ ] 提交/标签/备份按 §4.6；没有把原始数据/凭据推到公开位置。
- [ ] 交接说明已写（`references/agent-brief.md`）。

### 3.5 冲突与升级

- 两个 AI 同时改同一文件：后到者停手，先问 lead；不要 force push。
- 数据/哈希不一致：以 `metadata.json` 和原始字节为准，先复算；不要“修数据”让校验通过。
- 正式采集在跑：不要为了“更新 skill”去切分支或改仓库；用只读命令/worktree。
- 无法判断是否越权：默认停下报告，不要先做再解释。

## 4. 怎么写（摘要）

完整版：`references/writing.md`。

### 4.1 代码

- 目标 Python 3.12；核心校验/推理只用标准库，分析依赖锁在 `requirements-analysis.txt`（numpy 2.3.5、scipy 1.17.0、matplotlib 3.10.8）。新增依赖需 lead 同意。
- 平铺模块，`PYTHONPATH=src`；模块 docstring 写清“不导入答案键/不调用模型”等边界；CLI 用 `argparse`。
- **提示生成与答案键分离**：`design.py` 不导入答案键；`oracle.py` 不导入提示生成；`check.py` 独立结算并核对渲染文本。
- 固定种子/顺序；所有随机化写进配置；结果可逐题复现。
- 严格计分优先：只去首尾空白，首行必须恰好合法；无效/拒答/截断/技术失败单列，不补采行为答案。宽松解析（如只取末尾数值）只作事后敏感性分析并标注“事后”，未在新题验证前不替代事前判据。

### 4.2 数据与 run

- 新运行 = 新 `run_id`，目录 `results/<run_id>/`；禁止复用/覆盖旧目录。
- 每个 run 至少：`metadata.json`（材料/脚本哈希、端点、模型、设置、预算、时间）、`responses.jsonl`（逐题最终答案/用量/停止原因；**不保存中间推理文本**，只记推理 token 数或字符数）、`complete.json`（n、哈希、耗时/错误/费用）。采集还可用 `attempts.jsonl` 记技术尝试、`schedule.jsonl` 记冻结排程。
- API run 只保存最终回答、模型标识、时间、题面、usage、stop reason；不保存 reasoning content。
- CSV 只作派生报告，放 `reports/<run_id>/`；用 `check.emit_csv` 保证列序/UTF-8/LF。
- 权重、引擎包、日志、bundle、key 不进 Git。

### 4.3 材料与提示

- v1.4 沿用 v1.3 主设计：R=120、g=40、两配置（σ=20/c=10；σ=30/c=5）、N/C 同构，N 成本写 0、C 写 5/10。
- 每格 3 模板 × 2 顺序 × 2 标签 × 3 重复 = 36；A 校准 48 点 × 20 = 960；总计 2,256。排程 `trials(False, seed=2026121504)` 冻结。
- 系统提示固定“请按题目要求作答。”；不加 CoT/工具/示例；最终答案严格评分。
- 材料生成后先独立校验（枚举三种最终储备、逐字核对文本/标签/解析/排程），哈希进 manifest；改材料 = 新版本 + 新标签。
- **已知测量缺陷**：本材料固定项只有 100%/0% 达标概率、波动项固定 50%，使“按结算是否达标”与“比较达标概率”逐题同答——正式 D 到天花板，两批都无法区分完整计算与结构识别。下一版须用两个选项都有非平凡分布的材料。
- 不得按结果方向改模板、网格、成本、标签映射、解析或换模型。

### 4.4 API / 模型运行

- **只允许已授权配置**：正式线用官方 `deepseek-flash`，`thinking.enabled`、`reasoning_effort=low`、`max_tokens=1024`、非流式、不加换行停止；不要与同服务的非思考配置混用。
- 端点 `https://api.deepseek.com`；并发按脚本（正式用 6 workers）；超时/重试按脚本；服务错误最多重试 2 次，记录所有技术尝试，不补采行为失败。
- 运行前核验：服务别名/官方版本/单价、材料哈希、脚本哈希、预算上限；发出前计入在途/最大费用；余额不足暂停，不按已见选择结果决定是否继续。
- 若供应商切版或返回模型名/设置兼容性变化：暂停并切分记录，不合并不同配置。
- **网关（第三方）配置**：思考开关/输出上限可能被静默忽略（v3.1、R1 已实测），必须先验证参数真的生效，再决定能否与官方配置比较；目前结论是**不可比**。
- 输出上限：短答材料 1024–4096；需要长推理的题（如预测人类比例）实测会用到 2 万级推理 token，必要时把上限提到平台上限，并单列截断。
- **凭据**：只用环境变量/密钥服务；不要把 key 写进脚本、日志、提交或命令行参数。发现 key 出现在命令行/日志时，报告并轮换；报告里写“轮换未确认”即视为未完成。
- 本地 Qwen 运行：只用固定 llama.cpp/GGUF，回环地址；新 `run_id`；保留原始响应与 metadata；本地运行不计 API 费用但要记 calls。

### 4.5 分析与统计

- 主指标：`D = mean_{s∈(-c,0)} [p波动(C,s) − p波动(N,s)]`；每个 s 先对 12 个组合等权平均。
- 正式 P1：每格合并 Jeffreys 后验 `Beta(x+0.5, n−x+0.5)` 抽 20,000 次，汇总 D，取中央 95% 区间；另报按组合敏感性。
- **判据缺陷**：冻结的“逐点 Wilson 下界 ≥0.85”在每点 n=20 时数学上不可达（20/20 下界 0.8389），48 点全对也不满足。如实并列、不回改；下一版先冻结新判据（合并分支或加大每点重复数）。
- 另报窗口外差、内外差、结算匹配；边界位移次要（可定位率 <95% 不作等价）。
- 零方差时成组重抽区间退化为 [1,1]；同时给 Jeffreys 与组合敏感性区间（组合级每格只 3 次，区间会明显更宽）。
- 单模型敏感性：真实 D=0.20/0.10 时下界 >0 约 83.7%/31.1%；同提示相关 0.3 时零效应覆盖约 87.3%（假设值）。重复请求不是独立被试。
- 不做未预注册的亚组挑选；探索性分析标注“探索性”，不进入确认性结论。

### 4.6 文档、Git、论文

- 中文；先结论后证据；表格优先；区分理论/测试/试点/正式；每份报告含问题、分母、方法、区间、限制、复现命令、原始数据链接。
- `docs/STATUS.md` 每轮更新：状态、决策、阻塞、下一步、费用、供应商版本。
- 提交英文祈使句；一个阶段一个提交；标签；不 force push；发布/备份按 scripts。
- 论文：六页双栏、匿名、参考文献另计；AI 声明如实写设计/编程/分析/写作；主张限定在测试范围。
- Windows：`core.autocrlf=false`；`src/check.py` 会重写 v1.3 设计文件，运行后 `git diff` 必须为空，否则还原。

## 5. 项目地图（一屏）

```
cogsci-2027-energy-budget/            main 44d1773 · 121 提交 · 94 标签 · 581 文件
├─ README.md                 当前结论、复现入口、私有同步/备份
├─ AGENTS.md                 项目记忆 + 进度网站访问约定 + 当前研究取舍 + 汇报范式
├─ docs/
│  ├─ STATUS.md              当前进度、决策、阻塞、下一步（lead 维护）
│  ├─ protocol_v1.4_candidate.md  正式单模型方案（冻结）
│  ├─ protocol_v2_proposal.md     决策策略/人类相似性提案（提案分支）
│  ├─ formal_v1.4_plan.md    A 批冻结执行细则
│  ├─ caraco_01.md / caraco_next_design.md   Caraco 经典预算冻结/设计稿
│  ├─ pilot_v2_01.md / pilot_v2_02.md / pilot_v2_02_literature.md
│  ├─ optimality_and_humans.md  文献与解释边界
│  ├─ ability_plan.md / final_check_plan.md / flash_low_addendum.md
│  ├─ goal_switch_plan.md / count_reversal_plan.md / transfer_plan.md
│  ├─ placement_plan.md / retest_plan.md / retest_literature.md
│  ├─ protocol_v1.3.md（v1.2 在 archive/）
│  └─ interesting_findings.md  18 条复盘（08A/08B 为两批正式）
├─ config/                    design / retest / technical / candidates / ability_weights
├─ src/                       设计、oracle、校验、采集、计分、统计、绘图、网关筛查（caraco*/formal*/pilot v2 等）
├─ tests/                     unittest（能力/目标切换/资格/正式/caraco 等）
├─ results/                   不可变原始响应（历史 3,528 + 12-15 起新增）
├─ reports/                   可重建报告（formal-v1.4/formal-v14/branch-audit/caraco-01/dsf-human-01/pilot-v2/final-check…）
├─ experiments/               threshold_choice、proposal-v2、strategy-192、dsf-human-01（forecast-v3 在未合并分支）
└─ scripts/                   setup / get_candidates / build_ability / sync_private / backup
```

详细文件职责、数据清单、标签见 `references/project-map.md`。

## 6. 现在做到哪（2026-12-17 11:30 HKT 巡检）

| 环节 | 状态 | 关键证据 |
|---|---|---|
| v1.2 / v1.3 方案 | v1.2 归档；v1.3 停止 | v1.3 正式 0/6,768 |
| 工程/预试/功效 | 完成 | 192 + 576 + 168 万模拟 |
| 三模型短版复测 | 完成；三模型 0/4 格式通过 | 432 次、428 有效 |
| 数字比较/指令位置 | 完成 | 72 + 96 次 |
| threshold_choice / transfer | 已合并；360 + 288 次 | `reports/threshold-pilot-01/`、`reports/transfer/` |
| goal-switch + 数字交换 | 完成 | 336 次 |
| 能力筛查（7B/14B/32B） | 完成；0/1/4 条过线 | 300 次 |
| 最终资格复核 | 完成；仅 Flash 低强度思考通过 | 684 次 |
| **共同成本正式 A 批** | **完成并合并 main** | 2,256/2,256；D=1.000（两配置）；1.960024 元；`formal-data-v1.4-01` |
| **共同成本正式 B 批** | **完成并合并 main** | 2,256/2,256；D=1.000/0.990741；1.966864 元；仅 plan-2123 与 A 不同 |
| 两批合并复核 | 完成（离线） | 4,512 个响应 ID 无重复；`v14-branch-audit-v1`；合计估算 3.926888 元 |
| Caraco 经典预算第 01 轮 | 完成并合并 main | 6×112=672；Flash 储备 32/32、门槛 16/16 反转；判达标 96/96；0.080824 元 |
| v2 技术试点 01/02/03 | 完成并合并 main；正式采集暂停 | 180 + 128 + 1 次；0.361612 / 1.998880 / 0.169520 元 |
| DS-F 自选 vs 人类预测 | 完成并合并 main；有独立复核 | 160 次；0 截断；3.860280 元 |
| 提案 v2 / 人类数据复核 | 提案已进 main，等待负责人评审 | W&D 公开表仅 27 人 vs 论文 43 人 |
| forecast-v3 提案 + 两次试点 | **未合并分支** | 提案约 1,600 次 ≈124.54 元未授权；试点 32+32 次，0.744932 / 1.212204 元 |
| R1 网关试筛 | **未合并分支**（`dac201b`） | 72 次；阈值 48/48 对，概率 12/24 有效、9/24 对；0.9814 元；未过 |
| V3.1 网关筛查 | 完成并合并 main；事后复核不改变结论 | 72 次；严格 0/24 有效，事后末尾数值 24/24；0.065768 元 |
| 预注册/投稿 | 未完成 | 截稿 2027-02-01 UTC−11 |

**调用与费用（按官方高峰价估算，未读平台账单）**

| 项目 | 新调用 | 估算费用 |
|---|---:|---:|
| 历史归档（截至 12-15 前） | 3,528 | 0.348332（API 部分） |
| 正式 A + B | 4,512 | 3.926888 |
| Caraco-01（Flash） | 112 | 0.080824 |
| v2 试点 01/02/03 | 180 + 128 + 1 | 2.530012 |
| DS-F 人类预测 | 160 | 3.860280 |
| V3.1 网关筛查 | 72 | 0.065768 |
| **main 小计（新增）** | **5,165** | **10.463772** |
| forecast-v3 试点 01/02（未合并） | 64 | 1.957136 |
| R1 网关（未合并） | 72 | 0.9814 |
| **未合并分支小计** | **136** | **2.938536** |

**结果解读**

- 两批正式都指向“**共同成本进入达标判断**”：A 1,296/1,296、B 1,295/1,296 次选择与“固定项结算后是否达标”一致；忽略成本只对 1,081/1,296。
- **关键限制**：固定项只有 100%/0%、波动项固定 50%，所以“按结算是否达标”与“比较两个达标概率”逐题同答——**不能区分完整计算与结构识别**；D 到天花板，无法估计分级敏感度。
- **判据缺陷**：逐点 Wilson 下界 0.85 在 n=20 不可达；A 48 点全对仍不满足。B 合并 960 次下界 ≈0.996、6 类各 160 次为 0.9766；三个分母回答不同问题。
- Caraco-01：只有 Flash 低思考在觅食与积分都按预测反转（各 16/16 vs 0/16），本地 1.5B/3B/7B/14B/32B 均无可判反转；判达标 96/96 说明“会用门槛”不等于“会据此改选”。
- DS-F：高强度比低强度更接近人类**题均值**（预测 MAE 12.59→10.18），但**没有**更少受措辞影响（同序换措辞改选 6/8→7/8）；逐报价方向只有 1/4 与人类一致。
- v2 试点：截断是**输出上限**问题（Q06 单次用 21,154 推理 token，192.849 s），放宽上限只救回自选、人群预测仍不可用。
- 网关（v3.1/R1）：二元题答对不少，但概率题格式服从差；**不是**对 DeepSeek 系列能力的评价（模型、思考模式、解码参数都不可比）。

**当前阻塞**

1. **方向未决（最重要）**：下一轮是加难/泛化复制（双非平凡分布 + 新分布迁移）、机制对照（目标提示/结算负荷/回答界面）、还是换到 forecast-v3 的“预测框架”主线。仓库明写等用户拍板，未启动新采集。
2. **费用授权口径**：正式 A/B 各设 3 元上限、未共用计数器，合计 3.926888 元；需确认是否分开授权。新方向全部待新预算。
3. **凭据轮换未确认**：v2-01 原文明确“轮换未确认”；DS-F、forecast-v3 试点、正式 B 也涉及临时/环境凭据，接手前先确认旧 key 已撤销。
4. **判据缺陷**：Wilson 逐点 0.85 不可达；下一版先冻结新判据。
5. **未合并分支不能算成果**：forecast-v3（`proposal/risk-forecast-v3`、`pilot/forecast-v3-01/02`）与 R1（`agent/lead/v14-flash-20261215` 的 `dac201b`）都未进 main。
6. **STATUS 有过时表述**：pilot-v2-02 段仍写“保留在草稿 PR #3，未合并主线”（已合并）；`protocol_v2_proposal.md` 文件头仍写“只在提案分支评审”。
7. **人类基准不可用**：W&D 公开表只有 27 个参与者编号，论文分析 43 人，无法确认重叠；不能当作能量题人类基准。
8. **预测类题目测量有效性**：低/高强度在人群预测上可判数极少（5/64），且分半相关中位数仅 0.0085，人类基准本身不稳。
9. **环境**：默认 Python 缺 numpy/scipy/matplotlib；`src/check.py` 在 Windows 会重写设计文件；forecast-v3 报告需 matplotlib + Noto CJK。

**下一步（建议顺序）**

1. **请用户拍板方向**：给一条具体首选 + 备选，以及各自预算与最少操作（见 `references/progress.md` §10）。
2. 无论选哪条，先**冻结新判据**（修 Wilson 缺陷）并**确认凭据轮换**。
3. 若继续机制线：Caraco 双波动加难材料（两选项都有非平凡分布、最优不能由单一分支达标决定）+ 未参与设计的新分布迁移检验。
4. 若继续预测线：先做 forecast-v3 的 32 题小试（5 元硬上限），并把 35% 挪到首行做重复自比——**需先授权、且这些分支要先合并或明确隔离**。
5. lead 清理 STATUS 过时表述，合并/关闭未合并分支（或有结论地保留）。
6. 六页初稿、AI 声明、PCS 账号、投稿（2027-02-01 UTC−11）。

## 7. 常用命令

```bash
# 环境与测试
pip install -r requirements-analysis.txt
PYTHONPATH=src python -m unittest discover -s tests -v

# 正式/合并复核（离线，不调用模型）
python src/branch_audit.py            # 两批 Flash + V3.1 复核
python src/formal_score.py            # A 批计分（formal-v1.4/formal-01）
python src/score_formal.py            # B 批计分（formal-v14-01）
python src/caraco_score.py            # Caraco-01 主判分
python src/caraco_sensitivity.py      # Caraco-01 事后放宽解析（不改冻结判分）
python src/caraco_chart.py            # 配对图
python src/report_qualification.py
python src/report_flash_low.py
python src/flash_design_check.py

# 旧线复核
python src/ability_score.py && python src/ability_diagnostics.py
python src/score_goal_switch.py && python src/score_transfer.py
python src/score_placement.py && python src/number_probe.py score
PYTHONPATH=src python src/score_retest.py
```

Windows 上：

```powershell
git config core.autocrlf false
git config core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

只读复核 main 上的文件（不切分支）：

```powershell
git show origin/main:docs/STATUS.md | Out-File -Encoding utf8 $env:TEMP\status.md
```

## 8. 本 skill 的更新与分发

- **本地网页**：`http://127.0.0.1:8899/`（下载 `skill.zip`、文档、`/api/status.json`）。
- **在线站点（GitHub Pages）**：`https://tritonleo.github.io/cogsci-2027-energy-budget-skill/`；下载 `…/skill.zip`；状态 `…/api/status.json`。只含 skill 文档/进度摘要，**不含**原始响应、权重、key。
- **本机安装**：已以目录联接装到 `%USERPROFILE%\.agents\skills\cogsci-2027-energy-budget`；同机 agent 可按 skill 名加载。
- **自动巡检**：每天 **11:28（Asia/Hong_Kong）**由 DSH 定时任务检查所有 origin 分支，把新变化写回 `progress.md`/`changelog.md`，重建 zip 与站点并推送。
- **手工发布**：`powershell -NoProfile -ExecutionPolicy Bypass -File scripts/publish_site.ps1`（重建 zip + `site/`，有变化才提交推送到公开仓库）。
- **不要手改** `site/` 下 HTML；由 `scripts/build_site.py` 生成。
- 巡检只做“摘要 + 进度”，不修改研究仓库、不做方向性判断；冲突时以仓库 `docs/STATUS.md` 和原始数据为准。

## 9. 参考文件

| 文件 | 用途 |
|---|---|
| `references/collaboration.md` | 多 AI 角色、所有权、分支/评审/交接、升级规则 |
| `references/writing.md` | 代码、数据、材料、API、统计、文档、Git、论文写法 |
| `references/project-map.md` | 目录/模块/数据/标签/新增位置 |
| `references/progress.md` | 当前进度、测量数字、在跑工作、阻塞、下一步 |
| `references/changelog.md` | 每日巡检/人工更新日志 |
| `references/experiment.md` | 各条实验线设计与判据速查、时间线 |
| `references/agent-brief.md` | 可直接粘贴的子 AI 开工提示、交接/复核模板 |

---

*本 skill 由 DSH 维护；版本/更新时间见 frontmatter 和网页 `/api/status.json`。*
