---
name: cogsci-2027-energy-budget
description: 参与 Tritonleo/cogsci-2027-energy-budget（CogSci 2027 能量预算 × LLM 风险选择）时的多 AI 协作规范、写作指南、项目地图与实时进度。任何 AI 在读写该项目、生成材料、跑模型、做分析、写报告或论文之前，先完整读取本 skill；它规定红线、文件所有权、分支与评审流程、代码/材料/统计/文档写法，以及当前做到哪一步。
version: 1.1.0
updated: 2026-12-14T19:29+08:00
repo: git@github.com:Tritonleo/cogsci-2027-energy-budget.git
visibility: private
---

# CogSci 2027 能量预算项目 · 多 AI 协作 Skill

> 这是一份给“下一个接手项目的 AI”的操作手册，不是论文草稿，也不是可以泛化到其他项目的通用规范。
> **先读第 0 节，再动手。** 详细规则见 `references/` 下的对应文件。

## 0. 开工前 60 秒

按顺序做，不要跳步：

1. **确认仓库与身份**：项目只存在于私有仓库 `Tritonleo/cogsci-2027-energy-budget`。用 SSH 访问；没有权限就不要尝试公开克隆，也不要把任何原始数据复制到公开位置。
2. **同步与读状态**：`git fetch origin main --tags`，`git status`，`git log --oneline -15`；读 `README.md`、`docs/STATUS.md`、`docs/protocol_v1.3.md`，以及本 skill 的 `references/progress.md`。
3. **选一个可验证的小任务**：从 `references/progress.md` 的“阻塞 / 下一步”里选，不要同时改材料、模型和分析。开工前在分支名和提交说明里写清任务。
4. **建分支**：从最新 `origin/main` 建 `agent/<你的名字>/<主题>-<yyyymmdd>`，不要直接在 `main` 上开发。
5. **遇到以下情况先停**：新费用、新模型/新 API、需要公开数据、需要改已有 `results/`、需要按结果方向改材料、与当前方案冲突。说明原因、一个首选方案、预计成本和用户最少要做的操作，等授权。
6. **完成时**：按 §3.4 的完成定义自检；提交前跑测试/复现命令；更新 `docs/STATUS.md`；打标签/同步/备份按 §4.6。

如果你是被别的 AI 召唤来干活的，先把 `references/agent-brief.md` 里的开工提示贴进你的上下文。

## 1. 项目一句话

研究单轮阈值觅食任务中，语言模型的选择是跟着**名义储备**走，还是跟着**结算储备**走；共同成本是否把选择推过阈值。目标是 CogSci 2027 六页论文。当前处于**正式冻结前的材料与测量诊断阶段**：工程试点、三模型预试、功效模拟、3B 标签诊断、1.5B/3B 短版复测已完成；正式调用 **0 / 6,768**；预注册与投稿均未开始。

关键日期：CogSci 2027 截稿 **2027-02-01 UTC−11**；六页双栏、匿名双盲、生成式 AI 声明单列。内部排期见 `references/experiment.md`，以 `docs/STATUS.md` 的实际记录为准。

## 2. 五条红线（违反即回滚）

1. **私有边界**：只允许同步到 `Tritonleo/cogsci-2027-energy-budget` 私有仓库。推送前确认账号、仓库归属、私有属性、写权限和目标 URL。禁止把原始响应、提示、模型文件、凭据放到任何公开位置。
2. **原始数据不可变**：`results/<run_id>/` 下的 `responses.jsonl`、`metadata.json`、`complete.json` 是原始记录。禁止覆盖、截断、手工“修正”、合并或删除。修订用新版本/新 `run_id`；回滚用新分支或 `git revert`，不要改写历史。
3. **不按方向做选择**：不得根据成本效应的方向筛选模型、修改提示/材料/网格、挑样本、改解析规则或挑结果。材料/模型/样本量必须在看结果前定；预试、正式、失败重跑按 `run_id` 隔离，试点不得并入正式分析。
4. **不越权花钱与泄密**：优先现有算力和固定版本开源模型；新费用先说明预算并取得授权。凭据只走已授权连接或密钥服务，不写入文件、日志、命令历史或提交。
5. **不夸大结论**：只能声称“在所测模型、量化版本、三个中文模板、给定解码设置下”的行为；不得声称模型具有鸟类式生存计算、内部算法已被识别，或结果可推广到 LLM 总体/生物。试点只作技术核查，不能当正式证据。

