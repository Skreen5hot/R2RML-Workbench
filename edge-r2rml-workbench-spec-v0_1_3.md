# Edge R2RML Grounding Workbench — Product/Behavioral Specification · v0.1.3

**The first usable slice.** A secure, edge-canonical tool that turns a relational schema into R2RML a semantic engineer can read, run, and critique — winning trust through strict structural honesty.

---

## 0. What changed, and the scope of this revision (read first)

**v0.1.3 is a rendering-honesty pass — not a model change and not a layout redesign.** A UX prototype was built and put through two (simulated) expert reviews. Both **validated the architecture**: the four-stage journey, the table-centered workbench, work queues, root-blocker summaries, the semantic-model area, engine/reference separation, per-facet inspection, safe bulk actions, runtime-policy restraint, and the local/offline treatment — **nobody recommended restructuring anything** (§7). So the ledger (v0.1.2 §3), the conservation invariant (§4), the interface contract, and the journey are all **unchanged**.

**What the reviews found is one defect wearing four faces: the UI lets a user collapse a distinction the model worked hard to preserve.** v0.1.1→v0.1.2 fixed "honesty as badges" by making the ledger a rigorous, multi-dimensional model. The reviews found the ledger's *projection to the screen* re-flattens those dimensions into single ambiguous labels — the Local TBox shows one class while the artifact emits another; "Table is an Event" implies the table is the event; "Grounded/Accepted/Ready/Emitted" read interchangeably though they're four independent facts; "Engine → Engine · Accepted" compresses value-provenance and review-provenance into one unreadable token. **The model is honest; the render re-hides what the model separated.** This is the same defect class the project keeps catching — honesty real in the model, hollow on the surface — now one layer below where v0.1.2 fixed it: at UI rendering.

**The organizing principle:** *the urgent risk is now authority ambiguity, not workflow confusion.* v0.1.3 adds a **normative rendering layer** whose master requirement is one unmistakable evidence chain per decision (§1), with the four Priority-0 collapses (§2), the affordance-vs-inference gaps (§3), the trust-language corrections (§4), and layered terminology (§5) as its instances. **This is the first revision driven by feedback from a rendered artifact rather than from reading a spec** — the corrections are about how the honest model meets a human eye, not about whether the model is honest.

---

## 1. The master rendering requirement — the evidence chain (normative)

> **Every decision resource (v0.1.2 §3.2) MUST be able to render its full evidence chain, with no step collapsed into another:**
>
> **source evidence → semantic proposal → local projection → review action → current authoritative value → projection validity → emission state → generated R2RML component.**

This single requirement resolves nearly every Priority-0/1 finding, because each is a *collapsed step*. The chain maps directly onto ledger fields the model **already carries** — v0.1.3 requires the projection to *keep them separate on screen*, not to add data:

| Chain step | Ledger source (v0.1.2) |
|---|---|
| source evidence | `sourceElementId` + `structuralOrigin` (+ parse-ledger entry / assertion) |
| semantic proposal | the engine facet's `proposal {value, proposalOrigin=engine}` |
| local projection | the workbench facet's `proposal {value, proposalOrigin=workbench}` (IRI/template/datatype) |
| review action | `reviewState` (§2.4) |
| current authoritative value | `finalValue` + `finalDecisionActor` (§2.1) |
| projection validity | `projectionStatus` (§2.3) |
| emission state | `emissionState` |
| R2RML component | `edge:appliesTo` link (v0.1.2 §10.1) |

The summary badges (a chip, a status) remain — but any badge is a *summary of*, and drillable to, the full chain. **No badge may be the only representation of a multi-field fact.**

---

## 2. The four Priority-0 collapses — normative rendering requirements

