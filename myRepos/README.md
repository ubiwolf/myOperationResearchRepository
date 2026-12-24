# myRepos

本目录收录 GitHub 上活跃度排名前 10 的运筹学（Operations Research, OR）开源代码仓库快照。

- **抓取日期**：2026-12-25（UTC）
- **活跃度口径**：默认分支近 90 天（2026-09-26 至 2026-12-25）提交数，由浅克隆仓库的 `git rev-list --count` 统计（含合并提交）；近 365 天提交数作为参考。
- **候选来源**：GitHub 仓库搜索（`operations research`、`topic:operations-research`、`linear-programming`、`mixed-integer-programming`、`constraint-programming`、`vehicle-routing`、`combinatorial-optimization` 等关键词/主题，按 star 降序取候选后逐一核对）。
- **范围**：实际提供求解器、建模工具或优化算法的代码仓库。已排除教程/书稿/清单类仓库（如 `d-krupke/cpsat-primer`、`chkwon/jpor_codes`、各类 `awesome-*`）、已归档仓库（如 `apache/incubator-kie-optaplanner`），以及疑似刷星或冒名的仓库（如 `birdmedia03/gurobi-optimizer`、`juliagibson1560/simul8`：2026-12-13 创建、0 fork，与所声称的商业产品不符）。
- **边界说明**：第 10 名与第 11 名非常接近——`SciML/Optimization.jl` 155 次，`chocoteam/choco-solver` 151 次，`optimatika/ojAlgo` 117 次，`coin-or/Clp` 121 次。

## 排名

| # | 仓库 | 方向 | 主要语言 | 许可证 | Stars | 近90天提交 | 近365天提交 | 快照 commit |
|---|------|------|----------|--------|------:|-----------:|-----------:|-------------|
| 1 | [ERGO-Code/HiGHS](https://github.com/ERGO-Code/HiGHS) | LP / MIP 高性能求解器 | C++ | MIT | 2,024 | 1,307 | 4,416 | [`ae2dc9e`](https://github.com/ERGO-Code/HiGHS/commit/ae2dc9ee986af5687dc9c0bf2759f3d5e8b558da) |
| 2 | [QuipNetwork/xquad](https://github.com/QuipNetwork/xquad) | 二次优化（QUBO / Ising / 整数）工具链 | Rust / Python | AGPL-3.0 | 5,579 | 551 | 1,041 | [`686c6e3`](https://github.com/QuipNetwork/xquad/commit/686c6e350a2ed306d25be244fcf423a2009394c3) |
| 3 | [google/or-tools](https://github.com/google/or-tools) | 运筹优化套件（LP/MIP、CP-SAT、路径、调度） | C++ / Python / Java | Apache-2.0 | 14,751 | 532 | 1,262 | [`017b6e2`](https://github.com/google/or-tools/commit/017b6e219a35be26bc8ae6ce5b23218e8f606549) |
| 4 | [scipopt/scip](https://github.com/scipopt/scip) | 混合整数与约束整数规划求解器 | C | Apache-2.0 | 694 | 519 | 1,880 | [`d8c89f3`](https://github.com/scipopt/scip/commit/d8c89f3875fa36e79263caf2c78a618afadcc472) |
| 5 | [Pyomo/pyomo](https://github.com/Pyomo/pyomo) | Python 代数优化建模语言 | Python | BSD-3-Clause | 2,590 | 394 | 2,478 | [`4ac01f5`](https://github.com/Pyomo/pyomo/commit/4ac01f58be3e998126883318e658c508375985e6) |
| 6 | [coin-or/Cbc](https://github.com/coin-or/Cbc) | 分支割平面 MIP 求解器 | C++ | EPL-2.0 | 1,033 | 300 | 738 | [`24e9f22`](https://github.com/coin-or/Cbc/commit/24e9f22729ebe0363b800c9f27556f7c9b27af17) |
| 7 | [NVIDIA/cuopt](https://github.com/NVIDIA/cuopt) | GPU 加速决策优化（LP/MIP、车辆路径） | CUDA / Python | Apache-2.0 | 1,169 | 288 | 1,089 | [`57cec9c`](https://github.com/NVIDIA/cuopt/commit/57cec9cc799f216e53d11ab6b70e878d8dc7239c) |
| 8 | [Gecode/gecode](https://github.com/Gecode/gecode) | 约束规划（CP）工具包 | C++ | MIT | 344 | 249 | 387 | [`5f57b57`](https://github.com/Gecode/gecode/commit/5f57b57bd954b40eaf1aec83d2f663ef56233d8a) |
| 9 | [TimefoldAI/timefold-solver](https://github.com/TimefoldAI/timefold-solver) | Java/Kotlin 规划与调度求解器 | Java / Kotlin | Apache-2.0 | 1,907 | 158 | 609 | [`c10a8f6`](https://github.com/TimefoldAI/timefold-solver/commit/c10a8f6d7db2851e7dd1abf2451a0a555b2ee24d) |
| 10 | [SciML/Optimization.jl](https://github.com/SciML/Optimization.jl) | Julia 数学优化建模与求解接口 | Julia | MIT | 854 | 155 | 491 | [`ec0caff`](https://github.com/SciML/Optimization.jl/commit/ec0caff6c817de052e30cf22d4bfdf514412af96) |

## 目录说明

- 每个子目录是对应仓库在表中 commit 处的**源码树快照**，不包含 `.git` 历史；因此体积远小于完整克隆（合计约 487 MB）。
- 各目录内保留上游 `LICENSE` 文件，版权归原作者所有。后续更新请参考上游仓库。
- 许可证提示：`xquad` 使用 AGPL-3.0，`Cbc` 使用 EPL-2.0，其余为 MIT / BSD-3-Clause / Apache-2.0；再分发时请遵守对应许可证条款。

### 排名之外值得关注的候选

| 仓库 | 近90天提交 | 说明 |
|------|-----------:|------|
| [chocoteam/choco-solver](https://github.com/chocoteam/choco-solver) | 151 | Java 约束规划求解器，与第 10 名仅差 4 次提交 |
| [coin-or/Clp](https://github.com/coin-or/Clp) | 121 | COIN-OR 线性规划求解器 |
| [optimatika/ojAlgo](https://github.com/optimatika/ojAlgo) | 117 | Java 数学优化与线性代数库（README 已列） |
| [PyVRP/PyVRP](https://github.com/PyVRP/PyVRP) | 29 | 车辆路径问题求解器 |
| [coin-or/python-mip](https://github.com/coin-or/python-mip) | 11 | Python MIP 建模工具 |
| [PyJobShop/PyJobShop](https://github.com/PyJobShop/PyJobShop) | 0 | 作业车间调度（近 90 天无提交） |
