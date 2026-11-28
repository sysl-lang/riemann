# riemann

The non-trivial zeros of the Riemann zeta function, computed in [sysl](https://github.com/sysl-lang/sysl):
found on the critical line by the Riemann–Siegel formula, certified complete by Turing's method,
checked against an independent Euler–Maclaurin evaluator and against Odlyzko's tables, confirmed to
fifty digits in fixed point over 256-bit integers, and summed back into the primes by the explicit
formulas.

It is a program and a stress test at once. It leans on the parts of the language a numerical program
needs: generics over the float widths, the operator traits, integers of any width, scoped threads
and vector registers.

This is the numeric core. It has no window; it has a command line.

## Building and running

It needs sysl 0.14.0 or later and nothing else.

```
sysl build . -o riemann
sysl test .
```

```
$ ./riemann zeros 1 5
        1  14.134725141735
        2  21.022039638772
        3  25.010857580146
        4  30.424876125860
        5  32.935061587739
certified: N(g_4) = 5 by Turing's method, every zero between simple and on the line

$ ./riemann verify 1000000
N(1000000) = 1747146
Riemann-von Mangoldt: theta(T)/pi + 1 = 1747145.508632, so S(T) = 0.491368
certified by Turing's method: every zero up to T is simple and on the critical line
```

| command | what it prints |
|---|---|
| `riemann zeros <from-index> <count>` | zeros `from-index` onward, counted from 1, and whether Turing's method certifies them |
| `riemann z <t>` | $\theta(t)$, $Z(t)$ by both evaluators, and $\zeta(\tfrac12 + it)$ |
| `riemann psi <x> <nzeros>` | Chebyshev's $\psi(x)$ from the explicit formula over the first `nzeros` zeros |
| `riemann pi <x> <nzeros>` | $\pi(x)$ from Riemann's formula over the first `nzeros` zeros, with $\operatorname{li}(x)$ and $J(x)$ |
| `riemann verify <T>` | the certified count $N(T)$ beside the Riemann–von Mangoldt main term |

## The sources are the explanation

The mathematics is written as literate programs: each `.lsysl` file is a Markdown document whose
indented blocks are the program, with every formula directly above the lines that compute it. The
compiler reads them as they are. GitHub shows a `.lsysl` file as plain text; any Markdown viewer
with LaTeX math renders one as the paper it is.

| file | what it derives and computes |
|---|---|
| [`theta.lsysl`](theta.lsysl) | the Riemann–Siegel $\theta$ by Stirling's series, Gram points, the smooth zero count |
| [`zeta.lsysl`](zeta.lsysl) | $\zeta(s)$ for complex $s$ by Euler–Maclaurin summation, in binary64 |
| [`siegel.lsysl`](siegel.lsysl) | $Z(t)$ by the Riemann–Siegel formula with the remainder terms $C_0$ to $C_4$ |
| [`zeros.lsysl`](zeros.lsysl) | Gram blocks, Brent's method, and Turing's method for a certified count |
| [`hp.lsysl`](hp.lsysl) | fixed point over `i256` and `i512`: $\zeta$ and its zeros to fifty digits, and the Taylor series of $\Psi$ |
| [`e1.lsysl`](e1.lsysl) | the exponential integral $E_1$ in the complex plane, $\operatorname{Ei}$ and $\operatorname{li}$ |
| [`explicit.lsysl`](explicit.lsysl) | von Mangoldt's formula for $\psi$, Riemann's for $J$ and $\pi$, summed over threads |

`main.sysl` reads the command line, and the `tests_*.sysl` files are the suite; those are ordinary
sources.

## The mathematics in brief

On the critical line the function $Z(t) = e^{i\theta(t)} \zeta(\tfrac12 + it)$ is real, where
$\theta(t) = \arg \Gamma(\tfrac14 + \tfrac{it}{2}) - \tfrac{t}{2} \ln \pi$, so a zero of $\zeta$ on
the line is a sign change of $Z$. The Riemann–Siegel formula evaluates $Z$ in $\sqrt{t / 2\pi}$
terms,

$$
Z(t) = 2 \sum_{n \le \sqrt{t / 2\pi}} \frac{\cos(\theta(t) - t \ln n)}{\sqrt{n}} + R(t) ,
$$

with a remainder expanded in powers of $(t / 2\pi)^{-1/2}$; five terms leave an error below
$0.017\, t^{-11/4}$. Below $t = 1000$ the program takes $Z$ from $\zeta$ itself instead.

Sign changes are looked for between Gram points, where $\theta$ is a multiple of $\pi$, and each is
run down by Brent's method. That finds zeros; Turing's method proves there are no others. If a few
consecutive Gram blocks on either side of a stretch each show as many sign changes as their length,
the number of zeros of $\zeta$ in the stretch, on the line or off it, is at most the number of Gram
intervals in it; when that many sign changes have been found, every zero there is accounted for, is
simple, and is on the line.

The explicit formulas run the other way. With the sum taken over the zeros $\rho$,

$$
\psi_0(x) = x - \sum_{\rho} \frac{x^{\rho}}{\rho} - \ln 2\pi - \frac12 \ln\left(1 - x^{-2}\right),
\qquad
\pi_0(x) = \sum_{n \ge 1} \frac{\mu(n)}{n} J_0\left(x^{1/n}\right),
$$

where $J_0(x) = \operatorname{li}(x) - \sum_{\rho} \operatorname{li}(x^{\rho}) - \ln 2 +
\int_x^{\infty} \frac{dt}{t (t^{2} - 1) \ln t}$.

## The oracle

The zeros are checked against Andrew Odlyzko's published tables, fetched from
<https://www.dtc.umn.edu/~odlyzko/zeta_tables/>:

| file | what it is | SHA-256 |
|---|---|---|
| `zeros1` | the first 100,000 zeros, accurate to within $3 \times 10^{-9}$ | `3436c916a7878261ac183fd7b9448c9a4736b8bbccf1356874a6ce1788541632` |
| `zeros2` | the first 100 zeros, accurate to over 1000 decimal places | `0439d90a4c025d1ab3ed25f2241f27afeb6d01e651d95672267783b859ee170f` |

Only what the tests read is vendored, in `data/`, 99 kB in all:

| file | rows of the table |
|---|---|
| `data/zeros1-1-5000.txt` | zeros 1 to 5000 of `zeros1`, one to a line, leading spaces removed |
| `data/zeros1-99001-100000.txt` | zeros 99,001 to 100,000 of `zeros1` |
| `data/zeros2-100-80digits.txt` | the 100 zeros of `zeros2`, each joined onto one line and cut to 80 decimal places |

## What the tests check

Forty-seven tests, in `sysl test .`:

- **Zeros against the tables.** The first 5000 zeros and zeros 99,001 to 100,000 agree with `zeros1`
  to $4 \times 10^{-9}$, which is the table's own accuracy; the first 100 agree with `zeros2` to
  $10^{-12}$. Every one of those windows is certified by Turing's method.
- **Counts.** The certified $N(T)$ equals the table's count at six heights, and the published
  $N(100) = 29$, $N(1000) = 649$, $N(10^{4}) = 10142$. The first bad Gram point is $g_{126}$, and
  Lehmer's close pair near $t = 7005$ is resolved.
- **Two evaluators.** $Z(t)$ by the Riemann–Siegel formula agrees with $Z(t)$ from Euler–Maclaurin
  summation within Gabcke's bound from $t = 200$ to $54321$, and to $10^{-7}$ at $t = 10^{6}$, where
  twenty certified zeros are each confirmed as sign changes of $\zeta$ itself.
- **$\theta$ and $\zeta$ against fixed point.** $\theta(t)$ matches minus the argument of
  $\zeta(\tfrac12 + it)$ computed to sixty digits, modulo $\pi$; $\zeta(s)$ in binary64 matches
  $\zeta(s)$ in fixed point on and off the line; closed forms, published values and the functional
  equation hold.
- **Fifty digits.** The first five zeros and the hundredth, walked out from binary64 by a secant
  iteration in the complex plane, agree with `zeros2` to at least 52 characters, and their real
  parts come back as one half to $2^{-180}$.
- **Both widths.** $\theta$ at `f32` is $\theta$ at `f64` to a few units in the last place; $Z$ at
  `f32` keeps four places at $t = 30$ and $t = 1000$ and none at $t = 10^{6}$.
- **$E_1$ and $\operatorname{li}$** against Abramowitz and Stegun, against each other across the
  seam between the series and the continued fraction, and against their own derivative.
- **The primes.** $\psi$ over 5000 zeros is within $0.03\, x \ln^{2}(xT)/T$ of the exact $\psi$ at
  every half-integer to $10^{4}$; $\pi$ over 5000 zeros rounds to the exact $\pi(x)$ at every
  half-integer to 3000; over 40,000 zeros found by this program it is exact at the half-integers
  sampled up to $10^{4}$.
- **Threads.** The sum over zeros on 2, 3, 4, 7 and 16 threads equals the serial sum **bit for
  bit**: the zeros are cut into fixed blocks of 1024, each block is summed by one fixed procedure,
  and the block sums are added in block order, so threads decide only who computes a block.

## Speed

A release build (`sysl build . --release`) on an Apple-silicon Mac, one thread, the machine
busy with other work:

| where | zeros a second |
|---|---|
| from $t = 10^{3}$ (zeros 650 to 5649) | about 300,000 |
| from $t = 10^{6}$ (zeros 1,747,147 to 1,767,146) | about 57,000 |

`riemann verify 1000000` finds and certifies all 1,747,146 zeros below $10^{6}$ in 21 seconds.

## References

- H. M. Edwards, *Riemann's Zeta Function*, Academic Press, 1974.
- A. M. Turing, "Some calculations of the Riemann zeta-function", *Proc. London Math. Soc.* (3) 3
  (1953), 99–117.
- R. P. Brent, "On the zeros of the Riemann zeta function in the critical strip", *Math. Comp.* 33
  (1979), 1361–1372.
- W. Gabcke, *Neue Herleitung und explizite Restabschätzung der Riemann-Siegel-Formel*, Göttingen,
  1979.
- A. M. Odlyzko, *Tables of zeros of the Riemann zeta function*,
  <https://www.dtc.umn.edu/~odlyzko/zeta_tables/>.

Each literate source ends with the references for what it derives.
