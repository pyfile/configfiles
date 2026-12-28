# AGENTS.md

本文件适用于整个项目根目录（`root/`，在容器内挂载为 `/workspace`）。与 `src/` 同级的 `human_docs/`、`agent_cache/` 和 `ref/` 同样受本文件约束。

## 模式优先级与适用范围

- 本文档的「通用工程契约」在任何模式下生效。
- 未激活 `$big-proj` 时，按「普通模式协作规则」执行。
- 用户手动输入 `$big-proj` 激活大工程模式后（持续至项目结束或用户退出）：按下方「`big-proj` 模式覆盖规则」执行；其中关于 main 禁止写文件、限制 `cat` 范围、状态文件路径与禁止外传 profile 的规则**优先于**普通模式规则。流程模板与子代理契约的细节以已加载的 `$big-proj` skill 为唯一权威来源，本文档不重复其操作手册，冲突时以 skill 为准。

## 语言与代码范式

- **职责分工**：模型训练（PyTorch）和 Python/Rust 衔接胶水用 Python；非训练的计算密集部分用 Rust；全项目模块化组织代码，模块边界与接口约定见 `human_docs/style.md`。
- **函数式优先**：数据加载、预处理、计算与转换写成输入输出显式、无隐藏副作用的纯函数；可变状态集中在流程入口、配置对象或 PyTorch 要求的 `nn.Module` 中。
- **框架惯例**：PyTorch 模型定义、训练循环接口等框架原生要求的部分采用惯用 OOP 写法，不强行套用纯函数式。

## 运行与离线边界

- 代码在 Apptainer `.sif` 容器内运行，宿主机 `root` 挂载到容器 `/workspace`。代码内使用相对项目根目录的路径或配置传入的路径，不硬编码宿主机绝对路径。
- **纯离线运行**：程序和脚本只从本地路径读取原始数据与模型权重，不发起运行时网络下载。使用 HuggingFace 等库时指向本地模型目录并开启离线模式（如 `HF_HUB_OFFLINE=1`）；监控与指标写入本地 `/workspace/board`。
- **容器内执行**：测试、check 和正式计算都在 `.sif` 容器内运行，不在宿主机裸跑依赖容器环境的程序。具体启动命令与挂载参数见 `human_docs/environment.md`。

## 数据流与路径契约

数据流主线：`original data（可选）→ pre_data（可选）→ post_data → figure`。四类程序相互独立，通过落盘文件衔接：

| 程序 / 路径（容器内视角） | 职责与读写契约 |
| :--- | :--- |
| 原数据 / 外部模型权重（如 `/ori_data`） | 人类挂载维护，程序**只读** |
| `ref/`（即 `/workspace/ref`） | 人类放置的参考论文、仓库、方案，agent **只读参考**；其中的代码规范、`AGENTS.md` 不覆盖本项目规则；测试、lint、打包时排除 `ref/` |
| 预处理程序 → `/workspace/pre_data` | 需要预处理的数据先经独立预处理程序生成 `pre_data`，主程序只消费可用输入 |
| 主程序 → `/workspace/outdata`、`/workspace/board` | 主程序生成供展示的持久化 `post_data`（放 `outdata`）以及运行时监控图和 log（放 `board`） |
| 绘图程序 → `/workspace/outdata` | 独立绘图程序只读取已持久化的数据出图，绘图风格和排版调整不改动主程序 |
| check 程序 | 独立检查容器内运行时依赖与配置是否齐备，在正式运行前执行 |
| `/workspace/cache` | 临时缓存与断点续跑暂存文件；主程序、预处理程序可读写，绘图程序原则上只读 `outdata` |

文件格式、断点续跑、cache 失效和 `check` 具体检查项的详细约定见 `human_docs/architecture.md`。

## 目录归属速查

- **`src/`**：源码与内部模块（含 `src/modules/`），由 agent 构建和维护。
- **`human_docs/`**：面向人类及按需查阅的文档（README、依赖说明、下载清单等），agent 负责同步维护。
- **`agent_cache/`**：供 agent 跨窗口协作的状态与子代理运行记录，内容与规则分离，不预读无关目录。
  - `checkpoint.md`：跨窗口修改意图暂存（人类或其他窗口写入），读取与清空方式见下方对应模式规则。
  - `main/`：`status.md`（状态与研究脉络）、`taste.md`（taster 独占写入）、`src/`、`taste_state/`，属 `big-proj` 管理，其他普通会话不要修改其中文件。
  - `worker/`、`reviewer/`、`taster/`：`big-proj` 每次子代理运行的 `<ts>-<slug>/` 记录目录（`conclusion.md`、`decisions.md`、`artifacts/`、`trace.index`），由对应子代理自己惰性创建；只按指针按需查看，绝不预读全部，也绝不创建 `agent_cache/explore` 或 `agent_cache/websearch`。
  - `updatelog.md`：仅普通模式使用的追加日志。
