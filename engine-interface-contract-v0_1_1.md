# Engine Interface Contract — PFP ⇄ Grounding Workbench · v0.1.1

**Purpose.** The stable, versioned, **invokable** seam between the PFP demo (engine of record) and the Grounding Workbench (spec v0.1.2). v0.1.0 defined the behavioral *boundary*; v0.1.1 defines the **callable interface** — the request/response an implementer can build and test against — plus the runtime-outcome semantics with a truth table, and a content-addressable pin. The workbench builds against **this contract**, not the demo's `HEAD`.

---

## 1. The pin — content-addressable (review issue 2)

A commit + fixture name alone is not full reproducibility. The pin is a **digest set** (fill before development):

| Field | Value |
|---|---|
| Engine commit | `pfp_build @ __________` |
| Engine build/package digest | `sha256:__________` |
| Dependency-lock digest | `sha256:__________` |
| Fixture-manifest digest | `sha256:__________` |
| Expected-output digest | `sha256:__________` |
| Contract-schema version | `0.1.1` |
| Grounding state | Workstream-S re-grounding + any denotational refinements (`OrdererRole`, party typing, `ShipInfo` category, `Date`→temporal-region) merged **as of the commit** |

**Rule:** the workbench is developed and acceptance-tested against this exact pin and **fails explicitly** if paired with an engine whose digests/contract-version do not match — it never silently accepts changed behavior. Any engine change → new pin + contract-version bump + re-run of the engine-facing acceptance tests.

## 2. The callable interface (review issue 1)

```
classify(EngineRequest) → EngineResponse
```

**The engine consumes the workbench's normalized canonical source model — NOT raw DDL.** Parsing, the DDL profile, and the parse ledger are workbench responsibilities (spec §5); the engine sees only admitted, normalized elements. The interface is deterministic, side-effect-free, and invokable in **both browser and Node** (edge-canonical — no network, no server).

### 2.1 `EngineRequest` (JSON-LD)
Required: `contractVersion`; `sourceModelVersion`; `canonicalSourceModel` (the normalized elements — tables, columns, key constraints with `keyKind`, foreign keys with column-level join detail — each with its **stable structured `sourceElementId`**, spec §10.1); `requestedElements` (the element IDs to classify, or "all"). Optional: `configuration` (classification options). The request carries **no IRI strings, no rr:templates** — those are workbench-local (§4).

