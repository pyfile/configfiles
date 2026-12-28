# 代码风格、函数式范式与跨语言接口（按需读取）

> 本文档在拆分模块、设计 Python/Rust 边界或需要编码范式示例时查阅。

## 1. 模块化目录约定

- 主程序入口保持薄：只负责解析配置、装配依赖、调用阶段函数并落盘结果。
- 可复用计算逻辑放在 `src/modules/`（Python 包或 Rust crate/模块），按领域能力拆模块，而不是按“大文件脚本”堆叠。
- 预处理、主计算、绘图、check 各自的入口脚本放在 `src/` 下清晰位置（如 `src/preprocess.py`、`src/main.py` 或 `src/main.rs`、`src/plot.py`、`src/check_env.py`，落地时在 README 写明实际入口）。

## 2. 函数式范式落地准则

优先追求**可单独测试、无隐藏 I/O 的变换函数**：

- **纯计算核心 + 薄 I/O 外壳**：把算法/数学变换写成接收数据与配置、返回结果的纯函数；读写文件、写 log、更新全局计数器等副作用放在流程入口或专门的 I/O 适配函数里。
- **显式优于隐式**：依赖（随机种子、配置、权重路径）作为参数传入，不读模块级可变全局变量；避免原地修改传入的可变参数。
- **不可变数据优先**：配置用不可变结构（如 Python `dataclasses.dataclass(frozen=True)`、Rust `struct` + 不可变引用）传递；转换返回新值或明确的增量结果。
- **组合代替深层分支**：用流水线式的阶段函数串联 `original → pre_data → post_data`，每个阶段只关心自己的输入契约和输出契约。

示例对比（Python 风格示意）：

```python
# 推荐：纯函数，输入输出显式，配置不可变
def normalize_batch(batch: Tensor, mean: Tensor, std: Tensor) -> Tensor:
    return (batch - mean) / std

# 模型定义属于框架要求的部分，正常使用 nn.Module
class MyModel(nn.Module):
    def __init__(self, cfg: ModelConfig) -> None:
        super().__init__()
        self.backbone = build_backbone(cfg)

    def forward(self, x: Tensor) -> Tensor:
        return self.backbone(x)
```

## 3. Python 与 Rust 衔接约定

> 项目首次落地时在下方选定一种主衔接方式并固定下来，避免不同模块各用一套机制：

- **首选判断依据**：
  - 计算被 Python/PyTorch 高频逐 batch 调用、对调用开销敏感 → 优先用 **PyO3 + maturin** 编译为 Python 扩展模块，把密集计算放进 Rust 函数/类。
  - 计算是独立的大规模离线批处理、输入输出本来就落盘 → 用 **Rust CLI 二进制 + Python 胶水脚本调用**（Python 负责准备参数、调用子进程、整理 `outdata`），进程边界最简单、最好排查。
- **数据边界**：跨语言边界传递原始 buffer / NumPy 数组或序列化后的字节流，减少逐元素转换；大数组优先零拷贝视图（PyO3 buffer protocol）或共享内存/内存映射文件。
- **错误传递**：Rust 侧返回 `Result<T, E>`，在扩展边界转换为清晰的 Python 异常；CLI 边界用非零退出码和 stderr 明确报错。
- **测试边界**：Rust 纯计算逻辑用 `cargo test` 单测；Python 侧对扩展/子进程接口做最小集成测试（测试数据放测试目录或 `/workspace/cache` 下临时目录，不污染 `outdata`）。
