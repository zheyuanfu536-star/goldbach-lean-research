# Dyadic reflected cancellation: research status

Date: 2026-12-01

Research area: Goldbach's conjecture; dyadic reflected-cell correlation.

## 1. Frozen statement and notation

For `k : ℕ`, put

```text
n = 2^k
H = 2^(k-k/4)
B = 2^(k/4-3)
w(m) = log(m) if m is prime, and 0 otherwise.
```

For `j < B`, `s,t < H`, write

```text
a(j,s) = w(n/2 + jH + s)
b(j,t) = w(n - (n/2 + jH + t)).
```

The frozen quantity is

```text
D_k = sum_{j<B}
        (sum_{s<H} sum_{t<H} (a(j,s)-a(j,t)) * (b(j,s)-b(j,t)))
        / (2H).
```

The task is exactly

```text
exists K, forall k >= K, -n/64 <= D_k.
```

This statement has not been changed or weakened.

## 2. Exact unconditional reduction

Define

```text
R_k = sum_{j<B} sum_{t<H} a(j,t)b(j,t)
P_k = sum_{j<B} (sum_{s<H} a(j,s)) (sum_{t<H} b(j,t)) / H.
```

The elementary identity

```text
sum_{s<H} sum_{t<H} (a_s-a_t)(b_s-b_t)
  = 2 H sum_s a_s b_s - 2 (sum_s a_s)(sum_t b_t)
```

gives, for `H > 0`,

```text
sum_{j<B} (cell numerator)/(2H) = R_k - P_k.
```

Therefore

```text
D_k = R_k - P_k.                                               (2.1)
```

This identity is formalized in the new research support file
`lean/ResearchSupport/GoldbachDyadicCellResearch.lean`, independently of the
unresolved estimate.  It contains no `sorry`, `admit`, or new axiom.

### Sufficient centre-window estimate

If there are `δ > 0` and `K` such that, for every `k >= K`,

```text
centerMass(k) >= (7/64 + δ) 2^k,                               (2.2)
```

and if the mean-product term satisfies

```text
P_k <= (1/8 + δ) 2^k,                                          (2.3)
```

then (2.1) gives

```text
D_k >= (7/64 + δ)n - (1/8 + δ)n = -n/64.
```

This reduction is fully formalized in
`GoldbachDyadicCellResearch.frozen_of_centerMassMargin_and_meanProductUpper`.

The currently verified short-interval module
`Conjectures.Goldbach.DyadicCellShortPrimeFloor` proves the individual
half-window prime-logarithmic mass floor needed by the parent assembly.  It does
not prove the upper estimate (2.3), and it does not prove the two-sided
correlation lower bound (2.2).  A uniform short-interval theta asymptotic would
give (2.3), but no such imported Lean theorem was found in the current module
set.

## 3. Existing verified circle-method premises

The relevant verified declarations are as follows.

### Major arcs

`Conjectures.Goldbach.ArcMajorFloor` and `MajorFixed144` prove

```text
exists N, forall even n >= N,
  n/144 <= Re integral_{narrow major arcs} S_n(w)^2 E(-nt) dt.
```

This is a lower bound only for the full prime weight and the narrow arcs

```text
Q(n) = (log_2(n+2))^2
A_n = {t | exists q<=Q(n), (a,q)=1,
       |t-a/q| <= Q(n)/(q n)}.
```

It does not lower-bound the central-window bilinear integral
`integral S_n(w 1_[n/2,n/2+n/8]) S_n(w) E(-nt)`.

### Minor arcs and endpoint reduction

`WeightArcSplit` proves

```text
major + minor = prime convolution
(-epsilon n <= Re minor) <-> (Re major <= convolution + epsilon n).
```

`SmallSmallSaving` and `SmallBulkSaving` prove absolute `o(n)` bounds for the
low-low and low-high parts when the cutoff is `k^3 <= n`.

`MinorBilinearSupport` and `MajorBilinearSupport` give explicit finite-support
energy bounds.  `MinorBulkTransfer` and `Endgame` correctly assemble a
one-sided high-high lower bound into a minor-arc lower bound and then into a
prime-pair existence statement.

These theorems reduce the problem but do not supply the high-high signed bound.

### Deep minor arcs and skirt

`VinogradovPolylogMinorSaving` proves, outside
`arcsPoly(2 ceil(A)+16,n)`, both

```text
|S_n(Lambda,t)| <= n (log n)^(-A)
|S_n(w,t)|      <= n (log n)^(-A).
```

