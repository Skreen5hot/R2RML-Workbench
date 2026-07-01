# R2RML Workbench — Specification

**Version 1.0 (Final / Consolidated).** Companion document: *Engine Interface Contract v0.1.1*. Engine of record and functioning reference: the **Percept Formation Pipeline (PFP) demo** (§1).

A secure, browser-local tool that turns a relational schema into R2RML mappings a semantic engineer can read, run, and trust — by grounding each table and column through a pinned classification engine while keeping an auditable, honest record of exactly what was mapped, what was skipped, and who decided.

**Audience and bar.** For semantic/knowledge engineers who today hand-write R2RML to publish a relational source as RDF. The bar this first slice must clear: **a real semantic engineer runs their own schema through it and gives specific feedback on the emitted R2RML.** Everything that does not serve that bar is deferred (§19).

---

## 1. Relationship to the demo — where the engine functions come from

This specification governs a **product surface**, and it deliberately specifies **no engine mechanism.** The functions the Workbench depends on — structural resolution, semantic classification, modality, witnessed-identity, and the four-outcome runtime behavior — already exist as **real, functioning, verified code** in the **Percept Formation Pipeline (PFP) demo**, which is the **engine of record.** The developer takes those functions *from the demo* and builds the Workbench around them; they are referenced here, not re-derived.

**The demo site — the functioning reference.**

> **PFP demo:** `https://skreen5hot.github.io/Percept-Formation-Pipeline/` — the live "Percept Formation Pipeline" page, where the engine functions are observable working end-to-end (declared structure → resolved, grounded, honest RDF) against real fixtures. Repo: `https://github.com/Skreen5hot/Percept-Formation-Pipeline/`
>
> **Stable, testable pin:** the demo is pinned to a specific commit + fixture set + behavior contract in the **Engine Interface Contract v0.1.1** (§20). The demo *site* is where the behavior is **seen**; the *contract* is the fixed reference the Workbench is **built and tested against.** The Workbench tracks the **pin**, not the demo's `HEAD`.

**What the demo provides (the functions the Workbench builds on).** For a relational source with declared foreign keys, the demo's structured front already: reads the declared structure; classifies each table's **row-subject referent** (frame kind — entity/event — and concept); classifies each foreign key's **role and modality** (constitutive/accidental); mints **witnessed-identity** IRIs from the business key (coreference iff same key); and materializes an **honest graph** exhibiting the four resolution outcomes (`resolved` / `absent` / `dangling` / `excluded`) — never fabricating an entity, never silently dropping a broken reference. The demo's resolution surface and materialization surface demonstrate exactly these functions.

**The surface-to-demo map — what the Workbench renders vs. what the demo computes.**

| Workbench surface | The engine function it renders — demonstrated live in the demo |
|---|---|
| Screen 3, "proposed grounding" (§10) | the demo's **structured-front resolution + classification** (frame kind / concept / role / modality / identity), surfaced and made shapeable — not re-derived |
| Screen 4, grounded-vs-annotated split (§10) | the demo's **four-outcome honesty** (grounded → mapping; ungroundable/ambiguous → annotation), projected to the mapping level |
| Runtime-outcome policy (§8) | the demo's **four-outcome runtime behavior**, recorded as metadata (executable materialization is fixture-gated, §8) |
| Witnessed-identity template (§6) | the demo's **witnessed-identity minting** — identity *semantics* from the engine, the `rr:template` *string* local to the Workbench |

**The boundary, stated once.** The engine (the demo) owns **semantic classification** — frame kind, concept, role, modality, witnessed-identity semantics, and the runtime-outcome behavior. The Workbench owns everything else: DDL parsing and the input profile, the decision ledger, the user experience, dependency management, provenance, R2RML projection, validation, and export. Where a later section shows engine behavior, it points here and to the Interface Contract; it does not restate the mechanism. Keep the whole tool edge-canonical — an in-browser application that ingests DDL and emits R2RML is fully coherent with the demo's edge-canonical architecture.

---

## 2. Core principles

