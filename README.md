# 📦 Modern Python Library × AI Collaboration（Template）

> **定位**：面向“库模式”的现代 Python 模板，强调**简洁工程结构**与**AI 协作规范**。
> **用途**：既可做模型推理组件、数据处理/指标计算库，也可承载小型数据分析算子。
> **协作**：Git 版本管理 + Cursor 项目规则（只保留两条示例规则）。

---

## 1) 目录结构（最小可用）

```text
repo/
├─ src/
│  └─ your_pkg/
│      ├─ __init__.py
│      └─ core.py
├─ tests/
│  └─ test_core.py
├─ examples/
│  └─ minimal.py
├─ .cursor/
│  └─ rules/
│      ├─ rule-format-always.mdc                # 规则写作与组织（全局）
│      └─ git-commit-conventional-agent.mdc     # 提交信息规范（Agent）
├─ .github/workflows/ci.yml
├─ pyproject.toml
├─ Makefile
├─ README.md  LICENSE  .gitignore  .editorconfig
```

> 仅保留 `__init__.py + core.py` 两个文件作为起步示例；后续按需求扩展包结构。

---

## 2) 快速开始

```bash
python -m venv .venv && source .venv/bin/activate    # Win: .venv\Scripts\activate
pip install -U pip
pip install -e .[dev]

# 本地质量闸门（与 CI 同步）
make qa
```

作为库使用（示例）：

```python
from your_pkg.core import add
print(add(2, 3))  # -> 5
```

---

## 3) AI 协作（仅两条规则）

本模板只保留两条 **Cursor Rules**，便于最小化上手：

1. **`rule-format-always.mdc`**（全局）

   * 用途：统一**如何编写规则文件**与**放置位置/命名/前言字段**。
   * 规范：文件需包含前言三要素 `description / globs / alwaysApply`，主体三段 **“使用场景 / 关键规则 / 示例”**；`globs` 不加引号、禁止 `{}` 分组；示例仅用 `<example>` 标签且缩进 2 格。
   * 用法：默认全局生效（`alwaysApply: true`），作为规则写作与组织的**唯一权威**。

2. **`git-commit-conventional-agent.mdc`**（Agent）

   * 用途：在**生成/审校 Git 提交信息**时使用，确保符合 **Conventional Commits**，便于工具生成 changelog。
   * 规范：`<type>(<scope>): <subject>`，`type` 取 `feat|fix|docs|perf|refactor|style|test|chore`；`subject` 动词开头、一般现在时、末尾不加句号；可选 `<body>` 与 `<footer>`，`BREAKING CHANGE:` 放在 footer。
   * 用法：在 Cursor 对话/Composer 中通过 **`@Cursor Rules`** 点选该规则后，请 AI 生成/修订提交信息。

**在 Cursor 中使用建议**

* 在对话/Composer 里 `@src`、`@tests`，再 `@Cursor Rules` 选择：

  * `rule-format-always.mdc`（通常默认已生效）
  * `git-commit-conventional-agent.mdc`（需要生成 commit message 时加载）
* 引导语示例：

  > “请阅读 `git-commit-conventional-agent.mdc`，为本次改动生成 3 条备选提交信息，分别包含简短/详细/含 issue 关联 的版本。”

---

## 4) Makefile 的作用（为什么留它）

**一句话**：把“质量闸门”**一键化**，让 **人/AI/CI** 三端跑同一套命令，减少环境差异与口头约定。

```makefile
.PHONY: qa fmt type test
qa: fmt type test
fmt:
	ruff check . && black --check .
type:
	mypy src/
test:
	pytest -q
```

* 本地：开发者与 AI 修改后统一执行 `make qa`。
* CI：工作流与 `make qa` 保持一致，避免“本地过了/CI 挂了”。
* 规范：搭配 `git-commit-conventional-agent.mdc`，形成**提交前检查 + 规范化提交**的闭环。

---

## 5) CI（轻量）

`.github/workflows/ci.yml`：在 push/PR 时运行 `ruff`、`black --check`、`mypy`、`pytest`。

> 如需覆盖率门槛、文档发布、打包发布等，可在此基础上逐步扩展。

---

## 6) 版本与贡献

* **语义化版本**：Tag `vX.Y.Z`。
* **提交规范**：遵循 `git-commit-conventional-agent.mdc`。
* **贡献流程**：新分支 → 本地 `make qa` 通过 → 发起 PR（写清变更/影响/验证/回滚）→ CI 全绿后合并。

---

## 7) 附：关键文件片段

**`pyproject.toml`（核心段）**

```toml
[build-system]
requires      = ["hatchling>=1.26"]
build-backend = "hatchling.build"

[project]
name = "your-pkg"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []

[project.optional-dependencies]
dev = ["ruff>=0.5","black>=24.4","pytest>=8.2","pytest-cov>=5","mypy>=1.10"]
```

**`src/your_pkg/core.py`**

```python
from __future__ import annotations

def add(a: int, b: int) -> int:
  """Return the sum of two integers.

  Example:
    >>> add(2, 3)
    5
  """
  return a + b
```

**`tests/test_core.py`**

```python
from your_pkg.core import add

def test_add():
  assert add(2, 3) == 5
```

---

### ✅ 小结

* 最小库结构，**只保留两条规则**：

  1. `rule-format-always.mdc`（规则写作与组织规范 · 全局）
  2. `git-commit-conventional-agent.mdc`（提交信息规范 · Agent）
* 保持**工程化质量闸门**（Makefile/CI）与 **AI 协作闭环**（规则 + 提交规范）。
* 需要时再按项目添加更多规则与模块，模板不设限、可渐进扩展。
