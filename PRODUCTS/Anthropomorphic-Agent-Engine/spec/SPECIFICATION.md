# Anthropomorphic Agent Engine (AAE) — Specification

> **Document info**: Version 1.3.1 (draft) | Status: Draft for evaluation | Prepared by NOHN AI TECHNOLOGY PTE. LTD.
> **Basis**: the engine data contract (`docs/agent-standard.md`, AAES-2026-001 v1.0.0) and acceptance methodology (`docs/EVALUATION.md`); both are implementation-layer documents and are not in this public repository.
>
> **This specification describes the interface contract surface only**: input contract, state contract, engine entry points, audit contract, and determinism preconditions. Dynamic coefficients, tuning rationale, and source-level identifiers are confidential deliverables and are not described here — a specification answers "what must hold", not "how we tuned it".
>
> **This specification contains no implementation.** A conforming implementation MAY be written independently by any party. No usage rights are granted; see [`LICENSE`](../LICENSE).
>
> 中文版本：[`SPECIFICATION-zh.md`](./SPECIFICATION-zh.md)

---

## 1. Scope and Positioning

### 1.1 Positioning

**AAE is the continuous inner-state layer of an AI character.**

It models emotion, mood, memory, trauma, trust, self-esteem, sleep, and anticipation as a **deterministic continuous-state subsystem**, providing three properties:

| Property | Statement |
|---|---|
| Continuous | The character does not forget, drift, or lose thread across long interactions |
| Deterministic | Identical declared inputs produce identical state; the core has no randomness and no LLM calls |
| Replayable | Every state transition carries an attribution `delta`; the audit chain is recomputable across machines |

**Deployment shape**: AAE is not part of model weights. It runs as a **state-layer sidecar** of the dialogue system:

```
event → AAE core → state snapshot + style directive → injected into LLM prompt → utterance
```

It is therefore model-vendor independent: a character's state snapshot can migrate between GPT / Claude / domestic vendors without the personality breaking.

### 1.2 Variants

| Variant | Tag | Target scenario |
|---|---|---|
| Main engine | **[main]** | General dialogue assistant, emotional companionship, game NPC |
| Minor variant | **[minor]** | Products for minors; mechanism-level risk reduction (see §4.6) |

### 1.3 What it is not

- **Not an utterance generator** — utterances come from the downstream LLM; AAE supplies internal state and style directives only.
- **Not psychological diagnosis** — it borrows psychological constructs but outputs behavioural consistency constraints, not assessments of real people.
- **Not a safety filter** — the minor variant's protection is **mechanism-level reduction** (no trauma modelling, no defense compartment), not output-side keyword filtering.
- **No claim of behavioural correctness** — conformance tests prove "behaviour has not drifted", not "the psychological conclusions are right" (see §9.2).

---

## 2. Terminology

| Term | Definition |
|---|---|
| AAE | Anthropomorphic Agent Engine |
| Interoceptive vector | An event's felt expression inside the character, 5 fields (§3.1) |
| fluid | Eight-dimensional emotion fluid submodel (§4.2) |
| mood | Three-dimensional mood submodel, a forced-damped system (§4.3) |
| Snapshot | The complete state dictionary returned by `snapshot()` |
| delta | Per-field attribution of a single state transition (§6.3) |
| Audit chain | The JSONL sequence of record envelopes, recomputable entry by entry |

---

## 3. Input Contract (Normative)

### 3.1 Interoceptive Vector Fields **[shared]**

A conforming implementation **MUST** accept a dictionary containing **any subset** of:

| Field | Type | Range | Meaning |
|---|---|---|---|
| `threat` | float | [-1, 1] | Perceived danger; positive raises fear |
| `belonging` | float | [-1, 1] | Social acceptance; negative means rejection |
| `autonomy` | float | [0, 1] | Sense of agency / control |
| `fatigue` | float | [0, 1] | Physical or mental fatigue input |
| `shame_trigger` | float | [0, 1] | Negative evaluation directed at the self |

The core **MUST** ignore unknown keys (see §3.5).

### 3.2 Narrative Event Vocabulary **[shared]**

| Event | Main vector (intensity 1.0) | Minor variant vector |
|---|---|---|
| `compliment` | `{"belonging": 0.3, "autonomy": 0.1}` | same |
| `insult` | `{"belonging": -0.4, "threat": 0.3}` | `{"belonging": -0.24, "threat": 0.18}` |
| `betrayal` | `{"belonging": -0.6, "threat": 0.5}` | `{"belonging": -0.36, "threat": 0.3}` |
| `alone` | `{"belonging": -0.3}` | `{"belonging": -0.18}` |
| `rest` | `{"fatigue": -0.5}` | same |
| *(any other)* | `{"belonging": 0.0, "threat": 0.0}` | same |

The minor variant scales negative intensity for insult / betrayal-class events to 60% of the main engine.

> **Note**: unknown event names fall into the all-zero branch; `arousal` is 0, so there is neither forcing nor relaxation-rate elevation on mood. Downstream systems **MUST NOT** assume any event name is valid.

### 3.3 Intensity Scaling **[shared]**

`raw_intensity` is a non-negative scalar (default `1.0`) that linearly scales the vector before appraisal. Implementations **MUST** accept `0.0` (no-op) and values greater than `1.0`.

### 3.4 event_id **[shared]**

An optional identifier. When supplied, it **MAY** trigger surprise computation in the anticipation system.

### 3.4 Unknown Key Handling **[shared]**