1. **Zero-friction trust** — runs locally; no login, no upload; the data never leaves the device. This is why a user with sensitive data can use it at all.
2. **Correction, not creation** — the user shapes the engine's *proposed* grounding; they do not author an ontology from a blank page.
3. **Transparent failure as information** — ambiguity, ungroundability, and emission-blocking are first-class ledger states, projected into the output as machine-readable annotations. For this audience, honesty about the hard cases is the differentiator, not a limitation.
4. **Honesty as a model property** — every claim lives in the decision ledger (§3); no claim exists only as a UI badge or a Turtle comment.
5. **Provenance and epistemic humility, per facet** — the tool is honest about *whose claim* each facet of each element rests on, and about *what it can attest* (it parsed the supplied DDL; it does not know the DDL matches the deployed database).

---

## 3. The decision ledger (the spine)

The canonical model is a set of **decision records** — one per **admitted** source element — represented as **canonical JSON-LD** that must exist as a real artifact, not transient UI state (§17). The four screens, the R2RML, and the conservation summary are all **projections** of this ledger; the conservation invariant (§4) is a property **of the ledger**, not of any screen.

**3.1 Source-element records.** One record per admitted table, column, key constraint, and foreign key (each element that enters the canonical source model, §5). Each carries: `sourceElementId` (a stable, structured, deterministic identifier — §13.1); `elementKind` (`table` | `column` | `keyConstraint` | `foreignKey`); `structuralOrigin` (`ddl` | `userAsserted`); `keyKind` for key constraints (`primary` | `unique` | `userAssertedCandidate`); and a set of **typed decision resources**.

**3.2 Typed decision resources (one element → many decisions).** An element is not one decision. A table's grounding is several facets, each an independent decision resource: **table** → `frameKind`, `conceptCategory`, `classIRI`, `subjectIdentity`, `logicalTable`; **column** → may be **both** `identityComponent` **and** `scalarProperty`, plus `datatype`, or `excluded`; **keyConstraint** → `identityBasis` (ordered components); **foreignKey** → `structuralJoin`, `semanticRole`, `roleIRI`, `modality`, `runtimePolicy`, `predicateObjectMap`. Each decision resource carries: `decisionType`; `proposal {value, proposalOrigin}`; `reviewState`; `finalValue`; `finalDecisionActor`; `validation`; `semanticGroundability` and/or `projectionStatus` (§3.4); `emissionState`; `blockedBy`; `dependsOn`; `reasonCode` + `reasonText`. Conservation restated: every admitted element has a record, and **every decision within it has an `emissionState` (`emitted` | `annotated` | `blocked`).**

**3.3 Per-facet provenance.** Provenance is per decision facet, three fields — `proposalOrigin` (`engine` | `workbench`), `reviewState` (`proposed` | `accepted` | `overridden` | `excluded` | `unresolved`), and `finalDecisionActor` (`engine` | `workbench` | `user`) — so a *mixed* result is faithful: the engine may classify `frameKind`, the Workbench may generate the `classIRI`, and the user may override the label, each with distinct provenance. (SQL→XSD `datatype` is workbench-origin, never engine.)

**3.4 `semanticGroundability` vs `projectionStatus`.** Two distinct dimensions — a semantic classification can be valid while its R2RML projection is not. `semanticGroundability` (**engine**, on semantic facets — `frameKind`, `conceptCategory`, `semanticRole`, `modality`): `grounded` | `ambiguous` | `ungroundable`. `projectionStatus` (**workbench**, on projection facets — `classIRI`, `subjectIdentity`, `roleIRI`, `predicateObjectMap`, `datatype`): `valid` | `incomplete` | `invalid`. A keyless table is not "ungroundable as a subject"; it is semantically grounded as an event **and** its `subjectIdentity.projectionStatus` is invalid → its columns' maps are `blocked`.

**3.5 The key model.** Key constraints carry `keyKind = primary | unique | userAssertedCandidate`; a user-selected identity is never presented as a DDL-origin primary key. `UNIQUE` constraints are admitted (§5.1) for identity candidacy and referential validation.

---

## 4. The conservation invariant (the one non-negotiable)

