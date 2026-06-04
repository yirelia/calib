# calib

FMU(Functional Mock-up Unit)参数标定工具,基于 [fmpy](https://github.com/CATIA-Systems/FMPy)。

加载 FMU 模型,通过优化算法反复仿真,使模型输出逼近参考/实测数据,求解最优参数集。

## 环境与安装

本项目使用 conda 环境 `calib`(Python 3.12),依赖通过 `pyproject.toml` 声明、用 [uv](https://docs.astral.sh/uv/) 管理。

```bash
conda activate calib
pip install -e ".[dev]"      # 首次安装(或克隆后)同步全部依赖
```

## 依赖管理(uv)

依赖的增删统一用 **`uvc`**——它是一个别名,让 uv **默认作用于 calib conda 环境**(写入 `pyproject.toml` + 装进 calib + 更新 `uv.lock`,不会新建 `.venv`)。别名已配置在 `~/.zshrc`:

```bash
alias uvc='UV_PROJECT_ENVIRONMENT=/Users/yangrui/miniforge3/envs/calib uv'
```

常用命令(新开终端后生效;当前终端先 `source ~/.zshrc`):

```bash
conda activate calib

uvc add pandas               # 增加运行时依赖 → 自动写入 [project.dependencies]
uvc add --dev mypy           # 增加开发依赖   → 自动写入 dev 依赖组
uvc remove pandas            # 移除依赖(同步改 pyproject + 卸载)
uvc sync                     # 按 pyproject/uv.lock 把环境对齐(克隆或换机后用)
uvc lock                     # 仅重新解析并更新 uv.lock
```

> **注意**
> - 必须用 `uvc` 而不是裸 `uv`:裸 `uv add` 会忽略 conda、自建 `.venv` 并装错地方。
> - uv 会按 `pyproject.toml` **修剪** calib 环境(卸载未声明的包),所以 calib 应专供本项目使用。
> - `uv.lock` 已纳入版本控制,用于复现完全一致的依赖版本。

## 测试

```bash
pytest
```
