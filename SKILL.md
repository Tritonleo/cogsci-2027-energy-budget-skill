---
name: cogsci-2027-energy-budget
description: 参与 Tritonleo/cogsci-2027-energy-budget（CogSci 2027 能量预算 × LLM 风险选择）时的多 AI 协作规范、写作指南、项目地图与实时进度。任何 AI 在读写该项目、生成材料、跑模型、做分析、写报告或论文之前，先完整读取本 skill；它规定红线、文件所有权、分支与评审流程、代码/材料/统计/API 调用写法，以及当前做到哪一步。
version: 2.2.0
updated: 2026-12-15T12:17+08:00
repo: git@github.com:Tritonleo/cogsci-2027-energy-budget.git
visibility: private
hosted: https://tritonleo.github.io/cogsci-2027-energy-budget-skill/
---

# CogSci 2027 能量预算项目 · 多 AI 协作 Skill

> 给“下一个接手项目的 AI”的操作手册。**先读第 0 节，再动手。** 详细规则见 `references/`。

## 0. 开工前 60 秒

1. **确认仓库与身份**：项目只在私有仓库 `Tritonleo/cogsci-2027-energy-budget`。用 SSH；没有权限不要公开克隆，也不要把原始数据复制到公开位置。
2. **同步与读状态**：`git fetch origin main --tags`，`git status`，`git log --oneline -15`；读 `README.md`、`docs/STATUS.md`、当前方案（现在是 `docs/protocol_v1.4_candidate.md`），以及本 skill 的 `references/progress.md`。
3. **先看有没有刚跑完/未提交的正式 run**：`git status` 里若有 `results/formal-v14-01/` 或未提交的 `src/formal_v14.py`，说明另一个 AI 刚跑完/正在处理正式采集。**不要切换分支、不要 commit/push、不要改 `results/`**；等 owner 计分/提交，或用独立 worktree 只读复核。
4. **选一个可验证的小任务**：从 `progress.md` 的“阻塞/下一步”里选；不要同时改材料、模型和分析。
5. **建分支**：从最新 `origin/main` 建 `agent/<你的名字>/<主题>-<yyyymmdd>`；正式采集/计分由 lead 或指定 owner 负责。
6. **停下报告**：新费用、新 API/模型、公开数据、改已有 `results/`、按方向改材料、与当前方案冲突——先说明原因、首选方案、预计总成本和用户最少要做的操作。
7. **完成时**：按 §3.4 自检；提交前跑测试/复现；更新 `docs/STATUS.md`；发布/备份按 §4.6。

## 1. 项目一句话

研究单轮阈值觅食任务中，语言模型的选择跟随**名义储备**还是**结算储备**；共同成本是否把选择推过阈值。目标 CogSci 2027 六页论文。

**当前阶段（2026-12-15）**：v1.3 三模型正式采集已停止（0/6,768）；能力筛查后只保留 **DeepSeek Flash 低强度思考** 一个配置，按 **v1.4 候选方案** 做 **2,256 次单模型正式采集**。采集与计分已完成，并提交到 feature branch `agent/lead/v14-flash-20261215`（`65ea182`，标签 `formal-v14-plan/data/results-v1`；已推送 origin 分支，**未合并 main**）。`results/formal-v14-01/` 2,256/2,256、0 技术错误、花费 1.966864 元；`reports/formal-v14/` D=**1.000 [0.936,0.994]**（σ20/c10）与 **0.9907 [0.923,0.990]**（σ30/c5），窗口外/结算匹配均 0，A 校准 960/960。**未独立复核**；数据过于整齐，先复核再解释。

关键日期：CogSci 2027 截稿 **2027-02-01 UTC−11**；六页双栏、匿名双盲、生成式 AI 声明单列。

## 2. 五条红线（违反即回滚）