> **Stage 1 — Admission.** Every input construct is **admitted** into the canonical source model, or **reported** invalid/unsupported (the parse ledger, §5.1). Nothing is silently ignored.
>
> **Stage 2 — Disposition.** Every admitted element has **one source-element record**, and **every typed decision within it** has `emissionState ∈ {emitted, annotated, blocked}`. **No admitted element or decision disappears without a trace in the output.**

Instances and preconditions: **no fabrication** (no `emitted` for an `ungroundable` facet, except the §6.5 user-override rule); **no silent inference** (every element is `ddl` or `userAsserted`); **provenance preserved end-to-end** per facet (§13); **grounded ≠ emittable** (§3.4). Gated by §18.

---

## 5. Source model — input profile, parse ledger, origin, validation

**5.1 Input profile + parse ledger.** A deliberately narrow profile — one dialect or an explicit ANSI subset is more honest than nominally accepting arbitrary SQL. In profile: `CREATE TABLE`; `PRIMARY KEY` (single + composite); `UNIQUE` (single + composite, admitted for identity candidacy and FK-target validation); `FOREIGN KEY … REFERENCES` (single + composite); `ALTER TABLE … ADD CONSTRAINT` (PK/FK/UNIQUE); schema-qualified and quoted identifiers. Out of profile (reported, not silently dropped): views, generated/computed columns, `CHECK`, inheritance/partitioning, temporary tables, unmapped dialect types, multiple files redefining a table. The **parse ledger** records every construct as `admitted` · `recognized-but-unsupported` · `invalid` · `ignored-only-after-explicit-acknowledgement`, surfaced with file/line/column. *(The exact dialect/subset is pinned during the first build.)*

**5.2 Origin and validation.** A relationship is **`DDL-origin`** (parsed from the supplied DDL) or **`user-asserted`** (added by the user; use "assert" throughout). **DDL-origin is origin, not truth** — the tool attests only *"parsed from the supplied DDL artifact,"* never that the DDL is current or matches the deployed database. `structuralValidation` (per element/decision — `valid` | `invalid` | `warning` | `unverified`) partially validates a user-asserted FK (columns exist? arities match? target is a PK/UNIQUE key? types plausibly compatible?). The tool validates **structure**, never **data-truth**.

---

## 6. Element decisions — first-class, per facet

Every admitted element gets typed decisions (§3.2). **Scalar columns** each get ≥1 decision (`scalarProperty` and/or `identityComponent`, plus `datatype`, or `excluded`/`blocked`/`unresolved`) — no column lacks a decision. **Datatype** is a Workbench proposal, editable, annotated when unsupported/uncertain — never silently defaulted. **Identity** addresses composite keys (ordered components), no-PK tables (select a candidate or subject-block), nullable candidate keys (warning), surrogate-vs-business choice, template escaping/percent-encoding, collision policy, and user templates omitting required components (validation error, not silent emission); the **engine returns identity semantics + ordered components + warnings**, the **Workbench owns the `rr:template`, base IRI, encoding, and collision policy** (§1; Interface Contract). **Foreign-key joins** capture column-level detail (child table + ordered child columns, parent table + ordered parent columns, referenced key, composite correspondence, optional name) — an unlabeled table line cannot yield an `rr:joinCondition`. **Blocked (§3.4):** `emissionState=blocked` with `blockedBy` when a grounded facet cannot be projected (subject-less table, absent parent TriplesMap, unresolved composite component).

**6.5 User override of an engine-ungroundable element.** An engine-`ungroundable` facet **may not be emitted from an automatically generated grounding**, but **may be emitted following an explicit, structurally valid user override whose origin (`finalDecisionActor=user`) and rationale (`reasonText`) are preserved.** The engine never fabricates; a domain expert may **assert** knowledge the engine lacks, marked as theirs. (SHACL-enforced, §12.)

---

## 7. The grounding reference model

The Workbench grounds a schema into **generated local vocabulary structured by the engine's semantic classification** — the IRIs are locally generated (the user overrides them); the *structure* (frame kind, role/modality, witnessed-identity) is the engine's real classification, as computed by the demo (§1). This is **semantic projection / vocabulary generation** — not alignment to an external/mandated ontology (deferred, §19). Naming it "grounding" rather than "alignment" prevents the expectation that it aligns to the user's own ontology. The engine's classification authority is the Interface Contract; the functioning classification is observable at the demo site (§1).