### 2.1 Authority/lifecycle state on every local term; one current term across all surfaces (P0, most serious)
The Local TBox showed `commerce:OrderTransaction` while the emitted class was `example.org/commerce/Order`, with no indication which governs — undermining the user's ability to know *what the R2RML emits*, which is the tool's entire job. Required:
- **Every local semantic term renders an authority/lifecycle state:** `current-and-emitted` · `proposed` · `superseded` · `aliased` · `orphaned` · `reference-only`.
- **The artifact preview, decision inspector, and Local TBox MUST identify the same current term** for a given decision. A stale inventory copy is prohibited; each surface projects the decision resource's `finalValue`, not a cached label.
- **The Local TBox entry links to the decision resource controlling the emitted `rr:class`** (via `edge:appliesTo`). *(This is a ledger requirement surfacing as a rendering requirement: the authoritative value is a property of the decision resource, and every surface must project that one value.)*

### 2.2 Semantic classification applies to the row-referent, not the table (P0) — and a model-language sharpening
"Table frame kind: Event" invites the **ontological category mistake** that the SQL table is an event; the claim is that *each admitted row is proposed to denote an instance of an event-like category* — and this audience knows BFO and will notice. Required:
- Render "Table is an Event" as **"Proposed row-subject referent kind: Event"** (or "Each admitted row is proposed to denote: Order transaction event").
- **Model-language sharpening (not only UI):** the `frameKind` / `conceptCategory` decisions (v0.1.2 §3.2) classify the **row-subject referent**, not the table. The spec and the Engine Interface Contract state `frameKind`/`conceptCategory` as classifications *of the referent each admitted row denotes* — so the model and the label agree. *(This is a genuine correction: v0.1.2 named the facet on the table record without stating it classifies the referent.)*

### 2.3 Three independent status dimensions render distinctly (P0)
The model has them (v0.1.2 §3.4); the UI collapsed "Grounded/Accepted/Ready/Emitted" into interchangeable chips. A decision can be *semantically grounded, structurally valid, user-unreviewed, and eligible for emission* — **four different facts.** Required — three dimensions, rendered as distinct facets, never one merged chip:
- **Semantic status** — `grounded` · `ambiguous` · `ungroundable` · `user-overridden` · `unresolved` (from `semanticGroundability` + `reviewState`).
- **Projection status** — `valid` · `incomplete` · `invalid` · `warning` · `processor-tested`/`not-tested` (from `projectionStatus` + §13 conformance).
- **Emission status** — `emitted` · `annotated` · `blocked` · `excluded` (from `emissionState`).

### 2.4 Value-provenance separated from review-provenance (P0)
"Engine → Engine · Accepted" collapsed two of the three per-facet provenance fields (v0.1.2 §3.3). The reviews **disagreed** on this precisely because it's ambiguous — one read the intended chain, one asked "accepted by whom?"; the disagreement *is* the evidence. This is a §1.3 issue: if a user can't tell whether a *human reviewed* or a *policy auto-accepted*, a policy default reads as human judgment — the provenance-honesty violation the per-facet model exists to prevent. Required — render all of:
- **Proposal source** (`proposalOrigin`: PFP engine / workbench);
- **Proposed value**;
- **Final-value source** (`finalDecisionActor`: engine-proposal-retained / workbench / user);
- **Review action** (`reviewState`: **not-yet-reviewed** / **accepted-by-user** / **auto-accepted-by-policy** / **overridden**) — the ambiguity to kill;
- **Reviewer** (person or policy identifier);
- **Reason** (required for override);
- **Reviewed-at** (optional audit metadata).

---

## 3. The affordance-vs-inference gaps — normative affordances (P1)

The reviews' sharpest methodological finding: distinguish **found an actual control** / **correctly inferred the intended behavior** / **invented a plausible behavior not in the interface.** Review 2's enthusiasm was largely *inference*, not *found affordance* — which means the UI *implied* affordances it didn't *provide*. Each fix closes an imply-vs-provide gap:

### 3.1 Direct "Resolve identity" action on root blockers (P1)
The blocker hierarchy is correct (§7), but the repair was *inferred*, not *found* — no visible route. Required: a root blocker exposes a direct **"Resolve identity"** action revealing available primary / unique / user-asserted candidate keys, nullability, uniqueness basis, ordered composite components, structural warnings, the count of dependent decisions, and existing user overrides that would be affected. The user must not have to infer that the relevant table exists elsewhere.

### 3.2 Structural-validation evidence on asserted relationships (P1)
The prototype showed *origin* but not *evidence*. A user-asserted relationship renders a compact structural-validation summary — e.g. **"Columns exist · compatible SQL types · parent key unique · child nullable · data not inspected"** — and for composite FKs: ordered source columns, ordered target columns, arity match, referenced key, parent identity availability. This reinforces *validate structure, never claim data-truth* (v0.1.2 §5.2).

### 3.3 Conservation is traceable, not merely countable (P1)
The summary showed *counts*; "86 accounted-for" is not auditable without knowing *which 86*. The aggregate summary **opens an element-level manifest** (the complete-model export, v0.1.2 §11): per row — stable `sourceElementId`, `elementKind`, `structuralOrigin`, decision resources, semantic status, projection status, emission state, blocker (if any), generated R2RML component, and export location / decision-resource link. **The count is the summary; the manifest is the evidence.**

### 3.4 Reference candidates reframed as unaccepted comparison results (P1)
The "reference candidate" presentation resembled an *inferred alignment*. Required wording: **"unaccepted comparison result."** Each states: source reference library, match/retrieval method, evidence, whether ranking is meaningful, current acceptance state, and intended mapping relation — where **the user chooses the relation explicitly** (exact equivalence / subclass / broader / narrower / close match / replacement / no relationship). **Displaying a nearby term must not imply alignment.**

---

## 4. Trust-language corrections — the over-claims a sympathetic user believed (adopt all)

The reviews' most valuable section is where the *enthusiastic* reviewer over-trusted; each is a place the UI let a user believe something stronger than true — the project's signature defect at the trust-language level:

- **DDL is parsed, not certain.** Replace "knows with absolute certainty what was declared" with **"attests to what it successfully parsed from the *supplied DDL artifact*"** — connected to the parse ledger (§5.1). It cannot attest the file is complete, current, or matches the deployed database. Repeat "supplied DDL artifact"; link the claim to the parse ledger.
- **The engine classifies; it does not gatekeep.** "Logical gatekeeper enforcing structural constraints" blurs the contract: the **engine provides semantic classifications**; the **workbench validates schema assertions and R2RML projection**; SHACL/local validators enforce ledger/projection constraints. The Engine Reference panel states this boundary explicitly.
- **Content fingerprint, not "verified untampered."** A locally-computed digest is a **content fingerprint**; it proves non-tampering only against an *independently trusted* digest/signature. The UI says **"content fingerprint"**, not "verified untampered," unless a trusted external digest has actually been validated. *(This is an honesty issue of the exact project type — claiming a guarantee, "untampered," the artifact cannot make; it can fingerprint, not verify-against-trust.)*
- **Passive references — selection effect made explicit.** Selecting an external comparison result must state which it does: **not available in this slice** / **copies an IRI** / **creates an explicit alignment decision** / **changes the emitted `rr:class`.** It must not remain implicit — it is the boundary between this slice (local projection) and the deferred slice (external alignment, §18).

---

## 5. Terminology — layered, not dumbed-down

Both reviewers understood the internal terms, but one was portrayed as unusually product-aligned. For a shipping product, accessible labels help — **but several internal terms carry precision the "friendly" term loses, and this audience is best positioned to value that precision.** So: **layer, don't replace.** User-facing label on the surface; the precise term + definition in a tooltip/inspector; the precise term in the ledger, export, and spec.

