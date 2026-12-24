# Operations Research 资源精选

整理 GitHub 上值得关注的运筹学（Operations Research, OR）开源项目，涵盖优化求解器、应用工具和学习资料。此列表为入门索引，并非排名或完整清单。

## 通用优化与求解工具

- [Google OR-Tools](https://github.com/google/or-tools) — Google 开源的运筹优化工具集，支持线性/整数规划、约束规划、车辆路径和调度等问题。
- [Timefold Solver](https://github.com/TimefoldAI/timefold-solver) — Java/Kotlin 规划求解器，适用于车辆路径、员工排班、任务分配和维护计划等场景。
- [ojAlgo](https://github.com/optimatika/ojAlgo) — Java 数学优化与线性代数库，支持 LP、QP 和 MIP。

## 调度与路径优化

- [PyVRP](https://github.com/PyVRP/PyVRP) — Python 车辆路径问题求解器。
- [PyJobShop](https://github.com/PyJobShop/PyJobShop) — 使用约束规划建模和求解生产作业调度问题的 Python 工具。

## 教程与学习资料

- [CP-SAT Primer](https://github.com/d-krupke/cpsat-primer) — 介绍 Google OR-Tools CP-SAT 求解器的教程与示例。
- [Julia Programming for Operations Research — codes](https://github.com/chkwon/jpor_codes) — 《Julia Programming for Operations Research》配套代码。
- [Operations-Research-Theory](https://github.com/tanmoyie/Operations-Research-Theory) — 运筹学课程笔记及 Python 优化问题示例，包括旅行商和最小生成树等。

## 代码仓库（myRepos）

已按近 90 天提交活跃度收录 10 个活跃的 OR 代码仓库源码快照（2026-12-25 抓取），排名口径、许可证与提交数见 [myRepos/README.md](myRepos/README.md)：

- [HiGHS](myRepos/HiGHS) — LP / MIP 高性能求解器
- [xquad](myRepos/xquad) — 二次优化（QUBO / Ising）工具链
- [OR-Tools](myRepos/or-tools) — 运筹优化套件（LP/MIP、CP-SAT、路径、调度）
- [SCIP](myRepos/scip) — 混合整数与约束整数规划求解器
- [Pyomo](myRepos/pyomo) — Python 代数优化建模语言
- [Cbc](myRepos/Cbc) — 分支割平面 MIP 求解器
- [cuopt](myRepos/cuopt) — GPU 加速决策优化
- [Gecode](myRepos/gecode) — 约束规划工具包
- [Timefold Solver](myRepos/timefold-solver) — Java/Kotlin 规划与调度求解器
- [Optimization.jl](myRepos/Optimization.jl) — Julia 数学优化建模与求解接口

欢迎通过 Pull Request 补充其他高质量的运筹学项目，并注明项目用途、主要语言及许可证信息。