---

## 8. Runtime outcomes — the bounded claim

The R2RML the Workbench emits **records the intended PFP runtime policy as machine-readable metadata** (the `runtimePolicy` decision + `edge:` triples, §13). Standard R2RML joins do not automatically materialize explicit absence/dangling records — a failed join emits no triple — so **executable four-outcome materialization (`resolved`/`absent`/`dangling`/`excluded`) is subject to named-processor conformance fixtures.** The Workbench does not claim an arbitrary processor produces the four-outcome records without those fixtures passing. The **runtime-outcome vocabulary, its truth table across the FK cases, and what each outcome classifies** — including that `dangling` and `excluded` are disambiguated by modality and that a **null accidental FK produces nothing** — are defined in the Engine Interface Contract v0.1.1 and **demonstrated in the demo's materialization output** (§1).

---

## 9. Rendering honesty — the projection must not re-collapse what the model separates

The ledger (§3) is rigorous and multi-dimensional; the projection to the screen must keep those dimensions distinct. The urgent risk at the product surface is **authority ambiguity** — a user inferring stronger authority, certainty, or functionality than the model supports.

**9.1 The evidence chain (master requirement).** Every decision resource must be able to render its full evidence chain, with no step collapsed into another:

> **source evidence → semantic proposal → local projection → review action → current authoritative value → projection validity → emission state → generated R2RML component.**

Each step projects a ledger field the model already carries (source evidence ← `structuralOrigin` + parse-ledger/assertion; semantic proposal ← the engine facet's proposal; local projection ← the workbench facet's proposal; review action ← `reviewState`; current authoritative value ← `finalValue` + `finalDecisionActor`; projection validity ← `projectionStatus`; emission state ← `emissionState`; R2RML component ← `edge:appliesTo`). Summary badges remain, but any badge is a drillable summary — **no badge may be the only representation of a multi-field fact.**

**9.2 Authority/lifecycle state; one current term everywhere.** Every local semantic term renders an authority/lifecycle state (`current-and-emitted` · `proposed` · `superseded` · `aliased` · `orphaned` · `reference-only`). The artifact preview, decision inspector, and Local TBox **must identify the same current term** for a given decision — each projects the decision resource's `finalValue`, never a cached copy — and the Local TBox entry links to the decision resource controlling the emitted `rr:class`.

**9.3 Classification applies to the row-referent, not the table.** Render "Table is an Event" as **"Proposed row-subject referent kind: Event"** (each admitted row is proposed to denote an instance of an event-like category — not the SQL table). The `frameKind`/`conceptCategory` decisions are, in the model and the Interface Contract, classifications *of the referent each admitted row denotes.*

**9.4 Three status dimensions render distinctly.** Semantic status (`grounded`/`ambiguous`/`ungroundable`/`user-overridden`/`unresolved`), projection status (`valid`/`incomplete`/`invalid`/`warning`/`processor-tested`-or-`not-tested`), and emission status (`emitted`/`annotated`/`blocked`/`excluded`) are three distinct facts — never merged into one interchangeable chip. A decision can be *semantically grounded, structurally valid, user-unreviewed, and eligible for emission* at once.

**9.5 Value-provenance separated from review-provenance.** Render all of: proposal source, proposed value, final-value source, **review action** (`not-yet-reviewed` / `accepted-by-user` / `auto-accepted-by-policy` / `overridden` — the ambiguity to kill: a policy default must never read as human judgment), reviewer (person or policy id), reason (required for override), and reviewed-at (optional). Never compress these into a single token.

**9.6 Affordances, not inferences.** Where the UI implies an action, it must provide it: a direct **"Resolve identity"** action on root blockers (revealing candidate primary/unique/user-asserted keys, nullability, uniqueness basis, ordered composite components, warnings, dependent-decision count, and affected overrides); a **structural-validation summary** on asserted relationships (e.g. "columns exist · compatible SQL types · parent key unique · child nullable · data not inspected", plus ordered source/target columns and arity for composites); a **conservation manifest** the aggregate counts open (per row: `sourceElementId`, `elementKind`, `structuralOrigin`, decisions, semantic status, projection status, emission state, blocker, R2RML component, export link) — the count is the summary, the manifest is the evidence; and **"unaccepted comparison result"** framing for any reference match (with source library, match method, evidence, ranking meaningfulness, acceptance state, and an **explicit user-chosen relation** — exact/subclass/broader/narrower/close/replacement/none — so a displayed nearby term never implies alignment).