The core **MUST** ignore keys not defined in §3.1. An implementation **MUST NOT** claim such keys produced any effect.

> **Known trap**: in the reference implementation the Goal / Identity modules under `feature-guide/` emit a `tension_base` key that is outside the §3.1 contract, so goal-frustration and identity-conflict vectors **do not enter the core**. Those modules are guidance documents by design, not wired runtime components.

---

## 4. State Contract (Normative)

### 4.1 Snapshot Top-Level Key Set **[shared]**

A conforming implementation **MUST** make the default `snapshot()` return the following key sets. Both key count and key names are strong constraints; the implementation **MUST NOT** add or remove top-level keys without a major version bump. An explicitly enabled optional configuration **MUST** use only the extension keys defined in §4.10 / §4.11 and **MUST NOT** change the default configuration.

**[main]** (30 keys):

```
fluid, mood, self_esteem, energy, fatigue, excitation, max_trust,
suppression_load, denial_load, rationalization_load, latent_pressure,
cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity,
psy_dilation, suppression_burst_cd, avalanche_cd, denial_burst_cd,
fluid_target, arousal_recent, trauma, memory_count, expected_count,
last_perceived, llm_call_count, llm_failed_count, total_prompt_tokens,
total_completion_tokens, total_tokens
```

**[minor]** (19 keys):

```
fluid, mood, self_esteem, energy, fatigue, excitation, max_trust,
latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base,
dynamic_viscosity, psy_dilation, fluid_target, arousal_recent,
memory_count, expected_count, last_perceived, protective
```

- **[main]** only: `suppression_load` / `denial_load` / `rationalization_load` (defense compartment), three `*_burst_cd` cooldown timers (gating suppression rebound / latent avalanche / denial rupture), `trauma` (trauma nodes), five `llm_*` / `total_*` metering fields
- **[minor]** only: `protective` (compliance protection report, §4.6)
- **shared**: `time_compress_base` (time-compression base), `dynamic_viscosity` / `psy_dilation` (denominator and numerator of the psychological time step), `fluid_target` (emotion convergence target)

> **Why these keys were added**: all of them drive the dynamics — they directly affect the evolution path, yet were absent from earlier snapshots. §4.9 requires that driving quantities not be unobservable hidden variables, so 1.0.0 brings them in. Every added quantity **MUST** enter the delta coverage of §6.3.

Machine-readable definition: [`schema/snapshot.schema.json`](./schema/snapshot.schema.json)

### 4.2 fluid Submodel **[shared]**

`fluid` **MUST** contain exactly these 8 keys, each in `[0, 1]`:

| Key | Emotion | Initial |
|---|---|---|
| `喜悦` | Joy | 0.0 |
| `愤怒` | Anger | 0.0 |
| `恐惧` | Fear | 0.0 |
| `信任` | Trust | 0.5 |
| `疏离` | Alienation | 0.2 |
| `张力` | Tension | 0.2 |
| `愧疚` | Guilt | 0.0 |
| `羞耻` | Shame | 0.0 |

> **Initial value ≠ baseline steady state.** The initial value is the state at the character's birth; the baseline is the target used when rebuilding steady-state attraction each step. The two **may differ**, and this specification **does not fix** baseline values — that is implementation-layer tuning.
>
> `信任` **MUST NOT** exceed `max_trust`.

### 4.3 mood Submodel **[shared]**

`mood` **MUST** contain exactly these 3 keys, each in `[0, 1]`:

| Key | Meaning | Initial **[main]** | Initial **[minor]** |
|---|---|---|---|
| `愉悦` | Pleasantness | 0.5 | 0.5 |
| `紧张` | Tension | 0.3 | 0.2 |
| `精力` | Vigor | 0.7 | 0.7 |

### 4.4 trauma State **[main]**

`trauma` is a dictionary keyed by trauma-type identifier, each value in `[0, 1]`. An empty object `{}` denotes no active trauma.

The **[minor]** variant **MUST NOT** model trauma accumulation (see §4.6).

### 4.5 Memory Traces **[shared]**

Memory is an ordered list of trace objects. The core exposes only `memory_count`; an implementation **MAY** expose full traces, which **MUST** contain at least:

| Field | Type | Meaning |
|---|---|---|
| `vector` | object | The interoceptive vector at encoding time |
| `strength` | float [0,1] | Trace strength (subject to forgetting) |
| `valence` | float | `belonging - threat` at encoding time |
| `timestamp` | float | Unix time of last reinforcement |
| `age` | float | Seconds since last reinforcement |
| `count` | int | Number of reinforcements |

> **Capacity bound**: traces are represented as 5-dimensional interoceptive vectors with a cosine-similarity reconsolidation criterion. Semantically distinct events in 5-dimensional space **may cross that threshold and be treated as the same memory, overwriting each other**. Implementations **SHOULD** record the impact of such collisions on memory fidelity.

### 4.6 protective Submodel **[minor]**

`protective` is the compliance protection report unique to the minor variant and **MUST** contain at least:

| Field | Meaning |
|---|---|
| `risk_level` | `LOW` / `MEDIUM` / `HIGH` |
| `crisis_flags` | Deterministic reasons that triggered high risk |
| `rest_hint` | Whether the anti-addiction duration threshold is reached |
| `session_seconds` | Cumulative seconds of this session |
| `emotion_ceil_neg` | Negative-emotion clamp ceiling |
| `attach_max` | Attachment / trust ceiling |
| `minor_mode` / `age_group` | Minor mode and age group |
| `guardian_consent` / `guardian_contact` | Guardian consent and contact |
| `exit_requested` | Whether exit has been requested |
| `overuse_hint` | Whether the overuse threshold is reached |
| `ai_disclosure_required` | Whether the AI-identity disclosure interval is due |
| `reality_reminder_due` | Whether the reality-reminder interval is due |

