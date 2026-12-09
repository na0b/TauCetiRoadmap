# Roadmap: p-harmonic functions in the plane

**Summary.** Let `Ω` be an open set in the plane and let `1 < p < ∞`. A function `u` in the Sobolev
space `W^{1,p}_loc(Ω)` is `p`-harmonic if it is a weak solution of `div(|∇u|^{p−2}∇u) = 0`. When
`p = 2` these are the harmonic functions, and the complex gradient `u_x − i u_y` is then holomorphic.
For `p ≠ 2` the equation is nonlinear and degenerates at the critical points of `u`. The key fact in
the plane is that the complex gradient is still a quasiregular map. This roadmap develops the analytic
theory of planar quasiregular maps and uses it to study `p`-harmonic functions.

The main theorem is the following. Let `K(p) = max(p − 1, 1/(p − 1))` and let `u` be `p`-harmonic in
`Ω`. After a change on a null set `u` is continuously differentiable, its complex gradient is
`K(p)`-quasiregular, its gradient is locally Hölder continuous with exponent
`1/K(p) = min(p − 1, 1/(p − 1))`, and its second derivatives are locally integrable to a power
`2 + η`, with `η > 0` depending only on `p`. Three consequences follow. If `Ω` is connected and `u` is
not constant, the critical points of `u` are isolated. The functions `u_x` and `u_y`, and `log|∇u|` off
the critical points, solve one linear equation `div(σ∇h) = 0` whose ellipticity depends only on `p`.
Finally, if `u ≤ v` are two `p`-harmonic functions in a connected `Ω`, then either `u = v` in `Ω` or
`u < v` in `Ω`.

The theorems on quasiregular maps are of independent interest. A planar `K`-quasiregular map is locally
Hölder continuous with the sharp exponent `1/K`, has a derivative in `L^{2+η}_loc`, and can be written
as a holomorphic function composed with a quasiconformal homeomorphism (Stoïlow factorization). In
particular it is open and discrete unless it is constant on a component. Locally bounded families of
`K`-quasiregular maps are precompact, and their limits are `K`-quasiregular. Moreover, complex
gradients that are quasiregular are exactly those of `W^{2,2}_loc` solutions of linear elliptic
equations in non-divergence form.

We take the definition of quasiregular maps from QuasiregularMaps, the measurable Riemann mapping
theorem from TeichmullerGeometry, and the estimates for linear equations with measurable coefficients
from PDE. VariationalMethods supplies the direct method.

The first layer proves the estimates for planar quasiregular maps, and the second the Stoïlow
factorization. The third layer relates complex gradients to linear elliptic equations. The fourth
treats the `p`-Laplace equation in the plane, including the strong comparison principle away from common
critical points. The fifth approximates planar `p`-harmonic functions by solutions of uniformly elliptic
equations, and the sixth proves the main theorem and its consequences.

## How to read the build

Layers 1 and 2 are independent of each other. Layer 3 needs Layer 1. Layer 4 is
independent of Layers 1–3. Layer 5 needs Layers 1, 3 and 4, and Layer 6 needs all the others. Only
Layer 2 uses quasiconformal maps and the measurable Riemann mapping theorem, so everything except
Layer 2, §6.2, the last statement of §6.3, and §6.4 can be built without them.

## Conventions

- **The plane** is `ℂ`, with its real inner product `⟨z, w⟩ = Re(z̄w)` and Lebesgue measure. An open set
  is a `TopologicalSpace.Opens ℂ`. A function on `Ω` is a function on all of `ℂ` whose values off `Ω`
  play no role.
- **Weak derivatives** are `TauCeti.HasWeakFDerivOn volume Ω`. The classes `W^{1,q}_loc(Ω)` and
  `L^q_loc(Ω)` are `TauCeti.MemW1pLoc` and `TauCeti.MemLpLoc`.
- **Quasiregular** means `TauCeti.IsQuasiregularOn K Ω`, that is, QuasiregularMaps §2.9 for `n = 2`:
  `1 ≤ K`, `F` is continuous, `DF ∈ L²_loc`, and `‖DF‖² ≤ K det DF` almost everywhere, with the operator
  norm. Equivalently `|F_z̄| ≤ k|F_z|` with `k = (K − 1)/(K + 1)`. Witness: `diag(2, 1)` has `K = 2` and
  `k = 1/3`; the Hilbert–Schmidt normalization would give `5/4` for the same map.
- **Complex gradient.** For a real function `u` it is `u_x − i u_y`, not `u_x + i u_y`. Witness: for
  `u = x² − y²` it is `2z`, while the other choice gives `2z̄`, which is not quasiregular.
- **Exponents.** `1 < p < ∞` is a real number, and `K(p) = max(p − 1, 1/(p − 1))`. Witness: `K(3) = 2`
  and `K(3/2) = 2`.
- **The flux** is `A(h) = |h|^{p−2}h`, with `A(0) = 0`.
- **Ellipticity.** A measurable field `σ` of linear maps of `ℂ` is `K`-elliptic on `Ω` when, for almost
  every `z ∈ Ω` and all `w`, `K⁻¹|w|² ≤ ⟨σ(z)w, w⟩` and `|σ(z)w| ≤ K|w|`. A weak solution of
  `div(σ∇h) = 0` is an `h ∈ W^{1,2}_loc` with `∫⟨σ∇h, ∇φ⟩ = 0` for all smooth `φ` with compact support in
  the open set.