**9.7 Trust language — attest only what is true.** The tool **attests to what it parsed from the supplied DDL artifact** (linked to the parse ledger), not "absolute certainty" about the schema. The **engine classifies semantics; the Workbench validates structure and projection** — the engine is not a "structural gatekeeper." A locally-computed digest is a **content fingerprint**, labeled as such — not "verified untampered" unless a trusted external digest/signature was validated. Selecting an external comparison result states its effect explicitly (**not available in this slice** / copies an IRI / creates an alignment decision / changes the emitted `rr:class`).

**9.8 Terminology — layered, not dumbed-down.** User-facing labels are accessible; the precise term and its definition live in a tooltip/inspector and remain authoritative in the ledger/export. Full renames where no precision is lost (Edge Drop → **Load Schema**; Honest Topology → **Review Source Structure**; Edge-canonical → **Local project model**; Fixture baseline → **Engine test baseline**). **Layered** where the friendly term is only a shadow: **Witnessed identity → "Subject identity basis"** (tooltip carries the real definition: mint from the witnessed business key, coreference iff same key) and **Modality → "Required or optional frame slot"** (tooltip carries the real definition: constitutive vs. accidental) — because collapsing these in a tool for ontologists loses precision the audience is best positioned to value. Reserve **"BFO Role"** for a realizable entity actually modeled as one; use **frame role / frame slot / participant slot** for frame slots.

---

## 10. The journey — four screens, each a projection of the ledger

- **Screen 1 — Load Schema.** Paste DDL or drop `.sql` files; ingest client-side; produce the parse ledger with file/line/column. A persistent local-execution indicator; nothing uploaded.
- **Screen 2 — Review Source Structure.** Verify the parsed structure as a node-edge graph showing **exactly the DDL-origin FKs — no inference**; tables the user knows relate but the DDL didn't declare appear disconnected until asserted. **Assert FKs the DDL didn't declare, collecting column-level join detail** (§6); DDL-origin vs. user-asserted are visually distinct (solid/dashed **+ text label**) and persist through Screens 3–4, with structural-validation evidence (§9.6).
- **Screen 3 — Grounding Workbench.** Inspect and shape the engine's **proposed grounding** — the demo's resolution + classification, surfaced (§1) — per facet, with explicit resolution actions (select candidate, enter IRI, reclassify frame kind/modality, replace identity template, exclude, leave unresolved, **accept**, provide reason). Ambiguous/ungroundable facets are editable (they most need it); every decision renders the evidence chain (§9.1), the three distinct status dimensions (§9.4), and the full provenance (§9.5); dependency-aware organization is required (§11).
- **Screen 4 — Annotated Artifact.** R2RML for `emitted` facets only; `annotated` and `blocked` facets present as **machine-readable `edge:` triples** (plus readable comments); a conservation summary that opens the element manifest (§9.6); export the **complete model** (§14). Output validated per §16. Every emitted term matches the current authoritative value (§9.2).
- **Iterate.** The user runs the R2RML **in their own environment, with their own processor**, against the real database, and returns via a "Back to workbench" control that preserves all ledger and navigation state (§11). The app does not run the R2RML — the data and processor stay the user's.

---

## 11. Screen 3 — dependency-aware interaction

