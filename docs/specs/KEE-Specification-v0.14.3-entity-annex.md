# KEE Specification v0.14.3 — Annex B: Entity Framework Specification (Informative)

Status: Informative annex to `docs/specs/KEE-Specification-v0.14.3.md`\
Version: 0.14.3\
Date: 2026-12-16

---

## B.0 What this annex is

This annex carries the Entity Framework Specification: the framework contract for KEE's Entity responsibility boundary, which covers entity, agency, sovereignty, intent, identity, responsibility, policy, decision and continuity concerns (specification, Section 5).

**Entity and W3C PROV.** The Entity boundary names an area of responsibility, not a class. In this annex, whose subject is the boundary, a capitalized Entity means the boundary and `prov:Entity` means the class. The name follows `prov:Entity`: the boundary reuses PROV's `prov:Entity` and `prov:Agent`, and PROV's association and attribution, unchanged, and what it adds is not a class but the distinctions that must stay apart for those things and agents, such as role, delegated authority, credential and legal responsibility (EFS-040 and EFS-041). Where KEE's RDF representation needs a class for an entity or an agent, it uses W3C PROV's `prov:Entity` as PROV-O defines it, "a physical, digital, conceptual, or other kind of thing with some fixed aspects", and `prov:Agent`, "something that bears some form of responsibility for an activity taking place, for the existence of an entity, or for another agent's activity" (PROV-O, https://www.w3.org/TR/prov-o/). PROV is the authority for both classes. This names the classes KEE's RDF representation uses and adds no requirement: a conforming artifact may type the same things with domain classes as well, and a representation that is not RDF need not use PROV classes. Neither this annex nor the specification defines an entity class or gives `prov:Entity` a narrower or competing meaning; the Entity boundary governs how KEE composes PROV and other established standards for the concerns above, and forbids new primitives (Section 6.1). Entity is also not the top-level category `entity` of any foundational ontology.

**Standing.** **Nothing in this annex creates an obligation on an implementation.** The annex is Informative at v0.14.3. Its requirement statements use the key words of Section 0 to say what an artifact claiming conformance to this framework contract does; that claim is voluntary and is not a KEE conformance claim. Where this annex and the specification differ, the specification controls. The annex is outside the public normative API (`normative-api/v0.14.3.json`). A later release may promote it on the evidence rule used for profiles.

**Where the text came from.** The text was developed as a separate specification, the Eidos Framework Specification v0.4.0-alpha, and KEE v0.12.0 and v0.14.0, which were cut and not released, carried it under that name. v0.14.1, also cut and not released, renamed the boundary from Eidos to Entity, stated its relation to PROV and edited the text for publication within KEE: the history of the separate specification, its own decision records and its evidence records are not carried. The requirement identifiers EFS-001 to EFS-064 and the section numbers are kept, so that a citation of "Annex B, Section n" or of a requirement identifier still holds; EFS-041 is reworded at v0.14.2, also cut and not released, to read with PROV association and attribution, and its identifier names the reworded text. The requirements that governed the text's publication and versioning as a separate specification do not apply within KEE (Section 19). Its KEE baseline is v0.14.3. The one external work it relies on, XwkOnt, the crosswalk ontology, is public (Section 6.2).

---

# Entity Framework Specification

## 0. Document status and normative language

This text states the Entity framework contract within KEE v0.14.3. It changes only in a KEE release, under KEE's versioning rules (Section 19).

It is deliberately small in semantic scope. It establishes a framework contract, not an entity, identity, continuity, sovereignty, or agency model.

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to be interpreted as described by RFC 2119 and RFC 8174 when, and only when, they appear in uppercase.

A conformance claim against this framework contract is the claimant's own declaration under Section 17. Publication of this text does not review, endorse, or certify any claim.

## 1. Purpose

Entity is the responsibility boundary of KEE for entity and agency concerns. It is not a layer, an ontology, or, by itself, a normative definition of sovereignty, entity qualification, agency, autonomy, identity, privacy, control, ownership, authority, responsibility, continuity, or legal personhood.

KEE v0.14.3 §5 describes the Entity boundary as "the responsibility boundary for entity, agency, sovereignty, intent, identity, responsibility, policy, decision, and continuity concerns" and states that these project boundaries "SHALL NOT be interpreted as mandatory KEE-owned ontology layers or as requiring every conforming artifact or profile to instantiate KEE-owned semantic layers for identity, agency, provenance, policy, credentials, time, evidence, or decisions." This specification adopts KEE's description as the architectural position.

This specification governs how Entity work:

- composes current KEE capabilities;
- references externally owned results and domain determinations;
- preserves source-native meaning and qualification;
- prevents semantic collapse across similarly named concepts;
- introduces and governs Entity-originating artifacts;
- advances extensions only after adoption, composition, and profiling are shown insufficient;
- declares conformance without claiming validation outside Entity or KEE authority.

**EFS-001:** Entity artifacts claiming conformance to this specification MUST identify this specification version and the applicable KEE specification baseline and amendments.

**EFS-002:** An Entity artifact MUST NOT claim that conformance to this specification establishes truth, real-world identity, legal status, privacy, continuity, authority, authorization, ownership, responsibility, autonomy, intent, or policy compliance unless an explicitly identified external authority owns and establishes that result.

## 2. Position within KEE

KEE is the combined KnoEdg + Entity framework. KEE v0.14.3 §0: "KnoEdg and Entity are architectural responsibility boundaries, not mandatory duplicate semantic layers." This annex is informative within KEE: Entity work declares the KEE baseline it relies on (EFS-003), and KEE takes no dependency on this annex. KnoEdg is the responsibility boundary for epistemic-governance and organizational-memory concerns. The Entity boundary is the responsibility boundary for entity, agency, sovereignty, intent, identity, responsibility, policy, decision, and continuity concerns, developed under KEE's prior-art-first, compositional, profile-based discipline. The Entity boundary is not an ontology and owns no mandatory semantic layer; for the things and agents its concerns are about it uses PROV (Section B.0).

Entity is not a separate framework competing with KEE and is not an ontology merely because its work may reference ontologies, vocabularies, identifiers, credentials, legal concepts, agent models, or knowledge-representation standards.

**EFS-003:** Entity work MUST remain compatible with the declared KEE baseline and MUST identify any known incompatibility.

**EFS-004:** Entity MUST NOT redefine a KEE-owned capability within Entity vocabulary, profiles, schemas, predicates, protocols, conformance layers, or implementation mechanisms.

**EFS-005:** The terms `sibling` and `descendant` MUST NOT be used to claim KEE-wide architectural standing unless accepted by KEE governance. An Entity-controlled subordinate artifact MAY state only the standing recognized by Entity and the declared KEE baseline.

## 3. Scope

This specification governs:

1. Entity framework artifact hierarchy and status;
2. KEE capability composition;
3. external responsibility boundaries;
4. source qualification and non-collapse;
5. treatment of Entity-originating references, assertions, mappings, and imported external results;
6. privacy and disclosure claims at the framework boundary;
7. identity, identifier, representation, and referent separation;
8. continuity non-adjudication;
9. software-agent and operational-identity boundaries;
10. conformance declarations;
11. extension and research-gap gates;
12. versioning, amendments, supersession, and publication.

This baseline does not accept a residual Entity profile, new vocabulary, schema, predicate set, protocol, or implementation mechanism.

## 4. Non-goals

Entity does not define, through this specification:

- a class of entities of its own, or any root class: where KEE's RDF representation needs a class, PROV's `prov:Entity` and `prov:Agent` are used as PROV defines them (Section B.0);
- an upper ontology or neutral ontology-integration abstraction;
- an Entity ontology;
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

**EFS-006:** No Entity artifact MAY imply that an item excluded by this section is supplied by Entity conformance.

## 5. Artifact hierarchy and authority

Entity uses the following artifact hierarchy:

| Artifact | Default classification | Normative role |
|---|---|---|
| Versioned framework specification | Normative when explicitly designated | Integrated Entity framework baseline |
| Normative amendment | Normative when explicitly designated | Additive change to a named specification baseline |
| Accepted profile | Normative only when integrated and designated | Bounded capability or domain composition |
| Conformance artifact | Normative only to the extent designated by its controlling specification or profile | Declares or checks a stated conformance layer |
| ADR | Accepted architectural decision | Pending integration until incorporated into a specification or amendment |
| Research brief or report | Informative | Evidence and analysis; never normative by presence alone |
| Example or fixture | Informative unless explicitly designated otherwise | Demonstration or validation input |
| README, TODO, plan, session, or transcript | Informative or historical | Orientation, planning, or provenance |

**EFS-007:** Every Entity artifact that makes current-state or conformance claims MUST declare its status, classification, applicable Entity and KEE baselines, and normative effect.

**EFS-008:** An accepted ADR MUST NOT be represented as an integrated normative requirement until a versioned specification or normative amendment incorporates it.

**EFS-009:** Research, examples, implementations, and repository presence MUST NOT be treated as normative merely because they support, resemble, or precede a normative artifact.

## 6. Development and prior-art adoption discipline

Entity follows:

```text
Adopt -> Compose -> Profile -> Extend -> Research Gap
```

The evidence-bearing workflow is:

```text
Research Brief -> ADR -> Specification Update or Amendment -> Profile or Implementation
```

A narrow clarification MAY begin from accepted evidence and existing ADRs when it introduces no new semantic or implementation construct.

**EFS-010:** Before introducing an Entity-specific primitive, term, class, predicate, field, schema, protocol, state, model, profile, conformance construct, or implementation mechanism, the proposer MUST document:

1. the relevant external standards and KEE capabilities reviewed;
2. what can be adopted directly;
3. what can be composed;
4. whether documentation or a crosswalk is sufficient;
5. why a narrow profile is insufficient;
6. the exact interoperability or conformance gap that remains;
7. the implementation or independent-consumer evidence for that gap;
8. explicit non-goals and non-collapse boundaries.

**EFS-011:** A profile MUST NOT be used to bypass the evidence burden for a new primitive or to duplicate a KEE-owned capability.

**EFS-012:** A research gap MUST remain a research gap until a governed decision accepts a bounded response. Absence of one universal standard does not itself establish an Entity gap.

### 6.1 Composite-only acceptance

The `Extend` and `Research Gap` steps remain available, but their output is constrained. Entity is a KEE responsibility boundary, not an ontology, and does not own foundational primitives; a gap that no composite can express belongs to KEE governance or stays an open question. This constraint does not apply to the framework contract itself, which is procedural and makes no claim about what entities, agents, or referents exist.

**EFS-056:** An accepted Entity capability MUST be a composite: an adopted standard, a composition of adopted standards, a KEE-owned capability, a profile, a crosswalk of already-adopted concepts, or a bounded extension to an adopted vocabulary's own extension points. It MUST NOT be a new, self-standing ontological primitive, root class, bearer category, or axiom.

**EFS-057:** A documented, evidence-backed gap that cannot be expressed through any composite MUST be escalated to KEE governance as an architectural question or retained as an open research question. It MUST NOT be resolved by defining an Entity-specific primitive.

### 6.2 XwkOnt as a non-normative prior-art reference

Entity documentation, research, decision records, and candidate-evidence work, including EFS-010 reviews, MAY use XwkOnt, the crosswalk ontology, at release `ontology-core-v0.3.0` (https://github.com/xwkont/xwkont), for concept comparison against upper-ontology prior art and for corroborating a Non-Goal with a confirmed negative finding, alongside and never instead of the review this specification requires. XwkOnt is a public crosswalk of existing foundational ontologies (BFO, DOLCE, SUMO, UFO, GFO, YAMATO, TUpper and GUM), compared concept by concept against their primary sources; it is not itself a foundational ontology, and using it does not adopt any of them.

**EFS-058:** XwkOnt MUST NOT be treated as a controlling ontology, required import, conformance dependency, schema or shape dependency, vocabulary source, or required implementation component for Entity unless a later KEE release introduces that stronger dependency.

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

**EFS-013:** Entity-originating governed artifacts MUST reuse the applicable KEE owner for each shared dimension.

**EFS-014:** An artifact that omits an applicable KEE capability MUST declare the omission and MUST NOT imply the omitted dimension was satisfied.

**EFS-015:** Use of a Draft or Draft / Non-Normative Design Note KEE profile MUST preserve its declared status. Entity MUST NOT promote a KEE profile by reference or describe it as an accepted conformance standard.

At KEE v0.14.3 the ownership above corresponds to the shared-dimension ownership contract of KEE §7.0 and the seventeen non-collapse rules `NC-01` through `NC-17` of KEE §7.1. Of the KEE profiles Entity work has composed, the Assertion Metadata and Governance Transition Profiles are Accepted / Normative; the Authority and Delegation, Artifact Identity and Granularity, Historical and Bitemporal Querying, Contradiction Records, and Lifecycle Crosswalk Profiles are Draft / Non-Normative, and the Organizational Memory Profile is Draft (KEE §19). EFS-015 applies to each Draft or Draft / Non-Normative profile.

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

**EFS-016:** Referencing or governing a record of an external result MUST NOT transfer ownership of the external function to Entity or KEE.

**EFS-017:** A claim based on an external result MUST identify the source system or authority, result type, applicable version or policy when known, scope, relevant jurisdiction or trust domain, time, status, and unresolved limitations needed to interpret the claim.

**EFS-018:** Entity and KEE conformance MUST NOT be represented as conformance to an external identity, credential, security, privacy, legal, registry, attestation, or continuity regime.

## 9. Source qualification

A source-qualified reference or assertion preserves the conditions under which its source gives it meaning. Qualification is not a new universal model; it is an obligation to avoid silently broadening a source-native claim.

**EFS-019:** When material to interpretation, an Entity artifact MUST preserve or explicitly reference:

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

Entity artifacts MUST preserve distinctions whenever the distinguished concepts are present or material. At minimum, the following MUST NOT be silently collapsed:

1. referent, identifier, name, alias, pseudonym, account, credential, controller, holder, custodian, operator, service, deployment, and representation;
2. identity, identification, proofing, authentication, authorization, authority, responsibility, provenance, control, custody, possession, ownership, consent, and legal status;
3. provenance, authority, correctness, confidence, trust, evidence strength, lifecycle state, scope, and context;
4. agent kind, performed role, delegated authority, runtime capability, intent, autonomy, personhood, and liability;
5. operational identifier, workload credential, service account, deployment, software version, and organizational identity;
6. artifact persistence, record retention, identifier persistence, referent existence, and entity continuity;
7. continuity, equivalence, succession, replacement, merger, split, renaming, control change, and source-specific matching;
8. structural validation, profile-semantic conformance, procedural evidence, governance acceptance, interoperability, and real-world validity.

**EFS-022:** Where a representation cannot preserve a required distinction, the artifact MUST disclose the loss and MUST NOT claim semantic or interoperability conformance for that distinction.

Informative cross-reference to KEE v0.14.3 §7.1. Where an Entity distinction above and a KEE non-collapse rule name the same separation, the stable KEE identifier may be cited: item 2 composes with `NC-01`, `NC-02`, and `NC-03`; item 3 with `NC-04`, `NC-05`, `NC-06`, `NC-07`, and `NC-15`; item 4 with `NC-13`; item 6 with `NC-10`; item 8 with `NC-12`. `NC-14` (accepted decision versus specification integration) corresponds to EFS-008 rather than to any item here. Items 1, 5, and 7 name entity-side distinctions that KEE's rules do not enumerate. The identifiers add no obligation (KEE §7.1), and an Entity artifact that does not use them is not deficient.

## 11. Entity-originating artifacts in KEE governance

Entity may originate framework documents, references, mappings, assertions, examples, or future accepted profiles. Once treated as governed knowledge artifacts, they compose into KEE governance at an explicit managed granularity.

**EFS-023:** An Entity-originating governed artifact MUST identify its managed unit and MUST NOT assume that an artifact, version, statement occurrence, named graph, container, retrieval chunk, representation, and referent are identical.

**EFS-024:** Such an artifact MUST declare the applicable KEE baseline and profiles and SHOULD include applicable provenance, time, scope, lifecycle, authority, challenge, and history through their KEE owners.

**EFS-025:** Revision, challenge, deprecation, supersession, retirement, or archival treatment MUST preserve non-destructive history to the extent required by KEE and applicable law or policy. A required deletion, redaction, restriction, or tombstone MUST be disclosed through the governing implementation's policy and MUST NOT be disguised as semantic equivalence or absence.

## 12. References, assertions, mappings, and external results

A reference points to a source-identified resource or result. An assertion states a proposition attributable to a source or activity. A mapping expresses a qualified relationship between source concepts or references. None of these, by type alone, proves the substance it records.

**EFS-026:** A reference MUST NOT be treated as proof that its target exists, resolves, is current, is authoritative, or has the meaning expected by the consumer.

**EFS-027:** An assertion MUST remain attributable, time-qualified where relevant, and contestable. Governance standing MUST NOT be silently converted into truth or legal validity.

**EFS-028:** A mapping MUST identify its source and target regimes, relation asserted, direction, scope, version, status, provenance, and known loss or ambiguity. It MUST NOT claim global equivalence unless the cited owning regimes support that exact claim.

**EFS-029:** Imported external results MUST retain source-native status and limitations. Expiry, revocation, ambiguity, conflict, dispute, failed resolution, and unknown version MUST remain observable.

## 13. Privacy and disclosure boundary

Entity permits pseudonymous, scoped, local, or otherwise privacy-preserving references when compatible with the selected external regime and domain requirements. This permission is not a privacy guarantee.

**EFS-030:** Entity artifacts SHOULD minimize disclosure of real-world identity and sensitive linking information consistent with their governed purpose.

**EFS-031:** A pseudonymous reference MUST NOT be treated as anonymous, unlinkable, verified, legally recognized, controlled by one actor, or persistent across contexts without external evidence establishing the specific claim.

**EFS-032:** References to consent, privacy policy, selective-disclosure result, confidentiality control, or lawful-processing basis MUST identify the external owner and MUST NOT be represented as enforcement by Entity or KEE.

**EFS-033:** Conformance declarations MUST disclose material privacy and disclosure assumptions and MUST distinguish structural reference handling from real-world privacy properties.

## 14. Identity, identifier, representation, and referent separation

This specification does not select a universal referent class, identifier method, identity proofing method, credential system, or representation model.

**EFS-034:** An Entity artifact MUST state whether each material reference denotes or identifies a source-defined referent, identifier record, credential subject, account, representation, artifact, service, deployment, or other source-defined object when that distinction is known.

**EFS-035:** Unknown referent type or unresolved denotation MUST remain unknown. It MUST NOT be normalized to a generic entity class as a stand-in for the unknown type. Typing a resource `prov:Entity` where PROV's definition applies is not such a normalization: it asserts only PROV's meaning, and the referent type stays unknown.

**EFS-036:** Alias, alternate identifier, pseudonym, shared name, shared controller, reciprocal link, or credential subject relation MUST NOT imply global identity or equivalence.

## 15. Continuity non-adjudication

Continuity criteria are domain-specific. KEE can govern assertions and histories concerning continuity, but Entity does not determine whether a human, organization, software system, workload, legal person, record, deployment, or other referent continues to be the same.

**EFS-037:** A continuity, discontinuity, succession, merger, split, renaming, replacement, or control-change claim MUST identify its source, criteria or governing regime, scope, time, provenance, and contestability to the extent available.

**EFS-038:** Persistence of an identifier, credential, account, record, artifact, controller, key, service name, or deployment MUST NOT establish referent continuity.

**EFS-039:** Entity conformance MUST NOT be represented as legal, archival, organizational, operational, software, biological, or other domain continuity adjudication.

## 16. Software-agent and operational-identity boundary

KEE is source- and consumer-neutral. A human, organization, software process, AI system, instrument, or hybrid workflow may perform a provenance-bearing role. Actor type alone neither privileges nor disqualifies an artifact.

KEE owns representation of explicitly delegated software-agent authority over governed knowledge actions. Operational identity systems own workload credentials, attestation, trust domains, runtime authorization, and deployment semantics.

**EFS-040:** Agent kind, performed role, responsible activity, delegated governance authority, operational credential, runtime authorization, intent, autonomy, and legal responsibility MUST remain distinct.

**EFS-041:** Authentication, possession of a credential, control of a key, execution of an action, authorship, or provenance MUST NOT by itself establish authority, authorization, organizational accountability, or legal responsibility; each needs its own evidence. Responsibility in the sense of W3C PROV, an association of an agent with an activity or an attribution of an entity to an agent, is recorded as PROV-O defines it and carries none of these.

**EFS-042:** Redeployment, credential rotation, service-account reuse, model update, process restart, or identifier persistence MUST NOT establish software-agent, workload, organizational, or legal continuity.

**EFS-043:** Entity MUST NOT define an operational-identity model, workload model, AI-agent taxonomy, authentication protocol, authorization engine, or policy-enforcement model absent a separately accepted evidence path satisfying Section 6.

Under KEE v0.14.3 §12.3 (the obligation and its `sh:Violation` severity date from v0.10.0), a grantee of governance authority that is not itself a `prov:Person` or `prov:Organization` must resolve through its declared delegation chain to such an accountable root, and the KEE reference shape reports failure at `sh:Violation`; the owning Authority and Delegation Profile remains Draft / Non-Normative. That obligation is KEE's. Entity neither adds to it nor waives it. An Entity artifact that claims a KEE structural authority result for a non-person agent reports that result under KEE's rules and EFS-015.

## 17. Conformance model

Entity inherits KEE's layered conformance approach and does not create a parallel conformance hierarchy.

A declaration against this baseline may report:

- **documentary** — required declarations, qualifications, boundaries, and disclosures are present;
- **structural** — a selected representation satisfies declared machine-checkable constraints;
- **profile-semantic** — selected profiles preserve their defined distinctions and relations;
- **procedural** — required activities or workflow evidence occurred;
- **governance** — required authorization or policy evidence is present and accepted by the declaring implementation;
- **interoperability** — an independent consumer can interpret or exchange the artifact without private assumptions.

Documentary is an Entity reporting label for this baseline, not a new KEE conformance level. KEE conformance levels and accepted profile status remain governed by KEE.

**EFS-044:** A conformance declaration MUST identify the Entity version, KEE baseline and amendments, selected KEE profiles and their statuses, representation, validation assets and versions, implemented optional dimensions, external dependencies, implementation-specific policy, known limitations, and evidence for each claimed layer.

**EFS-045:** A declaration MUST NOT claim a layer for which it provides no identified evidence.

**EFS-046:** Structural validation MUST NOT be represented as proof of semantic correctness, procedure, governance authority, interoperability, privacy, legal validity, continuity, or truth.

**EFS-047:** Use of a vocabulary, format, identifier method, or KEE profile term MUST NOT by itself establish conformance.

## 18. Extension and research-gap gates

Three candidates remain unresolved and unaccepted:

1. bounded entity-reference crosswalk guidance;
2. identifier, alias, pseudonym, name, and representation crosswalk guidance;
3. continuity-assertion interchange.

No review of them to date has produced the reproducible failure EFS-050 requires. Unaccepted means not accepted, not rejected permanently.

**EFS-048:** No unresolved candidate MAY be described as an accepted Entity gap, profile, capability, or roadmap commitment.

**EFS-049:** A candidate MAY advance only when concrete exchange or implementation evidence shows that documentation, source qualification, existing standards, and KEE composition are insufficient.

**EFS-050:** Advancement requires evidence from at least two implementations or one implementation and an independent consumer, a reproducible interoperability or conformance failure, explicit managed units, and a demonstrated need for a bounded normative response.

**EFS-051:** Even when EFS-050 is met, the response MUST re-enter the `Adopt -> Compose -> Profile -> Extend -> Research Gap` path and follow the governed research, ADR, specification, and validation workflow.

### 18.1 Experimental representations

Machine-checkable schemas or shapes are appropriate only once a representation and an accepted residual profile justify them. Applied literally, that is a bootstrapping bind: no evidence without a representation, no representation without evidence. EFS-059 and EFS-060 allow one bounded case, as KEE does when it builds shapes for still-Draft profiles.

**EFS-059:** An experimental, non-normative, machine-checkable representation for an unresolved candidate MAY exist only for the purpose of soliciting the evidence EFS-050 requires. It MUST be labelled experimental and non-normative with no compatibility or stability guarantee, MUST be kept outside any location or status marker implying accepted or normative standing, MUST adopt or compose its fields from an existing self-review analysis already produced for that candidate per EFS-010 rather than invent them for the artifact, and its accompanying documentation MUST state plainly that its existence does not constitute candidate advancement and does not by itself satisfy EFS-048 through EFS-051. It MUST NOT be represented otherwise.

**EFS-060:** An independent-consumer exercise against such a representation MUST NOT be counted toward EFS-050 unless the consumer is independent of the representation's authors and consults neither them nor unpublished material during the exercise; the consumer works only from artifacts that are publicly retrievable in immutable form and identified by version and content hash; the task, the managed units, and the distinctions to be preserved are fixed and recorded before the exercise; every result is recorded with the identifiers of the artifacts used; and each failure is classified under EFS-061. A negative or ambiguous result MUST be recorded rather than discarded.

### 18.2 What counts as the reproducible failure

EFS-050's failure clause admits two readings: a defect in an experimental representation's own schema counted as a "reproducible … failure", or a failure of documentation and composition. The two readings admit different evidence. This text adopts the second, which is the reading EFS-049 already states.

**EFS-061:** The reproducible interoperability or conformance failure required by EFS-050 MUST be a failure of documentation, source qualification, existing standards, or KEE composition to preserve a required distinction in an exchange or implementation. A defect in an experimental representation's own schema, shape, or documentation is not such a failure and MUST be recorded as a representation defect.

EFS-061 narrows what may count as EFS-050's failure. No conformer could have relied on the excluded reading: EFS-048 through EFS-051 gate Entity's own candidate decisions, EFS-049 already required evidence that documentation and composition are insufficient, and no candidate has advanced under either reading.

KEE v0.14.3 §15.7 states the corresponding gate for a KEE profile promotion: evidence "from at least two independently implemented producers/consumers, or from one implementation independent of the KEE reference assets." EFS-050's second alternative, one implementation and an independent consumer, is the Entity form of the same gate; EFS-050 additionally requires the reproducible failure EFS-061 defines.

## 19. Versioning, amendment, supersession, and publication

Within KEE, the Entity framework contract has no release or version number of its own. It changes only in a KEE release, under KEE's versioning rules (KEE §18 and Annex A), and each change is recorded in KEE's changelog and release notes. Where a requirement asks for the Entity version or baseline, the KEE version identifies it.

**EFS-052:** A published or designated baseline MUST NOT be silently rewritten for material changes. Material changes require an additive amendment or later version supported by an accepted decision.

**EFS-053:** Superseding artifacts MUST identify what they supersede, preserve traceability, and state effects on dependent artifacts and conformance claims.

**EFS-054, EFS-055, EFS-062, EFS-063 and EFS-064** governed the publication and versioning of this text as a separate specification: its publication repository, its own Semantic Versioning classes and maturity tiers, and the change of its declared KEE dependency. They do not apply within KEE, which versions this annex with the rest of the specification. Their identifiers are not reused.

## 20. Relationship to decision records

The decisions this text integrated were recorded while it was a separate specification. Those records are not published and impose nothing on a reader or implementer; this text states each decision as it applies and controls. Later changes are KEE decisions, recorded as KEE records them.

## 21. What this baseline does not yet standardize

No residual Entity semantic or implementation capability is standardized at KEE v0.14.3.

In particular, this baseline provides no accepted:

- root class or entity definition of its own (PROV's `prov:Entity` is used where KEE's RDF representation needs a class);
- ontology, vocabulary, context, schema, predicate, field set, or serialization;
- identifier, alias, pseudonym, name, representation, or referent crosswalk;
- continuity-assertion interchange;
- sovereignty, agency, intent, autonomy, identity, control, custody, ownership, consent, privacy, authority, responsibility, or legal-person model;
- operational-identity, workload, deployment, or AI-agent model;
- authentication, authorization, policy, enforcement, registry, credential, wallet, or attestation mechanism;
- residual Entity profile;
- executable Entity validator or reference implementation.

The absence of these artifacts is intentional at this baseline because current evidence supports boundary and composition requirements but does not establish a residual interoperability gap.

No exchange or implementation to date has shown a reproducible failure of documentation and composition for the three Section 18 candidates. That is consistent with KEE v0.14.3 §5, under which the KnoEdg and Entity boundaries are responsibility boundaries and "SHALL NOT be interpreted as mandatory KEE-owned ontology layers".

## 22. Open work

This text enables concrete work without inventing semantics. None of the following is a roadmap commitment (EFS-048): an exchange with an independent consumer or a second implementation; a documentary conformance declaration against this text by a downstream artifact; and collection of reproducible failure evidence, as EFS-061 defines it, before any unresolved candidate is reopened. None has been found to date.

Normative machine-checkable schemas or SHACL shapes remain appropriate only after an accepted residual profile justifies them. Experimental, non-normative representations are permitted under EFS-059 and EFS-060 for the sole purpose those requirements state. No experimental representation is currently publicly retrievable, so no independent-consumer exercise can yet count toward EFS-050 under EFS-060.

## 23. References

### Sources

- KEE v0.14.3 — `docs/specs/KEE-Specification-v0.14.3.md` (§0, §1.1, §5, §7.0, §7.1, §12.3, §15.7, §18, §19, §21), its release governance annex `docs/specs/KEE-Specification-v0.14.3-release-governance-annex.md`, and `normative-api/v0.14.3.json`
- `docs/profiles/README.md` (public profile status index)
- W3C PROV-O: The PROV Ontology — https://www.w3.org/TR/prov-o/ (`prov:Entity`, `prov:Agent`)
- XwkOnt, the crosswalk ontology — https://github.com/xwkont/xwkont (release `ontology-core-v0.3.0`)

### Other

- Semantic Versioning 2.0.0 — https://semver.org/
- RFC 2119 and RFC 8174
