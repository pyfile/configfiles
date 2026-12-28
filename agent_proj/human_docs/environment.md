# 容器环境与依赖维护手册（按需读取）

> 本文档在构建/修改 `.sif`、调整挂载、排查容器环境或更新依赖清单时查阅。

## 1. 路径映射与运行方式

- **宿主 ↔ 容器映射**：宿主机项目根目录 `root` → 容器 `/workspace`。
- **目录在宿主机与容器内的名字**：宿主机上的 `root/outdata`、`root/pre_data`、`root/board`、`root/cache` 即容器内的 `/workspace/outdata` 等同名目录。
- **外部目录**：原始数据通常挂载为 `/ori_data`；外部模型权重挂载到单独目录（例如 `/models` 或 `/ori_models`，具体路径在配置中指定，代码不写死）。
- **参考目录**：`root/ref` 位于 `/workspace/ref`，不是外部挂载点；若不希望容器内写入它，可在 apptainer 命令里对其单独加只读绑定（`--bind <project_root>/ref:/workspace/ref:ro`）。

## 2. 运行命令模板

> 以下命令中的 `<sif_path>` 和 `<project_root>` 按实际项目替换，并在项目 `README.md` 中记录最终可用命令。

离线运行容器（`--cleanenv` 防止宿主环境变量污染，同时显式传入必要变量）：

```bash
apptainer exec --cleanenv --nv \
  --bind <project_root>:/workspace \
  --bind <ori_data_path>:/ori_data:ro \
  --bind <models_path>:/models:ro \
  --env HF_HUB_OFFLINE=1,TRANSFORMERS_OFFLINE=1,WANDB_MODE=offline,PYTHONDONTWRITEBYTECODE=1 \
  --cwd /workspace \
  <sif_path> python src/<entry>.py [args...]
```

- 纯 CPU 或不需要 GPU 的计算可去掉 `--nv`。
- `cache/`、`outdata/`、`board/`、`pre_data/` 均在 `/workspace` 内，随 `root` 绑定自动对容器可写；请确保宿主机目录权限允许容器内用户写入。

## 2.1 自动化验证与 `big-proj` 只读检查兼容

- 子代理（worker）跑编译/测试时，将构建与缓存重定向到该 worker 的 `cache_dir` 或系统临时目录，避免把无关编译产物散落到 `src/` 或 `root/` 顶层，例如设置 `CARGO_TARGET_DIR=<cache_dir>/cargo-target`、`APPTAINER_CACHEDIR=<cache_dir>/apptainer-cache`、`TMPDIR=<cache_dir>/tmp`。
- **reviewer 或只读巡检**只执行非变异检查（如 `PYTHONDONTWRITEBYTECODE=1 python -m pytest -p no:cacheprovider ...`、`cargo check --target-dir /tmp/...` 或容器内 `--read-only` 临时检查），不在源码目录生成 `.pyc`、`__pycache__`、`.pytest_cache` 或正式输出到 `/workspace/outdata`；check 程序的检查报告如需写文件，验证时重定向到临时目录或对应 `cache_dir`。

## 3. 依赖的单一事实源（避免双写漂移）

- **Python 包版本**：唯一权威来源是 `pyproject.toml`（或项目选定的 `requirements.txt`）及锁文件；`human_docs/requirements.md` 不手抄一份容易过期的 Python 版本清单，只写入口指引和容器外系统要求。
- **Rust 依赖**：唯一权威来源是 `Cargo.toml` 与 `Cargo.lock`。
- **`human_docs/requirements.md` 只维护**：基础镜像/`.sif` 构建要求、apt/apk 等系统级软件包、CUDA/cuDNN/驱动要求、外部预编译工具版本，以及“其余 Python/Rust 包见哪个清单文件”的指引。
- **`.sif` 构建说明**：记录基础镜像来源、离线构建或 `--fakeroot` 构建命令、容器内安装步骤。注意：`.sif` 一次性构建时允许在有网环境装包；装好后项目代码运行时严格离线。