## 3. 多 AI 协作行为规范（摘要）

完整版：`references/collaboration.md`。

### 3.1 角色

- **lead（整合者）**：维护 `docs/STATUS.md`，决定合并顺序，冻结版本，最终对仓库一致性负责。同一时间只应有一个 lead。
- **builder（实现者）**：写 `src/`、`tests/`、`config/`、材料生成脚本；对自己改的模块负责。
- **analyst（分析者）**：计分、统计、模拟、图表；对数字和区间负责，必须能从原始响应复算。
- **reviewer（独立复核者）**：不写被审对象；从原始数据/独立 oracle 重算，核对哈希、分母、缺失和结论边界。
- **writer（写作/整合）**：报告、论文段落、AI 声明；不替分析者“补”数字。

一个 AI 可以兼多个角色，但**同一份确认性结果不能由同一 AI 既产出又独立复核**。复核者至少换一个会话/上下文。

### 3.2 文件所有权（硬约束）

| 路径 | 谁可以写 | 规则 |
|---|---|---|
| `results/**` | 该 `run_id` 的所有者 | 只追加；禁止改旧文件；新运行用新目录 |
| `src/**` | builder | 一个任务尽量只动一个模块；改公共函数要通知 lead |
| `tests/**` | builder + reviewer | 新增测试随实现一起提交；复核者补独立测试 |
| `config/**` | lead / 指定 builder | 变更即新版本，配 SHA-256；不得热改正式配置 |
| `docs/STATUS.md` | **仅 lead** | 其他人只提案，不直接改；每轮更新状态/决策/阻塞/下一步 |
| `docs/protocol*.md` | lead | 方案变更走新版本，不覆盖旧版 |
| `reports/**` | analyst | 必须由脚本从 `results/` 可重建；不手改数字 |
| `scripts/**` | builder | 同步/备份脚本改动要 lead 复核 |
| `work/`、`*.gguf`、`*.bundle` | 任何人 | 已被 `.gitignore` 忽略；不得提交 |

跨所有权改动：先停下，和 lead 在分支/提交说明里说明；不要“顺手”改别人的文件。

### 3.3 分支、提交、合并

- 分支：`agent/<agent-id>/<topic>-<yyyymmdd>`；修复用 `fix/...`；冻结/发布由 lead 打标签。
- 提交信息用**英文祈使句**（仓库既有风格），一行说清“改了什么”，正文写动机、验证命令、`run_id`/标签、已知限制。示例见 `references/writing.md`。
- 一个提交只做一个可复现阶段；方案、材料、试点、冻结、正式结果分别打标签。
- **禁止 force push、禁止改写 `main` 历史、禁止直接删远端分支/标签。**
- 合并前：`git fetch` + `git rebase origin/main`；跑相关测试与复现命令；让 reviewer 复核；lead 合并。
- 发布：`bash scripts/sync_private.sh`（会核验私有属性和写权限，原子推送 main + 标签）；每个里程碑后 `bash scripts/backup.sh`。两者都是 Bash 脚本，Windows 上用 Git Bash/WSL，不要在 PowerShell 里硬改。

### 3.4 完成定义（Definition of Done）

一个任务只有同时满足以下条目才算完成：

- [ ] 复现命令可跑；相关测试通过（或明确记录环境缺依赖，并给出可复现的环境说明）。
- [ ] 新数据有 `metadata.json`（模型/权重哈希/引擎/参数/种子/时间）、`responses.jsonl`、`complete.json`，SHA-256 可核对。
- [ ] 计分/统计能从原始响应重算；分母、缺失、无效、拒答、技术失败分别报告。
- [ ] 结论带区间/不确定性；区分理论值、测试、试点、正式观察。
- [ ] `docs/STATUS.md` 已更新（状态、关键决策、阻塞、下一步）。
- [ ] 提交/标签/备份按 §4.6；没有把原始数据推到公开位置。
- [ ] 交接说明已写（模板见 `references/agent-brief.md`）。

