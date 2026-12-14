# KEE Specification v0.14.0 — Annex B: Eidos Framework Specification v0.4.0-alpha (Informative)

Status: Informative annex to `docs/specs/KEE-Specification-v0.14.0.md`\
Version: 0.14.0\
Date: 2026-12-08

---

## B.0 What this annex is

This annex carries the Eidos Framework Specification v0.4.0-alpha, the entity and agency layer of KEE, as a part of the KEE Specification. Everything below the rule that follows this section is that specification copied without change: its section numbers, its requirement identifiers (EFS-001 to EFS-064) and its wording are kept exactly as they were published, so that a citation of "Annex B, Section n" means Eidos Section n.

**Nothing in this annex creates an obligation on an implementation.** The annex is Informative at v0.14.0. The words "Normative" and "Current baseline" in the copied text describe its standing when it was published as a separate specification and do not govern here; where this annex and the specification differ, the specification controls. The annex is outside the public normative API (`normative-api/v0.12.0.json`). A later release may promote it on the evidence rule used for profiles.

The ADR identifiers and the `docs/` paths that the copied text cites refer to the Eidos repository (`KnoEdg/eidos`), which is retained as the historical record of this text; an ADR number in the copied text is that repository's own, and not the KEE decision of the same number. The exceptions are the copied text's citations of KEE Specification v0.11.0, its annex and its public API manifest, which name the KEE repository and are superseded by the corresponding v0.12.0 files, and its mention of an earlier KEE version in a historical remark. The copied text's statement that the Eidos specification is versioned separately from KEE, and its statements of KEE profile statuses, describe the time it was published: where they differ from the specification, the specification controls.

---

# Eidos Framework Specification v0.4.0-alpha

> **Status:** Current baseline. Supersedes v0.3.0-alpha, which is retained unchanged as historical normative provenance beside v0.1.0-alpha.  
> **Classification:** Normative  
> **Version:** 0.4.0-alpha  
> **SemVer classification:** MINOR relative to v0.3.0-alpha (Section 19; ADR-0010 item 5): a re-declaration of the KEE dependency to a later KEE MINOR release. EFS-001 through EFS-064 are carried with identical text and section; no requirement is added, removed or redefined; no candidate's status changes; no decision is newly integrated. Section 0 states the compatibility argument.  
> **Date:** 2026-10-20 (designated)  
> **Version provenance:** Derived from v0.3.0-alpha (designated and published 2026-10-06). The number is MINOR because Section 19 classifies a KEE re-declaration as MINOR and excludes it from PATCH; EFS-052 keeps v0.3.0-alpha unedited.  
> **KEE baseline:** `KnoEdg/kee` KEE Specification v0.11.0 (`docs/specs/KEE-Specification-v0.11.0.md` with its informative annex `docs/specs/KEE-Specification-v0.11.0-release-governance-annex.md`, published 2026-10-13 at tag `v0.11.0`; canonical identifier `https://w3id.org/kee`; public API manifest `normative-api/v0.11.0.json`). The compatibility review for this re-declaration is `docs/release/Eidos-v0.4.0-alpha-kee-compatibility-evidence.md`, summarized in this version's publication record, `docs/release/Eidos-v0.4.0-alpha-publication.md`.  
> **Controlling decisions:** ADR-0001 through ADR-0011 (Section 20)  
> **Supersedes:** `docs/specs/Eidos-Framework-Specification-v0.3.0-alpha.md`  
> **Superseded by:** None  
> **Normative effect:** Re-declares the KEE dependency that EFS-003 binds Eidos work to, from KEE v0.10.0 to KEE v0.11.0, and updates the KEE citations accordingly. It carries every requirement and every integrated decision of v0.3.0-alpha unchanged (ADR-0001 through ADR-0011, Section 20). Uppercase normative language governs Eidos work and conformance claims against this version.

## 0. Document status and normative language

This document is the third published Eidos Framework Specification baseline; it takes effect as stated in Section 19 (ADR-0011 item 7). Under Section 19 and ADR-0010 it is a Semantic Versioning MINOR release relative to v0.3.0-alpha: every requirement of v0.3.0-alpha (EFS-001 through EFS-064) is carried with byte-identical text and section, no requirement is added, and the declared KEE dependency moves from KEE v0.10.0 to KEE v0.11.0. The compatibility review is `docs/release/Eidos-v0.4.0-alpha-kee-compatibility-evidence.md` (EFS-063).

The compatibility argument is summarized here and in this version's publication record. KEE v0.11.0 is a MINOR release over v0.10.0 carrying three conformance-behaviour changes: a review-status check on four governance-record classes (KEE §9.2; reporting at v0.11.0, rejecting from v0.12.0), closed value slots on point-in-time query records and retrieval results (KEE §14.2, §14.5; rejecting from v0.11.0), and a reporting-only guard on the Assertion Metadata lifecycle slot (KEE §16.4) that rejects nothing. The first two fall on Draft / Non-Normative profiles outside KEE's public normative API, four of which Eidos work composes (Section 7); the third changes no conformance outcome. KEE §7.0 and §7.1, the shared-dimension ownership and non-collapse rules EFS-013 reuses, are byte-identical to v0.10.0, and no profile status changed. Eidos requires no structural conformance (EFS-046, Section 17), so no Eidos-conformant implementation must change; an implementation that additionally claims one of the affected KEE profiles must satisfy KEE's obligation, which is KEE's and not Eidos's (Section 16). No KEE term any published Eidos artifact uses exists to be retired. KEE v0.10.0 §20.1 and §20.2, which v0.3.0-alpha cited, are at v0.11.0 Section 20 and the annex's §A.9.1 and §A.9.2, with their text intact. Every KEE path this version cites resolves in the public `KnoEdg/kee` repository at tag `v0.11.0`.

It is deliberately small in semantic scope. It establishes a framework contract, not an entity, identity, continuity, sovereignty, or agency model.

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to be interpreted as described by RFC 2119 and RFC 8174 when, and only when, they appear in uppercase.