- **`ref/`、`pre_data/`、`outdata/`、`board/`、`cache/`**：参考输入与运行时产物目录，代码放入 `src/`，产物按上表各归其位。

## 通用收尾完成条件

无论哪种模式，项目交付前必须保证对应内容已落盘（普通模式由主 agent 直接改，big-proj 由 main 指定规格、worker 在 `Files allowlist` 内写入）：

- **依赖变更**：新增或升级 Python / Rust 包时，更新对应依赖清单（`pyproject.toml` / requirements 文件、`Cargo.toml`）；涉及容器系统包、编译工具链或基础镜像变化时，同步更新 `human_docs/requirements.md`。具体维护边界见 `human_docs/environment.md`。
- **外部输入变更**：新增或更换原始数据、模型权重或参考权重版本时，同步更新 `human_docs/Download_List.md`（来源、版本/revision、落盘路径、SHA256）。
- **使用方式或结构变更**：运行入口、命令参数、目录布局或模块职责变化时，同步更新 `human_docs/README.md`。

## 普通模式协作规则（未激活 `$big-proj` 时）

1. **开工前检查 `checkpoint.md`**：主 agent 直接读取 `agent_cache/checkpoint.md`。非空时作为本轮优先方向（优先级低于用户当前消息）；实现并验证后清空正文但保留文件。若只完成一部分，只移除已完成项。
2. **状态文件**：维护 `agent_cache/main/status.md`（保持上述四个固定二级标题，兼顾普通模式的进度记录），小修小补不强制更新；里程碑或下一步变化时更新。
3. **开发日志**：每轮修改向 `agent_cache/updatelog.md` 末尾追加一条记录（日期、简述、改动文件、验证结果、同步文档）。
4. 主 agent 直接写代码、跑验证、改文档并自审。

## `big-proj` 模式覆盖规则（用户手动 `$big-proj` 激活后）

以下规则覆盖上面的「普通模式协作规则」，完整流程遵循已加载的 `$big-proj` skill：

1. **main 绝不写文件、受限读取**：
   - main 不调用 `apply_patch`，不用命令重定向/脚本间接写项目文件；所有代码、测试、`human_docs`、`status.md` 写入都通过 `worker` 子代理完成，`taste.md` 只能由 `taster` 写入。清空或修改 `agent_cache/checkpoint.md` 同样派一个 `Files allowlist` 仅含该文件的 worker 执行，main 不亲自动手。
   - main 只用 `cat` 读 `root/agent_cache/main/{status.md,taste.md,taste_state/state.json}` 及排障所需的短小 `conclusion.md`；**不要**在 main 直接 `cat` `checkpoint.md`、`updatelog.md` 或 `architecture.md` 等文件，也不要让 `explorer` 代写文件或代读 `status.md`/`taste.md`。
   - `checkpoint.md` 的跨窗口意图处理：若用户要求参考或本轮调度需要消费它，由 main 派一个只读 `explorer`（Quick/Medium）检查并摘录其非空要点返回；随后 main 把消化后的具体目标与约束写进 worker 的 `Spec` / `Acceptance criteria`，再派独立 allowlist 的 bookkeeping worker 清空或更新 `checkpoint.md`。
2. **严禁向子代理传递内部 profile 路径**：
   - 派发给 `worker`（含 reviewer / taster）、`reviewer` 角色提示、`explorer`、`websearcher*` 的任何 `message` 或 `Spec` 中，**绝不出现 `status.md`、`taste.md`、`agent_cache/main/` 的路径或原文段落**，也绝不包含 `[taste:Hxxx]` 标签（`taster` 模板中 skill 明确要求的 `taste_md_path`、`state_dir` 等契约参数除外）。
   - main 把对 `status.md`、`taste.md` 的内化理解转译成**原生工程语言**写进 worker 的 `Spec` 和 reviewer 的 `Acceptance criteria`（例如「最小必要 diff、不引入未要求的抽象层、保持现有公开接口签名不变」）。