### 3.5 冲突与升级

- 两个 AI 同时改同一文件：后到者停手，先问 lead；不要靠强制推送解决。
- 数据/哈希不一致：以 `metadata.json` 和原始字节为准，先复算；不要“修数据”让校验通过。
- 方向性结果与方案冲突：记录，不改材料；按预先登记的规则处理，必要时新版本。
- 无法判断是否越权：默认停下并报告，不要先做再解释。

## 4. 怎么写（摘要）

完整版：`references/writing.md`。

### 4.1 代码

- 目标 Python 3.12；核心校验/推理只用标准库，分析依赖锁在 `requirements-analysis.txt`（numpy 2.3.5、scipy 1.17.0、matplotlib 3.10.8）。新增依赖需 lead 同意。
- 平铺模块，`PYTHONPATH=src`；模块开头写 docstring；`if __name__ == "__main__"`；CLI 用 `argparse`。
- **提示生成与答案键分离**：`design.py` 不导入答案键；`oracle.py` 不导入提示生成；`check.py` 用独立结算复算并核对渲染文本。
- 固定种子、固定顺序；所有随机化写进配置；结果可逐题复现。
- 计分先严格：只去首尾空白，首行必须恰好是合法标签；无效/拒答/技术失败单列，不补采行为答案。任何“宽松解析”只能作为事后敏感性分析，不能替代主计分。
- 测试用 `unittest`：`tests/test_<module>.py`；至少覆盖设计枚举、oracle、解析、归档哈希、区间方法。

### 4.2 数据与 run

- 新运行 = 新 `run_id`，目录 `results/<run_id>/`；禁止复用/覆盖旧目录。
- 每个 run 必须有：`metadata.json`（计划哈希、脚本哈希、配置、模型 SHA-256、引擎、采样参数、时间、run_id）、`responses.jsonl`（逐题原始响应，含 id/seed）、`complete.json`（条数、响应文件哈希、耗时）。
- CSV 只作派生报告，放 `reports/<run_id>/`；用 `check.emit_csv` 保证列序/UTF-8/LF。
- 模型权重、引擎压缩包、日志、bundle 不进 Git。

### 4.3 材料与提示

- 三模板、两顺序、两标签映射全交叉；N 与 C 用同构材料，只改成本数字（N 写 0，C 写 5/10）。
- 系统提示固定为“请按题目要求作答。”；不加思维链、工具、演示；要求“只输出一个字”。
- 先独立生成/校验：枚举三种最终储备的成功率，逐字核对文本、标签、解析；材料哈希进 manifest。
- 改材料 = 新版本 + 新标签 + 预注册式说明；不得按结果方向改。

### 4.4 分析与统计

- 主指标：窗口内三个 s 的 `D = mean[p波动(C,s) − p波动(N,s)]`，每 s 先对 3 模板 × 2 顺序 × 2 标签的 12 个组合等权平均。
- 区间：按组合/按格合并的 Jeffreys 后验，预先写清用哪一种；另报原始比例差、覆盖率、先验收缩、缺失上下界。
- 边界位移是次要分析；可定位率不足 95% 不作等价判断。
- 不做未预注册的亚组挑选；探索性分析明确标注“探索性”，不进入确认性结论。
- 报告必须能给出来源表/脚本/命令。

### 4.5 文档与报告

- 中文；先结论后证据；表格优先；区分“理论预测/独立校验/试点/正式观察”。
- 每份报告至少包含：问题、数据与分母、方法、结果（含区间）、解释与限制、复现命令、原始数据链接。
- `docs/STATUS.md` 每轮更新：当前状态、关键决策、阻塞、下一步。不要写“已完成”而不给证据。
- 文献检索先于主张；已有研究能解释的现象，设计可区分对照；把“有趣发现/待验证猜想”单列，不把检索空白当原创证明。

