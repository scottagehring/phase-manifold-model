# Eye of God — EOG

**Collective Event Geometry and Information**  
**Version:** 1.0.0 (EOG 100) · Draft 4  
**Date:** December 7, 2026  
**Author:** Scott Gehring  
**Status:** Standalone compact mathematical reference; proposed collective model

## Foundation

EOG describes collective relationships among completed events. Its starting inputs are individual event records, their relative geometry and their fidelity. The individual event algebra is taken as an interface, rather than redeveloped here.

Φ ≡ Eye of God; collective record geometry  
𝒞 ≡ Collection of completed event records  
𝒩 ≡ Relational network of records  
Aᵩ ≡ Collective area (m²)

Φ = (c³/kᵦ, Aᵩ) (inherited candidate)

General area composition: open. This scalar-area representation is insufficient by itself to specify the network, phase correlations or causal orientation.

## EOG Trifecta (Conceptual)

| Duality | Mathematical starting point |
|---|---|
| Certainty ↔ Uncertainty | Event probability, Shannon entropy, individual fidelity |
| Order ↔ Chaos | Interference, correlations, statistical organization |
| Inwardness ↔ Outwardness | Relational motion, causal propagation |

The dualities are separate research coordinates. No equivalence among them is assumed. A unified Φ law is open. Accessibility is a candidate central readout linking the dualities; Φ denotes collective record geometry, while accessibility describes the information available through that geometry to a specified observer.

## Constants and Interface

c ≡ Local speed of light  
ℏ ≡ Reduced Planck constant  
Gₙ ≡ Newtonian gravitational constant  
kᵦ ≡ Boltzmann constant  
ℓₚ = √(ℏGₙ/c³)  
αₑₘ ≈ 1/137.036  
FTU ≡ Field Transition Unit; individual event representation  
B, D, A ≡ Before, During, After  
@ ≡ Successful event contact  
𝓡ᵢᴬ ≡ Completed event identity  
xᵢyᵢ ≡ Planar record area (m²)

B → D → A  
A → Φ → B (reciprocal coupling architecture; candidate)

A → Φ: transcription of completed records.  
Φ → B: reconstruction of potential relational depth for subsequent events.

The existing FTU spatial activation is retained: Dₜ = sin(2θ), 0 ≤ θ ≤ π/2. The activation is symmetric about θ = π/4. Its rising and falling branches describe realization and withdrawal of spatial depth; their identification with outward and inward radial motion is open.

## Individual Fidelity (Inherited Postulate)

n ≡ Number of transcriptions of an individual record  
Cₙ ≡ Retained detail / effective contrast  
Fₙ ≡ Geometric fuzziness  
λ ≡ −ln(1 − αₑₘ)

C₀ = 1; F₀ = 0  
Cₙ = (1 − αₑₘ)ⁿ = e⁻λⁿ  
Fₙ = 1 − Cₙ  
Cₙ + Fₙ = 1  
λ ≈ 0.00732410844  
n½ = ln(2)/λ ≈ 94.64

𝓡ᴀ(n) = 𝓡ᴀ(0) (event identity only; observable detail varies)

Cₙ → 0 as n → ∞. Record identity persistence is a postulate; full microscopic information preservation requires a separate law.

## Certainty and Shannon Information (Candidate)

X ≡ Random event label; pₑ ≡ Event probability  
Yₙ ≡ Observer readout following n transcriptions  
Hₓ ≡ Source Shannon entropy (bits)  
Iₙ ≡ Mutual information I(X;Yₙ) (bits)  
Uₙ ≡ Conditional entropy H(X|Yₙ) (bits)

Hₓ = −∑ₑ pₑ log₂ pₑ  
Iₙ + Uₙ = Hₓ

Ideal erasure-channel correspondence: the source label is recovered with probability Cₙ, otherwise an identifiable erasure is returned; erasures are independent of X.

Iₙ = Hₓ Cₙ  
Uₙ = Hₓ(1 − Cₙ)

n = 0 ⇒ I₀ = Hₓ; U₀ = 0  
n → ∞ ⇒ Iₙ → 0; Uₙ → Hₓ  
n = n½ ⇒ Iₙ = Uₙ = Hₓ/2

A known completed event has zero uncertainty about its selected label for an observer with a perfect record. An inaccessible completed record can carry positive conditional uncertainty. Event certainty and observer uncertainty refer to different quantities.

Geometric contrast as erasure success probability: candidate; thermodynamic correspondence: open. The entropy of the source ensemble need not change through transmission.

## Relational Depth and Interference (Inherited Candidate)