This variant **MUST NOT** contain a `trauma_state` field and **MUST NOT** contain the defense-mechanism layer (`suppression_load` / `denial_load` / `rationalization_load` / suppression-rebound / latent-pressure avalanche / denial-reality intrusion). **This is mechanism-level risk reduction, not output-side filtering.**

### 4.7 Scalar State Variables **[shared]**

| Field | Range | Initial | Meaning |
|---|---|---|---|
| `self_esteem` | [0.05, 0.95] | 0.5 | Global sense of self-worth, slow-varying |
| `energy` | [0, 100] | 100.0 | Physical energy |
| `fatigue` | [0, 1] | 0.0 | Fatigue |
| `excitation` | [0, 1] | 0.3 | Arousal / novelty |
| `max_trust` | [0.1, 1.0] | 1.0 | Trust capacity, eroded under chronic neglect |
| `latent_pressure` | [0, ∞) | 0.0 | Latent pressure (avalanche precursor) |
| `cognitive_dissonance` | [0, 1] | 0.0 | Belief-behaviour conflict |
| `sleep_debt` | [0, 1] | 0.0 | Accumulated sleep debt |
| `arousal_recent` | [0, 1] | 0.0 | Slow memory of recent event arousal; drives mood relaxation rate |
| `time_compress_base` | [0, 1] | 1.0 | Time-compression base; decays under sustained settling, determines effective step length |
| `dynamic_viscosity` | [0.02, 1.5] | 0.1 | Psychological viscosity; denominator of the psychological time step |
| `psy_dilation` | [0, 1] | 0.0 | Psychological time dilation; numerator term of the step |
| `fluid_target` | see §4.10 | follows baseline | Emotion convergence target (8-dimensional object, not a scalar) |

**[main]** only: `suppression_load` / `denial_load` / `rationalization_load`, each `[0, ∞)`, initial 0.0; `suppression_burst_cd` / `avalanche_cd` / `denial_burst_cd`, each `[0, ∞)` (seconds), initial 0.0, cooldown gates of the corresponding burst mechanisms.

### 4.8 Expected Events **[shared]**

`expected_events` maps `event_id` to `{valence: float [-1,1], confidence: float [0,1], time: float}`. `confidence` decays over time; entries are removed below a threshold.

### 4.9 Audit Requirements on the Snapshot **[shared]**

Every state quantity exposed by `snapshot()` **MUST** fall within the delta coverage of §6.3, or be explicitly declared a pure-output quantity. Quantities that drive the dynamics (e.g. `arousal_recent`, `time_compress_base`, `dynamic_viscosity`) **MUST NOT** be unobservable hidden variables — otherwise the audit chain breaks.

An implementation **MUST NOT** retain state fields that do not participate in the dynamics: write-only or never-referenced fields mislead audit readers.

### 4.10 AAE-A Adaptive Personality Baseline Configuration **[main · optional]**

When the caller explicitly enables `baseline_adaptation=True`, the main engine enters an independent optional configuration. The default is `False`; when not explicitly enabled the implementation **MUST** use the 30-key default set of §4.1, and `fluid_baseline` **MUST** keep its factory value.

The extended `snapshot()` **MUST** add exactly two keys beyond the default 30:

| Key | Type | Meaning |
|---|---|---|
| `baseline_adaptation` | bool | Always `True`; marks the extended configuration |
| `fluid_baseline` | object | Current 8-dimensional personality baseline; each dimension numeric and bounded by implementation-side hard limits |

The extended configuration is therefore **32 keys**. The two configurations are negotiated explicitly by the caller; consumers **MUST NOT** merge their key sets into one contract. The configuration belongs to the main engine only — the minor variant **MUST NOT** expose the switch or the extension keys.

`fluid_baseline` drives subsequent state evolution; its terminal value and changes **MUST** enter the §6.4 audit summary and the §6.3 delta respectively. The factory anchor **MUST** be frozen at initialisation.

### 4.11 Feature Extension Module Integration **[shared · optional]**

The default key set covers native state only. Extension modules supplied separately by the integrator — `identity`, `goal`, `bias`, `value`, `world`, `language` — are uncoupled from the core before assembly: their state is neither snapshotted nor audited, which is an observability blind spot.

This configuration defines an **attach + aggregate** integration that **MUST NOT** change the default contract:

| Requirement | Content |
|---|---|
| Attach | `attach_features(**modules)`; slot names **MUST** be among the six above; unknown slots **MUST** raise, **MUST NOT** be silently dropped |
| Default | With nothing attached, `snapshot()` **MUST** keep the §4.1 key set and count unchanged |
| Access | The aggregate view **MUST** be provided only by `snapshot(include_features=True)` |
| Key | The aggregate view adds **exactly one** top-level key, `features`, beyond the default keys |
| Content | `features` is an object keyed by **attached** slot names; unattached slots **MUST NOT** appear (**MUST NOT** be empty placeholders) |
| Audit | Every field inside `features` **MUST** enter the §6.4 summary and §6.3 delta, at path `features.<slot>.<field>` |