### 4.6 Git / 发布

- 提交信息英文祈使句；一个提交一个阶段；标签覆盖方案/材料/试点/冻结/正式结果。
- 不 force push；不覆盖原始响应；不用 `git commit --amend` 改已推送的历史。
- 发布只走 `scripts/sync_private.sh`；备份只走 `scripts/backup.sh`；两者都要求工作区干净。
- Windows 注意：`core.autocrlf` 必须为 `false`（否则 JSONL/CSV 哈希对不上）；`src/check.py` 在 Windows 会重写 `results/design-v1.3/manifest.json` 与 `pilot.jsonl`（平台路径/编码差异），运行后必须 `git diff` 为空，否则还原，不要把平台差异提交。

### 4.7 论文

- 六页双栏正文，参考文献另计；匿名双盲；按模板填写 Declaration for Generative AI use，如实写 AI 在设计、编程、分析、写作中的参与，声明不计页数。
- 主张限定在测试范围；正文只放关键证据，补充材料去标识；不把试点当正式结果。
- 图/表必须能由 `reports/` 脚本重建；数字与 `docs/STATUS.md` 一致。

## 5. 项目地图（一屏）

```
cogsci-2027-energy-budget/
├─ README.md                 复现入口、目录导航、私有同步/备份说明
├─ AGENTS.md                 项目记忆（最高优先级的工作原则）
├─ docs/
│  ├─ STATUS.md              当前进度、决策、阻塞、下一步（lead 维护）
│  ├─ protocol_v1.3.md       当前候选方案（预注册候选稿）
│  ├─ archive/…v1.2.md       原始方案逐字归档
│  ├─ pretest_plan.md        三模型预试与功效计划（采集前固定）
│  ├─ retest_plan.md         短版材料复测计划
│  ├─ retest_extensions.md   补充检索、竞争预测、数字探针
│  ├─ retest_literature.md   复测前定向文献检索
│  └─ label_diagnostic.md    3B 标签/顺序诊断设计
├─ config/                   design / pretest / retest / technical / candidates
├─ src/                      设计、oracle、校验、采集、计分、统计、绘图
├─ tests/                    22 个 unittest（部分需 scipy）
├─ experiments/              仅并行分支：threshold_choice 提案（main 未合并）
├─ results/                  不可变原始响应（design-v1.3、tech、pre、label、retest）
├─ reports/                  可重建的统计表与图（tech、pretests、power、label、retest）
├─ scripts/                  setup_tech / get_candidates / sync_private / backup
└─ requirements-analysis.txt numpy / scipy / matplotlib 固定版本
```

详细文件职责、数据清单、标签和“新增东西放哪里”见 `references/project-map.md`。

## 6. 现在做到哪（2026-12-14 19:29 HKT）

**阶段**：v1.3 仍停在“正式冻结前的材料与测量诊断”；并行分支提出并试跑了 threshold_choice 新方向。**v1.3 正式调用 0 / 6,768**。已归档模型调用 **1,464** = v1.3 线 1,104（工程 192 + 预试 576 + 标签诊断 48 + 复测 288）+ 阈值选择 pilot 360。

main HEAD `c454df2`（27 提交、17 标签、126 文件）；最新分支 `origin/experiment/threshold-pilot-01` = `d227699`（+3 提交，未合并）。