- **Local estimates** are stated on discs, with constants that depend only on the listed parameters.

## Layer 1: estimates for planar quasiregular maps

### 1.1 The Jacobian and the Caccioppoli inequality

Let `F = a + ib ∈ W^{1,2}_loc(Ω)`. Prove that `∫ψ det DF = −∫a⟨(b_y, −b_x), ∇ψ⟩` for every Lipschitz `ψ`
with compact support in `Ω`. Next prove the Caccioppoli
inequality: if `F` is `K`-quasiregular in `Ω` and `χ` is Lipschitz with compact support in `Ω`, then

    ∫ χ²‖DF‖² ≤ 16K² ∫ |∇χ|²|F|².

- Deduce `‖DF‖_{L²(B(x,r))} ≤ C(K)(R − r)^{−1}‖F − c‖_{L²(B(x,R))}` for `r < R`, `B(x,R) ⋐ Ω` and every
  constant `c`.
- Prove that a map which is `K`-quasiregular near every point of `Ω` is `K`-quasiregular in `Ω`.

Route: for smooth maps the identity is an integration by parts, since `det DF` is the divergence of
`a(b_y, −b_x)`, and the general case follows by mollification. Then take `ψ = χ²` and absorb.

*Needs:* QuasiregularMaps §2.9; Tau Ceti `TauCeti.HasWeakFDerivOn`,
`TauCeti.hasWeakFDerivOn_iff_locally`.

**Checks.**

- The maps `F_m = e^{imx}`, `m ≥ 1`, satisfy `|F_m| = 1` and `‖DF_m‖ = m`, so no inequality of this form
  holds for them with a constant independent of `m`. They are not quasiregular, since `det DF_m = 0`.

### 1.2 Energy decay and Hölder continuity

Let `F ∈ W^{1,2}_loc(Ω)` satisfy `‖DF‖² ≤ K det DF` almost everywhere in `Ω`, with no assumption of
continuity. Prove that, whenever `0 < r ≤ R` and the closed disc `B̄(x,R)` is contained in `Ω`,

    ∫_{B(x,r)} ‖DF‖² ≤ (r/R)^{2/K} ∫_{B(x,R)} ‖DF‖².

Deduce that `F` has a continuous representative, which is `K`-quasiregular, and that for
`B(x,4R) ⋐ Ω` and `y, z ∈ B(x,R)`

    |F(y) − F(z)| ≤ C(K) (|y − z|/R)^{1/K} R^{−1} ‖F‖_{L²(B(x,4R))}.

Route (Morrey): the isoperimetric inequality bounds the integral of `det DF` over a disc of radius `r` by
`r²/2` times the integral of `‖DF‖²` over the angle. Integrating in `r`, after mollification, gives
`(1 + (2/K) log(b/a))E(a) ≤ E(b)` for `E(r) = ∫_{B(x,r)}‖DF‖²`, and iterating on a geometric
partition of `[r, R]` gives the decay. The Hölder estimate is then Morrey's Dirichlet growth theorem
together with §1.1.

*Needs:* §1.1; Tau Ceti `TauCeti.W1p.holderOnWith_preciseRepresentative_of_setIntegral_norm_gradient_le`.

**Checks.**

- The radial stretch `|z|^{1/K−1}z` is `K`-quasiregular and it is not Hölder continuous at `0` with any
  exponent larger than `1/K`. Its energy on `B(0,r)` is a multiple of `r^{2/K}`, so both statements are
  sharp.
- For `K = 1` the exponent is `1`, in agreement with the Lipschitz continuity of holomorphic functions.

### 1.3 The linear equation in divergence form

For `m ∈ ℂ` with `|m| < 1` define the symmetric linear map `σ_m` of `ℂ` with determinant one by the
requirement that, for every `a ∈ ℂ`, the pair `F_z = a`, `F_z̄ = ma` satisfies `σ_m ∇(Re F) = −i∇(Im F)`.
Prove that `|m| ≤ (K − 1)/(K + 1)` implies that `σ_m` is `K`-elliptic.

Let `F` be `K`-quasiregular in `Ω`. Prove that there is one measurable field `σ` of symmetric maps,
`K`-elliptic on `Ω`, such that

- `Re(cF)` is a weak solution of `div(σ∇h) = 0` in `Ω` for every `c ∈ ℂ`;
- `log|F|` is a weak solution of the same equation in the open set `{z ∈ Ω : F(z) ≠ 0}`.

Route: take `σ = σ_m` with `m = F_z̄/F_z` where `F_z ≠ 0` and `m = 0` elsewhere. The rotated gradient of
`Im F` is divergence free, and locally off the zeros of `F` a branch of `log F` satisfies the same
Beltrami equation.

*Needs:* §1.1; QuasiregularMaps §2.10; Tau Ceti `TauCeti.HasWeakFDerivOn`.

**Checks.**

- For a holomorphic `F` one has `σ = id`, and the two statements say that `Re(cF)` and `log|F|` are
  harmonic.
- For `F = z` the function `log|F|` is not a weak solution in a neighbourhood of `0`, so the zeros have
  to be removed.