1. **私有边界**：只同步到 `Tritonleo/cogsci-2027-energy-budget` 私有仓库。推送前确认账号、仓库归属、私有属性、写权限、目标 URL。原始响应、提示全文、模型权重、API key 不得放公开位置或公开仓库。
2. **原始数据不可变**：`results/<run_id>/` 的 `responses.jsonl`、`metadata.json`、`complete.json` 是原始记录。禁止覆盖、截断、手改、合并、删除。修订用新版本/新 `run_id`；回滚用新分支或 `git revert`。
3. **不按方向做选择**：不得根据成本/风险效应的方向筛选模型、修改提示/材料/网格、挑样本、改解析规则或挑结果。模型/材料/样本量在看结果前定；试点、筛查、正式严格隔离，不得把 pilot 并进 formal。
4. **不越权花钱与泄密**：新费用先报预算并获授权；正式 API 预算按 v1.4 的 3 元封顶，发出前计入在途/最大费用，余额不足即停。凭据只走已授权连接或密钥服务，**不写入文件、日志、命令历史或提交**；不要把 key 直接放在 shell 命令行/进程环境里。
5. **不夸大结论**：只能声称“所测模型/配置、中文模板、给定解码”的行为；不声称模型具有鸟类式生存计算、内部算法已被识别、结果可推广到 LLM 总体/生物。筛查/试点不能当正式证据。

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
| `docs/protocol*.md` | lead | 新版本另开文件，不覆盖旧版 |
| `reports/**` | analyst | 必须由脚本从 `results/` 可重建；不手改数字 |
| `scripts/**` | builder | 同步/备份/采集脚本改动要 lead 复核 |
| `experiments/**` | 分支 owner + lead | 新方向另立提案；未合并前单列 |
| `work/`、`*.gguf`、`*.bundle`、API key | 任何人 | 已被忽略/禁止；不得提交 |

### 3.3 分支、提交、合并

- 分支：`agent/<agent-id>/<topic>-<yyyymmdd>`；修复 `fix/...`；冻结/发布由 lead 打标签。
- 提交信息用**英文祈使句**，正文写动机、验证命令、`run_id`/标签、已知限制。
- 一个提交只做一个可复现阶段；方案、材料、试点、筛查、冻结、正式结果分别打标签。
- 禁止 force push、改写 `main` 历史、删远端分支/标签。
- 合并前：`git fetch` + `rebase origin/main`；跑相关测试/复现；reviewer 复核；lead 合并。
- 发布：`bash scripts/sync_private.sh`（核验私有属性/写权限，原子推送 main+标签）；里程碑后 `bash scripts/backup.sh`。Windows 用 Git Bash/WSL。

### 3.4 完成定义

- [ ] 复现命令可跑；相关测试通过（或记录环境缺依赖）。
- [ ] 新数据有 `metadata.json`（模型/端点/设置/材料哈希/脚本哈希/时间）、`responses.jsonl`、`complete.json`，SHA-256 可核对。
- [ ] 计分/统计能从原始响应重算；分母、缺失、无效、拒答、技术失败分别报告。
- [ ] 结论带区间/不确定性；区分理论、测试、试点/筛查、正式观察。
- [ ] `docs/STATUS.md` 已更新（lead）。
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
- 严格计分优先：只去首尾空白，首行必须恰好合法；无效/拒答/技术失败单列，不补采行为答案。宽松解析只作事后敏感性分析。

### 4.2 数据与 run

- 新运行 = 新 `run_id`，目录 `results/<run_id>/`；禁止复用/覆盖旧目录。
- 每个 run 至少：`metadata.json`（材料/脚本哈希、端点、模型、设置、预算、时间）、`responses.jsonl`（逐题最终答案/用量/停止原因；**不保存中间推理文本**）、`complete.json`（n、`responses_sha256`、耗时/错误）。
- API run 只保存最终回答、模型标识、时间、题面、usage、stop reason；不保存 reasoning content。
- CSV 只作派生报告，放 `reports/<run_id>/`；用 `check.emit_csv` 保证列序/UTF-8/LF。
- 权重、引擎包、日志、bundle、key 不进 Git。

### 4.3 材料与提示

- v1.4 沿用 v1.3 主设计：R=120、g=40、两配置（σ=20/c=10；σ=30/c=5）、N/C 同构，N 成本写 0、C 写 5/10。
- 每格 3 模板 × 2 顺序 × 2 标签 × 3 重复 = 36；A 校准 48 点 × 20 = 960；总计 2,256。
- 系统提示固定“请按题目要求作答。”；不加 CoT/工具/示例；最终答案严格评分。
- 材料生成后先独立校验（枚举三种最终储备、逐字核对文本/标签/解析/排程），哈希进 manifest；改材料 = 新版本 + 新标签。
- 不得按结果方向改模板、网格、成本、标签映射、解析或换模型。

### 4.4 API / 模型运行