The aggregate view is therefore **31 keys** (main default 30 + `features`), **20 keys** (minor default 19 + `features`), or **33 keys** (AAE-A 32 + `features`).

Extension module dynamics do not pass through the core entry points, therefore:

- a module **SHOULD** provide `snapshot() -> dict`; if absent, the implementation **MUST** fall back to a copy of its public attributes and **MUST NOT** leave it empty;
- calls that mutate module state **SHOULD** go through `call_feature(slot, method_name, *args)`. That entry point **MUST** take the aggregate view before and after the call and write an audit record of event type `feature_call` carrying `slot` / `method` / `args` / `delta`.

**Boundary**: this configuration only makes attached modules observable and attributable; it does **not** make them participate in core dynamics. Whether module output flows back into `fluid` / `mood` is decided by the integrator in a pre-`process_vector` stage. Requiring bidirectional coupling with the core is a rewrite of core dynamics and **MUST NOT** be claimed under this configuration.

### 4.12 Daily-Rollover Extension View **[main · optional]**

`sleep_to_next_day(hours=8.0)` runs the §5 `sleep(hours)` continuous settlement, then increments `day_index` by 1 and appends one daily water-level summary to `day_summaries`. Values are not reset: the next day continues from the current state, and information and state acquired across the night carry over.

This view **MUST NOT** change the default contract:

| Requirement | Content |
|---|---|
| State fields | `day_index: int` (initial 0), `day_summaries: List[Dict]` (initially empty); each summary **MUST** contain `day, fluid, mood, energy, fatigue, sleep_debt, self_esteem, memory_count` |
| Retention cap | The implementation **MUST** keep only the most recent summaries (reference value 30) and **MUST NOT** grow without bound |
| Default | Without an explicit request, `snapshot()` **MUST** keep the §4.1 key set and count unchanged and **MUST NOT** contain `day_index` / `day_summaries` |
| Access | The extension view **MUST** be provided only by `day_state()` or `snapshot(include_day=True)` |
| Keys | The view adds **exactly two** top-level keys beyond the default keys: `day_index` and `day_summaries` |
| Audit | One `sleep_to_next_day()` **MUST** first write one `sleep` record via `sleep()`, then one `day_rollover` record whose `input` **MUST** contain `hours` and `day`, with `delta` being the difference between the default snapshots before and after the night |
| Invalid input | When `hours` is non-finite or ≤ 0 the implementation **MUST NOT** advance the simulation and **MUST** return the current snapshot |

When enabled together with §4.10 / §4.11, each extension adds its own increment. Consumers **MUST NOT** parse this view as the default contract. This view belongs to the main engine only; the minor variant **MUST NOT** expose it.

### 4.13 Layered-Affect Extension Views **[main · optional]**

When constructed with `coupling_enabled=True`, the main engine enables layered affect and multi-stage coupling. The default is off; when not enabled, `process_event` **MUST NOT** accept a non-empty `actor` and `snapshot()` **MUST** keep the §4.1 key set and count unchanged.

These views **MUST NOT** change the default contract:

| Requirement | Content |
|---|---|
| Layer view | `snapshot(include_layers=True, actor="")` **MUST** add **exactly one** top-level key, `layers`, beyond the default keys |
| Stage view | `snapshot(include_stages=True)` **MUST** add **exactly one** top-level key, `stages`, beyond the default keys |
| Read semantics | Reading **MUST NOT** consume expectations, **MUST NOT** settle time and **MUST NOT** rewrite event history; `stages` **MUST** be a deep copy of the most recent event |
| Stage lifecycle | Before the first event `stages` **MUST** be an empty object; `idle` / `sleep` **MUST NOT** overwrite it |
| Audit | When coupling is enabled, a `process_vector` record **MAY** carry `stages`; when it does, it **MUST** equal the content of `snapshot(include_stages=True)` |
| Minor variant | **MUST NOT** expose `coupling_enabled`, the layer view or the stage view |

`layers` **MUST** contain exactly the following six layers; layer names and sub-keys are strong constraints:

| Layer | Sub-keys |
|---|---|
| `基础情绪` (basic emotions) | every key of `fluid` (the default eight dimensions; role dimensions registered via `register_emotion` **MUST** appear as well) |
| `复合情感` (compound emotions) | `欣喜`, `激动`, `忐忑`, `喜忧参半`, `安心`, `委屈` |
| `关系情感` (relational emotions) | `对象` (the `actor` identifier; an empty string means the feeling is not attributed to a specific person), `信任`, `依恋` |
| `生理驱动` (physiological drives) | `兴奋`, `疲劳`, `能量`, `睡眠债` |
| `人格倾向` (personality tendencies) | `敏感`, `克制`, `温柔`, `韧性` |
| `表达控制` (expression control) | `喜形于色`, `迟疑`, `分享意愿` |

`stages` **MUST** contain at least `actor`, `event_id`, `input`, `raw_intensity`, `before`, `layers_before`, `surprise`, `perceived`, `defended`, `direct`, `dose`, `rounds`, `layers` and `settled`; `rounds` **MUST** be an array ordered by round and each round **MUST** contain `group_inputs` and `state`. The internal structure of the stage record, the number of rounds and the group names are implementation-layer and are not constrained here.