### 1.4 Local boundedness

Prove that for `K ≥ 1` and `0 < q ≤ 2` there is `C = C(K, q)` such that

    sup_{B(x,R)} |F| ≤ C R^{−2/q} ‖F‖_{L^q(B(x,2R))}

for every `K`-quasiregular `F` in `Ω` and every `B(x,2R) ⋐ Ω`. Route: for `q = 2` apply De Giorgi's local
boundedness to `Re F` and `Im F`, which solve the equation of §1.3. For `q < 2` use
`‖F‖²_{L²} ≤ sup|F|^{2−q} ‖F‖^q_{L^q}` on intermediate discs and iterate on the radii.

*Needs:* §1.3; PDE §5.4.

### 1.5 Higher integrability

Prove that for every `K ≥ 1` there is `η = η(K) > 0` such that every `K`-quasiregular map in `Ω` belongs
to `W^{1,2+η}_loc(Ω)`. Prove the corresponding estimate on discs: for `B(x,2R) ⋐ Ω`,

    (⨍_{B(x,R)} ‖DF‖^{2+η})^{1/(2+η)} ≤ C(K) (⨍_{B(x,2R)} ‖DF‖²)^{1/2}.

Route: §1.3 and Meyers' theorem. The sharp exponent is not a target.

*Needs:* §1.3; PDE §5.2; Tau Ceti `TauCeti.PDE.exists_memLp_gradient_ball_divergence`.

**Checks.**

- The derivative of `|z|^{1/K−1}z`, `K > 1`, belongs to `L^s` near `0` if and only if
  `s < 2K/(K − 1)`. Thus `2 + η(K) < 2K/(K − 1)`, and `η(K) → 0` as `K → ∞`.

### 1.6 Limits and compactness

Let `F_j` be `K`-quasiregular in `Ω`, with the same `K`.

- If `F_j → F` locally uniformly in `Ω`, prove that `F` is `K`-quasiregular and that `DF_j ⇀ DF` weakly in
  `L²` on every compact subset of `Ω`.
- If `sup_j ‖F_j‖_{L^q(S)} < ∞` for some `q ∈ (0, 2]` and every compact `S ⊂ Ω`, prove that a subsequence
  converges locally uniformly in `Ω`.

Route: §1.1 bounds `DF_j` in `L²_loc`. By the identity of §1.1, `∫ψ det DF_j → ∫ψ det DF` for
every test function `ψ`, while `∫ψ‖DF‖² ≤ liminf ∫ψ‖DF_j‖²` for `ψ ≥ 0`. The second statement follows
from §1.4, §1.2 and the Arzelà–Ascoli theorem.

*Needs:* §1.1; §1.2; §1.4; Mathlib `TendstoLocallyUniformlyOn` and the Arzelà–Ascoli theorem.

**Checks.**

- The constant does not increase in the limit. With `K = 1` the first statement is the theorem that
  locally uniform limits of holomorphic functions are holomorphic, and the second is Montel's theorem.

## Layer 2: Stoïlow factorization

### 2.1 Composition with a quasiconformal map

Let `g : V → Ω` be a quasiconformal homeomorphism between open sets of the plane, in the sense of
TeichmullerGeometry §7.4, and let `f ∈ W^{1,2}_loc(Ω)` be continuous. Prove, in this order:

- for measurable `w ≥ 0` on `Ω`, `∫_V (w ∘ g) det Dg ≤ ∫_Ω w`;
- if `N ⊂ Ω` is a null set, then `Dg = 0` almost everywhere in `g^{−1}(N)`;
- `f ∘ g ∈ W^{1,2}_loc(V)`, with weak derivative `(Df ∘ g)Dg`.

Route: a `W^{1,2}` map agrees with Lipschitz maps off sets of arbitrarily small measure, by the pointwise
estimate through the maximal function, and the change of variables formula holds for each of these.
Summing gives the inequality, since `g` is injective. The second statement follows from the first and the
distortion inequality. For the third, approximate `f` by smooth functions and use
`‖D(f_j ∘ g)‖² ≤ K(‖Df_j‖² ∘ g) det Dg`.

*Needs:* TeichmullerGeometry §7.4; PDE §2.1; Mathlib
`MeasureTheory.lintegral_image_eq_lintegral_abs_det_fderiv_mul`.

### 2.2 The factorization theorem

Let `F` be `K`-quasiregular in `Ω`. Prove that there are a quasiconformal homeomorphism `h` of `ℂ` with
dilatation at most `K` and a holomorphic function `φ` on the open set `h(Ω)` such that `F = φ ∘ h` in `Ω`.

Route: let `μ = F_z̄/F_z` where `z ∈ Ω` and `F_z ≠ 0`, and `μ = 0` elsewhere. Let `h` be the normalized
solution of `h_z̄ = μh_z`. By §2.1 the continuous map `φ = F ∘ h^{−1}` is in `W^{1,2}_loc`, and the chain
rule gives `φ_w̄ = 0` almost everywhere, hence `φ` is holomorphic by Weyl's lemma for `∂/∂w̄`, the regularity
of weak solutions of the Cauchy–Riemann equations in Tau Ceti.

