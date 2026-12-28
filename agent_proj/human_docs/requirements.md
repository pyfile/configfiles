# 容器与环境依赖说明（requirements.md）

> 本文件面向人类准备 `.sif` 容器时阅读，说明**基础镜像、系统级软件包、GPU/CUDA 工具链和构建要求**。
> Python 包与版本以项目根目录 / `src/` 下的 `pyproject.toml`（或 `requirements.txt`）为准；Rust 依赖以 `Cargo.toml` 与 `Cargo.lock` 为准。修改包依赖时改上述清单，不要只改本文档。

## 1. 基础环境

- 目标容器格式：Apptainer `.sif`
- 基础镜像（Base Image）：（填写镜像地址及 tag/digest，例如 `ubuntu:22.04` 或 PyTorch 官方镜像）
- 需要挂载的宿主环境特性：（如 GPU 支持 `--nv`；无特殊需求填“仅文件绑定”）
- CUDA / cuDNN / 驱动版本要求（如适用）：

## 2. 系统级软件包（apt / apk / 编译工具链等）

| 软件包名 | 版本约束（如有） | 用途（哪个模块/编译步骤需要） |
| :--- | :--- | :--- |
| 例：`build-essential` / `cargo` / `rustc` | 例：Rust >= 1.xx | 编译 Rust 扩展或二进制 |
| （按需补充） | | |

## 3. Python 与 Rust 包清单入口

- Python 依赖文件位置：（填写相对路径，如 `src/pyproject.toml` 或 `src/requirements.txt`）
- Rust Cargo 工程位置：（填写 `Cargo.toml` 所在目录）
- 关键版本约束说明（如 `torch` 版本必须与容器内 CUDA 版本匹配，在此写明对应关系）：

## 4. 建议的 `.sif` 构建方式（摘要）

（填写基础镜像准备、离线构建或 `--fakeroot` 构建命令，以及构建完成后放入宿主机哪个路径。）