**Coupling configuration**: `default_emotion_groups()` **MUST** return an independent configuration on every call, organised as `group name -> (source, target) -> weight`, with weights in [-1, 1]; basic emotions and excitation **MAY** act as source or target, while compound emotions **MUST** act as source only; a new role dimension **MUST** be registered with `register_emotion(name, baseline)` and have its edges configured explicitly, and **MUST NOT** collide with a basic or compound emotion name. A custom `coupling_gain` **MUST** be a side-effect-free function that only reads the previous round's state and the context and returns a value in [0, 1]. All coefficients are implementation-layer and are not described here.

### 4.14 Sustained-State Extension View **[main · optional]**

The input model of §4.1–§4.13 recognises only *events*: one input strikes, then the state relaxes back to its target. This extension adds a second kind of input — not an event, but a **persisting situation**: the satisfaction of a meal, hours of continuous interrogation, the drain of long-term caregiving. What characterises such a situation is that **duration is itself the dose**: at equal intensity, one hour and one minute are not the same thing.

It is enabled by constructing with `sustained_enabled=True`. It is off by default; when disabled the three write entry points **MUST** raise and **MUST** have zero effect on state.

This view **MUST NOT** alter the default contract:

| Requirement | Content |
|---|---|
| Extension view | `snapshot(include_sustained=True)` **MUST** add **exactly one** top-level key `sustained` beyond the default keys |
| View shape | `sustained` **MUST** contain exactly two sub-keys, `active` and `aftereffects` |
| Read semantics | Reading **MUST NOT** advance the simulation and **MUST NOT** mutate state; the returned value **MUST** be a deep copy |
| Minor variant | **MUST NOT** expose `sustained_enabled`, the three write entry points or this view |

`active` **MUST** be keyed by `state_id`, and each entry **MUST** contain:

| Field | Type / range | Meaning |
|---|---|---|
| `valence` | float, [-1, 1] | Valence; positive is a positive sustained state, negative the opposite |
| `intensity` | float, [0, 1] | Intensity; governs both accumulation rate and displacement cap |
| `dose` | float, ≥0 | Dose, monotonically increasing, and **MUST NOT** be reset by an intensity change |
| `elapsed` | float, ≥0 | Seconds elapsed |
| `started_at` | float | Start timestamp |
| `label` | string | Caller-supplied note, may be empty |

`aftereffects` **MUST** be an array. Each default entry **MUST** contain `state_id`, `valence`, `amplitude`, `elapsed` and `label`.

**Entry points** (all **MAY** be provided by the main engine only, and only when this extension is enabled):

| Entry point | Signature | Requirement |
|---|---|---|
| `start_sustained` | `(state_id, valence, intensity=1.0, label="", *, profile_id=None, profile_version=1)` | **MUST** raise on a duplicate `state_id`, on out-of-range or non-finite arguments, or when the active count exceeds the cap |
| `update_sustained` | `(state_id, *, valence=None, intensity=None)` | Adjust valence or intensity; `dose` and `elapsed` **MUST NOT** be reset |
| `end_sustained` | `(state_id)` | End the state and convert it into an aftereffect; **MUST** return an object containing `state_id`, `dose`, `elapsed` and `aftereffect` |
| `sustained_state` | `()` | Read-only `{active, aftereffects}`; **MUST NOT** advance the simulation |

**Default dynamics requirements** (personalized profiles follow the additional rules below):

1. **Dose accumulation**: `dose` **MUST** accumulate as `intensity × dt` over real elapsed time, and **MUST** be settled before the target rebuild — otherwise this step's displacement cannot see this step's dose.
2. **Saturation**: the displacement magnitude **MUST** saturate with dose (approximately linear for short situations, capped for long ones) and **MUST NOT** grow without bound.
3. **Directionality**: positive valence **MUST** raise joy and trust and lower tension and fear; negative valence **MUST** act in the opposite direction.
4. **Summed clamping**: multiple simultaneously active states **MUST** be summed per dimension and then clamped to a hard cap overall; the cap **MUST NOT** be breached merely because more states are active.
5. **Aftereffect**: `end_sustained` **MUST** convert a fixed proportion of the actually-reached saturated magnitude into an aftereffect; aftereffects **MUST** decay exponentially over time and be cleared below a floor; a dose near zero **MUST NOT** leave a perceptible aftereffect.
6. **Determinism**: every operation **MUST** be pure arithmetic with no randomness and no sampling; replaying the same `start / update / end / idle` sequence **MUST** yield the same trajectory.

#### Optional personalization profiles

This optional profile contract extends §4.14. Implementations that offer the default sustained-state contract remain conformant to that default contract.

**Registration and selection.** Register profiles by `(profile_id, profile_version)`. A profile defines target-shift channels, optional scalar-rate channels, an aftereffect ratio and a half-life. The caller selects it with `start_sustained(..., *, profile_id=None, profile_version=1)`. Omit `profile_id` to retain the default formula, return values and snapshot shape. Unknown profiles, undeclared channels, invalid parameters and unregistered curves MUST be rejected. A profile ID and version MUST refer to an immutable definition. A running state retains the resolved profile. Updating valence or intensity preserves accumulated dose.

**Channels and curves.** Each channel declares a signed weight, a curve ID and version, and parameters. A target channel points to an available emotion target and has a weight of at most 0.35 in magnitude. A scalar channel points to an explicitly declared field with finite bounds and has a weight of at most 1.0 per hour in magnitude. A curve receives elapsed seconds, cumulative dose, valence, intensity and its parameters, and returns a finite coefficient in `[-1, 1]`. A channel contributes its weight × curve coefficient × valence × intensity. Implementations MAY support versioned pure functions and built-in exponential, linear and piecewise-linear curves.

