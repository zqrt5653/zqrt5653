# 你好，我是 zqrt5653 👋

**把每天重复的事写成脚本** —— Python 自动化 · A 股数据整理 · 正在学工程化

[![a-share-screener CI](https://github.com/zqrt5653/a-share-screener/actions/workflows/ci.yml/badge.svg)](https://github.com/zqrt5653/a-share-screener/actions/workflows/ci.yml)

## 精选项目

### 📈 a-share-screener —— A 股尾盘选股初筛

读一份日线快照 CSV，按涨幅区间、收盘强度、量比、成交额、换手率六条硬条件筛选，再按 100 分打分排序。

| | |
| --- | --- |
| 跑起来 | `python src/screener.py data/sample_watchlist.csv` |
| 依赖 | 无，纯 Python 标准库，3.9+ |
| 质量 | 13 个单元测试，push 后 GitHub Actions 自动跑 |
| 准则 | MIT 开源，可商用 |
| 线上 | [说明页](https://zqrt5653.github.io/a-share-screener/) · [源码](https://github.com/zqrt5653/a-share-screener) |

> 教学示例，规则未经过回测，不构成投资建议。

## 于什么写代码

- 手上有一堆重复的表格工作 → 写成 CSV 进、报表出的脚本
- 不想靠“我记得当时是这样” → 写了就用 `unittest` 钉住，CI 每次自动验
- 对 AI 工具的态度：能给 AI 写行为规则（`AGENTS.md`），而不是靠它自己猜

## 工具栈

![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab?logo=python&logoColor=white)
![StandardLibrary](https://img.shields.io/badge/deps-0-brightgreen)
![unittest](https://img.shields.io/badge/test-unittest-blue)
![GitHub Actions](https://img.shields.io/badge/CI-Actions-2088ff?logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/site-Pages-222?logo=github&logoColor=white)

## 当前进度

- ✅ 项目骨架、规则、测试、CI、Pages 已就绪
- 🚧 [把示例数据换成真实行情](https://github.com/zqrt5653/a-share-screener/issues/1)（进行中）
- 📚 下一步：回测统计与阈值外置

## 找入口

- 全部仓库：[github.com/zqrt5653?tab=repositories](https://github.com/zqrt5653?tab=repositories)
- 有建议或发现 bug：直接开 [Issue](https://github.com/zqrt5653/a-share-screener/issues)

---

<sub>这个仓库是 GitHub 的个人主页仓库：与用户名同名的公开仓库 README 会直接显示在主页顶部。</sub>