The ledger's rigor creates density that would become hostile if every blocked dependent showed as an equal error. The Workbench presents decisions in **dependency-aware, table-centered groups**; **downstream blocked records are summarized beneath their nearest actionable blocker** (e.g. "Identity required — 37 dependent decisions blocked: 31 scalar mappings, 4 outgoing, 2 incoming") and **do not expand automatically when unblocked**. Changes that invalidate accepted/overridden downstream decisions show an **impact preview**, **preserve navigation state** (scroll, filters, selections, collapsed groups), and mark affected decisions **"needs review after upstream change"** — never punitive errors, never silently discarded. **Bulk acceptance is available for homogeneous, warning-free local proposals** (accept-all warning-free scalar predicates / recognized datatypes; exclude selected audit columns; apply a predicate namespace; revert to proposal) **while ambiguous semantic classifications, asserted structures, identity decisions, and modality changes require explicit review.** Table groups expand in dependency order — table grounding, identity, relationships, scalar columns — and cross-table work queues include *needs my decision · root blockers · recently invalidated · user overrides · all elements.*

---

## 12. Legal ledger states (SHACL)

The ledger is JSON-LD; its legal states are validated by a normative **SHACL shape set** (shipped with the spec, part of the release gate, §18). At minimum: `blocked → blockedBy ≥ 1`; `accepted → finalValue = proposal.value`; `overridden → finalDecisionActor = user ∧ reasonText present`; `emitted → finalValue complete ∧ projectionStatus = valid`; `structuralValidation = invalid → emissionState ≠ emitted`; `semanticGroundability = ambiguous → emissionState ≠ emitted unless reviewState = overridden` (§6.5); `semanticGroundability = ungroundable → emitted only per §6.5`; `excluded → emissionState = annotated`. Also normative: structurally-invalid asserted FKs are not sent to the engine; ambiguous/asserted/modality/identity decisions never auto-accept; reverting an override restores the proposal and re-marks dependents "needs review"; warning-bearing conversions require acknowledgement before `emitted`.

---

## 13. Provenance and machine-readability

Provenance is carried into the output as machine-readable `edge:MappingDecision` resources — **not comments**, which do not survive RDF parse/reserialize — so per-facet provenance (§3.3) survives. **13.1 Stable identifiers and attachment:** element identifiers are structured/deterministic with explicit normalization and escaping (a dotted string like `schema.table.column` is unstable — quoted identifiers contain periods, case may matter, unnamed composite constraints need synthesized ids); a general `edge:appliesTo` (multi-valued, named components) attaches a decision to a TriplesMap, subject map, predicate-object map, object map, join condition, or class assertion — semantic attachment, not document order. Every `annotated` and `blocked` element and every user-origin decision has a surviving `edge:MappingDecision`.

---

## 14. Complete-model export and manifest

Export the **complete model**, not only the R2RML: the parse ledger, the canonical source elements, the decision ledger, mapping-component references, and a **build/contract manifest** — Workbench spec version, engine contract version, engine build/commit (+ digests, §20), DDL-profile version, input digest, canonical-ledger digest, base IRI, and generation configuration. A future reader can then determine what was admitted, rejected, proposed, overridden, blocked, and generated — not only what was mapped.

---

## 15. Canonicalization and determinism

"Byte-stable or canonically equivalent" names a method — RDF dataset canonicalization (URDNA2015) and/or JSON-LD canonicalization — with defined prefix generation, resource ordering, **named mapping resources preferred over blank nodes**, base-IRI rules, identifier normalization, locale, and timestamp exclusion/normalization. The determinism acceptance test (§18) names the exact canonical-equivalence method. *(The exact method is pinned during the first build.)*

---

## 16. R2RML conformance

The output **conforms to R2RML 1.0, parses as valid Turtle, passes the application's local structural validator, and passes named-processor fixture tests** — not "runs with any conformant processor." The application does not execute the mapping against a database to validate syntax/structure.

---

## 17. Edge-canonical, security, and persistence

Operationalized as acceptance criteria: a self-contained browser distribution with **full functionality network-disabled**; **no** telemetry, analytics, model calls, or crash uploads; **no network requests during a session**; DDL treated strictly as **data, never executed**; **safe rendering of hostile identifiers/comments**; no persistence outside the device. **Persistence:** the canonical **JSON-LD project state (the complete model, §14) is a saveable and reopenable local artifact**, and the Turtle artifact **embeds the machine-readable decision subset (`edge:` triples) losslessly** — because JSON-LD is authoritative and Turtle is a projection, the authoritative representation must be preservable. Session state beyond an explicit save is memory-only.