Lᵢ = √(xᵢyᵢ)  
kᵢ = π/(2Lᵢ)  
Eᵢ = ℏckᵢ  
z ≡ Potential depth coordinate  
r ≡ Relative separation  
aᵢ(r) ≡ Record influence amplitude  
sᵢ ∈ {−1,+1} ≡ Orientation  
ϕᵢ ≡ Relative phase

Ψᵩ(z,r) = ∑ᵢ aᵢ(r) exp[i(sᵢkᵢz + ϕᵢ)]  
Pᵩ(z,r) = |Ψᵩ|² / ∫𝒟_z |Ψᵩ|² dz

Pair branch, real amplitudes and opposite orientation, zero initial relative phase:

Ψ₁₂ = a₁ exp(ik₁z) + a₂ exp(−ik₂z)  
|Ψ₁₂|² = a₁² + a₂² + 2a₁a₂ cos[(k₁ + k₂)z]

Individual intensities are depth-independent at constant r; the cross term supplies depth sensitivity. Relative phase accessibility and local identifiability are required. Periodic ambiguity and physical reconstruction map remain open.

## Collective Precision (Conditional)

K = k₁ + k₂  
p±(z) = [1 ± Cₙ sin(K(z − z₀))]/2  
𝓕₁₂(z₀) = ∑± (∂p±/∂z)²/p± = Cₙ²K²

𝓕₁₂ ≡ Fisher information (m⁻²)  
Mᵣ ≡ Independent common-depth measurement relationships  
Iᵩ ≡ Fisher information relative to one pristine measurement  
σ₀ ≡ Pristine reference precision (standard deviation)  
σᵩ ≡ Collective standard deviation

Iᵩ = MᵣCₙ²  
σᵩ/σ₀ = 1/√Iᵩ (ideal efficient estimator)  
Mᵣ ≥ Cₙ⁻² ⇒ reference precision recovery

Equal sensitivity, equal contrast and independent measurements required. For unbiased estimation the inverse Fisher information gives a variance lower bound. Fisher information and Shannon entropy have separate definitions.

| n | Cₙ | Minimum integer Mᵣ |
|---:|---:|---:|
| 0 | 1.0000 | 1 |
| 50 | 0.6934 | 3 |
| 100 | 0.4807 | 5 |
| 200 | 0.2311 | 19 |
| 500 | 0.0257 | 1517 |

## Collective Balance and Precision Maximum (Conditional)

Iᵩ = Mᵣ(n)e⁻²λⁿ

Reference balance: Iᵩ = 1.

Continuous growth approximation:

d ln Iᵩ/dn = d ln Mᵣ/dn − 2λ

Stationary point: d ln Mᵣ/dn = 2λ ≈ 0.01464822.

A maximum occurs when the relationship growth rate crosses this threshold downward. A stationary point alone does not imply a maximum or dynamical equilibrium.

Discrete growth: Iᵩ(n+1)/Iᵩ(n) = [Mᵣ(n+1)/Mᵣ(n)](1 − αₑₘ)².

Compensation requires a per-transcription relationship growth factor of at least (1 − αₑₘ)⁻² ≈ 1.014756.

Exploratory power law:

Mᵣ(n) = (1 + n)ᵖ  
Iᵩ(n) = (1 + n)ᵖ e⁻²λⁿ  
n* = max(0, p/(2λ) − 1)

| p | Continuous maximum n* | Cₙ at maximum |
|---:|---:|---:|
| 1 | 67.27 | 0.6110 |
| 2 | 135.54 | 0.3706 |
| 3 | 203.80 | 0.2248 |

Power-law growth is an experimental input, not a derived physical law. Exponential growth need not produce an interior maximum.

## Network Geometry (Exact Counting; Candidate Mapping)

Nᵣ ≡ Number of distinct records  
R ≡ Number of unordered record pairs

R = Nᵣ(Nᵣ − 1)/2

A connected network of exact scalar relative displacements has rank Nᵣ − 1. Redundant pair relations may still improve statistical estimation if independently measured. Pair count alone cannot establish Fisher information growth.

Exploratory population mapping: Nᵣ = n + 2.

Linear reference: Mᵣ = Nᵣ − 1; integer peak n = 67.  
Independent pair reference: Mᵣ = R; integer peak n = 135.

Transcriptions of an existing record and formation of distinct records are separate processes. The population mapping is an experimental assumption.

## Network Correlations (Explicit Exploratory Model)

Let each pair observation measure the same scalar depth with equal sensitivity. Use additive Gaussian noise with variance σₑ² per pair and covariance ρσₑ² for pairs sharing one endpoint; disjoint pairs have zero covariance.

0 ≤ ρ ≤ 1/2 (independent endpoint plus edge-noise construction).