*Needs:* §2.1; QuasiregularMaps §2.10; TeichmullerGeometry §7.4; Tau Ceti
`TauCeti.exists_contDiffOn_ae_eq_of_hasWeakFDerivOn_cauchyRiemann`.

**Checks.**

- For `F = |z|^{a−1}z²` with `a > 0`, the choice `h = |z|^{(a−1)/2}z` gives `F = h²`.
- For holomorphic `F` one has `μ = 0` and `h = id`.

### 2.3 Discreteness, openness and unique continuation

Let `Ω` be connected and let `F` be quasiregular in `Ω` and not constant. Prove that `F` is open, that
every `z ∈ Ω` has a punctured neighbourhood in which `F ≠ F(z)`, and that `|F|` has no local maximum.
Deduce that `F` takes each value on a set without accumulation points in `Ω`. Prove also that `det DF > 0` almost everywhere in `Ω`.

Route: §2.2 and the corresponding properties of holomorphic functions. For the last statement, the
chain rule of §2.1 applied to `h^{−1} ∘ h = id` shows that `Dh` is invertible almost everywhere in `Ω`.

*Needs:* §2.1; §2.2; Mathlib `AnalyticOnNhd.eqOn_of_preconnected_of_frequently_eq` and the open mapping
theorem for analytic functions.

**Checks.**

- For `F = z²` every point other than `0` has a neighbourhood in which `F` is injective, and `0` does
  not. Discreteness does not give local injectivity.
- Without connectedness the statement fails: take `F = 0` on one component and `F = z` on another.

## Layer 3: complex gradients and linear elliptic equations

### 3.1 The complex gradient

For `u` with weak derivative `U` in `Ω`, define the complex gradient `F = U(1) − iU(i)`. Prove that
`|F| = ‖U‖`, that `U(z)w = Re(F(z)w)`, that `F(z) = 0` if and only if `U(z) = 0`, and that
`F ∈ W^{1,q}_loc(Ω)` if and only if `U ∈ W^{1,q}_loc(Ω)`. For `F ∈ W^{1,2}_loc(Ω)` prove that the second weak
derivatives of `u` are symmetric and that `F_z̄ = Δu/2` and `F_z = (u_xx − u_yy)/2 − iu_xy`.

*Needs:* Tau Ceti `TauCeti.HasWeakFDerivOn`, `TauCeti.wirtingerDeriv`.

**Checks.**

- If `u` is harmonic then `F_z̄ = 0`, and `F` is holomorphic.

### 3.2 Equations in non-divergence form

Let `u ∈ W^{2,2}_loc(Ω)` and let `F` be its complex gradient. For `K ≥ 1` prove that the following are
equivalent:

- `F` has a `K`-quasiregular representative;
- there are measurable real functions `A, B, C` on `Ω` with
  `|Ax² + 2Bxy + Cy² − (x² + y²)| ≤ k(x² + y²)` for all real `x, y`, where `k = (K − 1)/(K + 1)`, such
  that `Au_xx + 2Bu_xy + Cu_yy = 0` almost everywhere in `Ω`.

Deduce that if `a` is a measurable field of symmetric matrices with `0 < λ(z)|ξ|² ≤ a(z)ξ·ξ ≤ Kλ(z)|ξ|²`
for `ξ ≠ 0` and `tr(aD²u) = 0` almost everywhere, then `F` is `K`-quasiregular after a change on a null
set. Only the ratio of the eigenvalues of `a` matters; `λ` may be unbounded and may have infimum zero.

Route: with `F_z̄ = mF_z`, `|m| ≤ k`, take the real part of `F_z̄ − mF_z = 0`. For the converse,
diagonalize the matrix at a point. Continuity is §1.2.

*Needs:* §1.2; §3.1; QuasiregularMaps §2.10.

**Checks.**

- If `tr(aD²u) = 0` with `a = diag(1, K)` and `u = Kx² − y²`, then `F = 2Kx + 2iy` has distortion exactly
  `K`.
- For `K = 1` the equation is `Δu = 0`.

### 3.3 The equation for the derivatives

Let `F = u_x − iu_y` be `K`-quasiregular in `Ω`. Prove that there is a measurable field `σ` of symmetric
maps, `K`-elliptic on `Ω`, such that `u_x` and `u_y` are weak solutions of `div(σ∇h) = 0` in `Ω` and
`log|∇u|` is a weak solution in `{z ∈ Ω : ∇u(z) ≠ 0}`. Prove that `∇u` is locally Hölder continuous with
exponent `1/K` and that `∇u ∈ W^{1,2+η}_loc(Ω)` with the `η(K)` of §1.5.

*Needs:* §1.2; §1.3; §1.5; §3.1.

## Layer 4: the p-Laplace equation in the plane

### 4.1 The flux

For `A(h) = |h|^{p−2}h` prove that `A` is continuous, that `A` is the gradient of the strictly convex
function `|h|^p/p`, that `A(th) = |t|^{p−2}tA(h)`, that `A` commutes with linear isometries, and that

    ⟨A(a) − A(b), a − b⟩ > 0    for a ≠ b.