A conformance claim against this alpha baseline is the claimant's own declaration under Section 17. Publication of this baseline follows ADR-0002 and `docs/governance/PUBLISHING_WORKFLOW.md`; it does not review, endorse, or certify any claim.

## 1. Purpose

Eidos is the sovereign entity and agency layer of KEE. This is an inherited and explicitly qualified architectural label. It is not, by itself, a normative definition of sovereignty, entity qualification, agency, autonomy, identity, privacy, control, ownership, authority, responsibility, continuity, or legal personhood.

KEE v0.11.0 §5 describes Eidos as "the responsibility boundary for entity, agency, sovereignty, intent, identity, responsibility, policy, decision, and continuity concerns" and states that the KnoEdg and Eidos boundaries "SHALL NOT be interpreted as mandatory KEE-owned ontology layers or as requiring every conforming artifact or profile to instantiate KEE-owned semantic layers for identity, agency, provenance, policy, credentials, time, evidence, or decisions." This specification keeps the historical label as a name and adopts KEE's description as the architectural position.

This specification governs how Eidos work:

- composes current KEE capabilities;
- references externally owned results and domain determinations;
- preserves source-native meaning and qualification;
- prevents semantic collapse across similarly named concepts;
- introduces and governs Eidos-originating artifacts;
- advances extensions only after adoption, composition, and profiling are shown insufficient;
- declares conformance without claiming validation outside Eidos or KEE authority.

**EFS-001:** Eidos artifacts claiming conformance to this specification MUST identify this specification version and the applicable KEE specification baseline and amendments.

**EFS-002:** An Eidos artifact MUST NOT claim that conformance to this specification establishes truth, real-world identity, legal status, privacy, continuity, authority, authorization, ownership, responsibility, autonomy, intent, or policy compliance unless an explicitly identified external authority owns and establishes that result.

## 2. Position within KEE

KEE is the combined KnoEdg + Eidos framework. KEE v0.11.0 §0: "KnoEdg and Eidos are architectural responsibility boundaries, not mandatory duplicate semantic layers." KEE v0.11.0 §21 defines Eidos as that responsibility boundary and states that "The Eidos specification is versioned separately and is not part of the KEE normative contract"; this specification relies on that statement: Eidos declares its KEE dependency (EFS-003, EFS-063), and KEE declares none on Eidos. KnoEdg is the responsibility boundary for epistemic-governance and organizational-memory concerns. Eidos is the responsibility boundary for entity, agency, sovereignty, intent, identity, responsibility, policy, decision, and continuity concerns, developed under KEE's prior-art-first, compositional, profile-based discipline.

ADR-0004 (accepted 2026-07-31) chose the words "a KEE layer, not a new ontology" against KEE v0.7.2's "sovereign entity and agency layer". KEE's own move from "layer" to "responsibility boundary" is recorded in this version's publication record as a review trigger for ADR-0004, not as a silent change to that decision. The two framings agree on what matters here: Eidos is not an ontology and owns no mandatory semantic layer.

Eidos is not a separate framework competing with KEE and is not an ontology merely because its work may reference ontologies, vocabularies, identifiers, credentials, legal concepts, agent models, or knowledge-representation standards.

**EFS-003:** Eidos work MUST remain compatible with the declared KEE baseline and MUST identify any known incompatibility.

**EFS-004:** Eidos MUST NOT redefine a KEE-owned capability within Eidos vocabulary, profiles, schemas, predicates, protocols, conformance layers, or implementation mechanisms.

**EFS-005:** The terms `sibling` and `descendant` MUST NOT be used to claim KEE-wide architectural standing unless accepted by KEE governance. An Eidos-controlled subordinate artifact MAY state only the standing recognized by Eidos and the declared KEE baseline.

## 3. Scope

This specification governs:

1. Eidos framework artifact hierarchy and status;
2. KEE capability composition;
3. external responsibility boundaries;
4. source qualification and non-collapse;
5. treatment of Eidos-originating references, assertions, mappings, and imported external results;
6. privacy and disclosure claims at the framework boundary;
7. identity, identifier, representation, and referent separation;
8. continuity non-adjudication;
9. software-agent and operational-identity boundaries;
10. conformance declarations;
11. extension and research-gap gates;
12. versioning, amendments, supersession, and publication.

This baseline does not accept a residual Eidos profile, new vocabulary, schema, predicate set, protocol, or implementation mechanism.

## 4. Non-goals

Eidos does not define, through this specification:

- a universal Eidos root or a universal class of entities;
- an upper ontology or neutral ontology-integration abstraction;
- an Eidos ontology;
- an identity, identifier, continuity, sovereignty, legal-person, responsibility, operational-identity, workload, or AI-agent model;
- a universal taxonomy of humans, organizations, software, collectives, devices, works, records, pseudonyms, accounts, or representations;
- identity proofing, enrollment, authentication, federation, credential issuance, credential status, registry resolution, or assurance evaluation;
- runtime authorization, access control, policy evaluation, policy enforcement, or a policy language;
- key, wallet, credential, or deployment custody;
- privacy, consent, minimization, selective disclosure, unlinkability, confidentiality, or lawful-processing enforcement;
- legal identity, personhood, status, capacity, ownership, liability, authority, responsibility, or succession adjudication;
- workload attestation, trust-domain operation, deployment identity, or service-account semantics;
- universal continuity criteria for any legal, archival, organizational, deployment, software, biological, or other domain;
- a graph model, serialization, storage engine, query language, transport, blockchain requirement, DID requirement, VC requirement, RDF requirement, or mandatory identifier method;
- a duplicate of any KEE profile or conformance system.

**EFS-006:** No Eidos artifact MAY imply that an item excluded by this section is supplied by Eidos conformance.

## 5. Artifact hierarchy and authority

Eidos uses the following artifact hierarchy:

| Artifact | Default classification | Normative role |
|---|---|---|
| Versioned framework specification | Normative when explicitly designated | Integrated Eidos framework baseline |
| Normative amendment | Normative when explicitly designated | Additive change to a named specification baseline |
| Accepted profile | Normative only when integrated and designated | Bounded capability or domain composition |
| Conformance artifact | Normative only to the extent designated by its controlling specification or profile | Declares or checks a stated conformance layer |
| ADR | Accepted architectural decision | Pending integration until incorporated into a specification or amendment |
| Research brief or report | Informative | Evidence and analysis; never normative by presence alone |
| Example or fixture | Informative unless explicitly designated otherwise | Demonstration or validation input |
| README, TODO, plan, session, or transcript | Informative or historical | Orientation, planning, or provenance |

**EFS-007:** Every Eidos artifact that makes current-state or conformance claims MUST declare its status, classification, applicable Eidos and KEE baselines, and normative effect.

**EFS-008:** An accepted ADR MUST NOT be represented as an integrated normative requirement until a versioned specification or normative amendment incorporates it.

**EFS-009:** Research, examples, implementations, and repository presence MUST NOT be treated as normative merely because they support, resemble, or precede a normative artifact.

## 6. Development and prior-art adoption discipline

Eidos follows:

```text
Adopt -> Compose -> Profile -> Extend -> Research Gap
```

The evidence-bearing workflow is:

```text
Research Brief -> ADR -> Specification Update or Amendment -> Profile or Implementation
```

A narrow clarification MAY begin from accepted evidence and existing ADRs when it introduces no new semantic or implementation construct.

**EFS-010:** Before introducing an Eidos-specific primitive, term, class, predicate, field, schema, protocol, state, model, profile, conformance construct, or implementation mechanism, the proposer MUST document:

1. the relevant external standards and KEE capabilities reviewed;
2. what can be adopted directly;
3. what can be composed;
4. whether documentation or a crosswalk is sufficient;
5. why a narrow profile is insufficient;
6. the exact interoperability or conformance gap that remains;
7. the implementation or independent-consumer evidence for that gap;
8. explicit non-goals and non-collapse boundaries.

**EFS-011:** A profile MUST NOT be used to bypass the evidence burden for a new primitive or to duplicate a KEE-owned capability.

**EFS-012:** A research gap MUST remain a research gap until a governed decision accepts a bounded response. Absence of one universal standard does not itself establish an Eidos gap.

### 6.1 Composite-only acceptance (ADR-0009)

The `Extend` and `Research Gap` steps remain available, but their output is constrained. Eidos is a KEE responsibility boundary, not an ontology (ADR-0004), and does not own foundational primitives; a gap that no composite can express belongs to KEE governance (ADR-0005) or stays an open question. ADR-0009's prior-art audit of BFO, DOLCE, UFO/gUFO, and SUMO supports this: mature upper ontologies do not converge on shared primitives, so an Eidos-invented primitive would add one more axiomatic choice rather than settle one. The audit is supporting evidence, not proof that no primitive could ever carry interoperability value (ADR-0011 item 6). This constraint does not apply to the framework contract itself, which is procedural and makes no claim about what entities, agents, or referents exist.

**EFS-056:** An accepted Eidos capability MUST be a composite: an adopted standard, a composition of adopted standards, a KEE-owned capability, a profile, a crosswalk of already-adopted concepts, or a bounded extension to an adopted vocabulary's own extension points. It MUST NOT be a new, self-standing ontological primitive, root class, bearer category, or axiom.

**EFS-057:** A documented, evidence-backed gap that cannot be expressed through any composite MUST be escalated as a KEE-level architectural question under ADR-0005 or retained as an open research question. It MUST NOT be resolved by defining an Eidos-specific primitive.

### 6.2 XwkOnt as a non-normative prior-art reference (ADR-0008)

Eidos documentation, research, ADRs, and candidate-evidence work, including EFS-010 reviews, MAY use XwkOnt `ontology-core-v0.3.0`, through `docs/glossary/xwkont-crosswalk.md`, for concept comparison against upper-ontology prior art and for corroborating a Non-Goal with a confirmed negative finding, alongside and never instead of Eidos's own review.

**EFS-058:** XwkOnt MUST NOT be treated as a controlling ontology, required import, conformance dependency, schema or shape dependency, vocabulary source, or required implementation component for Eidos unless a future accepted ADR introduces that stronger dependency.

## 7. KEE capability reuse

The declared KEE baseline owns:

- governed artifact identity and managed granularity;
- assertion identity and metadata attachment;
- provenance, attribution, derivation, and responsible activity;
- responsible agent and performed role;
- authority basis, scope, assignment, delegation, expiration, revocation, and contestation for governed knowledge actions;
- temporal qualification, validity, recording history, and historical reconstruction dimensions;
- governance transitions;
- challenge, contradiction, and non-destructive competing history;
- lifecycle, deprecation, supersession, retirement, archival preservation, and organizational memory;
- scope and context separation;
- specification and profile declarations;
- layered conformance;
- explicit delegated software-agent authority over governed knowledge artifacts.

**EFS-013:** Eidos-originating governed artifacts MUST reuse the applicable KEE owner for each shared dimension.

**EFS-014:** An artifact that omits an applicable KEE capability MUST declare the omission and MUST NOT imply the omitted dimension was satisfied.

**EFS-015:** Use of a Draft or Draft / Non-Normative Design Note KEE profile MUST preserve its declared status. Eidos MUST NOT promote a KEE profile by reference or describe it as an accepted conformance standard.

At KEE v0.11.0 the ownership above corresponds to the shared-dimension ownership contract of KEE §7.0 and the seventeen non-collapse rules `NC-01` through `NC-17` of KEE §7.1, both unchanged from v0.10.0. Of the KEE profiles Eidos work has composed, only the Assertion Metadata Profile is Accepted / Normative; the Authority and Delegation, Artifact Identity and Granularity, Governance Transition, Historical and Bitemporal Querying, Contradiction Records, and Lifecycle Crosswalk Profiles are Draft / Non-Normative, and the Organizational Memory Profile is Draft (KEE §19, which promotes no profile at v0.11.0). EFS-015 applies to each.