### 2.2 `EngineResponse` (JSON-LD)
Required: `engineBuild` (must match the pin, §1); `contractVersion`; `classifications` (one per requested element, §3); `diagnostics`. On any element the engine cannot classify, it returns an explicit `ungroundable` classification **with a stable reason code** (§3.3) — never a silent omission (mirrors the workbench's conservation). **Partial results are permitted and explicit:** each requested element appears in `classifications` with a status; a whole-request failure returns a diagnostic, not a truncated list.

### 2.3 Errors, diagnostics, ordering, canonicalization
- **Errors/diagnostics** are structured (code + message + element reference), never free-text-only.
- **Deterministic ordering + canonicalization:** `classifications` order is defined (by `sourceElementId` canonical order); the response is canonically stable for identical input (JSON-LD canonicalization) — a precondition of the workbench's determinism test (spec §17.5).
- **Version compatibility:** a request whose `contractVersion` the engine does not support returns a version-mismatch diagnostic (the fail-explicitly rule, §1).

## 3. What the engine returns per element (review issue 10)

The engine returns **semantic classifications, not IRIs or datatypes.** Precisely, per element:

- **`classificationId`** — a stable engine classification identifier (for referencing/testing).
- **`frameKind`** (table) — e.g. entity | event.
- **`conceptCategory`** (table) — the grounded concept category.
- **`roleCategory`** (FK) — the role the FK fills.
- **`modality`** (FK) — constitutive | accidental (by the PFP rule).
- **`suggestedLabel`** — a human-readable label suggestion (the workbench mints the IRI, §4).
- **`identity`** (key) — **identity semantics + ordered key component references + warnings** (NOT the `rr:template`, §4).
- **`semanticGroundability`** — `grounded` | `ambiguous` | `ungroundable` (mapping-time; distinct from runtime outcomes, §5).

### 3.1 Ambiguous responses carry actionable candidates (review issue 9)
An `ambiguous` classification MUST include: `candidates[]` — each with a **candidate id, value, and type**; `candidatesExhaustive` (boolean); `ranking` + whether **order is meaningful**; `evidence`/`explanation`; and a **stable `reasonCode`**. (Screen 3's "choose among candidates" is only implementable if the engine actually returns them.)

### 3.2 What an engine classification does NOT include
No IRI strings, no `rr:template`, no XSD datatype, no emission decision — all workbench-local (§4). This keeps the boundary the two documents exist to establish (spec §3.3 per-facet provenance).

### 3.3 Stable reason codes
Both `ambiguous` and `ungroundable` responses carry a **machine-stable `reasonCode`** (not only a status label), so the workbench can present and the fixtures can assert them.

## 4. The engine/local boundary — sharpened for identity (review issue 10)

| Decision | Source |
|---|---|
| `frameKind`, `conceptCategory`, `roleCategory`, `modality` classification | **Engine** |
| Witnessed-identity **semantics** + ordered key components + warnings | **Engine** |
| Mapping-time `semanticGroundability` + candidates + reason codes | **Engine** |
| `suggestedLabel` | Engine suggests; **workbench** mints the IRI |
| **`rr:template` string, base IRI, encoding/escaping, collision policy** | **Workbench** |
| Concept/property/role **IRI strings** | **Workbench** (Dana overrides) |
| **Scalar-column predicate + XSD datatype** | **Workbench** (never engine — fixes the v0.1.1 contradiction) |
| R2RML **emission**, blocking, `projectionStatus`, conformance | **Workbench** |
| Parse ledger, input profile, canonical-model construction | **Workbench** |

**Identity, precisely:** *Engine* — identity semantics, ordered identity components, warnings/classification. *Workbench* — the `rr:template` string, base IRI, encoding, collision policy. This avoids v0.1.0's error of describing the IRI template as both engine-owned and locally generated.

**Grounding reference model:** the engine grounds into **local vocabulary structured by its classification** — not an external ontology (spec §7). This contract is authority for *which structural classifications* the engine provides; the workbench generates local IRIs around them.

## 5. Runtime outcome semantics — vocabulary + truth table (review issue 11)

Separate from mapping-time `semanticGroundability` (§3): the **runtime four-outcome** vocabulary describes the **intended behavior when the emitted mapping is run on data.** Per spec §8, standard R2RML does **not** automatically materialize absence/dangling records — so this contract defines the **intended runtime policy**, and **executable materialization is fixture-gated** (§5.3). The contract is the single source for this vocabulary; the workbench does not invent outcome semantics.

### 5.1 What an outcome classifies
An outcome classifies a **reference occurrence** (a specific FK value in a specific row) and, where a constitutive reference fails, the **frame instance** (the row's subject) it invalidates. It is **not** a whole-table classification. *(This resolves the ambiguity of "what does an outcome apply to.")*

### 5.2 Truth table — the six FK cases (disambiguating `dangling` vs `excluded`)

| FK value | Modality | Outcome | Materialization (intended policy) |
|---|---|---|---|
| non-null, matches | any | **`resolved`** | grounded edge to the witnessed entity |
| **null** | **accidental** | **(nothing)** | **no edge, no record** — the v0.1.5 ruling; the optional relation is simply unfilled |
| null | **constitutive** | **`absent`** | honest record of the missing constitutive relatum (ICE); **not** a fabricated entity |
| partial-null composite | any | **`absent`** if the composite is constitutive; else **(nothing)** | treated as the composite key being incomplete → same rule as null by modality |
| non-null, **no match** | **accidental** | **`dangling`** | honest unresolved record on the referrer; **referrer frame survives** |
| non-null, **no match** | **constitutive** | **`excluded`** | the referrer **frame instance does not validly materialize** |

**`dangling` vs `excluded`, disambiguated:** both are non-null-no-match; they differ by **modality** — `dangling` (accidental) records a broken optional reference and the frame *survives*; `excluded` (constitutive) invalidates the *frame instance*. (Consistent with PFP: accidental dangling → unresolved record; constitutive dangling → excluded frame.)

### 5.3 The materialization claim is fixture-gated
This contract defines the **policy**; it does **not** assert that arbitrary R2RML+processor produces these records. The **executable fixtures** (DDL + rows + canonical model + classifications + generated R2RML + expected RDF dataset + expected outcomes + **named processor + DB dialect**) are what earn the executable claim. Until they pass, the workbench ships the narrowed claim (spec §8): *the mapping records the policy as metadata; executable four-outcome materialization is subject to named-processor conformance tests.*

## 6. Consumption & the workbench's use of the response

The workbench writes each engine classification into a **decision resource** (spec §3.2) with `proposalOrigin=engine` and `finalDecisionActor=engine` until Dana shapes it (`finalDecisionActor=user`). IRI strings, datatypes, templates, and emission are workbench decisions (`proposalOrigin=workbench`). The engine/local boundary (§4) governs which is which — so the ledger never presents a workbench or user choice as engine-grounded.

## 7. What is NOT in this contract (spec's, not the engine's)

Everything mapping-time, UI, and R2RML-emission: the decision/parse ledgers, canonical-model construction, scalar-column decisions, identity *templates*, FK join *detail assembly*, the Blocked state, `projectionStatus`, machine-readable provenance triples, SHACL legal states, the conservation invariant, the four screens, dependency-aware UX, and release-gating. This contract defines **only** the engine's classification behavior (§3), the engine/local boundary (§4), and the runtime-outcome policy + truth table (§5).

---

**Net.** v0.1.1 turns the behavioral memorandum into a callable, testable interface: `classify(canonicalSourceModel) → classifications+candidates+diagnostics`, with the engine returning **semantics not IRIs**, ambiguous responses carrying **actionable candidates + stable reason codes**, a **runtime truth table** that disambiguates `dangling`/`excluded` and honors the null-accidental→nothing ruling, an explicitly **fixture-gated materialization claim**, and a **content-addressable pin** with fail-explicit-on-mismatch. Fill the digest set (§1), and the workbench has a fixed, invokable reference to build and test against.