For a complete pair network, every pair shares an endpoint with 2(Nᵣ − 2) other pairs. The covariance matrix has constant row sum σₑ²[1 + 2ρ(Nᵣ − 2)].

Define q = 2ρ; 0 ≤ q ≤ 1.

M_eff = R/[1 + q(Nᵣ − 2)]  
Iᵩ = Cₙ² M_eff

This follows from the common-mean Gaussian Fisher information 𝟙ᵀΣ⁻¹𝟙, using the constant row sum. At singular endpoints use the pseudoinverse on the observable subspace. Contrast is modeled as a common sensitivity multiplier.

Integer scan n = 0…2000, Nᵣ = n + 2:

| q (endpoint noise fraction) | Peak n | Cₙ |
|---:|---:|---:|
| 0 | 135 | 0.3720 |
| 0.001 | 127 | 0.3945 |
| 0.005 | 110 | 0.4468 |
| 0.01 | 100 | 0.4807 |
| 0.05 | 79 | 0.5607 |
| 0.10 | 74 | 0.5816 |
| 1 | 66 | 0.6167 |

The peak shifts toward linear behavior as endpoint noise increases. This is a reproducible sensitivity experiment, rather than a covariance law derived from FTU interference. Correlations among actual phase measurements, independent sampling resources and network identifiability: open.

## Order, Chaos and Entropy (Research Coordinate)

Ω ≡ Number of compatible microscopic configurations (equiprobable ensemble)  
S = kᵦ ln Ω

General discrete ensemble: S = −kᵦ ∑ₘ pₘ ln pₘ.

Order may refer to phase coherence, geometric regularity or another measurable collective property. A candidate phase coherence observable is Q = |∑ᵢ exp(iϕᵢ)|/Nᵣ, with 0 ≤ Q ≤ 1. This is an optional diagnostic, not a governing EOG law.

Shannon conditional entropy, thermodynamic entropy and collective Fisher precision measure different things. Increasing collective precision can coexist with decreasing individual fidelity and increasing conditional entropy. The physical microstate ensemble, coarse-graining and entropy production law must be specified before linking these to thermodynamic order or the second law.

## Φ — Statistical Entropy and Collective Precision (Conditional)

**Statistical entropy and collective geometric precision can increase together.**

Nᵣ ≡ Number of records in the statistical ensemble  
Ω ≡ Number of compatible microscopic configurations  
S ≡ Statistical entropy (J/K)

For Nᵣ independent binary configurations with equal probabilities:

Ω = 2ᴺʳ  
S = kᵦ ln Ω = Nᵣkᵦ ln 2

For the same ensemble, assume one independent common-depth measurement per record, equal sensitivity, and common transcription count n:

Mᵣ = Nᵣ  
Iᵩ = NᵣCₙ²  
σᵩ/σ₀ = 1/(√Nᵣ Cₙ)

At constant n and Cₙ > 0:

Nᵣ ↑ ⇒ S ↑; Iᵩ ↑; σᵩ ↓

Eliminating Nᵣ gives the conditional correspondence:

Iᵩ = Cₙ² S/(kᵦ ln 2)  
σᵩ/σ₀ = √(kᵦ ln 2/S)/Cₙ

Shannon–Boltzmann correspondence: for the equiprobable binary microstate ensemble, H_micro = log₂ Ω = Nᵣ bits; S = kᵦ ln(2) H_micro. This source ensemble entropy is separate from the conditional event-label entropy Uₙ.

### Numerical reference

n = 100; Cₙ ≈ 0.480749.

| Nᵣ | S/kᵦ | Iᵩ | σᵩ/σ₀ |
|---:|---:|---:|---:|
| 10 | 6.93 | 2.3112 | 65.78% |
| 100 | 69.31 | 23.1119 | 20.80% |
| 1,000 | 693.15 | 231.1192 | 6.58% |
| 10,000 | 6,931.47 | 2,311.1920 | 2.08% |

### Scope

The binary ensemble and measurement independence are experimental assumptions. The entropy growth here compares populations of different sizes; entropy per record is constant. This is a coexistence result, rather than a derivation of entropy production in a closed system. Fisher precision measures estimator sensitivity; physical order requires its own observable. The physical EOG microstate ensemble, energy accounting and thermodynamic correspondence are open.

Event certainty describes completion of an individual event; conditional Shannon entropy describes observer uncertainty; statistical entropy describes the ensemble of compatible microstates. These quantities retain separate roles.

Next research target: entropy as a function of relative separation at specified energy, population and boundary conditions. An entropy gradient and its coupling to directional propagation require independent physical justification.

## Inwardness and Outwardness (Inherited Motion Interface)

rᵢⱼ ≡ Relational separation  
vᴿᵢⱼ = drᵢⱼ/dt

