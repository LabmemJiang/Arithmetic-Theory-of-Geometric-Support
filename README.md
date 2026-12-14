# Arithmetic Theory of Geometric Support

**Kenan Jiang** · Four preprints · [Mathematics collection](https://github.com/LabmemJiang/math#arithmetic-theory-of-geometric-support)

A divisor detects a cohomology class if its restriction to the divisor is nonzero. It supports the class if the class vanishes on the complement. These papers study how the two conditions are related for rational Hodge classes and how the degree of a divisor affects the arithmetic tests for support.

| Part | Paper | PDF | LaTeX |
| --- | --- | --- | --- |
| I | [Foundations and Rational Detection](I-Foundations-and-Rational-Detection/) | [9 pages](I-Foundations-and-Rational-Detection/main.pdf) | [Source](I-Foundations-and-Rational-Detection/main.tex) |
| II | [Degree Bounds for Algebraic Cycles and Nodal Sections](II-Degree-Bounds/) | [9 pages](II-Degree-Bounds/main.pdf) | [Source](II-Degree-Bounds/main.tex) |
| III | [Quantitative Lifting and Support Jumps](III-Quantitative-Lifting/) | [10 pages](III-Quantitative-Lifting/main.pdf) | [Source](III-Quantitative-Lifting/main.tex) |
| IV | [Frobenius, Pole Slopes and Geometric Support](IV-Frobenius-and-Pole-Slopes/) | [12 pages](IV-Frobenius-and-Pole-Slopes/main.pdf) | [Source](IV-Frobenius-and-Pole-Slopes/main.tex) |

## Reading guide

**I.** The survey develops a tensor formulation of rational nodal detection. It relates the criterion of Thomas, Totaro and Brosnan–Fang–Nie–Pearlstein to the common kernel of restriction maps and explains the role of Betti rationality.

**II.** On a fixed smooth polarized complex variety of dimension $2a$, the primitive projections of middle-dimensional cycles of degree at most $\delta$ are supported on a single nodal section of prime degree $n\le C_X\delta^{a+1}$. The paper gives an integral rank test and reverse bounds for fourfolds.

**III.** The lifting theorem bounds the total logarithmic weight of exceptional places for fundamental cycles of bounded degree. On a product of two CM elliptic curves and two projective lines, the least degree of a surface detecting a specified coherent subspace grows as $p^{1/4}$ for primes $p\equiv11\pmod{12}$.

**IV.** For a fixed ample boundary, the least ordinary pole order of a primitive of the chosen modular differential is $p\tau+O(1)$. The slope vanishes precisely when the boundary supports the class. The paper also treats moving divisors and uniform pole reduction at nodes.

The restriction maps used in the series are constructed in [Nodal sections and geometric support in primitive cohomology](https://github.com/LabmemJiang/nodal-primitive-support).

## Building the papers

Each directory contains a self-contained `amsart` source with an embedded bibliography. From the paper directory, run the following command twice with TeX Live, using a separate existing output directory for each paper.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