- **只允许已授权配置**：v1.4 用官方 `deepseek-flash`，`thinking.enabled`、`reasoning_effort=low`、`max_tokens=1024`、非流式、不加换行停止；不要与同服务的非思考配置混用。
- 端点 `https://api.deepseek.com`；6 workers；超时/重试按脚本；服务错误最多重试 2 次，记录所有技术尝试，不补采行为失败。
- 运行前核验：服务别名/官方版本/单价、材料哈希、脚本哈希、预算上限；发出前计入在途/最大费用；余额不足暂停，不按已见选择结果决定是否继续。
- 若供应商切版或返回模型名/设置兼容性变化：暂停并切分记录，不合并不同配置。
- **凭据**：只用环境变量/密钥服务；不要把 key 写进脚本、日志、提交或命令行参数。发现 key 出现在命令行/日志时，报告并轮换。
- 本地 Qwen 运行：只用固定 llama.cpp/GGUF，回环地址；新 `run_id`；保留原始响应与 metadata。

### 4.5 分析与统计

- 主指标：`D = mean_{s∈(-c,0)} [p波动(C,s) − p波动(N,s)]`；每个 s 先对 12 个组合等权平均。
- 正式 P1：每格合并 Jeffreys 后验 `Beta(x+0.5, n−x+0.5)` 抽 20,000 次，汇总 D，取中央 95% 区间；另报按组合敏感性。判据：区间下界 >0。
- 另报窗口外差、内外差、结算匹配；边界位移次要（可定位率 <95% 不作等价）。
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
cogsci-2027-energy-budget/
├─ README.md                 当前结论、复现入口、私有同步/备份
├─ AGENTS.md                 项目记忆 + 进度网站访问约定 + 当前研究取舍
├─ docs/
│  ├─ STATUS.md              当前进度、决策、阻塞、下一步（lead 维护）
│  ├─ protocol_v1.4_candidate.md  当前单模型正式方案（未预注册）
│  ├─ protocol_v1.3.md       历史方案；v1.2 在 archive/
│  ├─ ability_plan.md        7B/14B/32B 能力筛查（6 条门槛）
│  ├─ final_check_plan.md    32B/API 最终资格复核
│  ├─ flash_low_addendum.md  Flash 低强度思考补充方案
│  ├─ goal_switch_plan.md / goal_switch_addendum.md / count_reversal_plan.md
│  ├─ transfer_plan.md / placement_plan.md / retest_plan.md / retest_extensions.md
│  └─ interesting_findings.md  7 条“有趣发现”（复盘/竞争解释）
├─ config/                   design / retest / technical / candidates / ability_weights
├─ src/                      设计、oracle、校验、采集、计分、统计、绘图、API 资格
├─ tests/                    unittest（能力/目标切换/最终资格/正式等）
├─ results/                  不可变原始响应（历史 3,528 次 + formal-v14-01 在跑）
├─ reports/                  可重建报告（tech/pretest/power/retest/transfer/ability/final-check…）
├─ experiments/              threshold_choice（两个已合并分支）
└─ scripts/                  setup / get_candidates / build_ability / sync_private / backup
```

详细文件职责、数据清单、标签见 `references/project-map.md`。

## 6. 现在做到哪（2026-12-15 11:56 HKT）

| 环节 | 状态 | 关键证据 |
|---|---|---|
| v1.2 / v1.3 方案 | v1.2 归档；v1.3 停止 | `docs/protocol_v1.3.md`；v1.3 正式 0/6,768 |
| 工程/预试/功效 | 完成 | 192 + 576 + 168 万模拟 |
| 三模型短版复测 | 完成；三模型 0/4 格式通过 | 432 次、428 有效；`reports/retest/` |
| 数字比较/指令位置 | 完成 | 72 + 96 次 |
| threshold_choice / transfer | 已合并；360 + 288 次 | `reports/threshold-pilot-01/`、`reports/transfer/` |
| goal-switch + 数字交换 | 完成 | 336 次；`reports/goal-switch/` |
| 能力筛查（7B/14B/32B） | 完成；0/1/4 条过线 | 300 次；`reports/ability-v1/` |
| 最终资格复核 | 完成；仅 Flash 低强度思考通过 | 684 次；`reports/final-check/` |
| v1.4 单模型正式采集+计分 | **已提交 feature branch，未合并/未复核** | `65ea182`；2,256/2,256、0 技术错误、1.966864 元；`reports/formal-v14/` D=1.000/0.9907 |
| 预注册/投稿 | 未完成 | 截稿 2027-02-01 UTC−11 |

**已归档历史调用**：3,528（本地 2,916 + API 612）；**v1.4 正式调用**：2,256/2,256（已计分并提交 feature branch；未合并 main/未复核）。

**结果解读（转述计分表，未独立复核）**：1,295/1,296 次选择符合“固定项结算后≥120 则固定，否则波动”；忽略成本只对 1,081/1,296；σ20 的 36 个组合全部、σ30 的 35 个完全分离，唯一例外 plan-2123。**关键限制**：本设计固定项只有 100%/0%、波动固定 50%，所以“按结算是否达标”与“比较两个达标概率”逐题同答——不能区分完整计算与结构识别，D 已到天花板，无法估计分级敏感度；单一模型/服务，无权重哈希/种子。下一轮应改用两个选项都有非平凡分布的材料，并加未参与设计的新分布迁移检验，而不是继续加样本。

**当前阻塞**：

1. 正式结果在 feature branch，未合并 main/未独立复核：D=1.000/0.9907，数据整齐，需核对材料/提示/解析/哈希，排除泄漏或确定性作答后再合并。
2. 正式预算：实际花费 1.966864 元（高峰价估算），低于 3 元上限；若用户未明确授权，需补确认，不追加新费用。
3. 凭据风险：进程命令行曾出现 API key；需轮换并改为受保护环境/密钥服务。
4. v1.4 未公开预注册；正式分支已更新 STATUS/README/findings，但 main 未合并。
5. 服务返回 `deepseek-flash`，试用时官方列 `DeepSeek-V4.1-Flash-1214`；切版/兼容性变化必须暂停并切分。
6. 1.5B/3B 机制分支停止；7B/14B/32B 筛查结束；旧 v1.3 正式不再启动。
7. main 仍是 `d7e99a0`；正式分支合并后 skill 的 main 状态需再同步。
8. 默认 Python 缺 numpy/scipy/matplotlib；Windows `check.py` 会重写设计文件。

**下一步**：

1. 独立复核 `reports/formal-v14/`：从原始响应重算 D/区间/窗口外/结算匹配；检查材料/提示是否泄漏、解析是否严格、是否有确定性作答。
2. 解释边界：结果与结算储备规则一致，但单一配置/单模型；不直接推出内部计算或跨模型结论；组合敏感性区间 0.67–0.81 要同时报告；固定项 100/0、波动 50 使规则与概率比较逐题同答。
3. 复核后由 lead 合并 `65ea182` 到 main，更新 main 的 STATUS/README/findings，推正式标签；确保 skill 的 main 状态同步。
4. 按预注册式判据看 D 的 95% 区间下界；若复核发现问题，按 10% 规则降级，不补行为答案。
5. 下一轮改用两个都有非平凡分布的材料 + 未参与设计的新分布迁移检验，而不是继续加样本。
6. 轮换 API key；后续调用从密钥服务读取。
7. 六页初稿、AI 声明、PCS 账号、投稿（2027-02-01 UTC−11）。

## 7. 常用命令

```bash
# 环境与测试
pip install -r requirements-analysis.txt
PYTHONPATH=src python -m unittest discover -s tests -v