vᴿᵢⱼ > 0 ⇒ outward motion  
vᴿᵢⱼ < 0 ⇒ inward motion

ψɢ ≡ Gravitational depth (dimensionless)  
ψɢ = GₙM/(rc²) (stationary spherical source)  
κ² = 1 − 2ψɢ  
sin²θɢ = 2ψɢ (real exterior angle)  
κ = cosθɢ (exterior)

ψɢ ↑ ⇒ κ ↓ on the exterior branch.

Collective geometry → depth → curvature → relative motion (inherited proposed source chain). Native strong-field composition and direction selection remain open.

## Directional Propagation and Horizon Asymmetry (Conditional GR Recovery)

rₛ = 2GₙM/c²  
uᵩ = c√(2ψɢ) = √(2GₙM/r)

Adopted ingoing Painlevé–Gullstrand metric:

ds² = −c²dtᴾᴳ² + (dr + uᵩ dtᴾᴳ)² + r²dΩ²

Radial null branch:

v₊ = c − uᵩ  
v₋ = −c − uᵩ  
(v₊ − v₋)/2 = c  
(v₊ + v₋)/2 = −uᵩ

| Limit | v₊ | v₋ |
|---|---:|---:|
| ψɢ → 0 | c | −c |
| ψɢ = ½ | 0 | −2c |
| ψɢ > ½ | Negative | Negative |

Local light speed is c in either direction. These are coordinate rates; the −2c value does not imply superluminal local propagation. Interior values use the adopted metric, not a real continuation of θɢ or κ. The ingoing causal orientation is adopted, not derived from EOG. B → D outward and D → A inward remain candidate associations.

## Horizon Entropy (Adopted Correspondence)

Aᵩᴴ = 4πrₛ²  
Sᵩ = kᵦ Aᵩᴴ/(4ℓₚ²)

Inherited additive stationary-source approximation:

M = (πℏ/2c)∑ᵢ 1/√(xᵢyᵢ)  
rₛ = πℓₚ²∑ᵢ 1/√(xᵢyᵢ)

One current contribution per distinct active massive carrier; historical transcriptions are not additional mass. Null and binding-energy contributions require a broader source law.

Horizon entropy follows from the adopted area law. Derivation from EOG microstates, connection to fidelity and Hawking radiation: open.

## Φ — Entropy and Directional Preference (Experiment 8)

For free expansion of an ideal gas at constant internal energy and particle count, with V ∝ r³:

S = S₀ + Nkᵦ ln(V/V₀)  
dS/dr = 3Nkᵦ/r > 0

For an illustrative virialized ideal-gas cloud with homologous contraction, constant N and composition, Uɢ = −βGₙM²/r and kinetic temperature ∝ 1/r. Assume quasistatic energy exchange with a reservoir at constant Tᵣ:

E = −βGₙM²/(2r)  
dS꜀ₗₒᵤ𝒹/dr = 3Nkᵦ/(2r)  
dSᵣ/dr = −βGₙM²/(2Tᵣr²)  
dSₜₒₜ/dr = 3Nkᵦ/(2r) − βGₙM²/(2Tᵣr²)

The competing terms can favor opposite directions of entropy increase. A zero derivative marks a stationary point, not necessarily stable equilibrium. The model assumes Newtonian binding and prescribed virial behavior; it does not derive gravity or a motion law from entropy. Shannon uncertainty and thermodynamic entropy require separate physical identification.

## Φ — Fidelity and Directional Uncertainty (Experiment 9)

Candidate effective transcription mapping at a specified separation:

n(r) = n₀ + bψɢ(r), b ≥ 0  
C(r) = exp[−λ(n₀ + bψɢ)]  
U/Hₓ = 1 − C (conditional erasure model; Hₓ > 0)

For a constant spherical source M:

dψɢ/dr = −ψɢ/r  
d(U/Hₓ)/dr = −λbCψɢ/r  
d ln Iᵩ/dr = d ln Mᵣ/dr − 2λ dn/dr

The last equation holds for the inherited independent-measurement precision law with Mᵣ > 0. A stationary precision point requires the two logarithmic contributions to balance. The mapping b is an assumed coupling, not a derived transcription law. Comparing different radii does not establish that actual accumulated transcriptions reverse as a record moves outward.

At ψɢ = 1/2, C = exp[−λ(n₀ + b/2)] > 0 for finite n₀ and b. This is compatible with loss of direct exterior access at the horizon. Fidelity and causal accessibility are independent properties in the research architecture.

## Φ — Exterior Accessibility (Experiment 10; Exploratory)