Prove that for `g ≠ 0` there are `0 < λ ≤ Λ` such that, for all `a, b` near `g`,
`λ|a − b|² ≤ ⟨A(a) − A(b), a − b⟩` and `|A(a) − A(b)| ≤ Λ|a − b|`. Deduce that for such `a, b` there is a
matrix `M`, depending measurably on `(a, b)`, with ellipticity constants that depend
only on `λ` and `Λ`, and with `A(a) − A(b) = M(a − b)`.

*Needs:* Mathlib `Real.rpow`.

**Checks.**

- The local bounds fail at `g = 0` for `p ≠ 2`: with `b = 0` the quotient `|A(a)|/|a| = |a|^{p−2}` tends
  to `0` or to `∞` as `a → 0`.
- For `p = 2` the flux is the identity, with `λ = Λ = 1`.

### 4.2 p-harmonic functions

Define `IsPHarmonicOn p Ω u`: `u ∈ W^{1,p}_loc(Ω)` and `∫⟨A(∇u), ∇φ⟩ = 0` for every smooth `φ` with compact
support in `Ω`, where `∇u` is the weak gradient. Prove:

- the definition does not depend on the representative of `u`, and it is local in `Ω`;
- the equation holds for every `φ ∈ W^{1,p}(Ω)` with compact support in `Ω`;
- if `u` is `p`-harmonic, so are `cu + d` for real `c, d`, and `u ∘ T` in `T^{−1}(Ω)` for every similarity
  `T` of `ℂ`;
- affine functions are `p`-harmonic;
- for `p = 2`, `u` is `p`-harmonic if and only if it has a harmonic representative;
- a `C²` function with `∇u ≠ 0` in `Ω` is `p`-harmonic if and only if
  `|∇u|²Δu + (p − 2)⟨D²u∇u, ∇u⟩ = 0` in `Ω`.

```lean
/-- A suggested form. The existential is over the weak gradient. -/
structure IsPHarmonicOn (p : ℝ) (Ω : Opens ℂ) (u : ℂ → ℝ) : Prop where
  memW1pLoc : MemW1pLoc (ENNReal.ofReal p) Ω u
  exists_gradient : ∃ G : ℂ → ℂ, HasWeakFDerivOn volume Ω u (fun x ↦ innerSL ℝ (G x)) ∧
    ∀ φ : 𝓓(Ω, ℝ), ∫ x, fderiv ℝ (φ : ℂ → ℝ) x (‖G x‖ ^ (p - 2) • G x) = 0
```

*Needs:* §4.1; PDE §1.2; Tau Ceti `TauCeti.MemW1pLoc`, `TauCeti.HasWeakFDerivOn`.

**Checks.**

- For `p ≠ 2` the function `|z|^{(p−2)/(p−1)}` is `p`-harmonic in `ℂ ∖ {0}`, and for `p = 2` so is
  `log|z|`.
- For `p > 2` the function `|z|^{(p−2)/(p−1)}` belongs to `W^{1,p}_loc(ℂ)` and it is not `p`-harmonic in
  any neighbourhood of `0`, since `∫⟨A(∇u), ∇φ⟩` is a nonzero multiple of `φ(0)`. A definition that tests
  the equation only where `u` is smooth would accept it.

### 4.3 Minimizers and the weak comparison principle

Let `B` be an open disc and let `u ∈ W^{1,p}(B)`. Prove that `u` is `p`-harmonic in `B` if and only if
`∫_B|∇u|^p ≤ ∫_B|∇w|^p` for every `w ∈ u + W^{1,p}_0(B)`, and that the minimizer in `u + W^{1,p}_0(B)` exists
and is unique. Prove the weak comparison principle: if `u, v ∈ W^{1,p}(B)` are `p`-harmonic in `B` and
`(u − v)⁺ ∈ W^{1,p}_0(B)`, then `u ≤ v` almost everywhere in `B`.

*Needs:* §4.1; §4.2; PDE §1.5; VariationalMethods §1.4.

### 4.4 Strong comparison away from common critical points

Let `Ω` be connected and let `u ≤ v` be `C¹` functions that are `p`-harmonic in `Ω`. Prove:

- if `u(x₀) = v(x₀)`, then `∇u(x₀) = ∇v(x₀)`;
- if in addition `∇u(x₀) ≠ 0`, then `u = v` in a neighbourhood of `x₀`;
- if every point of `Ω` has a punctured neighbourhood in which `∇u` and `∇v` do not vanish
  simultaneously, then either `u = v` in `Ω` or `u < v` in `Ω`.

Route: near a point where the common gradient is not zero, §4.1 shows that `w = v − u ≥ 0` is a weak
solution of a linear uniformly elliptic equation, and the strong maximum principle applies. At an
isolated common critical point use §4.3: if `u < v` on a small circle, then `u + δ ≤ v` on the circle for
some `δ > 0`, and hence in the disc.

*Needs:* §4.1; §4.2; §4.3; PDE §5.4.

**Checks.**

- For `p = 2` this is the strong maximum principle for `v − u`, and the hypothesis on the critical points
  is not necessary.

## Layer 5: approximation in the plane

### 5.1 The regularized flux

For `0 < ε < 1` and `s ≥ 0` let

    g_ε(s) = ((ε + s)/(1 + εs))^{(p−2)/2},   A_ε(h) = g_ε(|h|²)h,   G_ε(s) = (1/2)∫₀ˢ g_ε(t) dt.

