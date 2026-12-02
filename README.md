# 普通 Spectre 超砖中孤立双大星的斐波那契计数

王久一 · 研究预印本 · v1.0.0 · 2026-12-02

*Fibonacci counts of isolated pairs of major star triples in ordinary Spectre supertiles*

在从一块普通 Spectre 砖出发生成的有限超砖 Δₙ 中，以完整的三砖星为顶点，以两颗星共至少一条完整单位边为邻接。记 I(n) 为恰含两颗星、且两颗均为大星的连通分量数。对每个 n ≥ 3，有 **I(n) = F₍₃ₙ₋₅₎**，其中 F₀ = 0，F₁ = 1。第 3 至第 7 层的计数依次为 3、13、55、233、987。

这里讨论的是 Boris K. Horvat 补表第 2 表中第一代 C 类星团的计数 N_GC(n)。Horvat 已列出这条公式，并说明其星团计数来自有限层实验。本预印本给出一份针对所有层数的证明。OEIS A400824 还涉及较大星团中的配对，计数范围更广。[Horvat 原表，第 4 页](https://oeis.org/A400812/a400812_2.pdf#page=4)

## 阅读与复现

- [中文研究说明 PDF](spectre-isolated-major-pairs-zh.pdf) · [HTML 版](spectre-isolated-major-pairs-zh.html)
- [证明源码与有限证书](proof-source.zip) · [空目录完整编译记录](clean-build-log.txt)

使用 Lean 4.12.0 和 Python 3.9 或更新版本，在仓库根目录执行下列命令。重放器验证源码哈希，在临时空目录逐模块编译。最后一行应显示 `PASS: 54 modules built from source.`。

```sh
python -m zipfile -e proof-source.zip proof
cd proof
python verify.py --lean lean
```

主定理在压缩包内的 `src/SpectreTheorem.lean`，名为 `SpectreTheorem.fibonacci_count`。它将 Kaplan 几何坐标中的共边、星团的无重复枚举和斐波那契计数接通。定理显式使用大两层超砖中不同砖内部互不重叠的条件 `DisjointInteriors`。其几何依据来自原作者的合法铺面构造以及简单多边形的绕数判据。部分有限检验依赖 Lean 4.12.0 的原生计算。[Smith、Myers、Kaplan 与 Goodman-Strauss 的构造，附录 A](https://arxiv.org/html/2305.17743v2#A1)

可用另一条计算路线核对小例子。在解压所得的 `proof` 目录执行 `python certificate/coordinate_census.py 3 4 5`，由 Kaplan 的放置规则直接生成几何坐标，分别得到 3、13、55 对。[Kaplan 的原始绘图程序](https://cs.uwaterloo.ca/~csk/spectre/)

## 作者、贡献与引用

王久一发起并确定研究问题和验收目标。Codex 协助设计计数论证、生成和调试 Lean 代码及计算证书、运行重放验证，并起草研究说明。该版本以预印本形式供复核，尚未经独立期刊同行评审。

建议引用：王久一（2026），《普通 Spectre 超砖中孤立双大星的斐波那契计数》，v1.0.0，Zenodo。[DOI 10.5281/zenodo.24755942](https://doi.org/10.5281/zenodo.24755942) · [引用信息](CITATION.cff)

论文采用 CC BY 4.0，新写的程序采用 MIT，随附的第三方程序保留原许可。[许可范围与第三方归属](RIGHTS.md)

**检索词**　Spectre tiling · isolated pairs of major star triples · finite supertile · Horvat Table 2 · N_GC · A033887 · Fibonacci numbers · Lean 4