Cₙ ≡ Individual record fidelity (inherited postulate)  
Tₒᵤₜ ≡ Candidate outward channel factor  
𝒜ₒᵤₜ ≡ Candidate exterior information accessibility

General product hypothesis:

**𝒜ₒᵤₜ = Cₙ Tₒᵤₜ**

Two candidate exterior factors are retained for comparison on 0 ≤ ψɢ ≤ 1/2:

Tκ = κ² = 1 − 2ψɢ (inherited EOG 100 v2 candidate)  
Tᴾᴳ = v₊/c = 1 − √(2ψɢ) (Experiment 10 candidate)

Experiment 10 readout:

**𝒜ₒᵤₜᴾᴳ = Cₙ[1 − √(2ψɢ)]**

| n | ψɢ | Cₙ | Tᴾᴳ | 𝒜ₒᵤₜᴾᴳ |
|---:|---:|---:|---:|---:|
| 0 | 0 | 100.00% | 100.00% | 100.00% |
| 95 | 0 | 49.87% | 100.00% | 49.87% |
| 0 | 0.25 | 100.00% | 29.29% | 29.29% |
| 0 | 0.5 | 100.00% | 0.00% | 0.00% |
| 500 | 0.5 | 2.57% | 0.00% | 0.00% |

Both candidates recover Cₙ in the flat limit and zero outward accessibility at the spherical horizon. These are algebraic boundary checks, not independent validation. The factors differ at intermediate radii. A Painlevé–Gullstrand coordinate velocity is not a physical transmission probability; κ² is also not a universal transmission probability. Exterior escape depends on emission geometry, observer, channel and measurement protocol. For a classical event inside the horizon, direct future-directed transmission to an exterior observer is causally prohibited. This does not establish microscopic information destruction or preservation. No interior extrapolation of the exterior probability candidates is intended.

### Conditional Shannon decomposition

If Cₙ and Tₒᵤₜ describe successive erasure-channel success probabilities (the second conditional on success of the first), then:

I(X;Y)/Hₓ = CₙTₒᵤₜ  
H(X|Y)/Hₓ = 1 − CₙTₒᵤₜ  
H(X|Y)/Hₓ = (1 − Cₙ) + Cₙ(1 − Tₒᵤₜ)

For Tᴾᴳ:

**H(X|Y)/Hₓ = (1 − Cₙ) + Cₙ√(2ψɢ)**

The two contributions represent conditional uncertainty from individual fidelity loss and channel inaccessibility. This equality requires the erasure model and Hₓ > 0; it does not establish that contrast or coordinate speed is an erasure probability. No identification with Boltzmann or horizon entropy is implied.

## Φ — Accessibility as the Central Readout (Conceptual)

The FTU establishes the completed event. Φ describes the collective geometry of completed records. Accessibility describes the extent to which information about those events is available to a specified observer or subsequent event.

| EOG duality | Proposed connection to accessibility |
|---|---|
| Certainty ↔ Uncertainty | Conditional information available to an observer |
| Order ↔ Chaos | Collective reconstruction through accessible record relationships |
| Inwardness ↔ Outwardness | Causal pathways for information transmission |

Φ → gravitational depth → curvature → information accessibility (candidate source chain with adopted gravitational propagation correspondence).

A → Φ → B (inherited reciprocal architecture): completed records contribute to collective geometry; that geometry may influence the information accessible to subsequent events. This is a candidate feedback relationship, not a new FTU operator.

The Eye of God as accessibility is a conceptual interpretation: Φ represents collective record geometry and accessibility is its proposed central information readout. Their mathematical equivalence has not been established. A complete collective history and complete access by an individual observer are separate propositions. Universal access by Φ itself, as opposed to observer-relative access, is an open research question. No theological or omniscience claim is implied by the name.

## Experiment 11 — Geometric Escape and Directional Information

For a static, isotropically emitting source outside a Schwarzschild black hole, let ψɢ = GM/(rc²), with 0 ≤ ψɢ < 1/2. The critical photon impact parameter is b꜀ = 3√3 GM/c². The local critical angle satisfies sin² θ꜀ = 27ψɢ²(1 − 2ψɢ). Outside the photon sphere the captured cone points inward; inside it the escaping cone points outward. Combining the two branches gives the fraction of photons escaping to infinity:

**Pₑₛ꜀ = [1 + (1 − 3ψɢ)√(1 + 6ψɢ)]/2**

dPₑₛ꜀/dψɢ = −27ψɢ/[2√(1 + 6ψɢ)]

Pₑₛ꜀(0) = 1; Pₑₛ꜀(1/3) = 1/2; Pₑₛ꜀(1/2) = 0 (exterior limit).