| 环节 | 状态 | 关键证据 |
|---|---|---|
| v1.2 归档 / v1.3 候选方案 | 完成 | `docs/archive/…v1.2.md`、`docs/protocol_v1.3.md`、`protocol-v1.2/v1.3` 标签 |
| 材料与独立数学核验 | 完成 | 18 对决策、48 个校准点、SHA manifest；`materials-v1.3` |
| 工程试点（0.5B，192 次） | 完成 | 191/192 可解析；明显首位偏好；`reports/tech-20261214-01/` |
| 三模型预试（576 次） | 完成，但**不支持正式启动** | 有效 479；3B 全选乙；7B 格式大量无效；校准均未过 0.85 下界；`reports/pretests/` |
| 功效/区间模拟 | 完成 | 每格 36 次为最低档；D=+0.20 检出 84.0–94.4%；`reports/power-v1.3/` |
| 3B 标签/顺序诊断（48 次） | 完成（事后） | 倒转末句 13/24 改变答案；去掉枚举后 24/24 选末位 |
| 1.5B / 3B 短版复测（288 次） | 1.5B 完成、3B 完成；**均未过材料筛查** | 1.5B 144/144 有效；3B 140/144 有效（4 条双标签无效）；`reports/retest/` |
| 阈值选择 proposal + 能量 pilot | 分支完成，未合并 | `experiments/threshold_choice/`；`reports/threshold-pilot-01/`；360 次、0 错误 |
| 7B 短版复测（v1.3） | **缺失** | 无 `results/retest-7b-01`、无 `reports/retest/7B` |
| 三模型复测汇总 | **未生成** | `score_retest.py` 需三模型齐全才写 `choice.csv`/`decision.json` |
| 数字比较探针（24 条） | 设计完成、**未采集** | `results/number-probe/prompts.jsonl`、`number-probe-plan-v1` |
| 正式冻结 / 预注册 | 未开始 | — |
| 正式收集 | 0 / 6,768 | — |
| 投稿 | 未开始 | 截稿 2027-02-01 UTC−11 |