| Internal term | User-facing label | Layering rule |
|---|---|---|
| Edge Drop | **Load Schema** | full rename (no precision lost) |
| Honest Topology | **Review Source Structure** | full rename |
| Edge-canonical | **Local project model** | full rename (UI); "edge-canonical" in docs |
| Fixture baseline | **Engine test baseline** | full rename |
| **Witnessed identity** | **Subject identity basis** | **layer — tooltip MUST carry the real definition** (mint from the witnessed business key; coreference iff same key) |
| **Modality** | **Required or optional frame slot** | **layer — tooltip MUST carry the real definition** (constitutive vs. accidental; "required/optional" is its shadow, not the thing) |

The two layered terms (`witnessed identity`, `modality`) are flagged because collapsing them to their shadows in a tool *for ontologists* would lose exactly the precision the audience can appreciate — and both remain the authoritative terms in the ledger/export.

**Frame-slot vs. BFO-role (P2).** Where the UI describes `Orderer → Customer party`, use **frame role / frame slot / participant slot**; reserve **"BFO Role"** for a realizable entity actually modeled as a BFO role. (Connects to the ontologist's `CustomerRole`→`OrdererRole` finding; this audience will notice the ambiguity.)

---

## 6. Screen-3 rendering (refines v0.1.2 §16, unchanged in structure)

The dependency-aware, table-centered organization, blocked-cascade summarization, constrained bulk actions, and stale-override impact preview from v0.1.2 §16 are **unchanged** — v0.1.3 only requires that each rendered decision within them carries the evidence chain (§1), the three distinct status dimensions (§2.3), and the full provenance (§2.4), and that root blockers carry the direct action (§3.1). Bulk actions still never auto-accept ambiguous semantic classifications, asserted structures, identity decisions, or modality changes (the reviews jointly confirmed this boundary).

## 7. Explicitly preserved — the validated architecture (do NOT change)

Both reviews jointly support retaining, and v0.1.3 does not touch: the four-stage journey; the table-centered workbench; work queues; root-blocker summaries; the semantic-model area; the separation of the active pinned engine from passive references; Local TBox visibility; per-facet decision inspection; safe bulk-action concepts; the annotated R2RML preview; runtime-policy limitation language; the local/offline visual treatment. **v0.1.3 is corrective rendering, not redesign.**

## 8. Testing protocol for the next round (normative for the study, not the build)

The two reviews are **simulated heuristic evaluations, not observed sessions**, and both "participants" were near-identical advanced-ontology / BFO-sympathetic experts — so their scores (≈4.0/5, ≈4.83/5; 8–10/10 likelihood) are **not evidence of real-user success rates.** The signal is the *findings*, not the numbers. The next moderated study MUST:

- **Score "found an actual visible affordance" — not "imagined a plausible implementation."** For each task, record: *found actual control* / *correctly inferred intended behavior* / *invented a behavior not in the interface* (§3).
- **Test a spread, not near-clones:** an advanced ontologist/R2RML engineer; a knowledge engineer with *moderate* R2RML; a **database engineer with *limited* ontology background**; an ontology-alignment specialist; a maintainer of an existing enterprise TBox; and **a reviewer who approves mappings but does not author them.**

This protocol is how the *next* round of feedback stays honest — the same read-the-artifact discipline applied to reading *users*, not just bytes.

---

**Net.** v0.1.3 keeps the v0.1.2 model, the interface contract, and the journey unchanged, and makes the **projection as honest as the model**: one unmistakable evidence chain per decision (§1), the four Priority-0 collapses rendered as distinct facts (§2), the affordance-vs-inference gaps closed with real controls and traceable evidence (§3), the trust-language over-claims narrowed to what the artifact can attest (§4), and internal terms layered rather than dumbed-down (§5). The architecture both reviews validated is preserved; the surface stops re-hiding what the ledger separates. This is the first revision shaped by contact with a rendered artifact — and the corrections are all of one kind: **make the honest model unmistakable to a human eye.**