## 8. External responsibility boundaries

External systems and domain authorities retain responsibility for:

- identity proofing and enrollment;
- identifier and registry issuance or resolution;
- credential issuance, status, revocation, assurance, and legal recognition;
- authenticator binding, authentication, and federation;
- runtime authorization and access-control decisions;
- policy evaluation and enforcement;
- custody of keys, wallets, credentials, accounts, and deployments;
- privacy, consent, minimization, selective disclosure, unlinkability, confidentiality, and lawful-processing enforcement;
- legal identity, personhood, status, capacity, ownership, liability, authority, responsibility, and succession adjudication;
- workload attestation, trust-domain operation, deployment identity, and service-account semantics;
- domain continuity criteria.

**EFS-016:** Referencing or governing a record of an external result MUST NOT transfer ownership of the external function to Eidos or KEE.

**EFS-017:** A claim based on an external result MUST identify the source system or authority, result type, applicable version or policy when known, scope, relevant jurisdiction or trust domain, time, status, and unresolved limitations needed to interpret the claim.

**EFS-018:** Eidos and KEE conformance MUST NOT be represented as conformance to an external identity, credential, security, privacy, legal, registry, attestation, or continuity regime.

## 9. Source qualification

A source-qualified reference or assertion preserves the conditions under which its source gives it meaning. Qualification is not a new universal model; it is an obligation to avoid silently broadening a source-native claim.

**EFS-019:** When material to interpretation, an Eidos artifact MUST preserve or explicitly reference:

- source and authoritative location;
- source version and status;
- identifier method, registry, vocabulary, schema, policy, or governing regime;
- scope and context;
- relevant jurisdiction, trust domain, deployment, or organizational boundary;
- valid, asserted, observed, recorded, reviewed, expired, revoked, superseded, retired, or archived time;
- confidence, ambiguity, conflict, dispute, and unresolved-reference status as supplied by the owning source.

**EFS-020:** Missing qualification MUST remain visible. An implementation MUST NOT replace an unknown source, version, scope, status, time, or authority with an inferred universal meaning.

**EFS-021:** Shared spelling, matching labels, reciprocal links, common controllers, common credentials, or co-occurrence MUST NOT establish semantic equivalence across sources.

## 10. Non-collapse contract

Eidos artifacts MUST preserve distinctions whenever the distinguished concepts are present or material. At minimum, the following MUST NOT be silently collapsed:

1. referent, identifier, name, alias, pseudonym, account, credential, controller, holder, custodian, operator, service, deployment, and representation;
2. identity, identification, proofing, authentication, authorization, authority, responsibility, provenance, control, custody, possession, ownership, consent, and legal status;
3. provenance, authority, correctness, confidence, trust, evidence strength, lifecycle state, scope, and context;
4. agent kind, performed role, delegated authority, runtime capability, intent, autonomy, personhood, and liability;
5. operational identifier, workload credential, service account, deployment, software version, and organizational identity;
6. artifact persistence, record retention, identifier persistence, referent existence, and entity continuity;
7. continuity, equivalence, succession, replacement, merger, split, renaming, control change, and source-specific matching;
8. structural validation, profile-semantic conformance, procedural evidence, governance acceptance, interoperability, and real-world validity.

**EFS-022:** Where a representation cannot preserve a required distinction, the artifact MUST disclose the loss and MUST NOT claim semantic or interoperability conformance for that distinction.

Informative cross-reference to KEE v0.11.0 §7.1. Where an Eidos distinction above and a KEE non-collapse rule name the same separation, the stable KEE identifier may be cited: item 2 composes with `NC-01`, `NC-02`, and `NC-03`; item 3 with `NC-04`, `NC-05`, `NC-06`, `NC-07`, and `NC-15`; item 4 with `NC-13`; item 6 with `NC-10`; item 8 with `NC-12`. `NC-14` (accepted decision versus specification integration) corresponds to EFS-008 rather than to any item here. Items 1, 5, and 7 name entity-side distinctions that KEE's rules do not enumerate. The identifiers add no obligation (KEE §7.1), and an Eidos artifact that does not use them is not deficient.

## 11. Eidos-originating artifacts in KEE governance

Eidos may originate framework documents, references, mappings, assertions, examples, or future accepted profiles. Once treated as governed knowledge artifacts, they compose into KEE governance at an explicit managed granularity.

**EFS-023:** An Eidos-originating governed artifact MUST identify its managed unit and MUST NOT assume that an artifact, version, statement occurrence, named graph, container, retrieval chunk, representation, and referent are identical.

**EFS-024:** Such an artifact MUST declare the applicable KEE baseline and profiles and SHOULD include applicable provenance, time, scope, lifecycle, authority, challenge, and history through their KEE owners.

**EFS-025:** Revision, challenge, deprecation, supersession, retirement, or archival treatment MUST preserve non-destructive history to the extent required by KEE and applicable law or policy. A required deletion, redaction, restriction, or tombstone MUST be disclosed through the governing implementation's policy and MUST NOT be disguised as semantic equivalence or absence.

## 12. References, assertions, mappings, and external results

A reference points to a source-identified resource or result. An assertion states a proposition attributable to a source or activity. A mapping expresses a qualified relationship between source concepts or references. None of these, by type alone, proves the substance it records.

**EFS-026:** A reference MUST NOT be treated as proof that its target exists, resolves, is current, is authoritative, or has the meaning expected by the consumer.

**EFS-027:** An assertion MUST remain attributable, time-qualified where relevant, and contestable. Governance standing MUST NOT be silently converted into truth or legal validity.

**EFS-028:** A mapping MUST identify its source and target regimes, relation asserted, direction, scope, version, status, provenance, and known loss or ambiguity. It MUST NOT claim global equivalence unless the cited owning regimes support that exact claim.