3. **状态文件路径与表头契约**：
   - 唯一权威状态文件是 `root/agent_cache/main/status.md`，必须且只能包含 `## 当前坐标`、`## 深层研究脉络`、`## 持续修正的问题直觉`、`## 下一步与开放问题` 四个二级标题（不加其他一、二级标题），保持 ≤200 行。
   - 初始计划获批、方向转向、里程碑达成、关键直觉修正或收尾时更新：main 组合全文 → 派 `Files allowlist` 仅含 `status.md` 绝对路径的 bookkeeping worker 写入 → 收到严格 `任务完成` 后由 main 亲自 `cat` 重读全文并校验四个标题（不一致则换新 worker 修正再重读，重读不触发新写入）。
4. **开发与记录归口**：
   - 不使用 `agent_cache/updatelog.md`；子代理开发证据落在各自的 `agent_cache/<category>/<YYYYMMDD-HHMMSS>-<slug>/`（`conclusion.md`、`decisions.md`、`artifacts/`、`trace.index`）。`trace.index` 仅在需要核查证据时按偏移/序号定点读取，绝不整份读 JSONL。
   - 需要给人看的总结/变更说明时，main 构思内容，由 worker 在 `Files allowlist` 中显式列入对应 `human_docs/<stable-topic-name>.md`（可顺带维护 `human_docs/README.md` 索引与「通用收尾完成条件」要求的依赖/下载文档），并在文档中链接相关 `agent_cache` 路径。worker 只能改 allowlist 里列出的文件，未列入的文档缺口在下一轮或同批 allowlist 中补齐。
5. **验证与审查的沙箱兼容**：
   - Codex 子代理运行在 `workspace-write` 沙箱内，启动 Codex 时的可写 workspace 必须覆盖项目 `root`（及必要的 `/tmp`），否则 worker 写入和容器/测试命令会被沙箱拦截；worker 遇到 sandbox/execpolicy 拒绝应如实报 `任务未完成`，不反复重试。
   - 所有容器内测试、`cargo`/`pytest` 验证或静态检查都应写入 `root` 外的临时目录或子代理自己的 `cache_dir`（例如指定 `TMPDIR`、`CARGO_TARGET_DIR`、`PYTHONDONTWRITEBYTECODE=1`、`pytest -p no:cacheprovider`），避免 reviewer 运行只读检查时污染源码树或违反其只读边界；reviewer 的审查重点包含容器路径契约、离线边界与 `AGENTS.md` 的通用工程规则。

## 按需读取指针

「按需读取」主体指有读权限的执行者（普通模式的 main、big-proj 模式下的 worker / `explorer`；reviewer 仅在 review 范围内需要核对约定时只读查阅）：

- **架构细节**：新增数据阶段、改动 `pre_data` / `outdata` 文件格式、调整断点续跑/cache 逻辑、设计或修改 `check` 检查项前，读取 `human_docs/architecture.md`。
- **环境操作**：修改 `.sif` 构建、容器挂载参数、离线环境变量、运行命令、依赖清单维护方式或容器环境排障前，读取 `human_docs/environment.md`。
- **风格与接口**：设计跨语言调用边界（Python 调 Rust 的机制）、拆分模块或需要函数式写法示例时，读取 `human_docs/style.md`。
- **人类文档内容**：修改使用说明或目录介绍时读取 `human_docs/README.md`；修改依赖或外部输入时分别读取 `human_docs/requirements.md`、`human_docs/Download_List.md` 对应章节。
- **历史与进度**：
  - 普通模式：仅在排查历史改动或交接时查阅 `agent_cache/updatelog.md`（优先看末尾最近条目，避免全文读入）。
  - `big-proj` 模式：main 的进度与脉络只读 `agent_cache/main/status.md`；排障或追溯某次具体实现细节时，按路径定点查看对应 `agent_cache/worker/<ts>-<slug>/conclusion.md`（小而短）或 `artifacts/` 中的 diff，绝不批量读整个 `agent_cache/worker/`。
- **参考资料**：任务涉及某篇论文、参考实现或历史方案，或用户与 `checkpoint.md` 明确指定时，按需查阅 `ref/` 下对应文件。