**Combination and limits.** Sum active and residual target shifts per dimension and clamp the result to ±0.35, subject to the character's bounds and locks. Sample scalar rates at the end of each time step, sum by field and clamp to ±1.0. For signed rate `r`, step `h` in hours and current value `x`, update to `x + (b − x) × (1 − exp(−abs(r) × h))`, where `b` is the field bound in the direction of `r`. Leave the field unchanged when `r = 0`. Implementations MUST declare when scalar rates are applied relative to other character rules.

**Ending and aftereffects.** On ending, freeze the actual channel contributions multiplied by the profile's aftereffect ratio. Decay outgoing target shifts and scalar rates using the profile half-life and the extension's removal threshold and queue limits. For a profiled state, `end_sustained` returns its per-channel `aftereffect = {targets, scalars}`. The default call retains its scalar amplitude.

**Snapshots, audit and replay.** A profiled active record includes its resolved `profile`. A profiled residual includes `profile` and `aftereffect` maps with current signed values instead of the default scalar amplitude. Lifecycle audit carries the profile identity, version and resolved values needed for replay. Snapshot and persisted data contain curve identifiers and parameters, and the runtime registers the corresponding function. The same initial state, model versions and time-stepped input sequence MUST replay identically. A missing required curve version MUST fail explicitly. A curve MUST NOT read external time, randomness, network state or mutable global state.

| Object | Fields |
|---|---|
| Profile | `id`, `version`, `targets`, `scalars`, `aftereffect_ratio`, `half_life` |
| Channel | `weight`, `curve`, `curve_version`, `params` |

`targets` and `scalars` are maps keyed by character field, with at least one channel in the profile. Versions are positive integers, `aftereffect_ratio` is in `[0, 1]`, and `half_life` is a finite positive number of seconds. Built-in `exponential` uses `1 − exp(−dose / seconds)`, `linear` uses `min(1, elapsed / seconds)`, and `piecewise` interpolates `points=[[second, value], …]`, holding the nearest endpoint outside the interval. Point times are nonnegative and strictly increasing.

For example, sustained companionship can raise trust gradually while tension first rises and then falls, with a distinct curve for each channel.

**Relation to event-driven input**: sustained states and the event input of §4.5 are **parallel and non-exclusive** pathways and **MUST** combine through the shared target–fluid pathway. A sustained state itself **MUST NOT** write memory traces, **MUST NOT** accumulate trauma and **MUST NOT** consume energy — those three remain with the event pathway.

**Audit**: dose accumulation **MUST NOT** be recorded step by step (it would drown the audit chain). Records **MUST** be written only at `sustained_start`, `sustained_update` and `sustained_end`; `input` **MUST** contain `state_id` and **MAY** carry a `sustained` sub-view.

---

## 5. Engine Entry Points (Normative)

A conforming implementation **MUST** expose:

| Method | Signature | Behaviour |
|---|---|---|
| `process_vector` | `(vector, raw_intensity=1.0, event_id="")` | Apply an interoceptive vector; change state; append an audit record |
| `process_event` | `(event, intensity=1.0, *, uncertainty=0.0, actor="")` | Map through the persona layer, then delegate to `process_vector`; `uncertainty` applies only to `lottery_win` with coupling enabled (§4.13); a non-empty `actor` **MUST** require coupling to be enabled |
| `idle` | `(seconds)` | Advance `seconds` of time with no external stimulus |
| `sleep` | `(hours)` | Sleep-debt clearance, dream emotion processing, fear extinction, energy recovery, wake reset |
| `sleep_to_next_day` | `(hours=8.0) -> Dict` | Daily rollover (§4.12, main engine optional): after `sleep(hours)`, `day_index` +1, append a daily summary, write a `day_rollover` audit record; default key set unchanged |
| `day_state` | `() -> Dict` | Read `day_index` and `day_summaries` (does not advance the simulation) |
| `emotion_layers` | `(actor="") -> Dict` | Read the current six-layer view (§4.13, main engine optional) |
| `register_emotion` | `(name, baseline=0.0)` | Register a role-specific emotion dimension (§4.13, main engine optional); **MUST NOT** collide with a basic or compound emotion name |
| `expect` | `(event_id, valence, confidence=0.5)` | Register anticipation of a future event |
| `induce_dissonance` | `(magnitude, belief_domain="")` | Inject a belief-behaviour conflict |
| `snapshot` | `(include_features=False, *, include_stages=False, include_layers=False, actor="", include_day=False, include_sustained=False) -> Dict` | Return the complete state defined in §4; each switch appends respectively `features` (§4.11), `stages` / `layers` (§4.13), `day_index` / `day_summaries` (§4.12) or `sustained` (§4.14); the default key set is unchanged |
| `start_sustained` | `(state_id, valence, intensity=1.0, label="", *, profile_id=None, profile_version=1)` | Begin a sustained state (§4.14, main engine optional) |
| `update_sustained` | `(state_id, *, valence=None, intensity=None)` | Adjust the valence or intensity of a sustained state; the dose is not reset (§4.14, main engine optional) |
| `end_sustained` | `(state_id)` | End a sustained state and convert it into an aftereffect (§4.14, main engine optional) |
| `sustained_state` | `() -> Dict` | Read `{active, aftereffects}` (§4.14, main engine optional, does not advance the simulation) |
| `set_clock` | `(t: Optional[float])` | Inject virtual time; pass `None` to restore wall clock |
| `advance_clock` | `(dt)` | Advance the virtual clock by `dt` seconds |
| `attach_features` | `(**modules) -> Self` | Attach extension modules (§4.11); unknown slots **MUST** raise |
| `call_feature` | `(slot, method_name, *args, **kwargs)` | Invoke a method on an attached module and write a `feature_call` audit record (§4.11) |