`UnconditionalMinorFiveSixths` proves, outside the wider arcs with denominator
cutoff `floor(n^(1/3))`, the bound `n^(5/6+epsilon)`.

These are bounds outside the **wide** arcs.  Their domains are subsets of the
complement of the narrow arcs.  Consequently they control only the deep part,
not the skirt between the narrow and wide arc systems.  This distinction is
essential and cannot be omitted.

The repository also contains verified skirt modules:

```text
FrontierSkirtPolylogModuli
FrontierSkirtMediumModuli
WideRemainderInnerFloor
WideRemainderOuterFloor
WideSignedRemainderBridge
WideSignedUnconditional
```

They give one-sided `-epsilon n` bounds for the full-weight skirt
`wideArcs \ narrowArcs` under the repository's verified analytic imports.
They do not transfer that estimate to the localized weight
`w 1_[n/2,n/2+n/8]`, because the Fourier factor is not the same.

### Almost-all and density statements

The tree contains many stronger average statements, including
`CentralPositiveDensity`, `CentralGoldbachDyadic`,
`GrhShortIntervalGoldbachDensity`, `Type2MovingDiagonalMoment`, and
`DyadicExceptionLittleOSqrt`.

They do not imply the frozen pointwise bound.  A sparse exceptional set can
contain all powers of two, and an average over neighboring even targets does
not determine the value at `n = 2^k`.

## 4. Vaughan decomposition used by the current modules

Let `Lambda` be the von Mangoldt function, `mu` the Möbius function, and
`zeta` the constant-one arithmetic function.  Put

```text
h = n^(1/4)
a = mu restricted to m <= h
b = Lambda restricted to m <= h
I = a * log - a * b * zeta
J = (mu-a) * ((Lambda-b) * zeta).
```

`VaughanCutoffIdentity` gives the exact identity

```text
Lambda = b + I + J.                                             (4.1)
```

For the narrow minor arcs define the real bilinear form

```text
B_n(u,v) =
  Re integral_{A_n^c} S_n(u,t) S_n(v,t) E(-nt) dt.
```

`VaughanSignedBudget` proves the formal implication

```text
lower(B(.,I,Lambda)) and lower(B(.,J,Lambda))
  ==> lower(B(.,w,w)),
```

where

```text
lower(F) :=
  forall epsilon>0, exists N, forall even n>=N,
    -epsilon n <= F(n).
```

The proof uses:

1. the short `b * Lambda` term is `O(n^(3/4) log^3 n) = o(n)`;
2. replacing `w` by `Lambda` changes the minor quadratic form by
   `O(n^(3/4) log^3 n) = o(n)`;
3. (4.1) expands the `Lambda-Lambda` form into `b-Lambda`, `I-Lambda`, and
   `J-Lambda`.

The two displayed one-sided hypotheses are *not* proved by this module.  It is
a reduction, not a closure.

## 5. Type II band decomposition

The verified Type II frontier uses

```text
U  = floor(n^(1/16))
B1 = floor(n^(1/4))
B2 = floor(n^(1/3))
B3 = floor(n^(2/3))
```

and

```text
tau_i(n,m) =
  sum_{a | m, U<a, a in band_i, U<m/a}
    (sum_{d|a, U<d} mu(d)) Lambda(m/a).
```

The four bands partition the genuine Type II coefficient:

```text
typeII = tau_1 + tau_2 + tau_3 + tau_4.
```

Relevant verified estimates include:

```text
FrontierVaughanType1Elimination:
  Type I is removed on the deep arcs with o(n) error.

FrontierType2B1B4, FrontierType2B2B4, FrontierType2B3B4,
FrontierType2B4B4:
  absolute o(n) bounds for the stated cross-band deep integrals.

Type2FixedTargetReciprocalError:
  a fixed-target reciprocal discrepancy of size O(n^(125/128)).

Type2MovingDiagonalMoment:
  a mean-square bound over dyadic blocks; it is an exceptional-set statement,
  not a pointwise bound.

Type2PrimePowerSupport:
  the number of coefficients changed by replacing Lambda with the prime weight
  is at most 2 sqrt(nB) log_2 n.

Type2CenterWideSubtraction:
  the exact identity
  Jdeep(tau_3,tau_3) = sum_m tau_3(m)tau_3(n-m)
    - integral over the wide arcs.
```

