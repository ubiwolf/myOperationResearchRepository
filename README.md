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

## 代码仓库（活跃度前 15）

已按近 90 天提交活跃度收录 15 个活跃的 OR 代码仓库，直接放在本仓库根目录（2026-12-25 抓取）：

| # | 目录 | 仓库 | 方向 | 主要语言 | 许可证 | Stars | 近90天提交 | 近365天提交 |
|---|------|------|------|----------|--------|------:|-----------:|-----------:|
| 1 | [HiGHS](HiGHS) | [ERGO-Code/HiGHS](https://github.com/ERGO-Code/HiGHS) | LP / MIP 高性能求解器 | C++ | MIT | 2,024 | 1,307 | 4,416 |
| 2 | [xquad](xquad) | [QuipNetwork/xquad](https://github.com/QuipNetwork/xquad) | 二次优化（QUBO / Ising / 整数）工具链 | Rust / Python | AGPL-3.0 | 5,579 | 551 | 1,041 |
| 3 | [or-tools](or-tools) | [google/or-tools](https://github.com/google/or-tools) | 运筹优化套件（LP/MIP、CP-SAT、路径、调度） | C++ / Python / Java | Apache-2.0 | 14,751 | 532 | 1,262 |
| 4 | [scip](scip) | [scipopt/scip](https://github.com/scipopt/scip) | 混合整数与约束整数规划求解器 | C | Apache-2.0 | 694 | 519 | 1,880 |
| 5 | [pyomo](pyomo) | [Pyomo/pyomo](https://github.com/Pyomo/pyomo) | Python 代数优化建模语言 | Python | BSD-3-Clause | 2,590 | 394 | 2,478 |
| 6 | [Cbc](Cbc) | [coin-or/Cbc](https://github.com/coin-or/Cbc) | 分支割平面 MIP 求解器 | C++ | EPL-2.0 | 1,033 | 300 | 738 |
| 7 | [cuopt](cuopt) | [NVIDIA/cuopt](https://github.com/NVIDIA/cuopt) | GPU 加速决策优化（LP/MIP、车辆路径） | CUDA / Python | Apache-2.0 | 1,169 | 288 | 1,089 |
| 8 | [gecode](gecode) | [Gecode/gecode](https://github.com/Gecode/gecode) | 约束规划（CP）工具包 | C++ | MIT | 344 | 249 | 387 |
| 9 | [timefold-solver](timefold-solver) | [TimefoldAI/timefold-solver](https://github.com/TimefoldAI/timefold-solver) | Java/Kotlin 规划与调度求解器 | Java / Kotlin | Apache-2.0 | 1,907 | 158 | 609 |
| 10 | [Optimization.jl](Optimization.jl) | [SciML/Optimization.jl](https://github.com/SciML/Optimization.jl) | Julia 数学优化建模与求解接口 | Julia | MIT | 854 | 155 | 491 |
| 11 | [choco-solver](choco-solver) | [chocoteam/choco-solver](https://github.com/chocoteam/choco-solver) | Java 约束规划求解器 | Java | BSD-3-Clause | 784 | 151 | 329 |
| 12 | [Clp](Clp) | [coin-or/Clp](https://github.com/coin-or/Clp) | COIN-OR 线性规划求解器 | C++ | EPL-2.0 | 504 | 121 | 206 |
| 13 | [ojAlgo](ojAlgo) | [optimatika/ojAlgo](https://github.com/optimatika/ojAlgo) | Java 数学优化与线性代数库 | Java | MIT | 521 | 117 | 244 |
| 14 | [cvxpy](cvxpy) | [cvxpy/cvxpy](https://github.com/cvxpy/cvxpy) | Python 凸优化建模语言 | Python / C++ | Apache-2.0 | 6,443 | 107 | 397 |
| 15 | [libminizinc](libminizinc) | [MiniZinc/libminizinc](https://github.com/MiniZinc/libminizinc) | MiniZinc 约束建模语言编译器 | MiniZinc / C++ | MPL-2.0 | 713 | 107 | 317 |

**统计口径与说明**

- **活跃度口径**：默认分支近 90 天（2026-09-26 至 2026-12-25）提交数，由浅克隆仓库的 `git rev-list --count` 统计（含合并提交）；近 365 天提交数作为参考。
- **候选来源**：GitHub 仓库搜索（`operations research`、`topic:operations-research`、`linear-programming`、`mixed-integer-programming`、`constraint-programming`、`vehicle-routing`、`combinatorial-optimization` 等关键词/主题，按 star 降序取候选后逐一核对）。范围为实际提供求解器、建模工具或优化算法的代码仓库，已排除教程/书稿/清单类仓库（如 `d-krupke/cpsat-primer`、`chkwon/jpor_codes`、各类 `awesome-*`）、已归档仓库（如 `apache/incubator-kie-optaplanner`），以及疑似刷星或冒名的仓库（如 `birdmedia03/gurobi-optimizer`、`juliagibson1560/simul8`）。
- **并列与边界**：第 14、15 名均为 107 次提交（按 Stars 排序）；其后为 `coin-or/Cgl`（99）、`coin-or/Osi` / `cpmpy/cpmpy`（38）。
- **快照说明**：每个目录是对应仓库默认分支在 2026-12-25 抓取时的**源码树快照**，不包含 `.git` 历史；各目录保留上游 `LICENSE` 文件，版权归原作者所有。后续更新请参考上游仓库。
- **许可证提示**：`xquad` 使用 AGPL-3.0，`Cbc` / `Clp` 使用 EPL-2.0，`libminizinc` 使用 MPL-2.0，其余为 MIT / BSD-3-Clause / Apache-2.0；再分发时请遵守对应许可证条款。

### 排名之外值得关注的候选

| 仓库 | 近90天提交 | 说明 |
|------|-----------:|------|
| [coin-or/Cgl](https://github.com/coin-or/Cgl) | 99 | COIN-OR 分支割平面库 |
| [coin-or/Osi](https://github.com/coin-or/Osi) | 38 | COIN-OR 求解器统一接口 |
| [cpmpy/cpmpy](https://github.com/cpmpy/cpmpy) | 38 | Python 约束规划建模库 |
| [PyVRP/PyVRP](https://github.com/PyVRP/PyVRP) | 29 | 车辆路径问题求解器 |
| [coin-or/python-mip](https://github.com/coin-or/python-mip) | 11 | Python MIP 建模工具 |
| [PyJobShop/PyJobShop](https://github.com/PyJobShop/PyJobShop) | 0 | 作业车间调度（近 90 天无提交） |

欢迎通过 Pull Request 补充其他高质量的运筹学项目，并注明项目用途、主要语言及许可证信息。