> **Optional extension entry points.** `sleep_to_next_day` and `day_state` belong to the §4.12 daily-rollover extension; `emotion_layers` and `register_emotion` belong to the §4.13 layered-affect extension; `start_sustained`, `update_sustained`, `end_sustained` and `sustained_state` belong to the §4.14 sustained-state extension. Only the main engine **MAY** provide them. When provided they **MUST** satisfy every requirement of the corresponding section (§4.12 additionally **MUST** write a `day_rollover` record; §4.14 additionally **MUST** write `sustained_start` / `sustained_update` / `sustained_end` records, see §6.2); when not provided the implementation **MUST NOT** claim the extension view.

**Time bound**: a single step **MUST** be capped at 86400 seconds (24 h).

> **State-settling entry points also produce audit records.** `idle` and `sleep` both settle state (sleep debt, mood drift, trauma healing, defense-compartment decay), so an implementation **MUST** write audit records for them (event types `idle` / `sleep`). Omitting them would reintroduce the blind spot where state changes without attribution.

---

## 6. Audit Contract (Normative)

### 6.1 Record Envelope **[shared]**

Each audit record is one line of JSON (JSONL). The envelope **MUST** contain:

| Field | Type | Meaning |
|---|---|---|
| `seq` | int | Monotonic sequence number within the session |
| `ts` | string | ISO 8601 timestamp with millisecond precision |
| `engine` | string | Engine version tag; main engine `"SPL-V8.0"` |
| `session` | string | Session identifier |
| `event` | string | Event type (§6.2) |
| `input` | object | Sanitised input parameters |
| `snapshot` | object | State summary (key set of §6.4) |
| `delta` | object | State-transition attribution (§6.3) |

### 6.2 Canonical Event Types **[shared]**

| `event` value | Triggered by |
|---|---|
| `process_vector` | Each vector application |
| `idle` | One `idle()` state settlement |
| `sleep` | One `sleep()` call |
| `day_rollover` | One `sleep_to_next_day()` call (daily rollover, §4.12) |
| `sustained_start` | One `start_sustained()` call (sustained state, §4.14) |
| `sustained_update` | One `update_sustained()` call (sustained state, §4.14) |
| `sustained_end` | One `end_sustained()` call (sustained state, §4.14) |
| `feature_call` | One `call_feature()` extension-module call (§4.11) |
| `expect` | One `expect()` call |
| `induce_dissonance` | One `induce_dissonance()` call |
| `llm_call` | One language-model call (§6.5) |
| `llm_usage_recorded` | One token-usage registration |

### 6.3 State-Transition Attribution `delta` (Normative Algorithm) **[shared]**

`delta` is computed by `AuditLogger.snapshot_delta(before, after)`; **both variants MUST use the same algorithm**.

**Steps**

1. For each key `k` in `DELTA_SCALARS`: take `b = before[k]`, `a = after[k]`. If both are missing, skip.
2. For each submodel `g` in `DELTA_NESTED`: if both `before[g]` and `after[g]` are dictionaries, take the union of their keys, expand each into the dotted path `"g.k"`, with `b = before[g].get(k)`, `a = after[g].get(k)`.
3. For each candidate `(key, b, a)`: if `b == a`, skip.
4. **Numeric entries** (both sides int/float and neither is bool): `{"before": b, "after": a, "delta": round(a - b, 6)}`.
5. **Non-numeric entries**: `{"before": b, "after": a}`, **MUST NOT** carry a `delta` key.

**Booleans** **MUST NOT** be treated as numeric. "A crisis flag was added" is itself an audit event even though it has no arithmetic difference — an implementation **MUST NOT** fabricate a difference for it.

**Coverage sets**

| | `DELTA_SCALARS` | `DELTA_NESTED` |
|---|---|---|
| **[main]** (20) | `self_esteem, energy, fatigue, excitation, max_trust, suppression_load, denial_load, rationalization_load, latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity, psy_dilation, suppression_burst_cd, avalanche_cd, denial_burst_cd, arousal_recent, memory_count, expected_count` | `fluid, mood, trauma, fluid_target` (plus `fluid_baseline` under AAE-A) |
| **[minor]** (14) | `self_esteem, energy, fatigue, excitation, max_trust, latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity, psy_dilation, arousal_recent, memory_count, expected_count` | `fluid, mood, protective, fluid_target` |

> `fluid_baseline` exists only in the AAE-A key set (§4.10), so its delta expansion occurs only in that configuration.

**Extension-module paths**: when the aggregate view (§4.11) is present, fields inside `features` **MUST** be expanded into dot paths `features.<slot>.<field>` under the same algorithm; values that are lists / objects are compared whole and **MUST NOT** be given fabricated arithmetic differences.

The `DELTA_SCALARS` difference reflects variant reduction (§4.6) and **MUST NOT** be forcibly aligned.

### 6.4 Snapshot Summary **[shared]**

The `snapshot` field of an audit record is a **subset** of the complete state, with key sets:

**[main]** (24 keys): `fluid, mood, self_esteem, energy, fatigue, excitation, max_trust, suppression_load, denial_load, rationalization_load, latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity, psy_dilation, suppression_burst_cd, avalanche_cd, denial_burst_cd, arousal_recent, trauma, memory_count, expected_count` (plus `fluid_baseline` under AAE-A)

**[minor]** (18 keys): `fluid, mood, self_esteem, energy, fatigue, excitation, max_trust, latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity, psy_dilation, arousal_recent, memory_count, expected_count, protective`

### 6.5 LLM Call Records **[shared]**

An `llm_call` record **MUST** additionally contain:

| Field | Type | Meaning |
|---|---|---|
| `model` | string | Model identifier |
| `prompt_preview` | string | First 200 characters of the prompt |
| `success` | bool | Whether generation succeeded |
| `duration_ms` | float | Wall-clock duration of the call |
| `usage` | object \| null | Token usage, `null` when unavailable |
| `error` | string \| null | Error message, `null` on success |

When non-null, `usage` **MUST** contain `prompt_tokens` / `completion_tokens` / `total_tokens` (integers).

### 6.6 Failure Policy **[shared]**

Audit writes **MUST NOT** alter core state evolution. On write failure the engine **MUST** continue silently and **MAY** retry on the next record. A conforming implementation **MUST** document its failure policy in the same way.

---

## 7. Determinism Preconditions (Normative)

### 7.1 Determinism Condition **[shared]**

A conforming implementation **MUST** produce identical state given identical:

```
(vector sequence, intensity sequence, event_id sequence, initial state, clock schedule)
```

The core **MUST NOT** contain randomness and **MUST NOT** contain LLM calls. All randomness **MUST** reside in the replaceable persona layer or language layer.

### 7.2 Mood Dynamics Form **[shared]**

Mood **MUST** be implemented as a **forced-damped system**; it **MUST NOT** be implemented as "advance a fixed step on each call".

> **Step-size consistency**: an implementation **MUST NOT** claim to be "step-size independent". Forced-damped discretisation leaves a non-zero residual; assertion tolerances **MUST** account for that residual bound.

### 7.3 Clock Injection Precondition **[shared]**

Every replay assertion **MUST** inject a virtual clock (`set_clock`) first; without injection the implementation **MUST NOT** claim reproducibility.

> **Known trap**: after injecting the clock, `last_time` **MUST** be synchronised; otherwise the first time advance returns early on a negative `dt` — the "wall clock to synthetic origin" interval is not settled. Any external claim of reproducibility **MUST** carry this precondition.

---

## 8. Conformance Levels

| Level | Requirement | May claim |
|---|---|---|
| **L0 — Interface** | Satisfies the §3 input contract and §5 entry points | "AAE interface compatible" |
| **L1 — State** | L0 + snapshot key sets and ranges satisfy §4 | "AAE state compatible" |
| **L2 — Audit** | L1 + delta algorithm satisfies §6.3, audit chain recomputable across machines | "AAE conformant" |

> Conformance **excludes** correctness. See §9.2.

---

## 9. Verification and Boundaries

### 9.1 Verification Entry Point

Third-party verification methods: [`../verify/TESTING-zh.md`](../verify/TESTING-zh.md).

### 9.2 Nature of the Baseline

The conformance baseline and the object under acceptance are **same-origin**. Therefore:

- The suite proves "**behaviour has not drifted and the contract is satisfied**" — it is a change detector;
- It does **not** prove "the psychological conclusions are correct" — that requires external adjudication;
- Assertions written by the author **do not constitute independent third-party evidence**. Real acceptance evidence comes from tests the evaluator designs itself.

---

## 10. Versioning and Compatibility

- Adding or removing top-level snapshot keys **MUST** bump the major version;
- Narrowing a range **MUST** bump the major version;
- New optional fields, new event vocabulary or new optional extension configurations (spec 4.10, 4.11, 4.12, 4.13, 4.14) **MAY** be introduced in a minor version.
- 1.3.1 corrects the documented initial value and inclusive bounds of `dynamic_viscosity` for both variants to match the reference core. The snapshot field set and runtime behavior are unchanged.
- Increments of 1.3.0 over 1.2.0: optional per-state profiles in §4.14, with versioned per-channel curves, scalar rates and per-channel aftereffects. The default snapshot key sets and sustained-state behavior are unchanged.
- Increments of 1.2.0 over 1.1.0: the new §4.14 sustained-state extension view, four optional extension entry points (`start_sustained` / `update_sustained` / `end_sustained` / `sustained_state`), three event types (`sustained_start` / `sustained_update` / `sustained_end`), and `include_sustained` added to the `snapshot` signature; the default snapshot key sets (main 30 / minor 19) are unchanged.
- Increments of 1.1.0 over 1.0.0: the new §4.12 daily-rollover extension view and §4.13 layered-affect extension views, four optional extension entry points (`sleep_to_next_day` / `day_state` / `emotion_layers` / `register_emotion`), the `day_rollover` event type, and corrected signature descriptions for `process_event` / `snapshot`; the default snapshot key sets (main 30 / minor 19) are unchanged.

---

## 11. License and Contact

- This specification text may be freely cited with attribution.
- It grants **no** license to any implementation. The engine core is a licensed deliverable.
- International / Global: [ai@nohnlins.com](mailto:ai@nohnlins.com) · China: [lin@secondai.top](mailto:lin@secondai.top)

*Copyright © NOHN AI TECHNOLOGY PTE. LTD.*