`FrontierType2MatrixBridge` correctly reduces the deep quadratic form to the
ten cross-band terms provided all of its displayed hypotheses.  Of these, the
hard signed term is

```text
Re Jdeep(tau_3,tau_3) >= -epsilon n.                           (5.1)
```

An L2 shell estimate alone cannot prove (5.1).  The full convolution and the
wide-arc integral in `Type2CenterWideSubtraction` have competing signs and
main terms, so neglecting either or applying the triangle inequality loses the
required one-sided information.

## 6. What the Vaughan route still needs for this target

The existing `VaughanSignedBudget` concerns the full quadratic minor form.  The
frozen target asks for a localized one-sided estimate.  Define

```text
u_k(m) = w(m) if n/2 <= m < n/2+n/8, and 0 otherwise.
```

Then the desired centre-window mass is the bilinear convolution coefficient

```text
R_k = (u_k * w)(n)
    = integral_0^1 S_n(u_k,t) S_n(w,t) E(-nt) dt.
```

Using `w = Lambda + o(L2)` and (4.1), the minor part decomposes as

```text
B_min(u_k,w)
  = B_min(u_k,b) + B_min(u_k,I) + B_min(u_k,J) + o(n).          (6.1)
```

The short term `B_min(u_k,b)` is `O(h log n) = o(n)`.  The actual unresolved
localized Type II problem is therefore to prove an appropriate one-sided bound
for `B_min(u_k,J)`, after the Type I term `B_min(u_k,I)` has been dispatched.
The four-band version below uses the separate cutoff `n^(1/16)` from the
verified Type II modules, not the `n^(1/4)` cutoff from
`VaughanSignedBudget`; the Vaughan identity is valid for either cutoff, but the
two `J` coefficients must not be identified without changing the decomposition.

With the four-band expansion, the most focused sufficient target is

```text
forall epsilon>0, exists K, forall k>=K, every sufficiently large even n,
  Re integral_{W_n^c} S_n(u_k,t) S_n(tau_3,t) E(-nt) dt
    >= -epsilon n,                                               (6.2)
```

together with absolute `o(n)` bounds for the `tau_1`, `tau_2`, and `tau_4`
components and for `B_min(u_k,I)`.

This is more directly aligned with the frozen task than (5.1): it retains the
central interval weight.  The symmetric statement (5.1) can close a full
minor-arc argument, but by itself it does not localize the pair count to
`[n/2,n/2+n/8]`.

### The exact inequality that is currently lost

The already proved L2 and shell-energy estimates give only logarithmic powers
after Cauchy--Schwarz.  In schematic form, with `L = log n`,

```text
||u_k||_2^2       = O(n L^2),
||tau_3(n,.)||_2^2 = O(n L^4),
```

and therefore the triangle/Cauchy route gives

```text
|B_min(u_k,tau_3)|
  <= ||S(u_k)||_2 ||S(tau_3)||_2
  = O(n L^3),
```

while the required one-sided statement is `-n/64` or `-epsilon n`.  The missing
step is therefore a genuine signed cancellation saving by at least a fixed
constant factor (and, in the epsilon formulation, by an arbitrary fixed factor)
beyond every estimate obtainable from the current L2 budgets.

For the symmetric term, the same route gives only

```text
|Jdeep(tau_3,tau_3)|
  <= ||S(tau_3)||_2^2
  = O(n L^4),
```

again not `o(n)`.  The schematics suppress fixed constants; they do not affect
the point that none of the existing absolute-energy estimates supplies the
required sign.

## 7. Odd-character reflection route: useful, but not yet a proof

The verified modules

```text
DyadicCarryIncrement
DyadicCarryTelescope
DyadicPrimitiveReflectedForm
DyadicPrimitiveEnergy
DyadicPowerTargetDiagonal
DyadicTruncationFormBudget
DyadicCoarseReflectionBudget
```

provide exact finite character identities for power-of-two moduli.  In
particular, the reflected residue form on modulus `2^(k+1)` is represented by
primitive Dirichlet characters, and the target matrix is diagonal when
`2^(k+1) | 2n`.

This route is technically promising because it turns reflected cancellation
into an explicit Hermitian quadratic form.  However, its current statements
are about residue-class autocorrelations of a full interval.  They do not state
that the blockwise covariance `D_k` is bounded below.  A new assembly inequality
is still needed to pass from the carry character form to the frozen reflected
cell form.  The verified condition in `DyadicPowerTargetDiagonal` is also only
an exact equality under the stated divisibility assumption; it is not a
quantitative lower bound for the target itself.