This standard GR escape fraction replaces the coordinate-rate factor as the preferred spherical isotropic photon-channel reference. Both earlier factors are retained as historical candidates. A static emitter cannot exist on the horizon itself. Pₑₛ꜀ measures escape to infinity integrated over directions, rather than detection by an arbitrary individual observer.

Adopt the conditional erasure-channel model:

**𝒜 = CₙPₑₛ꜀**

U = H(X|Y)/Hₓ = 1 − 𝒜

At fixed n, increasing gravitational depth increases U. This supplies a conditional connection between directional propagation and observer uncertainty, completing the candidate EOG triangle. It assumes fidelity can act as a channel success probability, followed by independent geometric erasure. It makes no claim that all radiation channels or observers follow this probability.

## Experiment 12 — Accessible Collective Precision

For Mᵣ independent equal-sensitivity measurements, with fidelity acting as contrast and escape as parameter-independent erasure:

Iᵩ = MᵣCₙ²

**Iₐ = MᵣCₙ²Pₑₛ꜀**

Mₘᵢₙ = ceil[1/(Cₙ²Pₑₛ꜀)] for positive Cₙ and Pₑₛ꜀.

The normalized Fisher information refers to a common depth-sensitive parameter distinct from the escape probability parameter. The erasure flag is assumed observable; if the parameter being estimated also affects escape, the flag can itself carry information and the likelihood needs revision. Correlated measurements need a joint likelihood.

Numerical reference: αₑₘ = 1/137.036, n = 95, Cₙ = 0.4986801843.

| ψɢ | Pₑₛ꜀ | 𝒜 | U | Mₘᵢₙ |
|---:|---:|---:|---:|---:|
| 0 | 100.00% | 49.87% | 50.13% | 5 |
| 0.10 | 94.27% | 47.01% | 52.99% | 5 |
| 0.20 | 79.66% | 39.73% | 60.27% | 6 |
| 0.30 | 58.37% | 29.11% | 70.89% | 7 |
| 1/3 | 50.00% | 24.93% | 75.07% | 9 |
| 0.40 | 31.56% | 15.74% | 84.26% | 13 |
| 0.49 | 3.35% | 1.67% | 98.33% | 120 |
| 1/2 (limit) | 0 | 0 | 100% | ∞ |

Collective reconstruction can compensate for partial channel loss. At zero escape, any finite number of such direct channels contributes zero exterior Fisher information. This conditional result allows internal geometric precision to coexist with exterior uncertainty; it does not prove global record preservation.

## Experiment 13 — Horizon Entropy and Area Scaling

Benchmark: Sʙʜ = kᵦA/(4ℓₚ²), ℓₚ² = ℏG/c³.

For N independent equiprobable binary records, complete erasure gives H(X|Y) = N ln 2 (nats). Multiplication by kᵦ gives an entropy in thermal units, without establishing thermodynamic equivalence.

A hypothetical planar population N ∝ A yields area scaling. Linear and volumetric populations instead yield r and r³ scaling. The planar population law is an experimental assumption, distinct from planar geometry of individual completed events.

The trial assumption N = A/ℓₚ² yields S = kᵦ ln(2) A/ℓₚ², exceeding the benchmark by 4 ln 2 ≈ 2.772589. One bit per 4 ln(2) ℓₚ² would match by construction. This trial density is rejected as a native derivation; it is an EOG assumption, never an FTU requirement.

## Experiment 14 — Correlated Record Density

For a stationary symmetric binary Markov chain with flip probability p and adjacent correlation ρ = 1 − 2p (0 ≤ ρ ≤ 1):

h(ρ) = −p ln p − (1 − p) ln(1 − p)

H(X₁,…,X_N) = ln 2 + (N − 1)h(ρ), for a chain of N records.

The entropy rate h equals 1/4 nat at ρ ≈ 0.8628018665, p ≈ 0.0685990667. The correlation was inferred from the target and is therefore a fit. A microscopic record-area mapping would also be needed. Measurement covariance from earlier EOG experiments is a separate quantity from this microscopic Markov correlation. No physical density law follows. Retain this as a diagnostic, rather than a foundational assumption.

## Experiment 15 — Angular Temperature and Horizon Thermodynamics

Change of research route: recover the entropy normalization through horizon temperature and the first law, instead of counting microscopic records.

Standard nonextremal horizon reference (gₕ is surface gravity in acceleration units):

Tₕ = ℏgₕ/(2πckᵦ)

For Schwarzschild:

rₕ = 2GM/c²; A = 4πrₕ²; gₕ = c²/(2rₕ)

Tₕ = ℏc/(4πkᵦrₕ) = ℏc³/(8πGkᵦM)

dS = c²dM/Tₕ = (8πGkᵦM/ℏc)dM