**EFS-029:** Imported external results MUST retain source-native status and limitations. Expiry, revocation, ambiguity, conflict, dispute, failed resolution, and unknown version MUST remain observable.

## 13. Privacy and disclosure boundary

Eidos permits pseudonymous, scoped, local, or otherwise privacy-preserving references when compatible with the selected external regime and domain requirements. This permission is not a privacy guarantee.

**EFS-030:** Eidos artifacts SHOULD minimize disclosure of real-world identity and sensitive linking information consistent with their governed purpose.

**EFS-031:** A pseudonymous reference MUST NOT be treated as anonymous, unlinkable, verified, legally recognized, controlled by one actor, or persistent across contexts without external evidence establishing the specific claim.

**EFS-032:** References to consent, privacy policy, selective-disclosure result, confidentiality control, or lawful-processing basis MUST identify the external owner and MUST NOT be represented as enforcement by Eidos or KEE.

**EFS-033:** Conformance declarations MUST disclose material privacy and disclosure assumptions and MUST distinguish structural reference handling from real-world privacy properties.

## 14. Identity, identifier, representation, and referent separation

This specification does not select a universal referent class, identifier method, identity proofing method, credential system, or representation model.

**EFS-034:** An Eidos artifact MUST state whether each material reference denotes or identifies a source-defined referent, identifier record, credential subject, account, representation, artifact, service, deployment, or other source-defined object when that distinction is known.

**EFS-035:** Unknown referent type or unresolved denotation MUST remain unknown. It MUST NOT be normalized to `entity` as a universal Eidos root.

**EFS-036:** Alias, alternate identifier, pseudonym, shared name, shared controller, reciprocal link, or credential subject relation MUST NOT imply global identity or equivalence.

## 15. Continuity non-adjudication

Continuity criteria are domain-specific. KEE can govern assertions and histories concerning continuity, but Eidos does not determine whether a human, organization, software system, workload, legal person, record, deployment, or other referent continues to be the same.

**EFS-037:** A continuity, discontinuity, succession, merger, split, renaming, replacement, or control-change claim MUST identify its source, criteria or governing regime, scope, time, provenance, and contestability to the extent available.

**EFS-038:** Persistence of an identifier, credential, account, record, artifact, controller, key, service name, or deployment MUST NOT establish referent continuity.

**EFS-039:** Eidos conformance MUST NOT be represented as legal, archival, organizational, operational, software, biological, or other domain continuity adjudication.

## 16. Software-agent and operational-identity boundary

KEE is source- and consumer-neutral. A human, organization, software process, AI system, instrument, or hybrid workflow may perform a provenance-bearing role. Actor type alone neither privileges nor disqualifies an artifact.

KEE owns representation of explicitly delegated software-agent authority over governed knowledge actions. Operational identity systems own workload credentials, attestation, trust domains, runtime authorization, and deployment semantics.

**EFS-040:** Agent kind, performed role, responsible activity, delegated governance authority, operational credential, runtime authorization, intent, autonomy, and legal responsibility MUST remain distinct.

**EFS-041:** Authentication, possession of a credential, control of a key, execution of an action, authorship, or provenance MUST NOT imply authority or responsibility.

**EFS-042:** Redeployment, credential rotation, service-account reuse, model update, process restart, or identifier persistence MUST NOT establish software-agent, workload, organizational, or legal continuity.

**EFS-043:** Eidos MUST NOT define an operational-identity model, workload model, AI-agent taxonomy, authentication protocol, authorization engine, or policy-enforcement model absent a separately accepted evidence path satisfying Section 6.

Under KEE v0.11.0 §12.3 (the obligation and its `sh:Violation` severity date from v0.10.0), a grantee of governance authority that is not itself a `prov:Person` or `prov:Organization` must resolve through its declared delegation chain to such an accountable root, and the KEE reference shape reports failure at `sh:Violation`; the owning Authority and Delegation Profile remains Draft / Non-Normative. That obligation is KEE's. Eidos neither adds to it nor waives it. An Eidos artifact that claims a KEE structural authority result for a non-person agent reports that result under KEE's rules and EFS-015.

## 17. Conformance model

Eidos inherits KEE's layered conformance approach and does not create a parallel conformance hierarchy.

A declaration against this baseline may report:

- **documentary** — required declarations, qualifications, boundaries, and disclosures are present;
- **structural** — a selected representation satisfies declared machine-checkable constraints;
- **profile-semantic** — selected profiles preserve their defined distinctions and relations;
- **procedural** — required activities or workflow evidence occurred;
- **governance** — required authorization or policy evidence is present and accepted by the declaring implementation;
- **interoperability** — an independent consumer can interpret or exchange the artifact without private assumptions.

Documentary is an Eidos reporting label for this baseline, not a new KEE conformance level. KEE conformance levels and accepted profile status remain governed by KEE.

**EFS-044:** A conformance declaration MUST identify the Eidos version, KEE baseline and amendments, selected KEE profiles and their statuses, representation, validation assets and versions, implemented optional dimensions, external dependencies, implementation-specific policy, known limitations, and evidence for each claimed layer.

**EFS-045:** A declaration MUST NOT claim a layer for which it provides no identified evidence.

**EFS-046:** Structural validation MUST NOT be represented as proof of semantic correctness, procedure, governance authority, interoperability, privacy, legal validity, continuity, or truth.

**EFS-047:** Use of a vocabulary, format, identifier method, or KEE profile term MUST NOT by itself establish conformance.

## 18. Extension and research-gap gates

Three candidates remain unresolved and unaccepted:

1. bounded entity-reference crosswalk guidance;
2. identifier, alias, pseudonym, name, and representation crosswalk guidance;
3. continuity-assertion interchange.

Each candidate's non-advancement was confirmed on 2026-08-01 by a self-review, a pilot, and a blind reading, and the first candidate was re-examined by two experimental-artifact consumer rounds (2026-08-01 and 2026-08-10). None produced the reproducible failure EFS-050 requires. The evidence records are not published. Unaccepted means not accepted, not rejected permanently.

