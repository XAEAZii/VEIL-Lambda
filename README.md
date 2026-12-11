**English** · [Čeština](README.cs.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

# VEIL/λ — Veil Lambda

> Same light. Different perception. One intended observer.

`VISION SCIENCE` · `SPECTRAL COMPUTING` · `ADAPTIVE OPTICS / DISPLAY RESEARCH`

**Status:** Research concept / pre-prototype · **Version:** 0.1 · **License:** Not yet selected

VEIL/λ is a proposed observer-selective display system. It explores whether small, measurable differences in human visual sensitivity can be exploited to render a message visible to a particular person while making it difficult for other people to detect, even when they are looking at the same physical display.

The central idea is to turn observer metamerism from a color-reproduction problem into a controlled visual communication channel. A multispectral display, individualized psychophysical calibration and constrained spectral optimization would attempt to create a perceptual separation between the intended observer and everyone else.

**Important:** This is a falsifiable research hypothesis, not a working privacy product. A person's visual response is neither proven unique nor a cryptographic secret. Spectral encoding alone cannot guarantee that every other person or camera sees nothing. A separate directional/private optical channel is proposed for higher-assurance applications.

## Contents

1. [Scientific foundation](#1-scientific-foundation)
2. [Operating modes and design goals](#2-operating-modes-and-design-goals)
3. [System architecture](#3-system-architecture)
4. [Adaptive observer calibration](#4-adaptive-observer-calibration)
5. [Spectral encoder and mathematical model](#5-spectral-encoder-and-mathematical-model)
6. [Privacy limits and threat model](#6-privacy-limits-and-threat-model)
7. [Hardware and software design](#7-hardware-and-software-design)
8. [Experimental protocol and acceptance criteria](#8-experimental-protocol-and-acceptance-criteria)
9. [Roadmap and open questions](#9-roadmap-and-open-questions)
10. [Safety, ethics and references](#10-safety-ethics-and-references)

## 1. Scientific foundation

Human photopic color vision is dominated by three types of cone photoreceptors (L, M and S). Their spectral response curves overlap. A human eye does not have a single personal wavelength, nor does the visual field itself constitute a spectral identifier. Instead, the useful candidate feature is an observer-dependent mapping from physical light spectra to perceived contrast.

Differences in lens transmission, macular pigment, photopigments, cone response and visual processing can change the matching of colors between observers. Two physically different spectral power distributions (SPDs) may look identical to observer A yet distinguishable to observer B. This is **observer metamerism** [1, 2]. The Asano model provides a physiological population prior for color-normal observers [1]; it does not establish biometric uniqueness. Silent substitution provides a related example of controlling photoreceptor excitations using multiple primaries and individual calibration [3], not a demonstration of person-exclusive images.

VEIL/λ asks whether this effect can be intentionally amplified under realistic brightness, viewing and noise constraints. Conventional color calibration often reduces observer differences; this project attempts to use them selectively.

### Conceptual image

| Observer | Background spectrum | Glyph spectrum | Desired perception |
|---|---|---|---|
| Enrolled target | S₀ | S₁ | Readable glyph |
| Known bystander | S₀ | S₁ | Uniform field |
| Unknown bystander | S₀ | S₁ | Uncertain; measure risk |
| Camera | S₀ | S₁ | Potentially recoverable pattern |

In shared-spectrum mode, the physical spectra in each row are the same. Only their perceptual interpretation differs. No measured outcomes are implied by this table.

## 2. Operating modes and design goals

| Mode | Mechanism | Intended use | Assurance |
|---|---|---|---|
| A — Spectral Lab | Shared multispectral light, calibrated observer models | Demonstrate observer-selective patterns | Research only |
| B — Adaptive Veil | Mode A plus drift tracking, uncertainty estimates and risk gate | Controlled, low-stakes demonstrations | Conditional, measured |
| C — Private Optics | Authenticated user plus tracked viewing zone or enclosed near-eye optics; optional spectral layer | Higher-assurance private rendering | Requires independent validation of physical isolation |

The first milestone is not universal uniqueness. It is reproducible separation between two real, color-normal observers, followed by held-out groups and a realistic estimate of leakage. Mode C is a separate architecture: a demonstration using private optics must never be reported as proof of the naked-eye spectral hypothesis.

Non-goals: mind reading, medical diagnosis, universal invisibility, covert biometric surveillance, guaranteed privacy from cameras or replacement of authenticated encryption.

## 3. System architecture

```mermaid
flowchart TD
    U[Enrolled observer] --> C[Adaptive calibration]
    E[Ambient light and gaze sensors] --> C
    C --> P[Observer model and uncertainty]
    D[Measured primary spectra and device state] --> O[Spectral optimizer]
    P --> O
    B[Population models and known bystanders] --> O
    M[Message or glyph mask] --> O
    O --> R[Robust leakage and readability estimator]
    R --> G{Risk and safety gate}
    A[Authentication and optical isolation state] --> G
    G -->|Pass for selected mode| X[Multispectral renderer]
    G -->|Fail or uncertain| N[Public neutral field]
    X --> V[Display / optional private optical path]
    V --> U
    V -. shared mode .-> Y[Other observers / cameras]
    U -->|Validation responses| C
    X -->|Measured output and drift| D
```

The gate controls access to the actual frame buffer; it must not merely draw a cover over a secret image. A hardware watchdog independently blanks the optical output if the controller, telemetry or safe operating limits fail. Public fallback frames contain no payload. High-assurance mode also requires identity and optical isolation checks, independent of the spectral score.

### Optical concept (illustration, not test data)

```mermaid
flowchart LR
    S[Same physical image: S0 and S1] --> T[Target visual response]
    S --> B[Bystander visual response]
    S --> C[Camera response]
    T --> T1[Desired: visible glyph]
    B --> B1[Desired: no detectable glyph]
    C --> C1[Possible: recoverable spectral difference]
```

## 4. Adaptive observer calibration

An enrollment session should automate stimulus selection, fitting and validation, but cannot infer subjective color perception from an ordinary eye camera alone. A participant supplies brief perceptual judgments. Eye tracking monitors fixation, pupil state and viewing geometry; it is not a direct color-perception sensor.

**Factory/device calibration:** Measure each primary's SPD at several drive levels using a calibrated spectroradiometer. Build linearization tables; characterize spectral drift, thermal behavior, channel crosstalk, spatial uniformity, angle dependence, timing and quantization. Establish a safe operating envelope before any human testing.

**User enrollment:** Start from a physiological population prior; adapt the observer to a controlled neutral field. Present randomized color-match and two-alternative forced-choice (2AFC) trials, including easy positive and blank controls. Ask which interval or location contains a pattern. Fit a low-dimensional personalized response model, contrast thresholds and their uncertainty. Test the fit on withheld spectral pairs. Measure each eye separately when useful, then validate binocular performance. A model fitted to one field size or luminance must not silently generalize to all conditions.

**Session recalibration:** On activation, present a short non-sensitive verification sequence. Update the posterior profile only with reliable responses. Track ambient lighting, viewing distance, head pose, gaze and hardware temperature. If conditions change beyond validated bounds, pause protected rendering and request a new check. Longer-term changes (aging, corrective lenses, adaptation, ocular changes) trigger re-enrollment as needed. Non-response is not evidence that a person sees nothing.

Suggested observer profile fields: pseudonymous ID, device-calibration version, effective response matrix, parameter covariance, context-dependent thresholds, valid condition ranges, session date, test-retest reliability, consent and expiry. Store locally where possible, encrypt at rest, and allow deletion. Never treat this profile as an authentication secret.

```mermaid
stateDiagram-v2
    [*] --> Neutral
    Neutral --> Calibrating: Start consented session
    Calibrating --> Validating: Fit observer model
    Validating --> Ready: Held-out checks pass
    Validating --> Neutral: Fit unreliable
    Ready --> Rendering: Mode-specific gate passes
    Rendering --> Recheck: Drift or changed conditions
    Recheck --> Ready: Validation passes
    Recheck --> Neutral: Failure or uncertainty
    Rendering --> Neutral: Fault / timeout / stop
    Ready --> Neutral: Session expires
    Neutral --> [*]
```

## 5. Spectral encoder and mathematical model

### Forward model

Let `K` independently controlled primaries have measured spectra `p_k(λ)` and let `x ∈ [0,1]^K` be their linearized drives. In an additive, calibrated system:

```text
S(λ; x) = Σ[k=1..K] x_k p_k(λ)
A_i[j,k] = ∫ q_i,j(λ) p_k(λ) dλ
r_i(x) = A_i x + r_ambient,i
```

`q_i,j` denotes the effective spectral sensitivity of observer `i` for receptor channel `j` (initially L, M, S). `A_i` is a `3 × K` matrix in the simplified photopic model. The real system also needs adaptation, spatial and temporal processing, viewing geometry and hardware nonlinearities. The ambient term cancels in a local difference only when both regions receive the same ambient contribution; it can still change contrast thresholds.

Choose a neutral background drive `x0` and a glyph drive `x1 = x0 + d`. Their receptor-response difference is `A_i d`. An approximate detectability score is:

```text
D_i(d, c) = || W_i(c) A_i d ||₂
```

`c` is the viewing context and `W_i` is fitted to perceptual contrast and noise data; it is not a universal color metric. This score becomes useful only after validation against human detection trials. Luminance differences, edge artifacts, rods, temporal effects and other cues may invalidate a simple LMS prediction.

### Null-space intuition

For a single bystander B, an exact receptor match in the linear model requires `A_B d = 0`. If `K > rank(A_B)`, the null space is nonempty. One can search there for a perturbation with `A_T d ≠ 0` for target T, provided the target has a different effective response and the hardware permits it.

For multiple bystanders, stack their matrices into `A_stack`. Its null-space dimension is `K - rank(A_stack)`. The rank may grow until no nonzero exact shared metamer remains. Additional channels help only when their spectra supply useful independent degrees of freedom; increasing channel count is not a guarantee of success.

### Robust objective

Fit an ensemble of known and synthetic bystander models with uncertainty sets. Search for a perturbation that maximizes the target's worst-case detectability while limiting the bystanders' worst-case detectability within a defined envelope:

```text
maximize_d     min_{a in U_T, c in C} D_T(d, c; a)
subject to     max_{a in U_i, c in C} D_i(d, c; a) <= tau_leak  for each i
               0 <= x0 + d <= 1
               safe_output(x0, x0 + d, c) = true
               artifact_and_brightness_limits(d, c) = true
```

`U_T` and `U_i` contain plausible model parameters; `C` is the validated context set. `tau_leak` is a pre-specified, experimentally fitted threshold, not a promise of zero detection. A target-readability threshold must also be met. An infeasible result returns the neutral field. Start with null-space/SVD diagnostics, then bounded linear or convex subproblems for candidate directions; a general norm-maximization/minimax problem is not automatically convex. Validate every quantized candidate on the actual device. A population quantile is useful for exploration, but must not be confused with a worst-case bound or a guarantee for unseen humans.

### Rendering

For a simple glyph mask `m(u,v) ∈ [0,1]`, use `x(u,v) = x0 + m(u,v)d`. Recheck intermediate intensities, antialiasing, channel alignment, transitions, edges and quantization. Begin with static two-region patterns; add text only after spectral matches are reproducible. Multiple simultaneous personalized messages introduce joint constraints and may be infeasible.

## 6. Privacy limits and threat model

**Fundamental limitation.** Suppose a second observer has the same effective spectral response and detection threshold as the target under the same viewing context. Any shared stimulus readable by the target is also readable by that observer in this model. More generally, if their responses are arbitrarily close and the target has a nonzero readability margin, continuity implies that nearby observers may detect the pattern too. No finite population database, number of primaries or adaptive calibration can establish world-wide uniqueness. Personalization can increase separation in some cases; it cannot manufacture identity-specific information from identical responses.

| Threat / failure | Mitigation | Residual risk |
|---|---|---|
| Similar or unmodeled observer | Diverse held-out cohort, uncertainty margins, reject ambiguous solutions | Spectral-only leakage remains |
| Change in adaptation, angle or gaze | Short checks, context monitoring, automatic blanking | Unmeasured perception changes |
| Camera, RAW processing, multispectral sensor | Instrumented adversarial tests; physical shielding for private mode | Recoverable physical signal in shared mode |
| Reflections, side viewing, tracking loss | Enclosure or validated viewing zone, measure scatter and crosstalk, fail closed | Co-located optics, reflections and tracking latency |
| Spoofed identity or stolen profile | Separate authenticated session, liveness where justified, encrypted local profile | Authenticator or device compromise |
| Repeated observations, frame capture | Test accumulated leakage, restrict sensitive mode, protect digital pipeline | Small contrasts may become detectable over time |

A classifier that identifies enrolled users is not evidence that an encoded image is invisible to everyone else. Similarly, eye tracking can steer a beam or gate output, but does not measure an unobserved bystander's perceptual threshold. In Mode C, use a protected display path (e.g., enclosed near-eye optics) or independently tested angular isolation, authentication, and a fail-closed gate. A nearby lens in the authorized optical path remains a residual threat. Use conventional encryption and access control for data at rest and in transit. Do not send sensitive plaintext into shared-spectrum mode.

### Fail-closed policy (conceptual pseudocode)

```python
def render(request, state):
    if not state.hardware_safe or not state.device_calibration_valid:
        return blank_output()
    if not state.profile_fresh or not state.context_in_validated_range:
        return neutral_frame()
    if not state.candidate_validated or not state.risk_gate_passed:
        return neutral_frame()
    if request.sensitive:
        if request.mode != "PRIVATE_OPTICS":
            return neutral_frame()
        if not (state.authenticated and state.optical_isolation_valid):
            return neutral_frame()
    return validated_frame(request)
```

This policy is not implemented. Isolation validation and thresholds must be engineered and measured; they cannot be inferred merely from a model score.

## 7. Hardware and software design

| Component | Proposed starting point | Purpose |
|---|---|---|
| Spectral engine | Bench with 6–12 candidate visible LED channels; select after spectral rank and power analysis | Independent spectral degrees of freedom |
| Optical bench | Diffused, baffled, matched two-region aperture or registered projection | Eliminate unintended spatial cues |
| Spectroradiometer | Calibrated instrument with suitable spectral resolution and geometry | Measure SPDs and drift |
| Drivers | Stable current control, sufficient effective bit depth (evaluate 12–16-bit targets), synchronized output | Repeatable and finely controlled stimuli |
| Context sensors | Ambient light, temperature, optional eye tracker | Detect conditions outside calibration |
| Controller | Host computer plus independent output interlock | Optimization, logging, fail-safe blanking |
| Private optics (later) | Enclosed viewer or characterized directional display | Separate physical privacy layer |

The number of primaries and bit depth are initial engineering proposals, not validated requirements. An ordinary RGB display may illustrate metamerism-related ideas but generally lacks independent spectral control for the proposed null-space search. A screenshot cannot preserve the multispectral stimulus. Start with low-radiance, static visible-light stimuli; no laser, UV, high-intensity flash or rapid flicker is needed for the initial experiment.

Suggested stack: Python, NumPy/SciPy for matrix modeling and optimization; CVXPY only for formulations shown to be convex; psychophysics software such as PsychoPy; a hardware abstraction for LED control; structured experiment logs with versioned stimulus spectra and uncertainty. Consider Rust or C++ for a later real-time controller. These are implementation options, not dependencies of an existing codebase.

```text
veil-lambda/                 # proposed future repository
├── README.md
├── README.cs.md
├── README.ja.md
├── README.zh-CN.md
├── models/                 # observer priors and response fitting
├── calibration/            # device and psychophysical procedures
├── optimizer/              # spectral search and uncertainty
├── renderer/               # glyph masks and drive quantization
├── safety/                 # mode gate and hardware interlocks
├── experiments/            # preregistered protocols and analysis
├── hardware/               # measured spectral data and designs
└── tests/                  # simulations, unit tests and leakage tests
```

Only the four README files are supplied at this concept stage.

## 8. Experimental protocol and acceptance criteria

### Phase 0 — Simulation and device qualification

Use measured or explicitly synthetic primary spectra and a published observer prior [1]. Sweep channel count, spectral placement, power limits and observer similarity. Report feasibility rates, worst observed leakage, singular values and sensitivity to uncertainty. Split simulated observer sets into optimization and held-out evaluation sets. Never label simulated results as human evidence. Validate output stability and safety before exposure.

### Phase 1 — Two-observer proof of concept

With consent and appropriate ethics review, enroll two observers and separately fit their models. Find a spectral pair matched for one and predicted distinguishable for the other. Randomize identical, clearly visible and candidate trials; use a fixed viewing geometry and controlled adaptation. Swap the target and bystander roles. Test on independent trials and another session. Evaluate detection before attempting readable text. Record measured spectra and confidence intervals, including failures.

### Phase 2 — Cross-observer study

Recruit an exploratory cohort (e.g., 20–30 consenting adults). Include diverse age ranges and, in later studies, different color-vision phenotypes and optical corrections. Keep identity-disjoint training and held-out observers. For each enrolled target, generate candidates without using held-out profiles, then test target and non-target detection and decoding. Use randomized blinded 2AFC detection trials (chance = 50%), separate forced-choice glyph identification, and open transcription for readable messages. Include blank/positive controls and repeated sessions. Measure display artifacts, off-axis viewing, changed illumination, and camera recovery. Analyze clustering by person and session rather than treating every trial as an independent human.

| Metric | Proposed research gate (not achieved) |
|---|---|
| Target glyph identification | ≥ 95% on a prespecified task, with uncertainty reported |
| Bystander detection | Upper one-sided confidence bound ≤ 55% on 2AFC, for defined tested population/conditions; inspect individual outliers |
| Bystander decoding | Predefine chance rate and leakage event; report participant-level upper confidence bound |
| Repeatability | Repeat across days and validated context range; no uncontrolled drift |
| Gate behavior | Blank within a measured, specified latency on loss of required validity or safety |
| Camera / optical leakage | Report recovery and crosstalk measurements; no claim of secrecy in shared mode |

These are example targets to refine through power analysis and preregistration. A non-significant difference from chance does not establish invisibility; use an equivalence or one-sided non-inferiority-style test against a meaningful leakage margin. Report the detection task separately from semantic decoding: seeing a faint edge is different from reading a message. Report failure-to-enroll and no-feasible-solution rates as well as successful cases, so the system cannot hide low coverage through selective reporting.

**How much evidence is enough?** If zero independently sampled bystanders meet a predefined leakage criterion in a representative validation study, the exact one-sided 95% binomial upper bound is `1 - 0.05^(1/n)`, approximately `3/n`. With 30 independent people it is about 9.5%; with 299 it is just below 1%; with 2,995 it is just below 0.1%. Repeated trials improve per-person estimation, not the number of independent people. These bounds depend on sampling and reliable event classification; they do not prove universal invisibility, and a new target or viewing condition may have a different risk.

### Phase 3 — Independent validation and private-optics prototype

Expand to a representative cohort, challenge near-matching observers, test deliberate repeated viewing and instrumented capture. Independently validate the physical privacy path, tracking failure response, reflections and digital access control. Publish negative results and a clearly scoped operating envelope. If the spectral-only hypothesis fails, that is a valid result; private optics remains a distinct fallback, not evidence for the original hypothesis.

## 9. Roadmap and open questions

- [ ] **M0 / Numerical sandbox:** measured primaries, observer model ensemble, SVD/rank analysis and leakage simulations.
- [ ] **M1 / Bench:** independently driven visible channels, calibrated two-region output, safety review.
- [ ] **M2 / Pairwise experiment:** demonstrate repeatable, blinded target/bystander perceptual separation or document failure.
- [ ] **M3 / Adaptive calibration:** estimate uncertainty, cross-session drift, automatic rechecks and neutral fallback.
- [ ] **M4 / Held-out cohort:** characterize coverage, leakage, rare similar observers and device artifacts.
- [ ] **M5 / Private optics:** authenticate, measure isolation and crosstalk, validate fault response.
- [ ] **M6 / Reproducible release:** publish consent-compatible data, measured spectra, protocols and analysis; select license.

Open questions: How large is the usable spectral separation among healthy observers? How often does the optimizer reject all solutions? Which primaries maximize robust separation without reducing readability? Can calibrated response models predict held-out behavior? How stable are signatures across sessions and eyes? How much does joint spectral/spatial encoding actually help? Can camera leakage be reduced by physical isolation without making unacceptable security claims?

Potential applications, conditional on results: perception research, interactive art, personalized visual cues and low-stakes shared-display demonstrations. Sensitive workplace or medical information requires a separately validated privacy architecture; spectral selectivity alone is not sufficient.

## 10. Safety, ethics and references

Human testing requires informed consent, appropriate ethics review, withdrawal options, safe luminance and exposure limits, accessibility accommodations and careful handling of physiological data. Start with static stimuli and avoid rapid flicker. Obtain a qualified photobiological safety assessment and identify applicable standards (e.g., IEC 62471 family [5]); this README is not a safety certification or medical device specification. Do not infer identity, health or color-vision status without consent. Never test covertly on unaware bystanders.

### References and related work

1. Asano, Y., Fairchild, M. D., & Blondé, L. (2016). [Individual Colorimetric Observer Model](https://doi.org/10.1371/journal.pone.0145671). *PLOS ONE*. Physiological model and simulated observer populations.
2. [Mapping Quantitative Observer Metamerism of Displays](https://doi.org/10.3390/jimaging9100227) (2023). *Journal of Imaging*. Display-dependent variation in observer metamerism.
3. [Protocol for isolation of melanopsin and rhodopsin in the human eye using silent substitution](https://pmc.ncbi.nlm.nih.gov/articles/PMC10011832/) (2023). Multichannel spectral calibration and validation methods.
4. Rochester Institute of Technology (2015). [Reducing Observer Metamerism in Wide-gamut Multiprimary Displays](https://www.rit.edu/spotlights/reducing-observer-metamerism-wide-gamut-multiprimary-displays). Multiprimary display research.
5. IEC (2023). [IEC 62471-7:2023](https://webstore.iec.ch/en/publication/68810). Photobiological safety for primarily visible light sources and luminaires; determine applicability to the specific apparatus.
6. [US20220327982A1 — Metameric stabilization via custom viewer color matching function](https://patents.google.com/patent/US20220327982A1/en) (2022). Related individualized display calibration patent publication; not proof of selective privacy or an assessment of patentability.

This is a research specification, not a systematic literature review or patent clearance. The name VEIL/λ is a working title; trademark and domain availability have not been checked. No prototype, measurements, security certification or license are claimed.

---

**VEIL/λ** · Make perception a parameter, not a promise.

**English** · [Čeština](README.cs.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)