**并行分支（未合并）**：`origin/experiment/threshold-pilot-01`（`d227699`，3 提交）提出并试跑了 threshold_choice 方向：72 基础能量题 + 48 给数对照 + agent/device 备选模块，三模型各 120 次、0 技术错误。报告称基础版 23/21/25（基线 24/48），给数版 25/35/**48**，7B 给数后换标签/位置均 24/24、12/12 状态全对；分项计数 0/24 有效（16 token 截断）。**本 skill 未独立复核这些数字，不要当结论引用**。本地 checkout 就在该分支且有未跟踪 `src/retest_win.py`——不要切换/覆盖/提交。详见 `references/progress.md` §1.1。

**当前阻塞**：

1. 7B 复测没有记录；需先确认算力/时间/模型可用性，再决定采集或记录为阻塞。
2. 1.5B、3B 的复测均未通过预先登记的材料筛查（位置/标签交换一致率、缺失、单一标签等）；不能据此冻结正式材料。
3. 1.5B 出现“开放算式较好、二元比较较差”的分离（复测 21/24 vs 14/24）；数字探针尚未跑，不能推断原因。
4. `docs/STATUS.md` 尚未写入复测结果；`reports/retest/` 还没有 README/汇总报告。
5. 默认 Python 缺 numpy/scipy/matplotlib，完整测试/分析需按 `requirements-analysis.txt` 配环境；Windows 下 `src/check.py` 会因平台差异重写两个设计文件，不能直接提交。

**下一步（按顺序）**：

0. **先做方向决定**：lead/用户评审 `threshold_choice` 提案——继续 v1.3 复测修复，还是另立新方向？决定前不启动新采集/新费用；若转向，先新方案版本 + 功效 + 冻结。
1. 补齐或明确 7B 复测状态；三模型齐全后运行 `python src/score_retest.py`，生成 `reports/retest/choice.csv`、`arithmetic.csv`、`decision.json`。
2. 写 `reports/retest/README.md`：材料筛查、位置/标签/缺失、算术三类结果；明确“不通过”的依据和边界。
3. 按结果更新 `docs/STATUS.md`（只由 lead），列出冻结前还需修订什么。
4. 若材料需改：新版本号 + 新配置 + 新材料哈希 + 重新独立校验；不得按成本效应方向改。
5. 冻结正式材料/脚本/样本量 → 预注册 → 启动 6,768 次正式收集 → 分析 → 六页初稿 → 投稿。

详细进度与最新变化：`references/progress.md`；变更日志：`references/changelog.md`。

## 7. 常用命令

在仓库根目录（Linux/macOS 或 Git Bash）：

```bash
# 环境与校验
pip install -r requirements-analysis.txt
PYTHONPATH=src python -m unittest discover -s tests -v
python src/check.py          # 注意：Windows 会重写设计文件，运行后检查 git diff
python src/summarize.py tech-20261214-01

# 复测计分（不调用模型）
PYTHONPATH=src python src/score_retest.py 1.5B 3B
PYTHONPATH=src python src/retest_diagnostics.py 1.5B 3B

# 预试/功效/图表
PYTHONPATH=src python src/audit_pretest.py
PYTHONPATH=src python src/power.py
PYTHONPATH=src python src/plot_pretest.py

# 发布与备份（工作区必须干净）
bash scripts/sync_private.sh
bash scripts/backup.sh
```

Windows 上 Git 的 `ssh` 可能因环境限制失败；在仓库本地配置：

```powershell
git config core.autocrlf false
git config core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

## 8. 本 skill 的更新与分发

- **本地网页**：`http://127.0.0.1:8899/`（下载 `skill.zip`、查看文档、`/api/status.json`）。
- **在线站点（GitHub Pages）**：`https://tritonleo.github.io/cogsci-2027-energy-budget-skill/`；下载 `https://tritonleo.github.io/cogsci-2027-energy-budget-skill/skill.zip`；状态 `…/api/status.json`。该站点只含本 skill 文档与进度摘要，**不含**原始响应、权重或凭据。
- **本机安装**：已以目录联接装到 `%USERPROFILE%\.agents\skills\cogsci-2027-energy-budget`；同机 agent 可直接按 skill 名加载，其他机器用网页下载 zip。
- **自动巡检**：每天 18:44（Asia/Hong_Kong）由 DSH 定时任务检查私有仓库的新提交（**所有 origin 分支，不只 main**），把“新变化 + 当前进度”写回 `references/progress.md` 与 `references/changelog.md`，重建 zip，并检查网页服务。
- **手工更新**：`python scripts/check_repo.py --repo ..\cogsci-repo --state state.json` 查看新提交；改文档后 `python scripts/build_skill.py`；网页服务由 `scripts/start_server.ps1` 保活。
- **发布到 GitHub Pages**：`powershell -NoProfile -ExecutionPolicy Bypass -File scripts/publish_site.ps1` —— 重建 zip 与静态站点 `site/`，有变化才提交并推送到公开仓库 `Tritonleo/cogsci-2027-energy-budget-skill`。站点由 `scripts/build_site.py` 从同一批 Markdown 生成，**不要手改 `site/` 下的 HTML**。
- **公开边界**：GitHub 仓库只放 skill 文档、进度摘要与 `skill.zip`；不含原始响应、提示全文、权重、凭据。原始数据仍只在私有研究仓库。
- **只改进度不改事实**：巡检只做“摘要 + 进度”，不修改仓库、不重新解释数据、不做方向性判断；发现仓库与 skill 冲突时，以仓库的 `docs/STATUS.md` / 原始数据为准，并在 changelog 标注。
- 网页只绑定 `127.0.0.1`，不对外网开放；skill 内容不含原始响应、凭据或模型权重。需要给其他机器用时，先确认隐私边界，不要直接把服务暴露到公网。

## 9. 参考文件

| 文件 | 用途 |
|---|---|
| `references/collaboration.md` | 多 AI 角色、所有权、分支/评审/交接、升级规则 |
| `references/writing.md` | 代码、数据、材料、统计、文档、Git、论文的具体写法 |
| `references/project-map.md` | 目录/模块/数据/标签/新增位置的完整地图 |
| `references/progress.md` | 当前进度快照、测量数字、阻塞、下一步 |
| `references/changelog.md` | 每日巡检/人工更新的变更日志 |
| `references/experiment.md` | 研究设计、条件、估计量、样本量与判据 |
| `references/agent-brief.md` | 可直接粘贴给子 AI 的开工提示与交接模板 |

---

*本 skill 由 DSH 维护；版本与更新时间见 frontmatter 和网页 `/api/status.json`。*