Prove that `A_ε` is smooth, that it is the gradient of `h ↦ G_ε(|h|²)`, and that its derivative at `h` is
symmetric, with eigenvalues `g_ε(s)` and `(1 + (p − 2)θ)g_ε(s)`, where `s = |h|²` and
`θ = s(1 − ε²)/((ε + s)(1 + εs)) ∈ [0, 1]`. Deduce:

- the ratio of the two eigenvalues is at most `K(p)`, for every `h` and every `ε`;
- `ε^{|p−2|/2} ≤ g_ε ≤ ε^{−|p−2|/2}`, so that for fixed `ε` the flux `A_ε` is Lipschitz and strongly
  monotone;
- if `p ≥ 2`, then `G_ε(s) ≤ (ε + s)^{p/2}/p` and `G_ε(s) ≥ (s − 1)/2`;
- if `p ≤ 2`, then `((ε + s)^{p/2} − ε^{p/2})/p ≤ G_ε(s) ≤ s^{p/2}/p + ε^{(2−p)/2}s/2`;
- `G_ε(s) → s^{p/2}/p` as `ε → 0`, uniformly for `s` in bounded sets.

The more familiar regularization `(ε + |h|²)^{(p−2)/2}h` has the same bound for the ratio of the
eigenvalues, but it is not uniformly elliptic as `|h| → ∞`. The factor `1 + εs` is there to remedy this,
and it makes the regularized problem a problem in `W^{1,2}`.

*Needs:* Mathlib `Real.rpow`.

**Checks.**

- For `p = 2`, `g_ε = 1` for every `ε`.
- `g_ε(1) = 1` for every `p` and `ε`.

### 5.2 The regularized Dirichlet problem

Let `B` be an open disc and `f ∈ W^{1,2}(B)`. Prove that `∫_B G_ε(|∇w|²)` has a unique minimizer `v` in
`f + W^{1,2}_0(B)` and that `v` is the unique solution in this class of `∫_B⟨A_ε(∇v), ∇φ⟩ = 0` for all
`φ ∈ W^{1,2}_0(B)`. Prove that `v ∈ W^{2,2}_loc(B)`, that `tr(DA_ε(∇v)D²v) = 0` almost everywhere in `B`, and
that the complex gradient of `v` is `K(p)`-quasiregular in `B`.

Route: the functional is continuous, strictly convex and coercive on a Hilbert space. The second
derivatives are obtained with difference quotients, using that `A_ε` is Lipschitz and strongly monotone.
The last statement is §3.2, by the bound for the ratio of the eigenvalues in §5.1.

*Needs:* §3.2; §5.1; PDE §1.5; VariationalMethods §1.4.

### 5.3 Convergence

Let `u` be `p`-harmonic in `Ω` and let `B` be a disc with `B̄ ⊂ Ω`. Prove that there are `ε_j → 0` and
`v_j ∈ W^{2,2}_loc(B)` satisfying `div A_{ε_j}(∇v_j) = 0` in `B`, with `K(p)`-quasiregular complex gradients,
and a `C¹` function `ũ` on `B`, equal to `u` almost everywhere, such that `∇v_j → ∇ũ` locally uniformly
in `B`.

Route:

1. Let `u_j` be mollifications of `u`, so that `u_j → u` in `W^{1,p}(B)`. Choose `ε_j → 0` with
   `ε_j^{(2−p)/2}∫_B|∇u_j|² → 0` when `p < 2`, and any `ε_j → 0` when `p ≥ 2`. Let `v_j` be the solution of
   §5.2 with `ε = ε_j` and `f = u_j`.
2. By minimality and §5.1,
   `limsup ∫_B G_{ε_j}(|∇v_j|²) ≤ lim ∫_B G_{ε_j}(|∇u_j|²) = (1/p)∫_B|∇u|^p`. By the lower bounds for `G_ε` the
   functions `v_j` are bounded in `W^{1,q}(B)`, with `q = min(p, 2)`.
3. By §1.6 a subsequence of the complex gradients converges locally uniformly. Let `v` be the weak limit
   of `v_j` in `W^{1,q}(B)`. Then `v − u ∈ W^{1,q}_0(B)`, `v` has a `C¹` representative, and
   `∫_B|∇v|^p ≤ ∫_B|∇u|^p`, by uniform convergence on compact subsets of `B`.
4. Thus `v − u ∈ W^{1,q}_0(B) ∩ W^{1,p}(B)`, which for a disc is `W^{1,p}_0(B)`. By the uniqueness in §4.3,
   `v = u`.

The convergence of the gradients is a theorem of Lewis (Lewis1983). In the plane the compactness
comes from quasiregularity, and no other gradient estimate is used.

*Needs:* §1.6; §3.1; §4.3; §5.1; §5.2; PDE §1.2; PDE §1.5.

## Layer 6: p-harmonic functions in the plane

### 6.1 Regularity

Let `1 < p < ∞`. Prove that there is `η = η(p) > 0` such that every `p`-harmonic function in an open set
`Ω ⊂ ℂ` has a `C¹` representative `u` with the following properties (Manfredi1988, Theorem 1):

