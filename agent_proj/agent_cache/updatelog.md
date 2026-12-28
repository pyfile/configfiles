# Updatelog（仅普通模式使用）

> **适用范围**：本文件仅在未激活 `$big-proj` 的普通模式下由 agent 追加维护。
> 在 `$big-proj` 模式下不使用本文件：开发记录由每个子代理各自 `cache_dir` 下的 `conclusion.md` / `decisions.md` 以及 `human_docs/` 主题文档（链接相关 `cache_dir` 路径）承载，避免重复记账与上下文污染。

## 记录格式

每条记录使用如下结构：

```markdown
### YYYY-MM-DD | 第 N 轮（或简短主题）
- 改动内容：做了什么、为什么做
- 涉及文件：列出主要新增/修改/删除的路径
- 验证情况：在容器内运行了哪些命令（如 check / cargo test / 单步脚本）及结果；未运行的注明原因
- 同步更新：更新了哪些 human_docs 或 status.md（无则写“无”）
```