`ReflectionCharacterContraction` gives operator norm at most one for the
reflection matrix.  This is useful for absolute/error control, but a contraction
does not supply the positive margin (2.2).

## 8. Why the problem is genuinely not closed

The verified assembly

```text
DyadicCellShortPrimeFloor
DyadicCellWindowTransfer
DyadicCellParentAssembly
```

shows that the frozen bound, together with already proved short-block prime
mass estimates, implies a positive lower bound for the number of prime pairs in
the central third of every sufficiently large dyadic `n`.

Thus the missing pointwise estimate is not a formal bookkeeping gap.  It contains
new information about prime pairs at every sufficiently large power of two.
The existing almost-all, positive-density, GRH short-interval, and exceptional
set theorems cannot replace it.

## 9. Status

Completed:

1. Exact `D = R - P` reduction.
2. Formal Lean interface distinguishing proved algebra from unresolved estimates.
3. Audit of the major/minor, Vaughan, Type II, skirt, and odd-character modules.
4. Identification of the localized Type II obstruction.

Not completed:

1. No proof of the centre-window mass lower bound with a positive margin.
2. No proof of the localized Type II term (6.2).
3. No proof of the symmetric `tau_3 * tau_3` deep bound (5.1).

The frozen target statement remains unresolved; this report records auxiliary results and the remaining analytic gap.

## 10. Next concrete mathematical problem

Prove the localized Type II estimate (6.2) on the deep arcs, first in the
coefficient form

```text
tau_3(n,m) =
  sum_{a | m, n^(1/3) < a <= n^(2/3), n^(1/16) < m/a}
    (sum_{d|a, n^(1/16)<d} mu(d)) Lambda(m/a),
```

with the central test weight `u_k` fixed in the other bilinear factor.

The first estimate to isolate is

```text
forall epsilon>0, exists K, forall even n >= K,
  Re integral_{W_n^c} S_n(u_k,t) S_n(tau_3,t) E(-nt) dt
    >= -epsilon n
  + O(absolute small Type I and low-band errors).
```

If this estimate cannot be proved, the next best target is to prove the weaker
but structurally useful symmetric bound (5.1) and then determine exactly which
additional localization theorem is necessary to return from the full minor arc
to `R_k`.

## 11. Next research phase: lag decomposition and the Type II interface

The following work was added after the initial status report.  It preserves the
original mathematical statement and records additional formalized reductions.

### 11.1 Reusable positive-lag identity

Create the generic pairwise difference

```text
Pab(s,t) = (a_s-a_t)(b_s-b_t)
L_h = sum_{s<H-h} Pab(s,s+h).
```

The new module
`lean/Conjectures/Goldbach/LocalizedLagDecomposition.lean` proves, by induction
on `H`,

```text
sum_{s<H} sum_{t<H} Pab(s,t) = 2 sum_{h<H} L_h.
```

The key recurrence is transparent: increasing `H` to `H+1` adds twice the new
row to the ordered pair sum, while the positive-lag sum adds that row exactly
once.  The module exports:

```text
pairDiff
lagSum
pairDiff_comm
pairDiff_self
pair_sum_eq_two_lagSum
```

Therefore the frozen quantity has the exact form

```text
D_k = (1/H) sum_j sum_{h<H} L_{j,h}.
```

This is formalized as

```text
cellDifference_eq_two_sum_lagTerm
cellDifference_div_eq_lagAverage
cellD_eq_lagAverage
```

in `GoldbachDyadicCellResearch.lean`.  In particular, the denominator is
`H`, not `2H`, for the one-directional lag sum; the two orientations in the
ordered pair sum supply the factor two.

### 11.2 Odd lags are nonnegative

For `k >= 12`, the centre rectangle lies in `[n/2,n/2+n/8)`.  The following
facts are now proved in Lean:

```text
forwardPoint_bounds
forwardPoint_gt_two
reflectedPoint_gt_two
forwardPoint_even
reflectedPoint_even
primeLog_pair_eq_zero_of_even
lagTerm_nonneg_of_odd
```

The proof does not need a character sum or an unproved pairwise correlation.
At an even array index, both forward and reflected points are even integers
larger than two, so both prime-log weights vanish.  If `h` is odd, the two
indices `s` and `s+h` have opposite parity, so at least one endpoint has both
weights zero.  Every summand of `L_{j,h}` is then a product of two quantities
with the same sign, and the total one-directional lag is nonnegative.