- (i) `∇u ∈ W^{1,2+η}_loc(Ω)`;
- (ii) `∇u` is locally Hölder continuous in `Ω` with exponent `min(p − 1, 1/(p − 1))`;
- (iii) `u_x − iu_y` is `K(p)`-quasiregular in `Ω`.

Prove the estimate: for `B(x,4R) ⋐ Ω`,
`sup_{B(x,R)}|∇u| ≤ C(p)(⨍_{B(x,2R)}|∇u|^p)^{1/p}`.

Route: §5.3 and §1.6 give (iii) in discs, and quasiregularity is local by §1.1. Then (i) and (ii) are
§3.3. The estimate is §1.4 with `q = min(p, 2)` and Hölder's inequality.

```lean
theorem IsPHarmonicOn.exists_regularity {p : ℝ} (hp : 1 < p) :
    ∃ η : ℝ, 0 < η ∧ ∀ {Ω : Opens ℂ} {u : ℂ → ℝ}, IsPHarmonicOn p Ω u →
      ∃ v : ℂ → ℝ, u =ᵐ[volume.restrict (Ω : Set ℂ)] v ∧ ContDiffOn ℝ 1 v Ω ∧
        MemW1pLoc (ENNReal.ofReal (2 + η)) Ω (fderiv ℝ v) ∧
        (∀ z ∈ Ω, ∃ ρ > 0, Metric.closedBall z ρ ⊆ Ω ∧ ∃ C : ℝ≥0,
          HolderOnWith C (min (p - 1) (1 / (p - 1))).toNNReal (fderiv ℝ v)
            (Metric.closedBall z ρ)) ∧
        IsQuasiregularOn (max (p - 1) (1 / (p - 1))) Ω
          (fun z ↦ (fderiv ℝ v z 1 : ℂ) - Complex.I * fderiv ℝ v z Complex.I) := by
  sorry
```

*Needs:* §1.1; §1.4; §1.6; §3.3; §5.3.

**Checks.**

- The constant `K(p)` cannot be improved. For `u = |z|^{(p−2)/(p−1)}`, `p ≠ 2`, the complex gradient in
  `ℂ ∖ {0}` is a multiple of the conjugate of `|z|^{a−1}z` with `a = −1/(p − 1)`, and its distortion is
  exactly `K(p)` at every point.
- For `p = 2` the statement (iii) says that `u_x − iu_y` is holomorphic.

### 6.2 Critical points

Let `Ω` be connected and let `u` be a nonconstant `C¹` `p`-harmonic function in `Ω`. Prove that the zeros of
`∇u` are isolated in `Ω` (Manfredi1988, Corollary 1). Deduce that if `u` is constant in a nonempty open
subset of `Ω`, then `u` is constant in `Ω`. Prove that `u` is of class `C^∞` off its critical points.

*Needs:* §2.3; §6.1; PDE §5.3; PDE §5.6.

**Checks.**

- For `u = Re z^m`, `m ≥ 2`, and `p = 2` the only critical point is `0`.

### 6.3 The equation for the gradient

Let `u` be a `C¹` `p`-harmonic function in `Ω`. Prove that there is a measurable field `σ` of symmetric
maps, `K(p)`-elliptic on `Ω`, such that `u_x` and `u_y` are weak solutions of `div(σ∇h) = 0` in `Ω` and
`log|∇u|` is a weak solution in `{z ∈ Ω : ∇u(z) ≠ 0}` (Manfredi1988, Corollary 2). Deduce the maximum
principle for `|∇u|`: if `Ω` is connected and `|∇u|` has a local maximum in `Ω`, then `∇u` is constant.

*Needs:* §2.3; §3.3; §6.1.

### 6.4 The strong comparison principle

Let `Ω` be connected and let `u ≤ v` be continuous `p`-harmonic functions in `Ω`. Prove that either
`u = v` in `Ω` or `u(z) < v(z)` for every `z ∈ Ω` (Manfredi1988, Theorem 2). Deduce the strong maximum
principle: a nonconstant continuous `p`-harmonic function in `Ω` has no interior maximum.

Route: if `u` or `v` is not constant, its critical points are isolated by §6.2, and §4.4 applies. If both
are constant there is nothing to prove.

*Needs:* §4.4; §6.1; §6.2.

## Downstream consumers

No roadmap consumes this one. Layers 1 and 2 give the planar case of statements that QuasiregularMaps,
Part II is to prove in every dimension `n ≥ 2`, and they may serve there as a test.

## Scope and ownership

This roadmap owns:

- for planar quasiregular maps: the Caccioppoli inequality, the energy decay, the sharp Hölder exponent,
  local boundedness, higher integrability by Meyers' theorem, compactness, and the Stoïlow factorization
  with its consequences;
- the complex gradient and its relation to linear elliptic equations in the plane;
- the flux of the `p`-Laplacian, `p`-harmonic functions in the plane, their characterization as minimizers, the
  weak comparison principle, and the strong comparison principle of §4.4;
- the regularity of `p`-harmonic functions in the plane, their critical points, and the strong comparison
  principle of §6.4.

It leaves to named roadmaps:

- **QuasiregularMaps** owns the definition of quasiregular maps, their distortions, and the description by
  the Beltrami inequality in the plane.