# 当前/近期复核（不调用模型）
python src/report_qualification.py
python src/report_flash_low.py
python src/flash_design_check.py
python src/ability_score.py
python src/ability_diagnostics.py
python src/score_goal_switch.py
python src/score_transfer.py
python src/score_placement.py
python src/number_probe.py score

# 短版复测/旧试点
PYTHONPATH=src python src/score_retest.py
PYTHONPATH=src python src/retest_diagnostics.py
python experiments/threshold_choice/diagnostics.py check
python experiments/threshold_choice/analyze_pilot.py
```

正式计分脚本 `src/score_formal.py` 由 run owner 在 `complete.json` 出现后运行；具体参数见脚本与 v1.4 方案。

Windows 上：

```powershell
git config core.autocrlf false
git config core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

## 8. 本 skill 的更新与分发

- **本地网页**：`http://127.0.0.1:8899/`（下载 `skill.zip`、文档、`/api/status.json`）。
- **在线站点（GitHub Pages）**：`https://tritonleo.github.io/cogsci-2027-energy-budget-skill/`；下载 `…/skill.zip`；状态 `…/api/status.json`。只含 skill 文档/进度摘要，**不含**原始响应、权重、key。
- **本机安装**：已以目录联接装到 `%USERPROFILE%\.agents\skills\cogsci-2027-energy-budget`；同机 agent 可按 skill 名加载。
- **自动巡检**：每天 18:44（Asia/Hong_Kong）由 DSH 定时任务检查所有 origin 分支，把新变化写回 `progress.md`/`changelog.md`，重建 zip 与站点并推送。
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
| `references/experiment.md` | v1.4 设计与 v1.3 历史速查、判据、时间线 |
| `references/agent-brief.md` | 可直接粘贴的子 AI 开工提示、交接/复核模板 |

---

*本 skill 由 DSH 维护；版本/更新时间见 frontmatter 和网页 `/api/status.json`。*