S = 4πGkᵦM²/(ℏc) + S₀ = kᵦA/(4ℓₚ²) + S₀

Choose S₀ = 0 for the conventional area-law normalization. The coefficient follows from standard horizon temperature and the first law.

For pure de Sitter (Λ > 0):

R = √(3/Λ); A = 4πR²; |gₕ| = c²/R

Tᴅₛ = ℏc/(2πkᵦR)

Sᴅₛ = kᵦA/(4ℓₚ²) = 3πkᵦ/(Λℓₚ²) (standard GR horizon entropy reference).

The de Sitter entropy is a benchmark here, rather than an independent derivation by varying Λ. Such a derivation requires the appropriate cosmological horizon first law and energy/pressure terms. Black hole and cosmological horizons have contrasting causal accessibility directions for exterior and static-patch observers, respectively, with identical area normalization in Einstein gravity. Λ determines the de Sitter radius, and the quarter coefficient survives when Λ = 0.

## Experiment 16 — EOG Angular Thermal Postulate

Inherited angular assignments:

Θᴾ = 3π/2; Θᴼ = π/2

**Θₕ ≡ Θᴾ + Θᴼ = 2π**

**EOG postulate (angular thermal correspondence):** For a stationary, nonextremal horizon in the adopted gravitational correspondence, the combined participant-observer angular cycle Θₕ supplies the dimensionless thermal normalization.

**Tₕ = ℏ|gₕ|/(ckᵦΘₕ)**

This is a working physical postulate of EOG, rather than an amendment to individual event algebra. The angle sum is exact; identifying it with the Euclidean horizon thermal period is the postulate. No further microscopic explanation is required as an entry condition for testing its consequences.

Substitution gives the conventional Hawking/Gibbons–Hawking temperature. For Schwarzschild, the first law yields:

S − S₀ = kᵦΘₕ A/(8πℓₚ²)

**Sℓₚ²/(kᵦA) = Θₕ/(8π) = 1/4** (S₀ = 0).

| Algebraic contribution to normalization | Coefficient |
|---|---:|
| Θᴾ/(8π) | 3/16 |
| Θᴼ/(8π) | 1/16 |
| Θₕ/(8π) | 1/4 |

The two contributions are an algebraic decomposition only, rather than separate measurable participant and observer entropies. De Sitter temperature gives the correct reference with the same Θₕ and no new fitted constants.

The quarter-area coefficient is recovered conditional on the angular postulate and standard gravitational thermodynamics. This is a macroscopic correspondence, not an independent microscopic state-counting derivation or a new empirical prediction. EOG can adopt the postulate and test consequences without first explaining its deeper physical origin.

## EOG Trifecta — Draft 4 Status

| Connection | Mathematical basis | Status |
|---|---|---|
| Certainty ↔ Uncertainty with Order ↔ Chaos | Conditional Shannon and collective statistical models | Conditional |
| Order ↔ Chaos with Inwardness ↔ Outwardness | Competing entropy gradients | Conditional thermodynamic example |
| Inwardness ↔ Outwardness with Certainty ↔ Uncertainty | Escape cone and erasure channel | Conditional physical correspondence |
| Accessibility ↔ horizon thermodynamics | Angular thermal postulate and first law | Adopted postulate; standard-law recovery |

The candidate triangle is closed at the level of these separate correspondences. A unified microscopic Φ law, equivalence of conditional Shannon entropy and thermodynamic entropy, and observer-independent access are open. The area law supplies a horizon entropy correspondence, rather than a general entropy law for Φ.

Next research: test the angular thermal postulate against independently specified horizon temperatures and first laws (including rotating horizons, with angular momentum work), then investigate observer-relative versus collective accessibility. Seek consequences that discriminate EOG from the adopted GR benchmark. No changes to PMM 4.0 or the FTU algebra.

### Standard reference provenance for Experiments 11–16

- Synge, J. L. (1966), The Escape of Photons from Gravitationally Intense Stars, Monthly Notices of the Royal Astronomical Society 131, 463–466.
- Bekenstein, J. D. (1973), Black Holes and Entropy, Physical Review D 7, 2333–2346.
- Hawking, S. W. (1975), Particle Creation by Black Holes, Communications in Mathematical Physics 43, 199–220.
- Gibbons, G. W. and Hawking, S. W. (1977), Cosmological Event Horizons, Thermodynamics, and Particle Creation, Physical Review D 15, 2738–2751.

## Cosmological Reference Tests (Inherited Candidate Predictions)

### Hubble readout

Hᴬₙ/Hᴰ = √[1 + 2√(αₑₘ(1 − αₑₘ)) Cₙ]