Consequently

```text
evenLagMass_div_le_cellD :
  evenLagMass(k)/(H) <= D_k
```

for every `k >= 12`.  The proposition `EvenLagBudget` records a sufficient
condition that this discarded even-lag mass alone satisfy the required
`-n/64` lower bound, and `frozen_of_evenLagBudget` proves that this condition
implies the frozen statement.

This even-only budget is deliberately labelled non-sharp: discarding all
positive odd lags is lossy.  The exact equivalence is instead

```text
D_k = (evenLagMass(k) + oddLagMass(k))/H,
```

which follows from the split of the finite lag sum, not from a new arithmetic
assumption.  No claim is made that the even-only budget is equivalent to the
target.

The generic module also proves the useful baseline-one identity

```text
(1/(2H)) sum_{s,t} Pab(s,t)
  = sum_t (a_t-1)(b_t-1)
    - ((sum a-H)(sum b-H))/H.
```

Its two declarations are

```text
LocalizedLagDecomposition.cell_average_eq_centered_covariance_sub_defect
cellD_eq_centeredPairMass_sub_massDefectProduct
```

This separates a centred same-target covariance from the product of the two
cell-mass defects.  It is algebraically exact.  Existing one-dimensional mass
estimates can bound the defect product, but they still do not give a lower
bound for the centred covariance.

### 11.3 Exact circle-method bridge

The file also now proves:

```text
measurable_wideArc
continuous_bilinearIntegrand
bilinearOn_univ_eq_add_compl
bilinearOn_univ_eq_convolution
deepBilinear_eq_convolution_sub_wide
centerMass_eq_deepBilinear_add_wide
```

In symbols, for arbitrary real weights `u,v`,

```text
deepBilinear(n,u,v)
  = sum_{m<=n} u(m)v(n-m)
    - integral over wideArc(n) of S(u)S(v)e(-nt).
```

For the actual localized centre weight and prime-log weight,

```text
R(2^k)
  = deepBilinear(2^k, centralWeight, primeLog)
    + wideArcBilinear(2^k, centralWeight, primeLog).
```

This is an unconditional exact identity.  It removes any ambiguity about which
arcs a future Type II estimate must cover.  It does not prove that either term
has the required one-sided sign.

### 11.4 Vaughan/Type II obstruction after the new reductions

The verified repository modules still provide the following premises only:

1. `ArcMajorFloor`: a positive lower bound for the full prime-weight major
   contribution, not for `centralWeight * tau_3`.
2. `VinogradovPolylogMinorSaving`: pointwise `n (log n)^(-A)` saving for full
   `Lambda` and `w` outside polynomial arcs.
3. `UnconditionalMinorFiveSixths`: an `n^(5/6+epsilon)` pointwise bound on the
   same full weights.
4. `VaughanSignedBudget`: a reduction to two one-sided full-weight minor terms,
   with both hypotheses left explicit.
5. `FrontierType2MatrixBridge`: a symmetric `tau_3 * tau_3` reduction once ten
   Type II hypotheses are supplied.
6. `Type2CenterWideSubtraction`: the exact symmetric identity
   `Jdeep(tau_3,tau_3) = convolution(tau_3,tau_3) - wideArcIntegral`.
7. The short-interval prime-mass modules: one-dimensional lower bounds for
   cell masses, which do not control the two-point correlation.

The new localized bridge identifies the missing cross estimate precisely:

```text
for every epsilon > 0, all sufficiently large k, and n=2^k,
deepBilinear(n, centralWeight(n), tau_3(n)) >= -epsilon n.       (11.1)
```

For a proof of the full frozen bound, (11.1) must be combined with:

```text
absolute o(n) bounds for the localized Type I term and the low Type II bands;
a signed estimate for the same-target convolution or for the wide-arc part;
and an independent upper estimate for P_k, not another lower estimate for P_k.
```

The last direction is important.  Since `D_k=R_k-P_k`, an upper bound on
`P_k` helps; a lower bound on the separate cell masses pushes the required
value of `R_k` upward and cannot establish a correlation lower bound.

### 11.5 Why the tested inequalities do not close the estimate

For arbitrary nonnegative sequences the cell product baseline has no
pair-correlation lower bound.  Even with

```text
sum a >= H/2,  sum b >= H/2,
```