**EFS-048:** No unresolved candidate MAY be described as an accepted Eidos gap, profile, capability, or roadmap commitment.

**EFS-049:** A candidate MAY advance only when concrete exchange or implementation evidence shows that documentation, source qualification, existing standards, and KEE composition are insufficient.

**EFS-050:** Advancement requires evidence from at least two implementations or one implementation and an independent consumer, a reproducible interoperability or conformance failure, explicit managed units, and a demonstrated need for a bounded normative response.

**EFS-051:** Even when EFS-050 is met, the response MUST re-enter the `Adopt -> Compose -> Profile -> Extend -> Research Gap` path and follow the governed research, ADR, specification, and validation workflow.

### 18.1 Experimental representations (ADR-0006)

Section 22 of v0.1.0-alpha read that machine-checkable schemas or shapes "are appropriate only after a representation and accepted residual profile justify them." Applied literally, that created a bootstrapping bind: no evidence without a representation, no representation without evidence. ADR-0006 resolved it for one bounded case, mirroring `KnoEdg/kee`'s practice of building shapes for still-Draft profiles.

**EFS-059:** An experimental, non-normative, machine-checkable representation for an unresolved candidate MAY exist only for the purpose of soliciting the evidence EFS-050 requires. It MUST be labelled experimental and non-normative with no compatibility or stability guarantee, MUST be kept outside any location or status marker implying accepted or normative standing, MUST adopt or compose its fields from an existing self-review analysis already produced for that candidate per EFS-010 rather than invent them for the artifact, and its accompanying documentation MUST state plainly that its existence does not constitute candidate advancement and does not by itself satisfy EFS-048 through EFS-051. It MUST NOT be represented otherwise.

**EFS-060:** An independent-consumer exercise against such a representation MUST NOT be counted toward EFS-050 unless the consumer is independent of the representation's authors and consults neither them nor unpublished Eidos evidence during the exercise; the consumer works only from artifacts that are publicly retrievable in immutable form and identified by version and content hash; the task, the managed units, and the distinctions to be preserved are fixed and recorded before the exercise; every result is recorded with the identifiers of the artifacts used; and each failure is classified under EFS-061. A negative or ambiguous result MUST be recorded rather than discarded.

### 18.2 What counts as the reproducible failure

Two readings of EFS-050's failure clause had been applied in earlier evidence. The experimental-artifact rounds counted a defect in the representation's own schema as a "reproducible … failure"; the blind-reading reconciliations required a failure of documentation and composition. The two readings admit different evidence. This version adopts the second, which is the reading EFS-049 already states.

**EFS-061:** The reproducible interoperability or conformance failure required by EFS-050 MUST be a failure of documentation, source qualification, existing standards, or KEE composition to preserve a required distinction in an exchange or implementation. A defect in an experimental representation's own schema, shape, or documentation is not such a failure and MUST be recorded as a representation defect.

EFS-061 narrows what may count as EFS-050's failure; it changes no requirement's text. This release classifies it as a backward-compatible MINOR change, because no conformer could have relied on the excluded reading:

- EFS-048 through EFS-051 gate Eidos's own candidate decisions, which only Eidos governance makes;
- EFS-049 already required evidence that documentation and composition are insufficient, which a defect in Eidos's own representation does not show;
- v0.1.0-alpha recognised no experimental representation, because ADR-0006 was not integrated (EFS-008);
- no candidate advanced under either reading.

The narrowing is called out in the changelog and the publication record.

KEE v0.11.0 §15.7 states the corresponding gate for a KEE profile promotion: evidence "from at least two independently implemented producers/consumers, or from one implementation independent of the KEE reference assets." EFS-050's second alternative, one implementation and an independent consumer, is the Eidos form of the same gate; EFS-050 additionally requires the reproducible failure EFS-061 defines.

## 19. Versioning, amendment, supersession, and publication

Eidos releases use Semantic Versioning 2.0.0 (ADR-0010).

The **Eidos public normative API** is the externally relied-upon normative contract: this specification's `EFS-NNN` requirements and the section text that gives each its meaning; the declared KEE dependency that EFS-003 binds Eidos work to; the conformance-claim model of Section 17; the candidate gates of Section 18 and the list of unresolved candidates they govern; the publication discipline of this section; and any ADR decision once a specification version integrates it. Experimental representations (Section 18.1), the conformance declaration template's layout, the requirement index (a derived artifact whose content this specification fixes), research briefs and reports, evidence records, session records, planning documents, tooling, tests, and repository layout are not part of it.

Version numbers communicate compatibility of that contract, not effort, document count, or perceived importance. **PATCH** is a backward-compatible correction, clarification, or consolidation that adds or removes no requirement, changes no candidate's status, and leaves the declared KEE dependency unchanged. **MINOR** is a backward-compatible addition or material extension: integration of accepted ADRs that add a rule Eidos itself must follow, a newly accepted composite capability, a re-declaration of the KEE dependency to a later KEE release, or a change to Section 21. **MAJOR** is an incompatible change: removal or incompatible redefinition of a requirement, a change to the conformance-claim model that invalidates an existing declaration, or a KEE dependency change that an existing Eidos-conformant implementation cannot satisfy without change.

Class and number are distinct (ADR-0011 items 1 and 2). The class describes the change to the public normative API; the number applies it. Before `1.0.0`, `X` stays `0` because `1.0.0` is reserved for the stable tier, so a MAJOR-class release increments `y`, as a MINOR-class release does, and the changelog and publication record state which class it is. A **maturity-only** release changes no part of the public normative API and only advances the maturity tier.

The alpha tier is carried as the `-alpha` pre-release identifier while the beta criteria below are unmet; a beta baseline carries no identifier; `1.0.0` corresponds to the stable tier (ADR-0010 item 8; ADR-0011 item 2). The tiers:

- Alpha versions may establish unstable framework contracts and evidence gates.
- Beta versions should have stable terminology, reviewable conformance declarations, and implementation or independent-consumer evidence proportionate to normative claims.
- Stable versions should have publication approval, explicit dependency versions, validated examples, and conformance evidence for every accepted profile.

**EFS-052:** A published or designated baseline MUST NOT be silently rewritten for material changes. Material changes require an additive amendment or later version supported by an accepted decision.

**EFS-053:** Superseding artifacts MUST identify what they supersede, preserve traceability, and state effects on dependent artifacts and conformance claims.

**EFS-054:** Publication into `KnoEdg/eidos` MUST follow ADR-0002 and `docs/governance/PUBLISHING_WORKFLOW.md`. Working and publication repositories MUST NOT be treated as mirrors.

**EFS-055:** No artifact may claim published authority in `KnoEdg/eidos` until an explicit publication-readiness decision ends the freeze and the artifact is committed and verified there.

ADR-0007 (accepted 2026-08-01) was the publication-readiness decision that ended the initial `KnoEdg/eidos` freeze for a defined scope: the v0.1.0-alpha specification, its conformance template and requirement index, one worked example, the publishing workflow, and the ADRs then accepted. EFS-055 continues to apply to every later artifact, this version included: each requires its own publication-readiness review under ADR-0002. An artifact acquires published authority only when its commit is on the `main` branch of `KnoEdg/eidos` and post-commit verification under ADR-0002 has succeeded. Content on another branch or in an open pull request, this text included before its merge, is a publication candidate without authority (ADR-0011 item 7).

**EFS-062:** An Eidos release MUST be classified PATCH, MINOR, or MAJOR against the Eidos public normative API defined in this section, or as maturity-only when it changes no part of that API and only advances the maturity tier; its classification, what it integrates, what it does not do, and its declared KEE dependency MUST be stated in a publication record; and the release MUST be recorded in the root `CHANGELOG.md`. The record and the changelog are informative. Normative force stays in this specification, which states each integrated decision; where its text differs from an integrated ADR's decision, this specification controls for conformance and the difference MUST be recorded and corrected under EFS-052.

**EFS-063:** The declared KEE dependency MUST change only by a MINOR or MAJOR release, or exceptionally by a versioned amendment that the next release consolidates, and the publication record or amendment MUST cite a compatibility review. Before `1.0.0`, a MAJOR-class release MUST increment the MINOR component and reset the PATCH component, MUST NOT be numbered as a PATCH release, and MUST call out each incompatible change in the changelog and the publication record; from `1.0.0`, it MUST increment the MAJOR component.

**EFS-064:** The `-alpha` pre-release identifier MUST be carried while the beta criteria of this section are unmet and MUST be dropped only when they are met by evidence. A maturity-only release to beta is numbered `0.y.z` from `0.y.z-alpha`, and one to stable is numbered `1.0.0`; a release that also changes the public normative API takes the number its class requires, without the identifier; `1.0.0` corresponds to the stable tier. A published `0.y.z` baseline carries the PATCH and MINOR promises of this section whether or not it carries the `-alpha` identifier; this is a deliberate strengthening over Semantic Versioning 2.0.0 §9, under which a pre-release version "might not satisfy the intended compatibility requirements."

## 20. Relationship to ADRs

This baseline integrates the following accepted decisions without modifying their append-only record:

| ADR | Integrated effect |
|---|---|
| ADR-0001 | Eidos position within KEE; repository roles; prior-art obligation; working versus published authority |
| ADR-0002 | Explicit draft-to-publication workflow; independent numbering; Conventional Commits; post-commit verification |
| ADR-0003 | KEE profile-framework discipline; adoption path; evidence burden; no duplicate primitives or profiles |
| ADR-0004 | Eidos as a KEE layer, not an ontology; qualified layer label; framework-specification role (Section 2 notes KEE's later "responsibility boundary" wording; the publication record records it as a review trigger for this decision) |
| ADR-0005 | KEE-level governance for sibling and shared-descendant qualification; bounded Eidos authority over its own subordinate artifacts |
| ADR-0006 | Experimental, non-normative representations permitted for the sole purpose of soliciting EFS-050 evidence (Section 18.1, EFS-059, EFS-060); the Section 22 guidance sentence reinterpreted |
| ADR-0007 | Publication-readiness decision for v0.1.0-alpha; the initial freeze ended for a defined scope; every later artifact needs its own review (Section 19) |
| ADR-0008 | XwkOnt `ontology-core-v0.3.0` accepted as a non-normative prior-art crosswalk reference (Section 6.2, EFS-058) |
| ADR-0009 | Composite-only acceptance; no Eidos capability may be a primitive; irreducible gaps escalate to KEE governance (Section 6.1, EFS-056, EFS-057) |
| ADR-0010 | Semantic Versioning 2.0.0; the Eidos public normative API; maturity label as pre-release identifier; publication records; CHANGELOG (Section 19, EFS-062 through EFS-064) |
| ADR-0011 | Class and number distinct; unpublished decisions outside the public normative API; pre-1.0 MAJOR-class numbering; maturity-only releases; specification-over-ADR precedence for conformance; EFS-059 corrected toward ADR-0006; public evidence standard for EFS-060; architectural basis for ADR-0009; publication authority on `main` after verification (Sections 6.1, 18.1, 19, 20; EFS-059, EFS-060, EFS-062 through EFS-064) |

The specification states each integrated decision as normative text and controls for conformance; each ADR remains the decision record and its rationale. A difference between them is a defect, recorded and corrected under EFS-052 (EFS-062; ADR-0011 item 3). One such difference, EFS-059's source for an experimental representation's fields, was corrected toward ADR-0006 before publication.

This baseline also records one decision that concerns only unpublished material: the withdrawal of a permission to publish an experimental representation. That decision is not published, imposes no requirement on a reader or implementer of this specification, and is not part of the public normative API (ADR-0011 item 8).

## 21. What this baseline does not yet standardize

No residual Eidos semantic or implementation capability is standardized in v0.4.0-alpha.

In particular, this baseline provides no accepted:

- root class or entity definition;
- ontology, vocabulary, context, schema, predicate, field set, or serialization;
- identifier, alias, pseudonym, name, representation, or referent crosswalk;
- continuity-assertion interchange;
- sovereignty, agency, intent, autonomy, identity, control, custody, ownership, consent, privacy, authority, responsibility, or legal-person model;
- operational-identity, workload, deployment, or AI-agent model;
- authentication, authorization, policy, enforcement, registry, credential, wallet, or attestation mechanism;
- residual Eidos profile;
- executable Eidos validator or reference implementation.

The absence of these artifacts is intentional at this baseline because current evidence supports boundary and composition requirements but does not establish a residual interoperability gap.

This judgement rests on the development repository's evidence chain for the three Section 18 candidates, which found no reproducible failure of documentation and composition; that evidence is not published. It is consistent with KEE v0.11.0 §0 and §5, under which the KnoEdg and Eidos boundaries are responsibility boundaries and "SHALL NOT be interpreted as mandatory KEE-owned ontology layers".

## 22. Immediate implementation and validation work

This baseline enables concrete work without inventing semantics. The v0.1.0-alpha items and their status:

1. a conformance declaration template mapped to every requirement — `docs/conformance/Eidos-Framework-Conformance-Declaration-v0.3-template.md` (EFS-001 through EFS-064);
2. a normative-requirement index for review and test traceability — `docs/conformance/Eidos-Framework-v0.4.0-alpha-requirement-index.md`, derived from this document's markers, which control;
3. source-qualification and non-collapse validation checklists — carried as the template's Sections 6 and 7;
4. worked composition examples — `examples/delegated-software-agent-kee-composition-v0.1.md`;
5. independent review of whether an implementation can apply the framework contract without private assumptions — three blind readings (2026-08-01) and the first round of a documentary composition fixture (2026-09-28), all by readers of the same kind; a genuinely external consumer remains outstanding;
6. collection of reproducible failure evidence before any unresolved candidate is reopened — none found to date; EFS-061 now states what would count.

Next work under this baseline, none of it a roadmap commitment (EFS-048): an exchange with an independent consumer or a second implementation, and a downstream documentary declaration against this baseline.

Normative machine-checkable schemas or SHACL shapes remain appropriate only after an accepted residual profile justifies them. Experimental, non-normative representations are permitted under EFS-059 and EFS-060 for the sole purpose those requirements state. No experimental representation is currently publicly retrievable, so no independent-consumer exercise can yet count toward EFS-050 under EFS-060.

## 23. References

### Normative sources

- `docs/adr/ADR-0001-establish-eidos-governance-baseline.md`
- `docs/adr/ADR-0002-adopt-draft-to-publication-workflow.md`
- `docs/adr/ADR-0003-adopt-kee-profile-framework-development-discipline.md`
- `docs/adr/ADR-0004-establish-eidos-as-kee-layer-not-new-ontology.md`
- `docs/adr/ADR-0005-reserve-kee-sibling-and-descendant-qualification-for-kee-governance.md`
- `docs/adr/ADR-0006-permit-draft-tier-experimental-validation-artifacts.md`
- `docs/adr/ADR-0007-publication-readiness-and-scope-for-v0.1.0-alpha-baseline.md`
- `docs/adr/ADR-0008-accept-xwkont-as-non-normative-prior-art-crosswalk-reference.md`
- `docs/adr/ADR-0009-require-composite-not-primitive-acceptance.md`
- `docs/adr/ADR-0010-adopt-semantic-versioning-and-define-the-eidos-public-normative-api.md`
- `docs/adr/ADR-0011-complete-the-versioning-model-and-state-normative-precedence.md`
- `docs/governance/PUBLISHING_WORKFLOW.md`
- `docs/release/Eidos-v0.4.0-alpha-publication.md` (this version's publication record; informative)
- `docs/release/Eidos-v0.3.0-alpha-publication.md` (the previous version's publication record; informative)

### Evidence basis

The accepted evidence integrated by this baseline is held in a private development repository and is not published: a capability-ownership and prior-art adoption matrix; an Eidos–KnoEdg interface-requirements brief and its requirement-capability traceability review; the KEE v0.8.0-to-v0.10.0 compatibility review summarized in the v0.3.0-alpha publication record; three blind-reading reconciliations; two experimental-artifact evidence rounds; and the first round of a documentary composition fixture. The public part of that review is published as `docs/release/Eidos-v0.3.0-alpha-kee-compatibility-evidence.md`: its method, the public KEE surfaces compared with their content hashes, its findings, and what cannot be audited publicly. The KEE v0.10.0-to-v0.11.0 compatibility review behind this version's re-declaration is published in full as `docs/release/Eidos-v0.4.0-alpha-kee-compatibility-evidence.md`, by the same method. The XwkOnt crosswalk this baseline relies on is published at `docs/glossary/xwkont-crosswalk.md`.

### KEE dependencies

- `KnoEdg/kee` — `docs/specs/KEE-Specification-v0.11.0.md` (§0, §1.1, §5, §7.0, §7.1, §12.3, §15.7, §19, §20, §21)
- `KnoEdg/kee` — `docs/specs/KEE-Specification-v0.11.0-release-governance-annex.md` (§A.9.1, §A.9.2; informative in KEE, formerly v0.10.0 §20.1 and §20.2)
- `KnoEdg/kee` — `normative-api/v0.11.0.json`
- `KnoEdg/kee` — `docs/profiles/README.md` (public profile status index)
- `https://w3id.org/kee` (canonical KEE identifier; version-identifier dereference is not claimed by KEE at v0.11.0, KEE §18.7)

### Other

- Semantic Versioning 2.0.0 — https://semver.org/
- RFC 2119 and RFC 8174