- **QuasiregularMaps, Part II**, a planned roadmap, is to own Reshetnyak's theorem and the higher
  integrability of the Jacobian in dimension `n ≥ 2`. The planar theorems are stated here because they
  have proofs of a different nature, through the measurable Riemann mapping theorem and Meyers' theorem,
  and because §6.2 and §6.4 use them.
- **TeichmullerGeometry** owns quasiconformal maps of the plane and the measurable Riemann mapping
  theorem.
- **PDE** owns Sobolev spaces and the theory of linear equations, including De Giorgi–Nash–Moser and
  Meyers. Its quasilinear existence theory is for coefficients `A(x, u)`, and §5.2 here, where the flux
  depends on the gradient, is independent of it.
- **VariationalMethods** owns the direct method.

## Exact supplier contracts

### From Mathlib

- `TendstoLocallyUniformlyOn`, `HolderOnWith`, the Arzelà–Ascoli theorem, and
  `MeasureTheory.lintegral_image_eq_lintegral_abs_det_fderiv_mul`.

### From Tau Ceti

- `TauCeti.IsQuasiregularOn` (`TauCeti/Analysis/Quasiregular/Euclidean.lean`).
- `TauCeti.HasWeakFDerivOn` (`TauCeti/Analysis/Sobolev/WeakDeriv/Basic.lean`) and
  `TauCeti.hasWeakFDerivOn_iff_locally` (`TauCeti/Analysis/Sobolev/WeakDeriv/Local.lean`).
- `TauCeti.MemW1pLoc` (`TauCeti/Analysis/Sobolev/Local/FirstOrder.lean`) and `TauCeti.MemLpLoc`
  (`TauCeti/MeasureTheory/Function/MemLpLoc.lean`).
- `TauCeti.W1p.holderOnWith_preciseRepresentative_of_setIntegral_norm_gradient_le`
  (`TauCeti/Analysis/Sobolev/W1p/DirichletGrowth.lean`): Morrey's Dirichlet growth theorem.
- `TauCeti.PDE.exists_memLp_gradient_ball_divergence`
  (`TauCeti/Analysis/PDE/Regularity/HigherIntegrability.lean`): Meyers' theorem on balls.

### From TauCetiRoadmap.QuasiregularMaps

- §2.9, the Euclidean definition, and §2.10, the equivalence with `|F_z̄| ≤ k|F_z|`.

### From TauCetiRoadmap.TeichmullerGeometry

- §7.4: quasiconformal maps, their inverses, and the measurable Riemann mapping theorem.

### From TauCetiRoadmap.PDE

- §1.2, density and zero boundary values; §1.5, Poincaré inequalities; §2.1, the maximal function; §5.2,
  Meyers' theorem; §5.3 and §5.6, Schauder estimates; §5.4, local boundedness and the Harnack inequality, all
  used in dimension two.

### From TauCetiRoadmap.VariationalMethods

- §1.4: existence of minimizers of convex coercive functionals.

## Prior formalization

The branch `planar-p-harmonic` of https://github.com/na0b/TauCeti, under the Apache 2.0 license, contains
Lean proofs of parts of Layers 1, 3 and 4, and of the statements of Layer 6 under two hypotheses: the
approximation by `C²` solutions of regularized equations with locally uniform convergence of the gradients,
and the discreteness of planar quasiregular maps. These are supplied here by §5.3 and §2.3. The branch is a
source and not a specification. In particular its limit theorem is for `C¹` maps, and §1.6 asks for the
general case.

## References

- `Manfredi1988`: J. J. Manfredi, *p-harmonic functions in the plane*, Proc. Amer. Math. Soc. 103 (1988),
  473–479. Theorems 1, 2 and 3, Corollaries 1 and 2. Theorem 3 is the first implication of §3.2. In its
  proof the coefficient `B` on p. 479 should have the opposite sign.
- `BojarskiIwaniec1987`: B. Bojarski, T. Iwaniec, *p-harmonic equation and quasiregular mappings*, Partial
  Differential Equations (Warsaw, 1984), Banach Center Publ. 19 (1987), 25–38.
- `IwaniecManfredi1989`: T. Iwaniec, J. J. Manfredi, *Regularity of p-harmonic functions on the plane*,
  Rev. Mat. Iberoamericana 5 (1989), 1–19.
- `Lewis1983`: J. L. Lewis, *Regularity of the derivatives of solutions to certain degenerate elliptic
  equations*, Indiana Univ. Math. J. 32 (1983), 849–858.
- `AstalaIwaniecMartin2009`: K. Astala, T. Iwaniec, G. Martin, *Elliptic Partial Differential Equations and
  Quasiconformal Mappings in the Plane*, Princeton University Press (2009). Ch. 5 (Stoïlow factorization).
- `Morrey1938`: C. B. Morrey, *On the solutions of quasi-linear elliptic partial differential equations*,
  Trans. Amer. Math. Soc. 43 (1938), 126–166.
- `Meyers1963`: N. G. Meyers, *An `L^p`-estimate for the gradient of solutions of second order elliptic
  divergence equations*, Ann. Scuola Norm. Sup. Pisa 17 (1963), 189–206.
- `GilbargTrudinger`: D. Gilbarg, N. S. Trudinger, *Elliptic Partial Differential Equations of Second
  Order*, Springer.