the overlap `sum a_s b_s` can be zero or small.  The prime weights happen to be
structured by arithmetic, but the currently imported one-dimensional short
interval estimates do not certify that the two reflected endpoints are prime
simultaneously.

The usual Cauchy--Schwarz route yields only polylogarithmic loss:

```text
|B_min(u,tau_3)|
  <= ||u||_2 ||tau_3||_2
  = O(n (log n)^O(1)),
```

which is not `o(n)` in the epsilon formulation.  A positive-density or
almost-all Goldbach theorem cannot be substituted because the exceptional set
may contain every power of two.  Nor can the symmetric `tau_3*tau_3` estimate
be used to control the localized `centralWeight*tau_3` term; the matrix bridge
does not identify these two kernels.

Recent public discussion proposes additional reductions (modulo 6 residue
classes, zero-shift prime-pair counting, and Mobius-tail budgets).  Those are
research leads only.  No unverified public Gist is imported or treated as a
Lean theorem here.  In particular, the modulo-6 identity

```text
D - T_6 = sum_j (6 U_j V_j - A_j B_j)/H
```

is algebraically plausible and worth formalizing, but the remaining `T_6`
estimate is another same-target binary-prime correlation and is not a proof of
the frozen statement.

### 11.6 Numerical checks

Direct finite computation for `k=12..20` gives positive `D_k/n` at every
tested scale, with representative values:

| k | R/n | P/n | D/n |
|---:|---:|---:|---:|
| 12 | 0.127293 | 0.122122 | 0.005171 |
| 16 | 0.161296 | 0.122669 | 0.038627 |
| 20 | 0.165452 | 0.124621 | 0.040831 |

These numbers are evidence only.  They do not prove an eventual bound and are
not used as a substitute for an asymptotic theorem.  The odd/even split was
also checked at these finite scales; the even-only sufficient budget is not
claimed to be necessary.

### 11.7 Current status and next concrete target

Proved and compiled:

```text
LocalizedLagDecomposition.pair_sum_eq_two_lagSum
cellDifference_eq_two_sum_lagTerm
cellD_eq_lagAverage
lagTerm_nonneg_of_odd
evenLagMass_div_le_cellD
frozen_of_evenLagBudget
bilinearOn_univ_eq_add_compl
bilinearOn_univ_eq_convolution
deepBilinear_eq_convolution_sub_wide
centerMass_eq_deepBilinear_add_wide
```

Not proved:

```text
LocalizedDeepTypeIILower
the required positive lower bound for R(2^k)
the modulo-6 same-residue correlation T_6
the zero-shift binary-prime correlation
```

The original frozen lemma is still open.  No complete proof of the target is claimed.

The single most valuable next mathematical task is the coefficient-level
localized Type II inequality

```text
for every fixed epsilon>0 and all sufficiently large k,
  convolution(centralWeight(2^k), tau_3(2^k))(2^k)
  - wideArcBilinear(centralWeight(2^k), tau_3(2^k))
  >= -epsilon 2^k.
```

The first subproblem to isolate is the same-target convolution lower bound.
Without an independent proof of that bound (or a quantitatively equivalent
prime-pair correlation), the current Vaughan and character identities cannot
be assembled into the frozen theorem.

### 11.8 Verification record

The environment remained the locked Lean 4.36.0 toolchain:

```text
Lean (version 4.36.0, arm64-apple-darwin24.6.0,
  commit 611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9, Release)
lean-toolchain = leanprover/lean4:v4.36.0
```

No dependency update was performed.  The following builds completed
successfully:

```text
lake build Conjectures.Goldbach.LocalizedLagDecomposition
lake build ResearchSupport.GoldbachDyadicCellResearch
lake build ResearchSupport
```

`#print axioms` was run for the lag identity, lag average, centred covariance,
odd-lag nonnegativity, even-lag reduction, circle-method bridge, and Mangoldt
budget theorems.  Every report contained only the standard Lean axioms:

```text
propext
Classical.choice
Quot.sound
```

Source scans found no `sorry`, `admit`, or declaration-level `axiom`.
`git diff --check` was run for all four untracked deliverables.  The repository
does not contain the previously mentioned `tools/verify_tool.py`, so that
nonexistent helper was not run; the native Lean builds and kernel axiom reports
above are the available verification.

The target-specific file
`lean/Conjectures/Goldbach/DyadicCellReflectedCancellation.lean` remains absent.
This is intentional: there is no complete proof to place in the target file.
The report should be read as a record of auxiliary formalized results and an
explicit description of what remains unproved.