Using Hᴰ = 67.4 km/s/Mpc as the adopted reference:

n = 0 ⇒ Hᴬₙ ≈ 72.91 km/s/Mpc  
n = 67 ⇒ Hᴬₙ ≈ 70.82 km/s/Mpc  
n → ∞ ⇒ Hᴬₙ → 67.4 km/s/Mpc

The equation is monotone in n and has no interior precision peak. Physical transcription mapping and estimator classification remain open.

### Galactic acceleration

The inherited acceleration readout uses a₀ʳᵉᶠ = 2cHᴰ/(3π), multiplied by averaging, interference and angular factors. Its exploratory maximum is n ≈ 143.27 with Cₙ ≈ 0.3502 (reference J = 0.89414).

The independent-pair precision model peaks at n = 135 with Cₙ ≈ 0.3720. Peak proximity is a numerical correspondence, not an independently derived acceleration law. Correlated network models can yield very different peak positions. Preserve the original acceleration and Hubble equations as reference targets.

## EOG Research Program

| Component | Status |
|---|---|
| Trifecta | Conceptual architecture |
| Reciprocal record coupling | Candidate architecture |
| Fidelity | Inherited postulate |
| Shannon coupling | Conditional erasure-channel model |
| Pair interference depth sensitivity | Analytical result under stated phase assumptions |
| Collective precision | Conditional Fisher-information result |
| Balance and stationary-point criterion | Analytical result |
| Pair count | Exact combinatorial identity |
| Population mapping and independent pair growth | Exploratory |
| Network noise model | Explicit sensitivity experiment |
| Galactic acceleration correspondence | Research hypothesis |
| Directional propagation | Conditional GR recovery |
| Statistical entropy and collective precision | Conditional binary-ensemble coexistence result |
| Entropy and directional preference | Conditional thermodynamic example (Experiment 8) |
| Depth-dependent fidelity | Exploratory coupling (Experiment 9) |
| Fidelity × accessibility | Candidate channel model (Experiment 10) |
| Accessibility as central Φ readout | Conceptual hypothesis |
| Observer-independent Φ accessibility | Open |
| Native thermodynamic entropy and Φ direction selection | Open; horizon thermodynamic correspondence adopted in Experiment 16 |
| Geometric escape and accessible precision | Conditional GR and information model (Experiments 11–12) |
| Record density and correlation | Diagnostic trials; no independent coefficient recovery (Experiments 13–14) |
| Angular thermal normalization | EOG postulate; conditional ¼ recovery (Experiments 15–16) |

Next research priority: test the angular thermal postulate beyond the Schwarzschild and pure de Sitter references; subsequently determine whether Φ admits an observer-independent record-access law. The escape cone is the preferred reference for the static isotropic photon channel. Preserve both historical exterior factors for comparison. Redshift is an energy ratio, not automatically an information transmission probability.

Continuing network research: derive a joint likelihood for multi-record interference from record phases and measurement operations. Compute the Fisher information with nuisance phases and correlations included. Compare independent edge measurements against reused record measurements under equal measurement resources. Determine the effective growth law before introducing a collective order or entropy coupling.

Acceptance: preserve existing event algebra, distinguish exact identities from physical postulates, derive independent test conditions and avoid choosing network parameters solely to align existing cosmological peaks.

## Provenance

This standalone EOG research draft consolidates the discussion and experiments of December 7, 2026, with inherited equations from *Phase Manifold Model 4.0, Compact Math, Draft 47*, December 2, 2026, and *PMM 4.1 — Compact Math Change Request: Directional Propagation and Horizon Asymmetry*. Standard Shannon, Fisher, Boltzmann, Schwarzschild and Bekenstein–Hawking relationships are used as mathematical references. EOG is independently documented; the physical inputs inherited from PMM are stated explicitly rather than claimed as independently established.

Editorial note: network correlation values were recomputed using the explicit endpoint-noise model above; earlier illustrative correlation values without a specified covariance law are superseded in this document. No change to the PMM source files is made.

EOG 100 v2 addition: statistical entropy and collective precision, Experiment 7. Prior equations retained. The numerical reference and eliminated-population relation follow from the stated binary-ensemble assumptions.

EOG 100 v3 addition: Experiments 8–10, separation of fidelity and causal accessibility, conditional Shannon decomposition, and accessibility as the proposed central Φ readout. The v2 exterior factor is retained alongside the new coordinate-rate candidate. No PMM or FTU equations changed.

EOG 100 v4 addition: Experiments 11–16, geometric photon escape, collective accessible precision, rejected microscopic-density trials, horizon thermodynamic correspondence, and adoption of the angular thermal postulate. Numerical escape results recomputed. PMM and FTU equations unchanged.