---

## 18. Release-gating tests

1. **Admission integrity** — every DDL construct parsed, rejected, or reported unsupported.
2. **Element conservation** — every admitted element has one record; every decision has an `emissionState`.
3. **Emission integrity** — emitted R2RML corresponds only to `emitted` facets (incl. the §6.5 override rule).
4. **Machine-readable provenance** — per-facet origin/final/override survive parse + reserialize as `edge:` triples.
5. **Determinism** — identical normalized input + identical decisions → canonically equivalent output by the named method (§15).
6. **R2RML validation** — parses, local validator, named-processor fixtures (§16).
7. **Dependency safety** — invalidated/blocked decisions exposed (flag/block + `blockedBy`), never stale in the output.
8. **Legal-state validity** — the ledger passes the SHACL shape set (§12).
9. **Runtime-outcome fixtures** — the executable four-outcome fixtures (§8) pass and earn the strong claim, **or** the bounded claim (§8) is what ships — never the strong claim unproven.

---

## 19. Non-goals (so the slice stays a slice)

Deferred — each a later slice or behind-the-surface deepening; none needed to get a judgeable result: importing an external/mandated **target ontology** (local IRIs the user overrides beat an unverifiable external binding, and import re-introduces the alignment-judgment problem this slice avoids); the **graph front** and any non-relational source; **other outputs** (the metadata/SDD inventory; R2RML first as most judgeable); the **multi-project management shell**; **running the R2RML** for the user; **live database introspection** (this slice reads DDL/`.sql`).

---

## 20. Engine reference — pinned

The PFP demo is the engine of record, observable at the demo site (§1) and pinned — for stable independent development and acceptance testing — in the **Engine Interface Contract v0.1.1**, whose pin is content-addressable: engine commit · build/package digest · dependency-lock digest · fixture-manifest digest · expected-output digest · contract-schema version. The Interface Contract defines the callable `classify(canonicalSourceModel) → classifications` interface, the engine/local boundary, and the runtime-outcome truth table. **The Workbench fails explicitly if paired with an incompatible engine contract** — it never silently accepts changed engine behavior. Any engine change is a deliberate re-pin (new commit + contract-version bump + re-run of the engine-facing acceptance tests).

---

## 21. Testing protocol for the next round

Prior UX reviews were **simulated heuristic evaluations, not observed sessions**, and their scores are **not evidence of real-user success rates** — the signal is the findings. The next moderated study must **score "found an actual visible affordance" — not "imagined a plausible implementation"** (per task: *found actual control* / *correctly inferred intended behavior* / *invented a behavior not in the interface*), and test a **spread**: an advanced ontologist/R2RML engineer; a knowledge engineer with moderate R2RML; a database engineer with limited ontology background; an ontology-alignment specialist; a maintainer of an existing enterprise TBox; and a reviewer who approves mappings but does not author them.

---

## 22. Sequencing — the thinnest vertical first

Build the **vertical** before the richness and before completing every formalism: one table, one DDL-origin FK, one user-asserted FK — parsed to the canonical source model, `classify()`-ed by the pinned engine (§1, §20), written to the multi-decision ledger with per-facet provenance, projected to annotated R2RML with surviving `edge:` triples **and rendering the full evidence chain (§9.1)**, validated, end-to-end and edge-canonical. This proves the architecture (ledger → projections, two-stage conservation, per-facet provenance, machine-readable provenance, the bounded runtime claim, the honest projection). The remaining formalisms — the SHACL shape set, the digest chain, the exact id/canonicalization schemes, and the full Screen-3 and §9 rendering requirements across every surface — are then resolved against what the vertical teaches, rather than totalized in the abstract. The vertical coming first keeps the specification from formalizing semantics a running tool would prove wrong — which is the entire reason this product exists: to meet a real user, not to be perfected on paper.

---

*Companion: **Engine Interface Contract v0.1.1** — the callable interface, the engine/local boundary, the runtime truth table, and the content-addressable pin. Engine of record and functioning reference: the **Percept Formation Pipeline (PFP) demo** (§1), whose site URL is to be filled at the marked placeholder before independent development begins.*
