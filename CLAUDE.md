# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> ⚠️ 起步状态:本仓库目前为空(已 `git init`,尚无提交)。下方记录的是项目**意图与约定**,而非已落地的架构。随着代码落地,请用真实的命令、模块边界与数据流替换占位内容,并删除本提示。

## 项目目标

FMU(Functional Mock-up Unit)**参数标定**工具:加载 FMU 模型,通过优化算法反复仿真,使模型输出逼近参考/实测数据,求解出最优参数集。核心依赖 [`fmpy`](https://github.com/CATIA-Systems/FMPy) 做 FMU 解析与仿真。

## 技术栈与约定

- 语言:Python(建议 3.10+)
- FMU 运行时:`fmpy`(`simulate_fmu` / `read_model_description` / `instantiate_fmu`)
- 数值/优化:`numpy`、`scipy.optimize`(或后续引入的标定算法库)
- 依赖管理:在 `pyproject.toml` 中声明(优先 `pyproject.toml` 而非裸 `requirements.txt`)

## 常用命令

> 以下为约定的标准入口,待对应文件创建后生效。

```bash
# 安装(开发模式)
pip install -e ".[dev]"

# 运行全部测试
pytest

# 运行单个测试文件 / 单个用例
pytest tests/test_calibration.py
pytest tests/test_calibration.py::test_objective_converges -v

# 带覆盖率
pytest --cov --cov-report=term-missing

# Lint / 格式化(若采用 ruff)
ruff check .
ruff format .
```

## 架构提示(标定类项目的典型分层)

标定流程几乎都围绕一个**优化外循环**驱动**仿真内循环**展开,落地时建议按此分层,保持各层可单独测试:

1. **FMU 适配层** — 封装 `fmpy`:加载 FMU、读取参数/变量元数据、按一组参数值跑一次仿真并返回时间序列输出。把 fmpy 的副作用(实例化/释放 C 运行时)集中在此层。
2. **目标函数层** — 给定参数向量 → 调用 FMU 适配层仿真 → 与参考数据对齐 → 返回标量误差(如 RMSE/加权残差)。这是优化器的接口边界。
3. **优化驱动层** — 用 `scipy.optimize` 等驱动目标函数,管理参数边界、初值、收敛判据。
4. **配置/IO 层** — 标定配置(待标定参数、边界、参考数据路径、求解器设置)与结果输出。配置数据应在边界处校验后再进入计算。

> FMU 仿真有状态且涉及 C 运行时,务必确保每次目标函数求值都正确实例化并释放 FMU 实例,避免内存泄漏或状态串扰。

## 待补充

代码落地后,请在此文件补充:真实的模块路径与职责、实际的 CLI/脚本入口、FMU 文件存放约定、参考数据格式、以及标定结果的产出形式。
