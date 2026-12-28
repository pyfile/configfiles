# 项目源码说明（README.md）

> 本文档介绍 `src/` 中实现的项目内容、目录结构和使用方法，供人类阅读。代码行为约定以 `AGENTS.md` 为准；修改运行方式或目录结构时需同步更新本文件。

## 1. 项目简介

（用 3–5 句话说明：本项目解决什么问题；预处理 → 主计算（Python/Rust 分工）→ 绘图/展示的整体流程。）

## 2. 目录结构概览

- `src/`：源码根目录（容器内 `/workspace/src`）
  - `src/modules/`：主程序复用的核心模块函数（纯函数计算核心、数据读写、配置定义等）
  - （在此处补充实际入口文件名与职责，例如：预处理入口、主程序入口、绘图入口、环境检查入口）
- `human_docs/`：面向人类的文档
  - `README.md`（本文件）、`requirements.md`（容器与系统依赖）、`Download_List.md`（离线预下载数据与权重）
  - `architecture.md`、`environment.md`、`style.md`：架构契约、容器操作手册、代码风格与跨语言接口细节
- `agent_cache/`：agent 跨窗口协作状态与运行记录
  - `checkpoint.md`：跨窗口修改意图暂存
  - `main/`：`status.md`（四个固定标题的状态与研究脉络）、`taste.md` 等（`big-proj` 模式下管理）
  - `worker/`、`reviewer/`、`taster/`：`big-proj` 模式下每次子代理运行落盘的 `conclusion.md`、`decisions.md` 与 `artifacts/` 证据目录
  - `updatelog.md`：仅普通模式使用的开发日志
- `ref/`：参考论文、参考代码仓库、历史方案（只读参考，运行代码不依赖它）
- 运行时生成的卫星目录：`pre_data/`、`outdata/`、`board/`、`cache/`（均在 `root` 下，容器内为 `/workspace/<目录名>`）
- 外部挂载目录：原始数据目录（如容器内 `/ori_data`）、外部模型权重目录

## 3. 环境准备

1. 根据 `human_docs/requirements.md` 准备 Apptainer `.sif` 容器。
2. 根据 `human_docs/Download_List.md` 提前下载原始数据和模型权重到本地对应位置。
3. 容器启动时的目录绑定（`--bind`）与离线环境变量设置，记录在下面「运行方法」中。

## 4. 使用方法（容器内执行）

> 以下命令默认 `root` 已挂载到 `/workspace`，当前工作目录为 `/workspace`。项目首次实现后填写并验证真实命令。

1. **检查运行环境**：
   ```bash
   python src/<check_entry>.py [参数]
   ```
2. **数据预处理（如有需要）**：
   - 输入：`/ori_data`（只读）
   - 输出：`/workspace/pre_data`
   ```bash
   python src/<preprocess_entry>.py [参数]
   ```
3. **运行主程序**（生成 `post_data`、log 与监控图）：
   - 输出：持久化结果到 `/workspace/outdata`，监控图和 log 到 `/workspace/board`，暂存到 `/workspace/cache`
   ```bash
   python src/<main_entry>.py [参数]
   ```
4. **绘图与结果展示**（独立调整风格，不影响主程序）：
   ```bash
   python src/<plot_entry>.py [参数]
   ```

（若部分步骤使用 Rust 二进制或 Rust Python 扩展，在此写明构建命令如 `maturin develop --release` / `cargo build --release` 及调用方式。）

## 5. 断点续跑与结果位置

- 运行产物位置说明：`outdata` 中每次运行/各结果文件的含义，`board` 中监控图与日志的位置。
- 中断后如何恢复：说明默认是否自动读取 `/workspace/cache` 暂存进度，以及强制重跑的参数。
