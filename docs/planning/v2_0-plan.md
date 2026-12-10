# WASABI 2.0 — Product Vision & Discovery Design

**Document status:** Working planning document — product direction and initial capability scope established; detailed requirements remain in progress  
**Purpose:** Capture the intended direction, product philosophy, discovery capabilities, established decisions, scope boundaries, emerging directions, and open questions for WASABI 2.0.  
**Approach:** Collaborative product investigation. Approved 2.0 scope and established decisions are distinguished from detailed exploration, emerging directions, proposals, and unresolved questions. This document describes product intent and does not prescribe implementation, technology, architecture, or specific interface designs unless explicitly identified.

---

# 1. Project Context

WASABI is a personal media archive and taste-intelligence application for recording, evaluating, and exploring books, games, and video.

The existing application provides a foundation for:

- Maintaining a personal media archive.
- Recording evaluations through universal and media-specific scoring dimensions.
- Analyzing ratings, genres, distributions, and other archive characteristics.
- Identifying traits, observations, findings, designations, and identities.
- Presenting explainable interpretations of a user's media preferences.
- Preserving and restoring the archive through portable data export and import.

WASABI 2.0 is an opportunity to evolve the product beyond its original identity as a media-tracking application. It builds on the useful foundations of the existing application while establishing a more deliberate product model around the archive, intelligence derived from it, and recommendations informed by that intelligence.

## 1.1 Why 2.0?

The user's greatest personal excitement about WASABI is the possibility of **discovering unexpected patterns in their own taste**.

The value isn't merely recording what someone consumes or presenting familiar statistics in attractive visualizations.

The more compelling experience is discovering something about one's own preferences that wasn't previously obvious.

Examples of the desired experience:

- Discovering a recurring preference that crosses genre boundaries.
- Identifying similarities between seemingly unrelated works.
- Recognizing that preferences have changed over time.
- Understanding why an unusual or unexpected work received an exceptionally high or low evaluation.
- Finding connections between different forms of media that conventional categorization would miss.
- Discovering characteristics associated with both favorable and unfavorable experiences.
- Using those discoveries to identify movies outside the archive that the user might enjoy, with an explanation of why they may be a good fit.

WASABI should be able to surprise someone without making things up.

## 1.2 Intended Product Direction

WASABI 2.0 is built around three complementary product pillars:

**A. Archive**

A reliable, flexible, and user-controlled record of the Works someone has experienced and their individual Experiences with those Works. The archive preserves evaluations, personal responses, and the history of those experiences.

**B. Discovery**

An intelligence system that investigates the archive to uncover meaningful patterns in the user's tastes and experiences. It identifies affinities, relationships, changes over time, and exceptions, combining these perspectives when doing so produces additional insight. Discoveries must be grounded in evidence and explainable to the user.

**C. Recommendation**

A capability that uses established discoveries, particularly learned affinities, to identify movies outside the user's archive that they may enjoy. Recommendations must account for positive and negative preferences and explain their supporting evidence.

These pillars form a connected product experience. The Archive provides the evidence, Discovery develops an understanding of the user's tastes, and Recommendation uses that understanding to help the user explore movies they might love.

The three pillars are complementary parts of one product, rather than independent products or a hierarchy in which one is merely an optional extension. Each has an explicit role in the initial 2.0 product direction.

---

# 2. Foundational Product Principles

These principles should guide subsequent design decisions.

## 2.1 Evidence before interpretation

WASABI should distinguish between:

- What the archive explicitly records.
- What can be measured from that information.
- What patterns can be observed.
- What interpretations might explain those patterns.

A discovery must be grounded in actual archive evidence.

The system must also distinguish the user's recorded experience from information about the Work itself. A Work's characteristics may help explain a user's response, but those characteristics do not independently establish that the user liked, disliked, enjoyed, or was engaged by the Work.

## 2.2 Explainability

WASABI should show users why it reached a conclusion.

Where appropriate, discoveries and recommendations should expose:

- Contributing Works and Experiences.
- Relevant evaluations and dimensions.
- Relevant characteristics or categories.
- The number and coverage of supporting records.
- Data sufficiency.
- The strength of an observed association.
- The distinction between association strength and confidence.
- Relevant uncertainty and limitations.
- The relationship between a conclusion and its underlying evidence.

Opaque scores or unsupported conclusions should not be presented as established facts.

Explainability is an approved 2.0 capability. The extent and detail of evidence inspection may differ between capability areas, but users should be able to understand the basis of important discoveries and recommendation rationales.

## 2.3 Observation is not interpretation

A recurring characteristic does not automatically constitute a preference.

A correlation with high ratings does not automatically establish causation.

An interpretation is a hypothesis about what an observed pattern means, not necessarily an objective fact.

WASABI should be able to say what it sees, show why it sees it, and invite the user to decide what it means.

The system must distinguish:

- An individual observation.
- A recurring or measurable pattern.
- An interpretation of that pattern.
- A finding that meets the relevant evidence requirements to be presented as established.

These distinctions are important across all four discovery families and in recommendation explanations.

## 2.4 Preserve the user's interpretive authority

WASABI may identify patterns and propose explanations, but the user remains the authority on their own experience and preferences.

The system should not present psychological conclusions or definitive explanations of someone's taste without sufficient evidence and user context.

Users must retain control over their own archive records and the ability to inspect, correct, and manage important information about individual Works. This authority does not mean that every analytical conclusion requires user approval before it can be presented. WASABI must be capable of independently investigating the archive and explaining its findings.

Substantive user feedback intended to confirm, reject, or refine discovery-family conclusions is a future 2.x capability. Basic discovery-management actions, such as saving, dismissing, or marking a discovery as interesting, are organizational controls and do not constitute analytical feedback.

## 2.5 Avoid redundant concepts and terminology

Discoveries should not automatically become new Traits, Designations, or Identities.

Some findings may be temporary observations, unusual relationships, changes over time, exceptions, or questions worth investigating.

The existing conceptual vocabulary should be evaluated for usefulness rather than expanded for its own sake.

The four discovery families—Affinity, Relationships, Evolution, and Exceptions—represent distinct analytical responsibilities. Cross-family synthesis connects their findings but is not an additional discovery family.

Existing v1 concepts and systems should be evaluated as potential foundations or useful terminology, not automatically treated as equivalent to the 2.0 discovery model.

## 2.6 Archive Completeness and Historical Data

The quality and completeness of the archive directly affect the reliability of WASABI's analysis.

Historical media entries may contain incomplete evaluations, missing scores, or other gaps. Additional entries may also exist in external personal spreadsheets without yet being represented in the WASABI database.

These gaps matter because the intelligence system must distinguish between a genuine preference pattern and an apparent pattern caused by incomplete information.

For example, if several archive pages contain no scores, WASABI should not treat those missing evaluations as neutral responses or silently assume that the scored portion of the archive is representative.

Archive completeness should therefore be considered when evaluating:

- Average scores and scoring distributions.
- Positive and negative affinities.
- Comparisons between media types, genres, and periods.
- Relationships among Works and characteristics.
- Changes in preferences over time.
- The strength and reliability of discoveries.
- The evidence supporting recommendation matches and mismatches.

WASABI should be transparent about missing information, score coverage, and other limitations that affect its conclusions.

**Current archive remediation**

Historical archive remediation is an active archive-maintenance concern. Existing records may need corrections or completion where information was missing, incorrectly imported, or recorded inaccurately. Newer entries maintained outside the database may also need to be reviewed and reconciled with the archive.

The exact state of this work changes over time and should not be represented by a permanent numerical snapshot in this planning document.

This work improves the reliability and coverage of the current archive. It is distinct from defining the full future import capabilities of WASABI 2.0.

**Historical remediation and correction**

Users must be able to correct incomplete or inaccurate information in existing Work and Experience records. Corrections should preserve the distinction between the information's effective historical context and when the correction was recorded, where that distinction is relevant.

Historical remediation may involve reviewing existing records, correcting missing or inaccurate information, and carefully reconciling a known external record against an existing archive record.

**External data import and reconciliation**

Comprehensive external-data import is not an approved baseline 2.0 requirement. Broad workflows for importing arbitrary external collections, introducing large numbers of new Works and Experiences, mapping external schemas, and reconciling entire datasets are deferred to future 2.x development.

A narrower form of existing-record reconciliation has been explored as a possible 2.0 direction:

- The WASABI archive remains authoritative until the user accepts a proposed external change.
- External information is compared with an existing archive record rather than automatically replacing it.
- The user reviews and decides whether a proposed change should be applied.
- Matching uncertainty must be respected.
- The process must avoid unintended duplicates or loss of information.
- Discovery and import of entirely new records are not part of this narrower reconciliation model.

The precise scope, supported inputs, matching rules, review experience, and safeguards for this narrower capability remain to be established during CA-01 decomposition. It must not be treated as a commitment to comprehensive external import.

**Backup restoration is a separate workflow**

Restoring a WASABI backup is distinct from importing externally maintained data or reconciling an external record against the archive.

Backup and restoration preserve or recover the user's WASABI archive. They must not be treated as general-purpose import or reconciliation mechanisms. The initial 2.0 scope requires reliable backup and full archive restoration, while selective restoration and more elaborate recovery workflows are deferred to future 2.x development.

## 2.7 Distinguish Evaluation, Enjoyment, and Engagement

WASABI should not assume that a user's evaluation of a Work is equivalent to how much they enjoyed experiencing it.

These are related, but distinct aspects of a media Experience:

- **Evaluation:** How the user assesses the Work's qualities, execution, and overall merit.
- **Enjoyment:** How much the user actually enjoyed the Experience.
- **Engagement:** How strongly the Work held the user's attention or drew them into the Experience. A Work may be highly engaging without being particularly enjoyable, just as an enjoyable Experience does not necessarily demand sustained attention.

These dimensions may reinforce one another, but they can also diverge.

A user may highly appreciate a Work's writing, creativity, or artistic execution without particularly enjoying it. Conversely, a Work may provide an exceptionally enjoyable Experience without receiving equally high evaluations across other dimensions.

WASABI should preserve these distinctions rather than assume that one measurement can reliably represent the others.

Evaluation is part of the established Experience model. Enjoyment and engagement are recognized as distinct and potentially valuable aspects of personal response. Their precise measurement and capture remain open design questions; the initial 2.0 scope does not require an extensive enjoyment or engagement measurement system.

Where enjoyment or engagement information is available, the intelligence system may investigate it independently of evaluation. Missing historical enjoyment or engagement information must remain unknown.

Historical entries must not be assigned inferred enjoyment or engagement values merely because existing evaluations are high or low.

## 2.8 Data Ownership, Mutability, and Reinterpretation

- The user's archive is user-owned and user-managed. Users must retain the ability to correct, revise, update, and remove their own data.
- Work and Experience records are not immutable. Work information, Experience details, evaluations, and personal response information may change as users correct mistakes or reconsider their experiences.
- WASABI must preserve the distinction between a correction to previously recorded information and a reassessment that reflects a changed opinion or interpretation.
- The archive is the authoritative record of the user's Works, Experiences, and personal information. Analytical findings, affinities, relationships, and other intelligence outputs are derived from a particular saved state of that archive and its supporting information.
- WASABI must remain faithful to the chronology of recorded activity and subsequent revisions. A change to an existing record must not misrepresent when the original activity occurred or when the information was revised.
- Corrections and revisions must not leave outdated information permanently influencing current analysis after the user has refreshed the derived intelligence. Historical information may remain useful for understanding how a record or evaluation changed, but should not be confused with the current authoritative state.
- The application must be flexible enough to accommodate changing information without requiring users to preserve mistakes or outdated interpretations.
- Analytical outputs should be treated as evidence-supported interpretations of a particular archive state, not immutable facts. When underlying evidence changes, updated results may become available for the user to generate through the intelligence refresh process.
- Existing analytical results remain available until the user chooses to refresh. An archive change indicates that newer results are available; it does not, by itself, mean the previously generated results are necessarily wrong.
- The detailed history and lifecycle management of superseded discoveries should remain proportionate to the initial 2.0 scope. Comprehensive finding version histories and advanced dependency management are future 2.x considerations.

---

# 3. Independent and Collaborative Intelligence

A defining product decision emerged during the Affinity investigation.

The original mental model was:

**User records media → WASABI analyzes the archive → WASABI presents insights.**

A more capable model introduces a feedback loop:

**User records media → WASABI analyzes the archive → WASABI proposes a discovery → user responds → WASABI refines its understanding → future discoveries improve.**

The collaborative model offers greater interpretive depth but also introduces additional product and architectural scope.

WASABI 2.0 must establish the independent analytical capability and explainability necessary for the product to provide value without requiring users to participate in a continuous feedback process. More sophisticated collaboration can build on that foundation in future releases.

## 3.1 Core Principles

1. WASABI must independently analyze the user's archive without requiring user intervention.
2. Every important discovery must be inspectable and explainable, with its supporting evidence and reasoning available to the user.
3. Explainability is a core 2.0 capability. Users should be able to understand how and why a discovery was produced.
4. Users should be able to manage discoveries through basic organizational controls, including saving, dismissing, and marking discoveries as interesting.
5. Substantive user feedback on discoveries—such as confirming, rejecting, correcting, or commenting on interpretations—is deferred to future 2.x development.
6. User feedback, when introduced, must be preserved separately from the original archive evidence.
7. WASABI may eventually use substantive user feedback to refine future interpretations and analysis, provided that process remains transparent.

Explainability is a core capability of WASABI 2.0. Substantive user feedback and feedback-driven learning are intended as future collaborative capabilities beyond the initial 2.0 scope. Optional discovery-management controls are separate 2.0 capabilities and do not constitute analytical feedback.

Collaboration should deepen or clarify discoveries, not compensate for weak analysis.

It should not turn ordinary archive use into a questionnaire or require additional user effort before WASABI provides value.

## 3.2 Three Levels of Collaboration

| Level                | Capability                                                                                                                        | Scope      |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| 1. Explain           | Show evidence, reasoning, uncertainty, and contributing Works or Experiences                                                      | WASABI 2.0 |
| 2. Organize          | Allow users to save, dismiss, or mark discoveries as interesting without changing the analysis                                    | WASABI 2.0 |
| 3. Respond and learn | Allow users to confirm, reject, correct, or comment on discoveries and potentially incorporate that feedback into future analysis | Future 2.x |

These levels do not need to be implemented simultaneously.

The recommended progression is to establish independent discovery, explainability, and basic discovery management before investing in sophisticated feedback-driven intelligence.

## 3.3 Separate Evidence Sources

WASABI should distinguish between:

**Archive evidence**

What the user experienced, recorded, evaluated, and wrote about.

**Work information**

What is known or asserted about the Work itself, including descriptive metadata, characteristics, and other information obtained from external sources or developed through WASABI's interpretation.

**User insight**

What the user explicitly says about their own preferences, experiences, and interpretations beyond the information already represented in the archive.

For example:

WASABI discovers that highly evaluated Works frequently involve isolation.

The user later responds:

"I don't think it's isolation itself. I like the feeling of being alone in an unfamiliar place and having to figure things out."

That response is valuable information, but it should not retroactively rewrite the original archive evidence or silently transform the original discovery into a different conclusion.

The system should preserve the distinction between the original observation, the evidence supporting it, and the user's subsequent interpretation.

Substantive user insight of this kind is a future collaborative capability. The initial 2.0 product must nevertheless preserve the conceptual distinction so that future feedback can be incorporated without conflating it with original archive evidence.

## 3.4 Collaboration Should Be Evidence-Driven

Potential future interactions include:

- Confirming whether a discovery resonates.
- Rejecting an interpretation while retaining the underlying observation.
- Correcting an inferred characteristic.
- Explaining why certain Works were evaluated differently.
- Identifying which characteristics contributed to an Experience.
- Providing context that the archive alone cannot establish.

WASABI should involve the user when doing so meaningfully improves understanding, rather than asking questions merely because it can.

For the initial 2.0 scope, users must be able to correct their own archive records and inspect, correct, or exclude important information about individual Works. Those actions are not the same as providing substantive feedback on a discovery-family conclusion. The latter remains deferred to 2.x.

### Shared Evidence Foundation and Cross-Family Synthesis

WASABI's discovery families should operate as distinct analytical perspectives over a shared evidence foundation. They should not maintain isolated, competing representations of the archive or independently duplicate the underlying evidence they need.

**Shared Evidence Foundation**

WASABI should maintain a common, provenance-aware understanding of the user's archive and recorded Experiences.

This foundation should make relevant evidence available to all four discovery families, including:

- Information about individual Works and their established characteristics.
- The user's recorded evaluations and personal response information, including enjoyment or engagement where available.
- Historical archive activity and changes over time.
- Established relationships and other relevant connections between Works.
- The origins, reliability, limitations, and uncertainty associated with available information.

Evidence should retain its provenance and limitations as it moves between analytical contexts. Missing information, conflicting sources, and uncertain interpretations must remain distinguishable from established facts.

The shared evidence foundation establishes what WASABI knows and how that knowledge was obtained. It does not dictate how each discovery family must interpret the evidence.

**Family-Specific Reasoning**

Each discovery family retains its own analytical responsibilities, reasoning, and requirements for establishing findings.

The same evidence may be relevant to multiple families, but each family must interpret it according to its own purpose.

For example, evidence that a Work features isolation might contribute to:

- **Affinity:** Investigating whether the user tends to respond favorably or unfavorably to Works featuring isolation.
- **Relationships:** Investigating whether Works featuring isolation share other meaningful characteristics or connections.
- **Evolution:** Investigating whether Works featuring isolation have become more or less prominent in the user's archive over time.
- **Exceptions:** Investigating whether an individual Work featuring isolation received an unexpectedly different evaluation or response.

These are distinct questions supported by overlapping evidence. One family's conclusion must not automatically become another family's conclusion.

**Cross-Family Use of Findings**

Discovery families may use established findings from other families as additional supporting context when relevant.

However, a finding from another family must not be treated as an independently established fact or as sufficient evidence for a new conclusion. The receiving family must retain access to the underlying evidence and independently determine whether that evidence supports its own interpretation.

WASABI must preserve the distinction between:

- Original archive evidence.
- Work information and characteristics, including their provenance and uncertainty.
- Evidence-informed findings established by an individual discovery family.
- Additional supporting context contributed by findings from other families.
- New conclusions produced through cross-family synthesis.

References to the same underlying evidence must not be counted as independent corroboration merely because multiple families have used or interpreted it.

**Cross-Family Synthesis**

WASABI should be capable of combining independently established findings from multiple discovery families into a single, more complete discovery when their interaction provides meaningful additional insight.

Users should not be required to identify and assemble related findings themselves. WASABI should recognize when multiple analytical perspectives contribute to a coherent insight and present the result as a unified discovery.

Cross-family synthesis is an overarching capability of the intelligence system, not a fifth discovery family. Affinity, Relationships, Evolution, and Exceptions retain their individual responsibilities while contributing to a cohesive discovery experience.

**Emergent Discoveries**

In addition to combining existing findings, WASABI should be capable of identifying emergent discoveries: insights that arise from the interaction of multiple analytical perspectives and could not be established by any one family independently.

An emergent discovery must still be supported by identifiable evidence and explainable reasoning. Combining multiple perspectives does not automatically increase confidence or establish significance.

WASABI should make it possible to inspect the contributing findings, their underlying evidence, and the reasoning that connects them. Uncertainty and limitations must remain visible throughout the synthesis.

**Scope and Safeguards**

For the initial 2.0 scope:

- All four discovery families draw from the shared evidence foundation.
- Each family establishes its own conclusions according to its analytical responsibilities.
- Established findings from other families may contribute additional supporting context.
- Cross-family synthesis may combine independently established findings into unified discoveries.
- Straightforward emergent discoveries may arise from interactions between multiple families where the supporting evidence and reasoning can be clearly explained.
- Evidence provenance, uncertainty, and the distinction between evidence and interpretation must remain traceable.

Building new conclusions through extended chains of other families' findings, where those conclusions depend on multiple layers of derived findings rather than direct supporting evidence, is not an established 2.0 requirement. This more extensive form of analytical dependency may be investigated in future development.

The purpose of cross-family collaboration is to produce more complete and meaningful discoveries without sacrificing the independence, explainability, or evidentiary standards of the individual discovery families.

### Ongoing Analysis and Discovery Reassessment

WASABI's understanding of the archive should evolve as new evidence becomes available. Discoveries should not be treated as permanent conclusions that remain valid regardless of subsequent changes to the archive or its interpretation.

**Discoveries as Evidence-Supported Interpretations**

Discoveries represent WASABI's current evidence-supported understanding of the archive at the time the intelligence was last refreshed.

Their conclusions may change as the archive changes, Work information is corrected or updated, or the user revises Experience evaluations and other recorded information.

For example, an entry initially identified as an exception may no longer be unusual after additional Works establish a broader pattern. Similarly, new evidence elsewhere in the archive may reveal that an earlier discovery was incomplete or that its significance has changed.

WASABI should be able to revise, qualify, or withdraw discoveries when a refreshed analysis shows that their original conclusions are no longer supported.

The evidence and reasoning behind the currently presented discoveries must remain inspectable. Comprehensive historical versioning of every superseded discovery is not a baseline 2.0 requirement.

**User-Triggered Batch Refresh**

The 2.0 product model is based on user-triggered reassessment of the intelligence derived from the archive.

When relevant archive information or supporting Work information changes, WASABI should indicate that updated analytical results are available. This indication does not mean that existing results are necessarily wrong or unusable; it means they reflect an earlier saved state.

The user decides when to refresh the intelligence.

A refresh should:

- Use the latest saved archive information available at the time the refresh is performed.
- Reassess the analytical outputs that belong to the intelligence experience.
- Update or withdraw findings that are no longer supported.
- Make the resulting outputs available as a coherent set derived from the same underlying archive state.
- Preserve the existing results until the user chooses to perform the refresh.

The user should not be required to select individual findings or determine which analytical families need reassessment. The refresh is a batch operation from the user's perspective.

**Shared Archive Snapshot**

All analytical outputs presented together as the current intelligence experience must reflect the same underlying saved archive state.

WASABI must not present a mixture in which some families reflect newer archive information while others still reflect an older state, without clearly communicating that inconsistency.

The system should be able to identify whether the currently available intelligence reflects the latest saved archive state and whether newer results are available.

The archive remains authoritative. Intelligence outputs are derived from a particular archive snapshot and must not be treated as a second authoritative record of the user's experiences.

**Reassessment and Internal Processing**

The user-facing model is user-triggered batch refresh. This does not prescribe how WASABI performs the work internally.

Caching, precomputation, incremental calculations, and other internal optimizations may be used where they preserve the agreed product behavior:

- Archive changes make updated results available.
- Existing intelligence remains available until the user chooses to refresh.
- A refresh uses the latest saved archive state.
- The current intelligence outputs presented together reflect a consistent archive snapshot.

Automatic event-driven publication of new findings, scheduled broader reassessment, and sophisticated dependency-based reassessment are not baseline 2.0 requirements.

**Recommendation Generation Is Separate**

Recommendation generation is a separate capability from intelligence reassessment.

The intelligence refresh updates the archive-derived findings and affinities. Recommendation generation consumes the latest available intelligence when recommendations are requested or otherwise generated through the recommendation capability.

Generating recommendations is not automatically coupled to every intelligence refresh. The detailed recommendation-generation and refresh workflow remains subject to the CA-13 requirements and its open questions.

**Scope Direction**

For 2.0, the intelligence lifecycle must provide a clear and reliable way for users to refresh derived intelligence when archive changes make updated results available.

The product model is deliberately simpler than a continuously and automatically reassessed intelligence system. More sophisticated dependency tracking, granular automatic reassessment, background scheduling, and comprehensive finding-version management remain future 2.x possibilities.

# 4. Discovery Families

Four discovery families form the analytical foundation of WASABI 2.0:

1. Affinity
2. Relationships
3. Evolution
4. Exceptions

All four families are part of the approved initial 2.0 capability scope. They have distinct analytical responsibilities and contribute to a unified discovery experience.

Their inclusion in the 2.0 scope does not mean that every possible analytical technique, visualization, or advanced capability described during exploration is required for the initial release. Each family has a bounded core responsibility, with more sophisticated extensions reserved for future 2.x development.

The families are conceptually distinct but interconnected. They should use a shared evidence foundation without duplicating evidence or treating one family's conclusions as automatically established by another.

## 4.1 Discovery Quality Criteria

Each family and its individual findings should be evaluated against common standards.

| Criterion        | Question                                                                                             |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| Discoverability  | Can it reveal something the user might not have noticed independently?                               |
| Evidence         | Can WASABI show what supports the discovery?                                                         |
| Interpretability | Can it explain the finding clearly?                                                                  |
| Reliability      | Can it distinguish meaningful patterns from coincidence or insufficient data?                        |
| Distinctiveness  | Does it provide a useful analytical perspective without duplicating another family's responsibility? |

The families should also be evaluated for overlap, evidence requirements, dependencies, and the value they provide to the overall product.

These criteria guide the quality of discoveries. They are not a further gate for deciding whether the four approved families belong in WASABI 2.0.

## 4.2 Discovery Value: Revelation and Confirmation

WASABI should favor discoveries that reveal something the user might not have recognized independently, while retaining the ability to identify and confirm patterns the user may already suspect.

The desired experience is not simply one of validating a user's existing beliefs about their preferences.

WASABI should be capable of:

- Revealing connections that are not obvious from conventional categories.
- Identifying recurring characteristics the user may not have consciously noticed.
- Challenging assumptions when the archive provides evidence that points in another direction.
- Confirming suspected patterns when the evidence supports them.
- Presenting unexpected findings without exaggerating their significance merely because they are surprising.

A discovery should not be considered valuable solely because it is unusual. It must also be meaningful, sufficiently supported, and explainable.

Potential considerations when evaluating discovery value include:

- **Non-obviousness:** Does the discovery reveal something beyond what the user could readily infer?
- **Evidence strength:** How much relevant information supports it?
- **Specificity:** Does it identify a meaningful quality or connection rather than a vague similarity?
- **Explanatory value:** Does it help the user understand their relationship with media?
- **Surprise:** Does it challenge or expand the user's existing understanding?
- **Distinctiveness:** Does it provide information not already covered by another discovery?

Frequency and statistical strength should not be treated as equivalent to significance. A frequently occurring pattern may be uninteresting, while a less frequent relationship may be highly informative.

**Working principle: Favor revelation while retaining confirmation.**

WASABI should seek to expand the user's understanding, not merely reinforce it.

---

# 5. Discovery Family: Affinity

**Central question: What do I consistently respond to?**

Affinity investigates characteristics and qualities associated with how users evaluate, enjoy, and engage with their media Experiences.

It should identify more than genre preferences or simple averages.

A basic discovery might be:

"You rate science-fiction games highly."

A more meaningful discovery might be:

"Across several media types, you tend to rate Works highly when they involve isolation, constrained environments, and gradually revealing an unfamiliar system."

The second discovery is more interesting because it attempts to identify underlying characteristics rather than restating conventional categories.

Affinity is the primary intelligence foundation for the initial movie recommender. The recommender must use learned affinities rather than relying only on genre matching or hand-authored rules.

## 5.1 Two Sources of Affinity Discovery

### A. Known dimensions

Affinity 2.0 should investigate both characteristics already measured by the application and characteristics that can be established through the shared understanding of archived Works.

Both structured and unstructured archive information may contribute to Affinity analysis. WASABI should not be limited to predefined scoring dimensions or characteristics explicitly categorized by the user.

Affinity should draw on the shared evidence foundation established for WASABI, including user-provided archive information and sufficiently supported information about individual Works.

This allows Affinity to investigate associations between the user's responses and characteristics that may not be explicitly recorded by the user but can be established from available Work information.

External information must retain its source attribution and relevant uncertainty. WASABI-inferred characteristics must remain distinguishable from user-identified characteristics and externally asserted information.

Affinity must not treat an inferred characteristic as an established fact merely because it is available in a Work Profile. Its conclusions must remain proportionate to the underlying evidence and its limitations.

Examples:

- Users consistently rate atmosphere higher than pacing.
- Games with strong progression systems receive higher gameplay scores.
- Highly evaluated films tend to score well in writing and creativity regardless of genre.
- Evaluations of a particular dimension change over time.

Existing scoring dimensions provide structured evidence, but analysis must account for missing scores, sample sizes, media-type differences, and other limitations.

### B. Characteristics beyond existing scoring dimensions

WASABI should be capable of investigating characteristics that are not themselves existing evaluation dimensions.

These may be identified through the available understanding of archived Works, including descriptive information and structured characteristics.

Illustrative characteristics:

- Isolation.
- Confinement.
- Unreliable narration.
- Gradual revelation.
- Institutional systems.
- Liminal environments.
- Unusual narrative structures.
- Moral ambiguity.
- Environmental storytelling.

These are examples, not an agreed fixed taxonomy.

The goal is not to require users to score every possible characteristic in advance. WASABI should use the structured Work information available to it, investigate promising associations with the user's responses, and expose the evidence supporting those interpretations.

Characteristics must be sufficiently supported before they are used to establish meaningful associations. Their provenance and uncertainty must remain visible, and missing information must not be treated as evidence that a characteristic is absent.

WASABI must preserve the distinction between user-identified characteristics, characteristics asserted by external sources, and characteristics inferred by the system. An inferred characteristic must never silently become a user-confirmed fact.

The initial 2.0 requirement is to maintain enough structured Work characteristics to support useful Affinity analysis and movie recommendations. Comprehensive automated enrichment, extensive descriptive profiles, and broad multi-provider enrichment workflows are not implied by this requirement and remain future 2.x possibilities.

## 5.2 Evidence Sources and Provenance

Affinity should use the shared, provenance-aware evidence foundation established in Section 3.

This includes the user's recorded evaluations and personal response information, including enjoyment and engagement where available, alongside available information about individual Works and their characteristics.

Affinity retains responsibility for independently determining how characteristics relate to the user's responses. Information and findings from other discovery families may provide additional supporting context, but must not automatically establish Affinity conclusions.

The use of external information does not change Affinity's central purpose: investigating how the characteristics of media relate to the user's Experience and responses.

Relevant sources include:

1. **Structured archive evidence:** Existing scores, evaluation dimensions, genres, media types, dates, and other structured fields.
2. **User-authored evidence:** Reviews, notes, observations, descriptions, and other text supplied by the user.
3. **User-identified characteristics:** Characteristics explicitly recorded, selected, or otherwise identified by the user.
4. **Externally sourced Work information:** Claims or descriptions obtained from external sources and associated with their provenance.
5. **WASABI-inferred characteristics:** Characteristics identified through analysis of available Work information and other archive content.

These sources are not interchangeable.

WASABI must preserve the provenance of each characteristic and make it possible to distinguish an explicitly user-identified characteristic from one asserted by an external source or inferred by the system.

An inferred characteristic must never silently become a user-confirmed fact.

**External Information**

External information may contribute to Affinity through the shared Work-understanding capabilities described in Section 9.2.

Affinity should use only information relevant to its particular analytical questions, and must preserve the distinction between source claims, WASABI interpretations, and user-provided evidence.

External information does not independently establish a user's preferences or responses. It helps WASABI understand the characteristics of the Works being evaluated; the user's recorded Experience remains the evidence for how they responded to those Works.

The provenance and uncertainty of external information must remain available when Affinity uses it to support an association.

## 5.3 Stages of Discovery

Affinity should distinguish between individual observations, emerging associations, and established affinities.

**Observation:** WASABI identifies a characteristic or quality within an individual entry. An observation may be supported by a single entry when sufficient evidence exists, but it does not independently establish an affinity.

**Emerging association:** WASABI identifies a possible relationship between a characteristic and one or more aspects of the user's response. The available evidence may suggest a meaningful pattern, but remains insufficient to establish it reliably. These findings should be presented provisionally.

**Established affinity:** WASABI identifies a recurring association supported by evidence across multiple entries. An established affinity should reflect a sufficiently consistent and meaningful pattern rather than an isolated observation or coincidence.

These stages must not be collapsed into one confident-sounding statement. WASABI should communicate the distinction between an observed characteristic, a possible association, and an established pattern.

A single Experience may provide useful evidence about an individual Work, but it does not by itself establish a recurring affinity.

## 5.4 Positive, Negative, Conditional, and Neutral Affinities

Affinity must investigate more than simply whether a characteristic is associated with high or low evaluations.

**Positive affinity**

Characteristics associated with favorable user responses.

Example: A user consistently gives high evaluations to stories involving ambiguous endings.

**Negative affinity**

Characteristics associated with unfavorable user responses.

Example: A user consistently gives low evaluations to stories involving unresolved endings.

**Conditional affinity**

Characteristics whose relationship with user responses changes depending on context.

Example: A user dislikes slow pacing in action games but enjoys it in psychological horror.

The same characteristic may have different associations depending on genre, medium, context, or combinations of other characteristics. WASABI should preserve these conditional relationships rather than flattening them into universal positive or negative preferences.

**Neutral or mixed affinity**

Characteristics that do not show a consistently favorable or unfavorable relationship with user responses, or that produce varied responses across entries.

Neutral or mixed associations may still be meaningful. A characteristic might be consistently present across highly varied Experiences, or have little apparent relationship with evaluation.

WASABI should distinguish a genuinely neutral or mixed association from a situation where insufficient evidence exists to determine the relationship.

These categories are not necessarily mutually exclusive. A characteristic may have different associations across contexts or evaluation dimensions.

## 5.5 Important Qualification: Low Ratings Are Not Automatically Dislikes

Low evaluations may reflect:

- Technical problems.
- Poor execution.
- Unmet expectations.
- A mismatch with the user's interests.
- Other contextual factors.

WASABI should not automatically interpret every low evaluation as evidence of a negative preference.

It should distinguish an unfavorable evaluation of a particular Work from a recurring negative affinity toward one of its characteristics.

Likewise, a high evaluation does not automatically establish that the user enjoyed or felt engaged by the Experience.

Affinity should investigate relationships between characteristics and the user's recorded responses without assuming that evaluation, enjoyment, and engagement are interchangeable.

## 5.6 Additional Analytical Capabilities

Affinity 2.0 should investigate several dimensions of association beyond identifying individual positive or negative preferences.

**Combinations of Characteristics**

Affinity should investigate combinations of characteristics that may reveal associations not apparent when examining each characteristic independently.

For the initial 2.0 scope, this investigation should focus on:

- Pairs of characteristics.
- Small groups of characteristics.

For example, isolation and unreliable narration may not independently show a consistent relationship with favorable evaluations, but Works combining both characteristics may receive consistently strong evaluations.

WASABI should distinguish observed combinations from meaningful associations. Combinations must be supported by sufficient evidence rather than generated indiscriminately.

More complex combinations involving larger numbers of characteristics are deferred to future expansion unless their value and implementation requirements justify inclusion.

**Temporal Changes in Affinity**

Affinity findings may be compared across earlier and more recent archive periods to help identify whether an association appears to have changed.

The basic 2.0 responsibility is to support meaningful comparisons between current and earlier affinities as part of the broader Evolution capability. The system should preserve the distinction between an earlier pattern and a more recent pattern rather than overwriting the historical interpretation.

Sophisticated temporal affinity modeling, detailed contextual weighting, and complex detection of evolving or conditional affinities are future 2.x considerations.

A change in association should not automatically be interpreted as permanent or explained through unsupported assumptions about the user's motivations.

**Inconsistent Responses**

Affinity should investigate meaningful inconsistencies in how the user responds to Works with similar characteristics.

For example, two Works may share several characteristics but receive dramatically different evaluations.

Rather than automatically treating the difference as noise or an exception, WASABI may investigate whether other characteristics, combinations, or contextual factors help explain the difference.

If the available evidence does not explain the inconsistency, WASABI should preserve it as an observation rather than inventing an explanation.

This capability should complement Exceptions without replacing its responsibility for identifying and explaining unusual individual entries.

**Individual Evaluation Dimensions**

Affinity should investigate relationships between characteristics and individual evaluation dimensions, rather than relying exclusively on overall evaluation scores.

For example, a characteristic may be associated with high atmosphere evaluations but low gameplay evaluations, producing an average overall score that conceals the relationship.

WASABI should preserve these distinctions and investigate whether characteristics contribute differently to individual aspects of a media Experience.

**Enjoyment and Engagement**

Affinity should investigate enjoyment and engagement as distinct analytical subjects alongside evaluation, provided the relevant measurements are available.

It should be capable of investigating:

- Characteristics associated with greater or lesser enjoyment.
- Characteristics associated with stronger or weaker engagement.
- Characteristics that affect evaluation differently from enjoyment or engagement.
- Instances where evaluation, enjoyment, and engagement reinforce or diverge from one another.

Missing historical enjoyment or engagement information must remain unknown. WASABI must not infer these measurements from existing evaluations or other unrelated evidence.

The scoring-system implementation of enjoyment and engagement remains an open design question. Defining Affinity's ability to investigate these dimensions does not require that question to be settled first.

**Cross-Media and Media-Specific Affinities**

Affinity should investigate both associations that appear across multiple media types and associations that are specific to an individual medium.

For example:

- A characteristic may be associated with favorable responses across books, games, and video.
- A characteristic may be appealing in one medium but not another.
- A characteristic may have different relationships with evaluation, enjoyment, or engagement depending on the medium.
- An apparent cross-media affinity may be primarily driven by one particular media category.

WASABI should not assume that a preference transfers universally between different kinds of media Experiences.

Cross-media analysis should complement, not replace, media-specific analysis.

## 5.7 Evidence Sufficiency, Association Strength, and Confidence

Affinity must distinguish between insufficient evidence and evidence that does not demonstrate a meaningful association.

These are different analytical outcomes:

**Insufficient evidence**

The archive does not contain enough relevant information to determine whether a meaningful association exists.

**No demonstrated association**

Sufficient relevant evidence has been examined, but WASABI has not identified a meaningful relationship between the characteristic and the user's response.

**Established association**

Recurring evidence supports a meaningful relationship between the characteristic and the user's response.

**Inconsistent or conditional association**

A relationship is observable, but its direction or strength varies across contexts, entries, media types, or evaluation dimensions.

WASABI should not interpret insufficient evidence as neutrality, indifference, or evidence that no preference exists.

**Association Strength and Confidence**

WASABI should investigate and communicate both the strength of an observed association and its confidence.

- **Association strength** describes how pronounced or consistent the observed relationship is.
- **Confidence** describes how well the available evidence supports the interpretation.

These concepts must remain distinguishable. A pronounced association based on very few entries should not automatically receive high confidence.

Where appropriate, WASABI should expose:

- The number of relevant entries.
- The available evidence and its coverage.
- The observed strength and consistency of the association.
- Relevant contextual differences.
- Uncertainty and limitations.

WASABI should avoid presenting numerical measures as more scientifically precise than the underlying evidence warrants.

**Provisional Findings**

Potentially meaningful associations may be presented even when the evidence is insufficient to establish a reliable pattern, provided they are clearly identified as provisional.

As the archive grows, a provisional finding may become an established affinity, remain uncertain, or be withdrawn if subsequent evidence no longer supports it.

## 5.8 Provisional Affinity Definition

**Affinity investigates characteristics and qualities associated with how users evaluate, enjoy, and engage with their media Experiences, including positive, negative, conditional, neutral, mixed, and inconsistent responses.**

It should:

1. Analyze existing structured evaluation dimensions and other available measurements.
2. Use sufficiently supported Work characteristics available through the shared evidence foundation, while preserving provenance and uncertainty.
3. Distinguish user-identified characteristics from externally asserted and WASABI-inferred characteristics.
4. Identify individual observations and distinguish them from emerging and established affinities.
5. Investigate positive, negative, conditional, neutral, and mixed associations.
6. Investigate combinations of characteristics, initially limited to pairs and small groups.
7. Support meaningful comparisons between earlier and more recent affinities in coordination with Evolution, without requiring sophisticated temporal affinity modeling.
8. Investigate inconsistencies between Works with similar characteristics.
9. Analyze associations with individual evaluation dimensions and overall evaluation.
10. Investigate enjoyment and engagement independently of evaluation when measurements are available.
11. Support both cross-media and media-specific affinity analysis.
12. Communicate association strength, confidence, evidence sufficiency, and limitations.
13. Preserve the distinction between insufficient evidence and evidence that does not demonstrate a meaningful association.
14. Keep its analytical responsibilities distinct from Relationships, Evolution, and Exceptions.

Affinity should identify meaningful patterns without assuming that every characteristic represents a universal preference or that every observed association has a definitive explanation.

## 5.9 Affinity Status

The conceptual investigation is sufficiently developed to establish Affinity as an approved 2.0 capability. Its detailed detection methods, thresholds, and implementation requirements remain open.

**Approved 2.0 direction:**

- Associations between available Work characteristics and user responses.
- Use of existing structured evaluation dimensions and other relevant recorded measurements.
- Use of sufficiently supported structured characteristics beyond conventional genres and scoring dimensions.
- Preservation of user-identified, externally asserted, and WASABI-inferred characteristic provenance.
- Individual observations, emerging associations, and established affinities.
- Positive, negative, conditional, neutral, and mixed associations.
- Pairs and small groups of characteristics.
- Investigation of inconsistent responses.
- Associations with individual evaluation dimensions and overall evaluation.
- Separate analysis of evaluation, enjoyment, and engagement when measurements are available.
- Cross-media and media-specific affinity analysis.
- Explicit treatment of evidence sufficiency, association strength, confidence, and limitations.
- Use of established affinities as the primary intelligence foundation for movie recommendations.

**Future 2.x considerations:**

- More complex combinations involving larger numbers of characteristics.
- Investigating the independent contributions of overlapping characteristics.
- Sophisticated temporal affinity modeling and contextual weighting.
- Substantive user feedback that refines affinity interpretations.
- Feedback-driven improvements to future affinity analysis.

**Still unresolved:**

- How WASABI identifies and classifies previously unmeasured characteristics.
- How inferred characteristics are validated and represented.
- How external information sources are selected and evaluated for relevance and reliability.
- How conflicting or incomplete external claims are handled while preserving source provenance and uncertainty.
- How association strength and confidence are calculated.
- How sample sufficiency is determined.
- How contextual relationships and conditional associations are represented.
- How basic comparisons between earlier and more recent affinities should be presented.
- How characteristic combinations are investigated without generating excessive coincidental patterns.
- How enjoyment and engagement are measured and represented in the archive.

These are remaining design and technical investigation questions, not reasons to leave the conceptual scope undefined.

---

# 6. Discovery Family: Relationships

**Central question: What do seemingly unrelated things in someone's archive have in common?**

Relationships investigates connections between Works that aren't necessarily obvious from conventional classifications.

This may be one of WASABI's most distinctive opportunities.

Consider a hypothetical archive:

- A science-fiction film rated 5/5.
- A psychological horror game rated 4.9/5.
- A mystery novel rated 4.8/5.
- An experimental puzzle game rated 4.9/5.

These Works may differ significantly in medium, genre, setting, and narrative convention.

However, they might share characteristics such as:

- An unfamiliar environment.
- Rules that aren't immediately apparent.
- Gradual discovery of how a system works.
- A growing sense that something isn't quite right.
- An audience or player actively assembling an explanation.

WASABI could discover this relationship without relying on genre labels.

## 6.1 Possible Relationship Types

These are initial investigative categories, not a finalized taxonomy.

Relationships may investigate connections through several broader mechanisms:

- **Similarity:** Identifying Works or characteristics that share meaningful qualities.
- **Contrast:** Identifying meaningful differences between Works or characteristics that otherwise appear similar or related.
- **Clustering:** Identifying groups of Works connected by combinations of characteristics, even when no single characteristic explains the entire grouping.
- **Association:** Identifying relationships between characteristics themselves, rather than only identifying characteristics shared by individual Works.

These mechanisms are complementary investigative approaches, not necessarily mutually exclusive relationship types. The examples below illustrate possible discoveries rather than establish a finalized taxonomy.

The approved 2.0 core requires meaningful similarities and contrasts between Works based on shared characteristics. More sophisticated clustering, network analysis, and complex relationship taxonomies are future 2.x possibilities.

### A. Shared characteristics

Works that share qualities despite belonging to different genres or media types.

Example:

A user's highly evaluated games and films disproportionately involve isolation and constrained environments.

### B. Unexpected genre relationships

Genres or categories that seem unrelated but repeatedly appear together among highly evaluated entries.

Example:

A user evaluates certain psychological horror films and science-fiction games highly. Their shared qualities may be more meaningful than their genre labels.

### C. Cross-media relationships

Discovering that Works in books, games, and films share common patterns.

Example:

The narrative structures a user enjoys in games also appear in favorite books, even though the Experiences deliver them differently.

### D. Structural relationships

Connections based on how a Work is constructed rather than what it is about.

Example:

A user consistently responds positively to stories that withhold information, gradually reveal rules, and force reinterpretation of earlier events.

### E. Contrasting relationships

Works that seem similar but produce very different evaluations.

Example:

Two games share a setting, genre, and gameplay structure, but one receives an exceptionally high evaluation and the other a poor one.

These contrasts may be just as informative as similarities.

## 6.2 The User's Desired Discovery Experience

The user explicitly selected **all of the following, plus other kinds of connections not yet considered**:

1. "These five things you rated highly have something surprisingly specific in common."
2. "These two things you thought were unrelated are actually connected in a way you might not have noticed."
3. "You respond to the same underlying qualities across completely different kinds of media."
4. Other forms of unexpected connections that may emerge during investigation.

This is a broad endorsement of the Relationships concept, not a commitment to a specific implementation or exhaustive taxonomy.

The examples are illustrative. Relationships should remain open to meaningful connections that are not anticipated by the initial categories, provided they can be explained and supported by evidence.

## 6.3 Scope Boundary: Archive Relationships vs. External Recommendations

WASABI has two distinct capabilities for exploring connections beyond an individual archived Work.

**Archive-internal relationships**

Relationships investigates Works and characteristics already represented in the user's archive, identifying meaningful connections, similarities, contrasts, and associations.

Its purpose is to reveal what the user's existing collection has in common, including connections the user might not have recognized independently.

This is an archive-intelligence capability and should remain valuable independently of any external media catalog.

**External recommendations**

Recommendations looks beyond the archive to identify movies the user has not yet recorded. It uses established intelligence, particularly the user's established affinities, to identify potentially relevant Works and explain why they may be a good fit.

This is a product capability in its own right, not an additional discovery family. Its recommendations should be grounded in established evidence, while remaining distinct from the analysis that produced that evidence.

**The boundary**

Relationships answers: _What do the Works and characteristics already in my archive have in common?_

Recommendations answers: _What movies outside my archive might I want to experience, and why might they be right for me?_

The two capabilities may draw on related intelligence, but they have different subjects and responsibilities. Recommendations may consume established findings from the intelligence system; it does not replace or redefine the work of the discovery families.

## 6.4 Current Status

The broad ambition and initial 2.0 responsibility of Relationships are established.

**Sources and provenance of relationship evidence**

Relationships may draw on relevant information available through the shared, provenance-aware evidence foundation, including:

- Structured archive data, such as genres, media types, and recorded characteristics.
- Available descriptive information and structured characteristics about individual Works.
- External source information about individual Works where available and relevant.
- User-authored observations and interpretations.
- WASABI-inferred characteristics and relationships.

WASABI must preserve where each piece of evidence originated and how each relationship was established. An explicitly recorded genre, an external source claim, an inferred characteristic, and a relationship established through WASABI's analysis must not be presented as though they have the same evidentiary status.

User-provided context may help WASABI investigate or interpret a relationship. However, user-created relationship records and collaborative confirmation, rejection, or refinement of relationship discoveries are deferred to 2.x.

The system must retain the distinction between the underlying evidence, WASABI's interpretation, and any subsequent user input.

**Relationship to Affinity**

Relationships must not be limited to highly evaluated Works or connections among Works the user likes. Two Works may share meaningful characteristics even when the user evaluates them very differently.

WASABI should distinguish between identifying a relationship and investigating how the user responds to that relationship.

Affinity primarily investigates associations between characteristics and the user's evaluations, enjoyment, or engagement. Relationships investigates meaningful connections among Works and characteristics, regardless of the user's response.

This distinction allows Relationships to identify connections that may be useful or interesting even when they do not indicate a positive preference.

**Approved 2.0 core**

- Identify basic relationships between Works based on shared characteristics.
- Identify meaningful similarities and contrasts.
- Support discovery and provide relevant context for recommendations.
- Explain the characteristics and evidence behind identified relationships.

**Future 2.x possibilities**

- Sophisticated clustering and network analysis.
- Extensive relationship taxonomies.
- Complex multi-step relationship discovery.
- Large-scale relationship visualization.
- User-created relationships.
- More extensive exploration of tentative, emerging, indirect, and provisional connections.

**Still to investigate**

- What qualifies as a meaningful relationship?
- How should WASABI discover shared characteristics?
- Which relationship mechanisms are genuinely distinct?
- What can be discovered from available structured archive data?
- What requires additional Work information or user-authored notes?
- How should similarity and contrast be represented?
- How should WASABI avoid inventing connections?
- How should relationship discoveries differ from Affinity?
- How should basic relationship findings be presented and explored?

No specific algorithms, AI systems, embeddings, external catalogs, or implementation approaches have been selected.

## 6.5 Relationship Discovery: Favor Revelation While Retaining Confirmation

Relationships should prioritize uncovering connections the user might not have recognized independently.

The goal is not simply to validate existing assumptions about the user's taste. WASABI should be capable of identifying relationships that challenge expectations, connect seemingly unrelated Works, or reveal common qualities across different media types.

However, confirmation remains valuable. A discovery that supports something the user has suspected may still provide meaningful evidence and a clearer understanding of why the pattern exists.

Potential considerations for prioritizing relationship discoveries include:

- **Non-obviousness:** Is the connection difficult to recognize through conventional categories?
- **Evidence strength:** Are the shared characteristics or relationships sufficiently supported?
- **Specificity:** Does the finding identify a meaningful connection rather than a generic similarity?
- **Explanatory value:** Does it help explain something about the Works or the user's responses?
- **Surprise:** Does it reveal an unexpected connection or challenge an existing assumption?

WASABI should distinguish between a relationship that is genuinely meaningful and one that is merely unusual.

A rare coincidence is not automatically an important discovery, and a familiar pattern is not automatically uninteresting.

Discoveries should also be allowed to contradict the user's expectations when the evidence supports doing so. User feedback may eventually provide additional context for interpreting discoveries, but substantive feedback-driven refinement of relationship analysis is deferred to 2.x. Discoveries in 2.0 must remain grounded in the available evidence rather than being shaped to agree with the user's initial interpretation.

This principle should guide how Relationships identifies, evaluates, and prioritizes connections, without requiring every discovery to be surprising.

**Working principle: Favor revelation while retaining confirmation.**

# 7. Remaining Discovery Families

Evolution and Exceptions are approved WASABI 2.0 discovery families. Their intended purposes, core responsibilities, and initial scope boundaries are established.

The detailed detection methods, evidence thresholds, and presentation approaches remain subjects for further investigation. Exploratory concepts in this section should not be interpreted as automatic 2.0 launch requirements.

## 7.1 Evolution

**Central question: How have my interests, attention, and priorities shifted over time?**

Evolution investigates how a user's relationship with media changes over time.

The goal is not necessarily to determine whether someone likes different things now. It is to identify changing interests, periods of concentrated attention, emerging priorities, and recurring patterns.

Potential areas of investigation include:

**Trends and changing interests**

- Genres or media types that become more or less prominent in the user's consumption.
- Characteristics or themes that increasingly attract the user's attention.
- Interests that emerge, strengthen, fade, or return.
- Changes in the kinds of Experiences the user records over time.

**Trends and phases are related but distinct.** A trend describes a directional change in the prominence of an interest or characteristic over time. A phase describes a period of concentrated or particularly prominent activity or interest. A phase does not necessarily indicate a sustained directional change, and a trend does not necessarily form a clearly bounded phase. WASABI should preserve this conceptual distinction even where more sophisticated phase detection is deferred.

**Periods of interest**

Potential areas of investigation include:

- Periods of concentrated activity in particular genres, themes, or characteristics.
- Temporary interests that may not represent permanent preference changes.
- Recurring periods in which the user returns to particular kinds of media.
- Overlapping interests that develop independently of one another.

**Shifting priorities**

- Characteristics that appear to become more or less important in recent evaluations.
- Changes in the qualities the user particularly appreciates.
- Differences between what the user consumes, what they evaluate highly, and what they actually enjoy.
- Changes in enjoyment or engagement that may not be reflected in composite scores.

**Two complementary perspectives**

Evolution should distinguish between:

- **Consumption and attention:** What the user is exploring, returning to, or recording.
- **Evaluation and experience:** What the user evaluates highly, enjoys, and finds engaging.

These perspectives tell different stories and should not be treated as interchangeable.

A user might consume a large number of science-fiction games during a particular period without necessarily enjoying all of them. Similarly, a Work might receive an excellent evaluation without being an especially enjoyable Experience.

**Important distinctions**

WASABI must distinguish genuine changes in interest or priority from other factors that may produce similar patterns.

For example:

- Changes in what the user happens to consume.
- Changes in media availability or exposure.
- Changes in scoring standards or evaluation habits.
- Temporary interests or circumstances.
- Incomplete historical records.
- Missing scoring dimensions or inconsistent data coverage.

Evolution should not automatically interpret a change in consumption as a change in preference, or a change in evaluation as a change in enjoyment.

**Approved 2.0 direction**

Evolution must support basic analysis of activity and evaluations over time, identify meaningful changes in the user's interests and responses where sufficient evidence exists, and allow comparison between current and earlier affinities.

It should use Experience dates and evaluation history where relevant. It must avoid claiming that a preference has changed when the available evidence only establishes a change in activity, archive composition, or recorded evaluations.

**Emerging direction: interest phases**

Identifying periods of concentrated interest is a promising extension of Evolution. Phase detection should ideally be performed by WASABI from available evidence rather than requiring users to define and maintain phases themselves.

The conceptual distinction between trends and phases is established. The precise detection, classification, boundaries, and presentation of phases remain exploratory and are not a mandatory baseline 2.0 launch requirement.

### Phase Detection and Evidence

The following concepts preserve the detailed Evolution exploration and may guide future requirements work. They are not all approved 2.0 requirements.

**Automatic Phase Detection**

- A promising direction is for WASABI to identify periods of interest from available archive evidence, including approximate beginnings, endings, duration, intensity, and recurrence.
- Users should not have to maintain analytical timelines as a prerequisite for receiving useful discoveries.
- User-defined or user-adjustable phases may be explored as a future collaborative capability, but are not a core requirement.

**Evidence Strength and Interpretation**

- WASABI must distinguish between established patterns, emerging or tentative patterns, and patterns for which there is insufficient evidence.
- Tentative discoveries may be surfaced when potentially useful, provided their uncertainty is communicated clearly and the supporting evidence is inspectable.
- WASABI's interpretations must never exceed what the available evidence can reasonably support. It should describe observable patterns without inventing explanations for the user's motivations, feelings, or reasons for engaging with particular media.

Evolution may draw on available information about archived Works, including structured characteristics and relevant source information. This evidence can help WASABI interpret what the user was consuming during a particular period, but it must remain distinct from evidence of the user's personal evaluations, enjoyment, or engagement. Provenance and uncertainty must be preserved, and characteristics of a Work must not be treated as proof of the user's preferences.

**Recurring Interests and Intensity**

- Evolution should recognize interests that appear, fade, and return over time, rather than treating gaps in activity as permanent loss of interest.
- It may examine both the absolute amount of activity associated with an interest and its relative prominence within the user's overall activity during the same period.
- Duration, recurrence, and intensity may be considered together. None should be treated as a direct measure of enjoyment.
- Changes in consumption and attention must remain distinguishable from changes in evaluation, enjoyment, and engagement.

**Overlapping Phases**

- A future phase-detection capability may support multiple independently detected phases occurring simultaneously. Phases may overlap partially or completely and do not need to share the same beginning or ending.
- WASABI may identify and report temporal overlap between phases, but should not automatically interpret that overlap as evidence of a meaningful connection.
- Relationships is primarily responsible for investigating whether overlapping phases reveal meaningful connections. Evolution may provide temporal context and supporting evidence for that investigation.
- Evolution must not imply causation or significance merely because two phases overlap. Any interpretation must be supported by sufficient evidence.

**Hierarchical and Nested Phases**

- WASABI may eventually identify hierarchical relationships between phases when the available evidence supports a meaningful broader-interest and sub-interest relationship.
- A shorter or more focused phase may be presented as a subphase of a broader phase, but shared timing or category membership alone is not sufficient to establish that relationship.
- Phases that overlap without a supported hierarchical relationship should remain independently represented.
- Hierarchical phase relationships must remain revisable as the archive and its evidence change. WASABI should not preserve an artificial hierarchy when subsequent analysis no longer supports it.
- **Future 2.x / stretch consideration:** Rich hierarchical or nested phase analysis is desirable but is not a mandatory 2.0 launch requirement.

**Changing Phase Composition**

- A future Evolution capability may identify changes in the composition of an ongoing phase, even when the overall level of activity remains relatively stable.
- WASABI could distinguish changes in the overall prominence of an interest from changes in the characteristics or sub-interests that make up that activity.
- Analysis could examine which characteristics become more or less prominent over time, how those changes relate to one another, and whether the broader interest remains continuous despite shifts in focus.
- These interpretations should be supported by granular comparisons of activity and should not assume that a change in composition necessarily represents a new or separate phase.
- **Future 2.x / stretch consideration:** Detailed analysis and presentation of changing phase composition is not a mandatory 2.0 launch requirement.

**Cross-Media Evolution**

- Evolution should compare activity and interests across media types whenever the available evidence makes those comparisons relevant and meaningful.
- WASABI should identify basic patterns of convergence, divergence, and progression across games, films, books, and other supported media types.
- Analysis may consider whether an interest emerges in one medium before appearing in another, becomes prominent across multiple media types, or develops differently depending on the medium.
- Cross-media similarities must not erase meaningful differences in how users consume, evaluate, enjoy, or engage with different media types.
- Cross-media analysis should complement, not replace, media-specific analysis.

**Evolution of Evaluation Dimensions**

- Evolution should support basic analysis of changes in recorded evaluation dimensions over time, using evaluation history and Experience dates where available.
- WASABI may identify whether dimensions such as atmosphere, writing, gameplay, creativity, and other recorded qualities become more or less prominent in the user's evaluations.
- Analysis may support media-specific trends and comparisons between media types where the available evidence permits.
- Changes in scoring patterns must not automatically be interpreted as changes in personal priorities. WASABI should consider other possible explanations, including changes in the kinds of media consumed, differences in available scoring dimensions, and changes in evaluation standards.

**Evolution of Enjoyment and Engagement**

- Evolution may investigate changes in enjoyment and engagement over time when those measurements are available.
- WASABI should distinguish these changes from changes in evaluation.
- Missing historical enjoyment or engagement information must remain unknown. WASABI must not infer these measures from existing scores, reviews, or other unrelated evidence.

**Evolution Scope Boundary**

- For 2.0, Evolution focuses on basic trends in activity and evaluations, meaningful changes in interests and responses over time, comparisons between current and earlier affinities, and appropriate use of Experience dates and evaluation history.
- WASABI must distinguish observable changes in archive activity from changes in the user's underlying preferences or priorities.
- Sophisticated phase detection, automatic complex taste transitions, detailed temporal affinity modeling, and causal explanations for observed changes are not baseline 2.0 requirements.

**Flexible Phase Boundaries**

If phase detection is pursued, it should account for the possibility that an interest may fade gradually, change abruptly, or remain uncertain.

- WASABI should generally identify the fading of an interest through sustained changes in activity rather than treating every interruption as the end of a phase.
- Phase detection should also accommodate abrupt changes in consumption when the available evidence supports identifying a sudden transition.
- WASABI should distinguish between gradual decline, abrupt transition, and uncertain phase boundaries.
- A sudden reduction in activity should not automatically be interpreted as permanent loss of interest. WASABI should account for the possibility of temporary pauses, shifts in attention, or incomplete evidence.

**Phase Continuity and Interrupted Interests**

- WASABI should distinguish between temporary lulls within an ongoing phase and interruptions that separate activity into distinct phases.
- Phase continuity may be evaluated using an evidence-sensitive time threshold. Gaps shorter than the applicable threshold may be treated as lulls within the same phase, while longer gaps may indicate separate phases.
- The threshold should not be assumed to be a universal fixed duration. Its eventual determination should account for the nature and frequency of the observed activity, the user's broader consumption patterns, and the available evidence.
- Any thresholds or phase boundaries must remain subject to evidence-based interpretation rather than being treated as definitive proof of a change in the user's interests.

**Potential Phase Visualization**

A Gantt-style timeline is a promising visualization for presenting Evolution phases.

Such a presentation could make the duration, recurrence, overlap, and relationships between phases easier to understand. It may also provide a useful way to represent periods of reduced activity, nested phases, and changes in intensity.

This is an exploratory presentation idea, not a finalized interface requirement. Its usefulness should be evaluated alongside the broader discovery-presentation experience.

## 7.2 Exceptions

**Central question: What doesn't fit my usual patterns, and what can I learn from it?**

Exceptions investigates individual media entries that stand out from the user's established patterns or are otherwise unusually distinctive.

An unusual entry should not automatically be treated as noise, an error, or an inconsistency. It may represent a meaningful Experience that reveals something about the user's relationship with media.

Exceptions has two complementary purposes:

1. **Explain the exception:** Identify what makes an individual entry unusual or inconsistent with established patterns, and show the supporting evidence.
2. **Explore its significance:** Consider what the unusual Experience might reveal about the user's broader relationship with media, without assuming that one entry establishes a new preference or pattern.

### Outliers and Exceptions: Distinct Terminology

WASABI should distinguish between an **outlier** and an **exception** rather than using the terms interchangeably.

**Outlier**

An entry that is unusual or distinctive in its own characteristics or evaluation profile, regardless of whether WASABI has established broader patterns against which to compare it.

An outlier may stand out because of:

- An unusually high or low evaluation.
- An unexpected combination of individual scoring dimensions.
- A notable divergence between evaluation and enjoyment, where both are recorded.
- Other distinctive characteristics that make the entry meaningfully different from comparable entries.

**Exception**

An entry that meaningfully diverges from an established pattern in the user's archive.

For example, a Work may share many characteristics with other highly evaluated entries but receive a particularly low evaluation. Alternatively, a Work may receive an exceptionally high evaluation despite differing substantially from the user's established affinities.

The distinction is important:

- An outlier indicates that an entry is unusual.
- An exception indicates that an entry behaves differently from what an established pattern would lead WASABI to expect.

An entry may be an outlier, an exception, both, or neither.

An unusual entry does not automatically invalidate an existing affinity or establish a new one.

### Potential Outlier and Exception Discoveries

Initial areas of investigation include:

**Unexpectedly high evaluation**

A Work receives a particularly high evaluation despite having little in common with the user's typical favorites or established affinities.

**Unexpectedly low evaluation**

A Work receives a particularly low evaluation despite matching many of the characteristics associated with the user's established preferences.

**Unusual evaluation profile**

An entry has an unexpected contrast between individual scoring dimensions.

For example, a Work might receive exceptionally high creativity and atmosphere scores while receiving relatively low scores for writing or pacing.

**Enjoyment despite low evaluation**

A Work receives a relatively low evaluation but was nevertheless highly enjoyable, where enjoyment has been recorded.

**Evaluation without enjoyment**

A Work scores highly on technical, artistic, or other evaluative dimensions but was not particularly enjoyable to experience, where enjoyment has been recorded.

These are initial investigative categories rather than a finalized taxonomy. They may overlap, and other forms of meaningful distinctiveness may emerge during further investigation.

### Evaluation, Enjoyment, and Engagement

Outlier and exception discovery should account for the distinction between evaluation, enjoyment, and engagement established in Section 2.7.

Where sufficient information exists, WASABI should be capable of identifying unusual relationships between these aspects of a media Experience.

A low evaluation does not necessarily indicate low enjoyment, and a high evaluation does not necessarily indicate that the user enjoyed the Experience.

Missing enjoyment or engagement information must remain unknown. WASABI must not infer these values from existing evaluations.

### Meaningful Distinctiveness Over Statistical Rarity

Outlier discovery should prioritize meaningful distinctiveness rather than statistical unusualness alone.

Statistical unusualness may help identify potential outliers, but rarity or an extreme value does not automatically make an entry an interesting discovery.

WASABI should favor entries whose distinctive qualities offer potentially useful or interesting information to the user.

A discovery should have an understandable explanation and supporting evidence. WASABI should not surface an entry merely because it is statistically distant from other entries.

### Individual Discoveries and Broader Observations

Exceptions should support two complementary levels of presentation:

**Individual discoveries**

WASABI identifies a particular outlier or exception and explains what makes that entry distinctive.

**Broader observations**

WASABI identifies meaningful patterns across multiple outliers or exceptions.

For example:

"Your most unusually enjoyable games tend to receive more modest evaluations than your other favorites."

Broader observations must be supported by sufficient evidence. A small number of unusual entries should not automatically become a claim about the user's general preferences.

### Scope and Boundaries

**Approved 2.0 core direction**

- Identify basic outliers in evaluations and affinities.
- Identify individual entries that meaningfully diverge from established patterns.
- Recognize that exceptions may reveal insights rather than invalidate existing patterns.
- Explain simply why an entry stands out, using relevant supporting evidence.
- Preserve the distinction between unusual entries and exceptions to established patterns.
- Account for missing information and uncertainty rather than treating incomplete data as neutral.
- Keep initial exception analysis focused on individual media categories.
- Avoid generalizing from small samples or treating an isolated unusual response as proof of a broader preference.

**Future 2.x possibilities**

- Cross-media outlier detection.
- A comprehensive exception framework and more sophisticated anomaly detection.
- Deeper candidate investigation of unusual entries.
- Identifying recurring exceptions that may represent emerging patterns.
- More extensive classification and tracking of exceptions.
- **Substantive user feedback:** Allowing users to challenge discovery interpretations, correct inferred characteristics, and provide additional context about unusual entries, with the possibility of incorporating that feedback into future analysis. Substantive feedback-driven refinement is deferred to 2.x; ordinary correction of user-provided archive information remains separate from this capability.

These capabilities are not required for the initial 2.0 scope.

### Relationship to Evolution and Other Discovery Families

Exceptions should remain conceptually distinct from Evolution.

Evolution investigates the chronological development of the user's relationship with media, including changes in activity, evaluation, and other recorded responses.

Exceptions investigates individual Experiences that stand out from established patterns or are otherwise unusually distinctive.

An entire phase or period of activity should not be classified as an exception merely because it differs from what came before. Such periods are meaningful parts of the user's chronological Experience and belong within Evolution.

A period may contain multiple outliers or exceptions, and an individual exception may occur during an otherwise ordinary period. Neither should automatically redefine the other.

Relationships may investigate connections between unusual entries, while Affinity may establish patterns against which exceptions can be identified. Exceptions should not duplicate those responsibilities.

### Provisional Exceptions Definition

**Exceptions identifies and explains individual media entries that are unusually distinctive or meaningfully diverge from established patterns in the user's archive, and explores what those Experiences may reveal without overstating the available evidence.**

**Work Profile Relationship Boundary**

Work Profiles may present established, evidence-supported relationships as part of understanding an individual Work. However, the Work Profile is not intended to replace the Relationships discovery family or provide a full relationship-exploration interface in 2.0. Tentative and emerging connections, richer bidirectional exploration, and user-created relationships remain future 2.x capabilities.

**Status:** Conceptual direction established; initial 2.0 scope approved. Detailed detection methods and evidence thresholds remain unresolved.

---

# 8. Working Decisions and Open Questions

## 8.1 Decisions and Direction Accepted So Far

The following table summarizes important product decisions and directions. The approved 2.0 capability boundaries are established in the Capability Area Identification document. Detailed requirements and decomposition continue separately.

| Item                                   | Current position                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Overall product direction              | Three complementary pillars: Archive, Discovery, and Recommendation.                                                                                                                                                                                                                                                                                                                                                 |
| Central product promise                | A personal media archive that learns from what the user experiences, uncovers meaningful patterns in their tastes, and uses those discoveries to recommend movies they might love—with explanations.                                                                                                                                                                                                                 |
| Primary product excitement             | Discovering unexpected patterns in one's own taste.                                                                                                                                                                                                                                                                                                                                                                  |
| Historical data remediation            | Active archive-maintenance work. Historical records may need correction or completion; external records may need careful reconciliation. This work is distinct from comprehensive import functionality.                                                                                                                                                                                                              |
| Capability scope                       | First-pass scope triage of all 13 Capability Areas is complete and approved. Detailed requirements and decomposition remain in progress.                                                                                                                                                                                                                                                                             |
| Discovery families                     | Affinity, Relationships, Evolution, and Exceptions are all approved 2.0 capabilities with distinct responsibilities and bounded core scope.                                                                                                                                                                                                                                                                          |
| Evidence philosophy                    | Evidence must precede interpretation.                                                                                                                                                                                                                                                                                                                                                                                |
| Explainability                         | Important discoveries and recommendations should expose their supporting evidence and limitations.                                                                                                                                                                                                                                                                                                                   |
| User authority                         | WASABI proposes interpretations; the user retains authority over their archive and personal interpretations.                                                                                                                                                                                                                                                                                                         |
| Intelligence model                     | Independent analysis and explainability are core; substantive user feedback and feedback-driven learning are future 2.x capabilities.                                                                                                                                                                                                                                                                                |
| Cross-family synthesis                 | The four discovery families retain independent analytical responsibilities and establish their own findings. Cross-family synthesis may combine independently established findings into broader discoveries, including straightforward emergent connections, without becoming a fifth discovery family or allowing one family's conclusions to substitute for another's evidence.                                    |
| Archive and Experience model           | Works and individual Experiences are separate records; multiple Experiences may belong to one Work.                                                                                                                                                                                                                                                                                                                  |
| Evaluation and response                | Evaluations belong to individual Experiences. Evaluation, enjoyment, and engagement are distinct; enjoyment and engagement measurement remain open.                                                                                                                                                                                                                                                                  |
| Archive membership                     | The archive represents Works the user has actually begun or completed experiencing, not merely future intentions.                                                                                                                                                                                                                                                                                                    |
| External import                        | Comprehensive external import and reconciliation are future 2.x capabilities. A narrower existing-record reconciliation workflow remains under investigation.                                                                                                                                                                                                                                                        |
| Backup and restoration                 | Reliable backup and full archive restoration are approved 2.0 capabilities. Selective restoration and elaborate recovery are future 2.x.                                                                                                                                                                                                                                                                             |
| Affinity                               | Must investigate positive, negative, conditional, neutral, and mixed associations, while distinguishing insufficient evidence from no demonstrated association.                                                                                                                                                                                                                                                      |
| Affinity combinations                  | Combinations of characteristics are within the initial scope, initially focusing on pairs and small groups.                                                                                                                                                                                                                                                                                                          |
| Affinity evidence                      | Affinity uses available, sufficiently supported Work characteristics and recorded user responses, preserving provenance and uncertainty.                                                                                                                                                                                                                                                                             |
| Affinity and enjoyment                 | Investigate enjoyment and engagement independently of evaluation when measurements are available. Introducing new measurements is not yet a settled commitment.                                                                                                                                                                                                                                                      |
| Affinity temporal analysis             | Basic comparison of current and earlier affinities is supported through Evolution. Sophisticated temporal affinity modeling is future 2.x.                                                                                                                                                                                                                                                                           |
| Affinity and recommendation            | Learned affinities are the primary intelligence foundation for the movie recommender. The recommender must not rely only on genre matching or hand-authored rules.                                                                                                                                                                                                                                                   |
| Relationships                          | Identify basic relationships between Works based on shared characteristics; identify meaningful similarities and contrasts; explain their supporting evidence.                                                                                                                                                                                                                                                       |
| Relationship mechanisms                | Similarity, contrast, clustering, and association remain useful investigative concepts. Sophisticated clustering and network analysis are future 2.x.                                                                                                                                                                                                                                                                |
| Relationship evidence provenance       | Preserve where relationship evidence originated and how each relationship was established. Distinguish structured archive data, available Work information, external source claims, WASABI-inferred characteristics and relationships, and user-provided context. User-created relationship records and collaborative refinement of discoveries are deferred to 2.x.                                                 |
| Affinity and Relationships boundary    | Affinity investigates how characteristics relate to user responses; Relationships investigates connections among Works and characteristics regardless of evaluation.                                                                                                                                                                                                                                                 |
| Evolution                              | Basic trends in activity and evaluations; meaningful preference changes over time; comparison of current and earlier affinities; use of evaluation history and Experience dates; no unsupported claims.                                                                                                                                                                                                              |
| Trends and phases                      | Treat directional trends and periods of concentrated interest as distinct but complementary concepts. Basic trends are 2.0 core; sophisticated phase detection remains an emerging direction or future 2.x capability.                                                                                                                                                                                               |
| Phase detection                        | Automatic identification of interest phases is a promising direction; users should not have to maintain analytical phases. It is not a mandatory 2.0 launch requirement.                                                                                                                                                                                                                                             |
| Phase recurrence                       | If phase detection is pursued, interests may fade and return; gaps in activity do not automatically indicate permanent loss of interest.                                                                                                                                                                                                                                                                             |
| Phase intensity                        | Duration, recurrence, absolute activity, and relative prominence may be considered together; none independently establishes enjoyment.                                                                                                                                                                                                                                                                               |
| Overlapping phases                     | Multiple independently detected phases may overlap; overlap alone does not establish a meaningful relationship.                                                                                                                                                                                                                                                                                                      |
| Phase boundaries                       | Accommodate gradual decline, abrupt transitions, and uncertain boundaries if phase detection is implemented.                                                                                                                                                                                                                                                                                                         |
| Phase continuity                       | Distinguish temporary lulls from interruptions that may indicate separate phases, using an evidence-sensitive time threshold.                                                                                                                                                                                                                                                                                        |
| Nested phases                          | Evidence-supported hierarchy is desirable but a future 2.x or stretch consideration, not a 2.0 launch requirement.                                                                                                                                                                                                                                                                                                   |
| Changing phase composition             | Detailed detection of changes in characteristics or sub-interests within an ongoing phase is a future 2.x or stretch consideration.                                                                                                                                                                                                                                                                                  |
| Cross-media Evolution                  | Support meaningful comparisons across media types while preserving media-specific differences.                                                                                                                                                                                                                                                                                                                       |
| Evaluation over time                   | Basic analysis of changes in recorded evaluation dimensions using Experience dates and evaluation history.                                                                                                                                                                                                                                                                                                           |
| Enjoyment and engagement over time     | Investigate changes independently of evaluation when measurements are available; do not infer missing historical information.                                                                                                                                                                                                                                                                                        |
| Evolution scope boundary               | Focus on observable changes in 2.0; sophisticated phase detection and causal explanations for those changes are not baseline requirements.                                                                                                                                                                                                                                                                           |
| Exceptions terminology                 | Distinguish outliers (unusual entries regardless of established patterns) from exceptions (entries that meaningfully diverge from established patterns).                                                                                                                                                                                                                                                             |
| Exceptions discovery priority          | Favor meaningful distinctiveness over statistical rarity.                                                                                                                                                                                                                                                                                                                                                            |
| Exceptions presentation                | Support individual discoveries and broader observations across multiple outliers or exceptions when sufficient evidence exists.                                                                                                                                                                                                                                                                                      |
| Exceptions 2.0 scope                   | Identify basic outliers in evaluations and affinities and individual entries that meaningfully diverge from established patterns; provide simple evidence-based explanations.                                                                                                                                                                                                                                        |
| Exceptions scope boundary              | Focus on individual media categories in the initial scope; chronological phases and eras belong to Evolution.                                                                                                                                                                                                                                                                                                        |
| Exceptions future scope                | Cross-media outlier detection, deeper candidate investigation, comprehensive anomaly detection, and recurring-exception analysis are future 2.x possibilities.                                                                                                                                                                                                                                                       |
| Recommendation media scope             | 2.0 recommendations are limited to movies. Books and games are deferred to 2.x.                                                                                                                                                                                                                                                                                                                                      |
| Recommendation candidates              | Recommend only movies that are new to the user's archive. Previously recorded Works are excluded in 2.0, regardless of whether they are completed, in progress, or unwatched.                                                                                                                                                                                                                                        |
| Recommendation evidence                | Recommendations must be grounded in established affinities. A single strongly established positive affinity may be sufficient; multiple affinities may provide additional support. Weak, emerging, or insufficiently supported associations must not be presented as established evidence.                                                                                                                           |
| Negative affinities in recommendations | Established negative affinities should be considered as contextual evidence, not automatic exclusion rules. A negative response to one Work does not by itself establish a negative affinity. Where relevant, recommendation explanations should identify potential mismatches alongside positive matches.                                                                                                           |
| Recommendation explanations            | Every recommendation must explain why it was selected, connecting it to specific established affinities and inspectable supporting evidence.                                                                                                                                                                                                                                                                         |
| Recommendation presentation            | Recommendations should be presented as an unranked collection, without implying a comparative order or unsupported precision.                                                                                                                                                                                                                                                                                        |
| Recommendation generation              | Intelligence reassessment maintains and updates established affinities. Recommendation generation is a separate capability that consumes the latest available intelligence when recommendations are needed; it is not automatically coupled to every intelligence refresh.                                                                                                                                           |
| Saved recommendations                  | Users may save recommendations for later, view saved recommendations, and remove them. Saving or removing a recommendation is organizational only. It does not constitute evidence of preference or influence the intelligence system. A recommendation remains separate from the archive until the user actually records the Work.                                                                                  |
| Recommendation discovery boundaries    | Exploratory recommendations intended to challenge or broaden established taste, recommendations for previously recorded Works, recommendations for books or games, user-triggered recommendation refresh, streaming availability, and advanced recommendation feedback or personalization are future 2.x possibilities.                                                                                              |
| Intelligence lifecycle                 | Archive changes indicate that updated analytical results are available. Existing results remain available until the user chooses to refresh.                                                                                                                                                                                                                                                                         |
| Intelligence refresh                   | User-triggered batch refresh from the latest saved archive state. Analytical outputs presented together must reflect the same archive snapshot.                                                                                                                                                                                                                                                                      |
| Automatic reassessment                 | Event-driven publication, scheduled broader reassessment, and sophisticated dependency-based reassessment are not baseline 2.0 requirements. Internal optimizations are acceptable if the user-facing model is preserved.                                                                                                                                                                                            |
| Discovery priority                     | Favor revelation while retaining confirmation.                                                                                                                                                                                                                                                                                                                                                                       |
| Archive completeness                   | Intelligence must account for missing entries, incomplete evaluations, and limitations in archive coverage.                                                                                                                                                                                                                                                                                                          |
| Visual and interaction refinement      | Styling consistency and usability are cross-cutting product quality concerns. The extent of a broader interface audit remains to be investigated.                                                                                                                                                                                                                                                                    |
| Overall discovery experience           | Hybrid of proactive discovery presentation and optional user-directed exploration.                                                                                                                                                                                                                                                                                                                                   |
| Discovery feed                         | Primary feed should prioritize meaningfulness and potential value, rather than recency alone.                                                                                                                                                                                                                                                                                                                        |
| Recent discoveries                     | A separate, smaller section highlighting newer findings is a promising presentation direction.                                                                                                                                                                                                                                                                                                                       |
| Discovery exploration                  | Discoveries should provide entry points into broader investigations of evidence and meaningful connections.                                                                                                                                                                                                                                                                                                          |
| Visual exploration                     | Contextual visual relationship maps are a promising option; displaying the entire archive graph simultaneously is not the intended direction.                                                                                                                                                                                                                                                                        |
| Discovery management                   | Users may optionally dismiss, save, or mark discoveries as interesting; interaction is not required.                                                                                                                                                                                                                                                                                                                 |
| Discovery management and analysis      | Dismissing, saving, or marking discoveries as interesting must not affect analytical conclusions, scoring, or WASABI's assessment and prioritization of discovery significance in 2.0.                                                                                                                                                                                                                               |
| Explainability scope                   | Inspecting the evidence and reasoning behind discoveries is a central 2.0 capability.                                                                                                                                                                                                                                                                                                                                |
| Substantive user feedback              | Confirming, rejecting, correcting, or commenting on interpretations is deferred to a future 2.x release; feedback must remain separate from original archive evidence.                                                                                                                                                                                                                                               |
| Feedback-driven learning               | Using substantive user feedback to refine future interpretations and analysis is deferred to a future 2.x release.                                                                                                                                                                                                                                                                                                   |
| Work Profiles                          | 2.0 provides useful Work Profiles combining core Work information, the user's Experiences and evaluations, characteristics, and related findings. Users can inspect and correct important Work information, see basic information origins, and exclude inaccurate or irrelevant information. Extensive enrichment, advanced profile customization, and richer relationship exploration are future 2.x possibilities. |

## 8.2 Important Open Questions

The following questions remain open for further product and requirements investigation. Their inclusion does not imply that the underlying capability is outside the approved 2.0 scope.

**Discovery and evidence**

- What should count as a discovery rather than a statistic or observation?
- How should evidence strength and confidence be represented?
- How should WASABI handle insufficient data?
- How should the four discovery families maintain distinct analytical responsibilities while sharing evidence and contributing to cross-family synthesis?
- How should cross-family synthesis combine independently established findings, preserve family-specific evidence and confidence, and distinguish a genuinely emergent discovery from a coincidental overlap?
- How should discoveries be prioritized to balance unexpected revelation with useful confirmation?
- How should WASABI assess and prioritize the meaningfulness of discoveries?
- How should discovery prioritization balance evidence strength, explanatory value, specificity, and non-obviousness?
- How should users navigate from an initial discovery into related evidence and findings?
- What contextual visualizations would make relationships easier to explore without overwhelming the user?
- How should saved and dismissed discoveries behave as the underlying archive and its analysis change?

**Archive and historical information**

- What new data, if any, should the archive collect to support 2.0?
- Which capabilities can be delivered using the existing archive?
- Which capabilities justify changes to the underlying data model?
- How should WASABI measure archive completeness and evaluation coverage?
- How should discoveries account for missing evaluations or entries?
- How should WASABI distinguish an incomplete dataset from a genuine absence of preference?
- How should known external records be reconciled with existing database records while preserving the archive as authoritative?
- What should a future repeatable import and reconciliation workflow support?
- How should the application's interactive controls and visual styling be made consistent with its existing aesthetic?
- Which interface elements should be included in a broader visual and interaction audit?

**Evaluation, enjoyment, and engagement**

- How should WASABI distinguish evaluation, enjoyment, and engagement in the user experience?
- Should enjoyment become a universal scoring dimension or be handled differently?
- How should historical entries accommodate a scoring dimension that did not previously exist?
- Should users be able to revisit selected historical entries and add enjoyment information?
- How should WASABI represent missing enjoyment data without treating it as neutral?
- How should Evolution distinguish consumption trends from changing enjoyment or appreciation?
- Should enjoyment be recorded using a numerical scale, a binary response, or another form of measurement?
- How should engagement be captured without conflating it with enjoyment or evaluation?

**Evolution**

- How should WASABI identify periods of interest that overlap, recur, or do not align with fixed calendar periods if phase detection is pursued?
- How should WASABI determine the amount and duration of evidence required to classify a trend or phase as established rather than emerging or tentative?
- How should WASABI determine the appropriate time threshold for distinguishing a temporary lull from an interruption that separates two phases?
- How should phase boundaries account for the frequency and nature of different kinds of media activity?
- How should basic comparisons between current and earlier affinities be presented?
- What level of temporal analysis is useful without requiring sophisticated phase or causal modeling?

**Relationships and Exceptions**

- How should WASABI determine whether a relationship is meaningful when it connects Works with very different evaluations?
- How should WASABI distinguish a meaningful similarity from superficial overlap?
- How should basic relationship findings be presented and explored?
- How should WASABI determine when an entry is sufficiently distinctive to qualify as an outlier or sufficiently divergent from an established pattern to qualify as an exception?
- How should Affinity and Exceptions coordinate when an inconsistent response also qualifies as an unusual individual entry?
- How should Affinity and Evolution coordinate when an association changes over time?

**Affinity and Work understanding**

- How should previously unmeasured characteristics be identified and classified using the available shared evidence foundation?
- How should inferred characteristics be validated, represented, and revised as archive evidence changes?
- What evidence thresholds should distinguish provisional associations from established affinities?
- How should association strength and confidence be calculated and communicated without implying false precision?
- How should WASABI investigate pairs and small groups of characteristics while controlling for coincidental combinations?
- How should Affinity represent conditional associations across genres, media types, contexts, and evaluation dimensions?
- How should WASABI investigate inconsistent responses without forcing an unsupported explanation?
- How should enjoyment and engagement be measured and represented so they can become independent subjects of Affinity analysis?
- How should cross-media affinity comparisons account for differences in media-specific scoring dimensions and available evidence?

**Recommendation**

- How should WASABI identify and assemble a suitable candidate pool of external movies for recommendation?
- What criteria should guide candidate evaluation against established positive and negative affinities, without turning contextual mismatches into automatic exclusions?
- What external movie information is necessary to identify candidates, evaluate their relevance, and support evidence-based recommendation explanations?
- How should potential movie-data providers be evaluated for catalog coverage, metadata quality, reliability, licensing, cost, and API limitations?
- How should saved recommendations behave as the archive and its established affinities change?
- How should recommendation generation use the latest available intelligence without being automatically coupled to intelligence refresh?

**Work identity, provenance, and profiles**

- How should WASABI select external information sources for different types of media and subject areas?
- How should source reliability be evaluated in a subject-specific way, and how should that differ from WASABI's confidence in its own interpretations?
- How should WASABI distinguish independent corroboration from repeated claims that originate from the same underlying source?
- How should Work-matching confidence be calibrated, and what evidence is sufficient for automatic association?
- How should the shared characteristic vocabulary evolve while maintaining semantic consistency and avoiding unnecessary duplication or drift?
- How should WASABI represent competing source claims, ambiguous interpretations, and insufficient information without manufacturing certainty?
- How should Work Profile information origins and limitations be communicated clearly without requiring a comprehensive source-management interface?
- How should changes to Work information be reflected in the next user-triggered intelligence refresh?
- How should enrichment coverage, missing information, and unresolved uncertainty be communicated to users?

# 9. Investigation Process Going Forward

The initial conceptual investigation of the four discovery families has established their distinct responsibilities and their place in the WASABI 2.0 product.

The next planning stage is to translate the product direction into a more detailed understanding of the capabilities required across the entire product.

The first-pass scope triage of all 13 Capability Areas has been completed and approved. The Capability Area Identification document records the approved 2.0 Core and future 2.x boundaries.

Capability decomposition is now the active planning activity. It develops the high-level capability areas into more specific responsibilities, clarifies their boundaries, identifies relevant information and evidence, and investigates dependencies before detailed requirements and implementation decisions are established.

The decomposition should preserve the distinctions between:

- **Approved 2.0 scope:** Capabilities explicitly included in the initial product scope.
- **Established decisions:** Product and conceptual decisions already agreed upon.
- **Detailed exploration:** Concepts examined in greater depth without necessarily having complete requirements.
- **Emerging directions:** Promising approaches that need further investigation or agreement.
- **Open questions:** Matters that remain unresolved.
- **Future 2.x:** Capabilities deliberately deferred beyond the initial release.
- **Implementation proposals:** Possible technical or architectural approaches that are not product decisions.

The work should continue incrementally. Detailed investigation of an individual capability may expose dependencies or questions that require revisiting another area, but this should not silently expand the approved scope.

We should not jump prematurely into implementation plans, technologies, or feature lists. The goal is to understand what WASABI 2.0 should do before deciding how to build it.

**Unified Intelligence Experience**

WASABI 2.0 should present a unified discovery experience in which Affinity, Relationships, Evolution, and Exceptions work together to investigate the user's archive.

The four families represent distinct but complementary analytical responsibilities, not separate products or necessarily separate user-facing destinations.

A discovery may draw on independently established findings from multiple families, and some discoveries may emerge specifically from the interaction of different analytical perspectives. Cross-family synthesis must preserve each family's distinct analytical responsibility and supporting evidence. A finding from one family may contribute to another family's investigation, but cannot substitute for that family's independent examination of the underlying evidence.

WASABI should organize discoveries around the insight they provide to the user rather than requiring users to understand which analytical family produced each part of the finding.

The boundaries between families must nevertheless remain clear enough to preserve explainability, avoid duplicated responsibilities, and identify the evidence and reasoning behind each conclusion.

**Discovery Feed and Exploration**

WASABI should proactively present meaningful discoveries while also allowing users to investigate and explore the broader connections within their archive.

The intended experience is a hybrid of a discovery feed and an exploratory environment.

**Discovery Feed**

The primary discovery feed should prioritize findings according to their meaningfulness, significance, and potential value to the user rather than chronological order alone.

A separate, smaller section highlighting newer discoveries is a promising presentation direction. It would allow users to remain aware of recent analytical results without allowing recency to dominate the primary discovery experience.

Meaningfulness and statistical strength should not be treated as interchangeable. A rare or statistically unusual observation is not automatically an important discovery, and a less unusual finding may provide substantial explanatory value.

The methods WASABI uses to assess and prioritize meaningfulness remain to be investigated.

**Exploration**

Discoveries should serve as entry points into a broader exploratory experience. Users should be able to inspect supporting evidence, examine contributing Works and Experiences, investigate related findings, and follow meaningful connections throughout their archive.

Exploration should be optional. WASABI must provide valuable discoveries independently rather than requiring users to conduct their own investigations to receive value from the application.

The preferred direction is an interconnected exploratory environment, potentially incorporating contextual visual relationship maps when they help explain or navigate connections. WASABI should not attempt to display the entire archive and every possible relationship simultaneously. The experience should present relevant context around the discovery or subject currently being explored.

A visual network is a promising presentation approach, but interconnected readable discovery views or a hybrid of the two remain viable alternatives. The specific visual organization, navigation behavior, and presentation mechanisms are not yet finalized.

**Optional Discovery Interaction**

Users should have the option to manage discoveries without being required to participate in the analytical process.

WASABI should provide useful discovery and prioritization by default. Users who prefer a passive experience should not need to dismiss, save, rate, or otherwise interact with findings.

Optional discovery-management capabilities include:

- **Dismiss:** Remove a discovery from the user's active discovery presentation without deleting its supporting evidence or necessarily invalidating the analysis.
- **Save:** Preserve a discovery for convenient access and later reference.
- **Mark as interesting:** Identify discoveries the user finds particularly interesting or wants to explore further.

These interactions are intended to support personal organization and exploration. They must not be required for WASABI to function effectively.

For the initial 2.0 scope, these actions must not influence analytical conclusions, scoring, or the system's assessment and prioritization of discovery significance.

Learning from user interaction to personalize future discovery analysis or prioritization is a possible future capability, but is outside the current 2.0 scope.

## 9.1 Supporting Workstreams

In addition to investigating the four discovery families, WASABI 2.0 planning must account for the archive, work understanding, user experience, recommendation, and other supporting capabilities identified in the Capability Area Identification document.

These areas may progress alongside capability decomposition, but their detailed implementation should not be allowed to prematurely determine the product's direction.

They help establish the reliability, usability, and presentation of the overall product. They should support the three product pillars rather than displace them.

**A. Archive integrity and completeness**

The archive must provide a sufficiently reliable foundation for the rest of the product.

Areas for investigation include:

- Completing historical records with missing or inaccurate information.
- Correcting Work and Experience information without losing relevant history.
- Distinguishing missing, unknown, incomplete, and intentionally unrecorded information.
- Identifying possible duplicate or inconsistent records.
- Understanding how missing information affects analytical results.
- Communicating archive coverage and evidence sufficiency to the user.
- Establishing reliable backup, restoration, and export capabilities.
- Considering the boundaries of a narrow existing-record reconciliation workflow.

Current historical data remediation is an active concern. The design of comprehensive external import and reconciliation remains future 2.x scope.

**B. Visual and interaction consistency**

WASABI's interface should present a cohesive visual language across its screens and interactive elements.

Some controls may retain default browser styling that contrasts sharply with the application's aesthetic. The white-and-blue sliders are one example.

Areas worth investigating include:

- Slider appearance and interaction states.
- Buttons and selectable controls.
- Dropdowns and form elements.
- Checkboxes and toggles.
- Focus, hover, disabled, and active states.
- Dialogs, notifications, and other interactive feedback.

These are potential audit areas rather than a finalized implementation checklist.

The intention is to improve visual and interaction consistency, not necessarily redesign the entire application.

Accessibility, reliability, resilience, performance, privacy, security, and user data control are cross-cutting quality expectations. They should inform capability decomposition and subsequent design work rather than be treated as additional product pillars.

**C. Intelligence and discovery**

The four discovery families are established 2.0 capabilities:

1. Affinity.
2. Relationships.
3. Evolution.
4. Exceptions.

Their detailed requirements, evidence needs, boundaries, and dependencies must be developed through capability decomposition.

The shared evidence foundation, cross-family synthesis, intelligence lifecycle, and discovery experience are supporting capabilities that allow the families to operate as a coherent product.

**D. Work identity and content understanding**

The product requires reliable identification and sufficiently structured understanding of archived Works.

The initial scope includes core descriptive information and meaningful structured characteristics that can support Affinity, Relationships, and movie recommendations. Users must be able to inspect and correct important information and distinguish known information from unknown or uncertain information.

Broad automated enrichment, extensive multi-provider source management, and sophisticated identity resolution are not implied by the initial scope.

**E. External movie recommendation**

The initial recommender must identify movies outside the user's archive using established learned affinities.

Recommendations must consider positive and negative preference evidence, use meaningful characteristics beyond genre, and explain why a movie is being recommended.

Candidate discovery, provider selection, matching, and recommendation generation remain areas for further requirements investigation. The recommendation capability must remain distinct from intelligence refresh.

**Overall priority**

The Archive provides the reliable personal record. Discovery develops an evidence-supported understanding of the user's tastes and experiences. Recommendation uses that understanding to help the user explore movies.

Supporting workstreams should be evaluated according to how they improve the reliability, usability, and value of these three pillars.

## 9.2 Content Understanding and Work Enrichment

WASABI 2.0 requires a reliable, structured understanding of the individual Works contained in the user's archive.

The goal is not simply to collect additional metadata. WASABI must be able to identify a Work and maintain enough descriptive information and meaningful characteristics to support the initial discovery capabilities and movie recommendations.

This understanding should be available through a shared foundation so that the relevant capabilities can use it without each family maintaining an independent or conflicting representation of a Work.

The initial 2.0 scope is deliberately bounded. It does not require an exhaustive descriptive profile, broad automated enrichment of every possible aspect of every Work, or extensive multi-provider metadata management.

**Approved 2.0 foundation**

The initial Work-understanding capability must support:

- Reliable identification of the Work represented by an archive record.
- Core descriptive information, such as title, media type, creator, and relevant release information.
- Sufficient structured characteristics to support useful Affinity analysis and movie recommendations.
- Shared characteristics across media types, with media-specific characteristics where appropriate.
- A distinction between genres and characteristics.
- The ability to inspect and correct important Work information.
- A clear distinction between established, inferred, uncertain, conflicting, and unknown information.
- Basic visibility into the origins of important imported or enriched information.
- Preservation of relevant provenance and uncertainty.

The system should not require every possible descriptive field to be populated. Missing information must remain distinguishable from a known absence of a characteristic.

The following areas preserve broader conceptual exploration. They may inform future requirements, but must not be interpreted as a commitment to deliver every capability described below in the initial 2.0 release.

**A. Two Complementary Layers of Understanding**

Work understanding may eventually include two complementary forms of information:

**Descriptive Profile**

A descriptive profile could provide a substantive account of the Work itself. Depending on the medium and available evidence, this may include:

- Narrative, subject matter, and themes.
- Setting, environment, and atmosphere.
- Characters and their roles.
- Structure, progression, and presentation.
- Mechanics, systems, and player agency where applicable.
- Other meaningful qualities that help explain what the Work is and what distinguishes it.

The descriptive profile should be as informative as the available evidence reasonably permits. These examples are not a mandatory metadata checklist. The depth and nature of the description should reflect the Work and the information that can actually be established.

A comprehensive descriptive profile is an emerging direction, not a prerequisite for every archived Work in the initial 2.0 scope.

**Structured Characteristics**

WASABI must maintain enough meaningful structured characteristics to support the approved discovery and recommendation capabilities.

These characteristics provide a structured way to compare Works, identify recurring qualities, and support analytical questions across the archive.

Examples might include isolation, unreliable narration, environmental storytelling, nonlinear progression, restricted environments, or psychological tension.

Descriptive information and structured characteristics should complement one another. A description provides context and nuance; structured characteristics make meaningful qualities identifiable and comparable.

Neither layer should be treated as a substitute for the other.

The initial 2.0 requirement concerns sufficient, useful characteristics—not exhaustive characterization or a complete descriptive profile for every Work.

**B. Shared and Media-Specific Understanding**

WASABI should support a shared foundation of concepts that can be applied across different media types, supplemented by media-specific concepts where appropriate.

A characteristic such as isolation may be meaningful in a book, game, or film, even though the way it is expressed differs between those media.

At the same time, meaningful distinctions must be preserved. Examples include:

- Games: mechanics, progression, player agency, difficulty, and world structure.
- Books: narrative perspective, prose style, structure, and thematic development.
- Video: cinematography, editing, narrative structure, and tone.

These are illustrative areas of understanding, not fixed requirements for every Work.

The system should support both cross-media comparisons and media-specific interpretation without forcing different forms of media into identical descriptive or analytical structures.

**C. An Evolving Characteristic Vocabulary**

WASABI's structured characteristics should use a coherent vocabulary rather than an uncontrolled collection of labels.

Characteristics may have meaningful relationships, including:

- **Semantic relationships:** Concepts with closely related meanings, such as isolation and loneliness.
- **Hierarchical relationships:** A broader concept and a more specific form of it, such as confinement and restricted environments.
- **Contrasting relationships:** Concepts that represent meaningful differences, such as solitude and social connection.
- **Associative relationships:** Concepts that frequently occur together or have a meaningful thematic relationship, such as isolation and psychological horror.

Related characteristics must retain their distinct meanings. The existence of a relationship between two concepts does not establish that they are interchangeable or that one necessarily implies the other.

The vocabulary should be capable of supporting:

- Creation of genuinely new characteristics when existing concepts cannot adequately describe a meaningful quality.
- Identification and consolidation of duplicates, synonyms, and equivalent concepts.
- Representation of meaningful relationships between characteristics.
- Stability against gradual changes in meaning or increasingly broad application.
- More specific concepts when an existing concept is insufficient, rather than silently redefining the existing concept.

The origin and development of characteristics should remain traceable where relevant, including whether they originated from external information, WASABI interpretation, or information explicitly identified or recorded by the user.

**Shared, Media-Specific, and Archive-Specific Concepts**

The characteristic system should accommodate three complementary scopes:

- **Shared concepts:** Characteristics applicable across WASABI's supported media types.
- **Media-specific concepts:** Characteristics meaningful to a particular medium or its distinctive forms of expression.
- **Archive-specific interpretations:** Concepts or interpretations that emerge from the particular Works and patterns within an individual user's archive.

An archive-specific interpretation should not automatically become a shared characteristic. Its broader usefulness and consistency should be established before it is incorporated into the shared vocabulary.

A comprehensive vocabulary-management system and extensive semantic relationship framework are future 2.x possibilities. The initial 2.0 requirement is a sufficiently consistent set of characteristics to support the approved product capabilities.

**D. Genre Classification**

Genre classification should remain distinct from structured characteristics.

Genres provide recognizable classifications of a Work, while structured characteristics describe more specific qualities that may occur across multiple genres.

WASABI should not impose an arbitrary hard limit of three genres per Work.

Instead, genre assignments should distinguish between:

- **Primary genres:** A limited set of genres that represent the Work's central or dominant classifications.
- **Secondary genres:** Additional meaningful genres that help describe the Work without necessarily defining its central identity.

Secondary genres should not have an arbitrary numerical ceiling, but every assignment must remain defensible and supported by evidence. Removing the hard limit must not result in indiscriminate labeling.

Primary and secondary classifications describe the Work itself. They must not be determined by how highly the user evaluates or enjoys it.

Genre classifications may evolve as WASABI obtains better information or revises its understanding of a Work.

**E. Source Information, Reliability, and Ambiguity**

WASABI should preserve the distinction between information asserted by sources and interpretations developed by WASABI.

Important imported or enriched information should retain its origin. Source reliability should be considered in relation to the particular subject being established.

Source reliability must remain distinct from WASABI's confidence in its own conclusions. A source may be reliable for release information but less reliable for thematic interpretation or other descriptive claims.

Multiple sources repeating the same underlying information should not automatically be treated as independent corroboration.

When sources disagree or provide competing interpretations, WASABI should avoid silently selecting one account and presenting it as definitive.

The system should distinguish between:

- Multiple valid interpretations of a Work.
- Unresolved disagreement between sources.
- Insufficient information to establish a conclusion.

Ambiguity may be a legitimate property of a Work. A Work may meaningfully cross genre boundaries, support multiple interpretations, or resist a single definitive classification.

**True ambiguity is superior to manufactured certainty.**

WASABI should communicate what can be established, what remains uncertain, and where competing interpretations exist. Unsupported details should remain unknown rather than being guessed.

The initial 2.0 scope requires sufficient provenance and uncertainty information for important imported or enriched claims. Comprehensive source comparison, sophisticated reliability scoring, and advanced evidence lineage are future 2.x possibilities.

**F. Work Identity and External Matching**

Each specific Work or release should have a sufficiently reliable identity.

Different versions, remakes, remasters, expanded editions, and adaptations should not automatically be treated as interchangeable.

For example, an original release of a game and its later remake may share substantial characteristics while differing meaningfully in narrative, mechanics, presentation, or other qualities. Each should retain its own identity while preserving established relationships to the other.

Matching an archived entry to an externally identified Work must account for uncertainty.

The following is an exploratory matching direction:

- **High confidence:** WASABI may associate an entry with a likely matching Work when the available evidence is sufficiently reliable.
- **Moderate confidence:** WASABI may present a likely match and relevant alternatives for review.
- **Low confidence:** WASABI should leave the match unresolved rather than make an unsupported association.

Users must be able to correct important Work identity information.

A correction should improve the affected record, but should not automatically become a universal matching rule for unrelated Works. Broader feedback-driven refinement may be investigated separately.

The precise confidence thresholds, automatic matching rules, and sophisticated identity-resolution behavior remain open questions. Extensive multi-provider identity resolution is future 2.x scope.

**G. Continuous Enrichment and Reassessment**

Work information may change as new or better evidence becomes available.

An evolving understanding of a Work may eventually involve:

- Updating descriptive information.
- Reassessing structured characteristics and genre classifications.
- Revisiting relationships between characteristics and Works.
- Preserving the provenance of relevant changes.
- Making updated information available to discovery capabilities.
- Reconsidering affected findings during a subsequent intelligence refresh.

Changes to information about a Work must not overwrite or alter the user's original archive record or personal Experience.

The enriched understanding of a Work and the user's Experience of that Work must remain distinct, even as both evolve over time.

The user-triggered intelligence refresh model described in Section 3 governs when updated analytical results are generated. Continuous automated enrichment and automatic publication of reassessed findings are not baseline 2.0 requirements.

**H. User Inspection and Correction**

Users must be able to inspect and correct important Work information.

The system should preserve the distinction between different kinds of user intervention:

- Correcting descriptive information about a Work.
- Correcting an important characteristic or interpretation associated with a Work.
- Excluding information that is inaccurate or irrelevant.
- Correcting the user's own archive record or personal Experience information.

These actions have different meanings and should not be conflated.

The user should retain authority over their personal archive while being able to inspect, correct, and exclude important information presented about an individual Work.

Basic inspection, correction, and exclusion are part of the approved 2.0 direction. Comprehensive source management, extensive annotation, and sophisticated enrichment-feedback workflows are future 2.x possibilities.

These capabilities concern information about an individual Work. They do not constitute a general feedback mechanism for confirming, rejecting, or refining discovery-family conclusions. Substantive feedback on discoveries and feedback-driven refinement of analytical reasoning remain deferred to 2.x.

**I. Coverage and Uncertainty**

WASABI should make the coverage and limitations of Work information understandable to the user.

A Work may have substantial descriptive information, partial information, unresolved interpretations, or very little established information. These differences should be represented transparently.

Missing information must not be interpreted as evidence that a characteristic, theme, or other quality is absent.

WASABI should distinguish between what is established, what is inferred, what is disputed, and what remains unknown.

The initial 2.0 scope requires this distinction where it materially affects Work identity, important characteristics, discovery evidence, or recommendation explanations. A comprehensive coverage-management interface is not required.

**Scope Direction**

Work identity and content understanding are part of the shared foundation for WASABI 2.0.

The objective is to establish reliable Work identities, core descriptive information, and sufficient structured characteristics for the four discovery families and the movie recommender to operate meaningfully.

The exact external information sources, enrichment methods, validation procedures, update frequency, and user-interaction mechanisms remain subjects for further investigation.

Broad automated enrichment, extensive descriptive profiles, comprehensive multi-provider metadata coverage, sophisticated source reliability management, and continuous enrichment workflows remain future 2.x possibilities unless separately approved.

### 9.3 Work Profiles

WASABI 2.0 should provide a useful **Work Profile** that brings together important information about an individual Work, the user's Experiences with it, and relevant established connections.

The Work Profile provides a consistent place to inspect a Work and understand its relationship to the user's archive and tastes. It should keep information about the Work distinct from the user's own records and responses.

The approved 2.0 scope is a useful, coherent profile—not an exhaustive content dossier or comprehensive source-management interface.

**Approved 2.0 profile responsibilities**

A Work Profile should bring together:

- Core descriptive information about the Work.
- The user's individual Experiences and their evaluations.
- Relevant structured characteristics.
- Relevant established findings or connections.
- Basic visibility into the origins of important enriched information.
- The ability to inspect and correct important Work information.
- A simple way to exclude information that is inaccurate or irrelevant.
- Context that helps explain the relationship between the Work and the user's tastes.

The profile should remain useful when some information is unavailable. Missing or uncertain information must not be replaced with unsupported assumptions.

The following sections preserve the more detailed Work Profile exploration. They describe useful directions and possible future extensions, not a requirement that every detail be implemented in the initial 2.0 release.

**A. A Consistent Destination**

A consistent Work Profile is the preferred presentation direction.

Representations of a Work throughout WASABI—such as the Library, discoveries, recommendations, and lists—should provide an intuitive path to its profile where appropriate.

Contextual entry points may direct users to relevant information within the profile, but the Work Profile should remain the common destination for understanding an individual Work.

The exact navigation model and whether every appearance of a Work must link directly to the profile remain interface-design questions.

**B. Three Complementary Areas of Understanding**

The Work Profile brings together three distinct but related areas:

**Information About the Work**

This area presents the important information WASABI has established about the Work, including:

- Core descriptive information.
- Relevant genre classifications.
- Structured characteristics.
- Important source or information origins.
- Relevant uncertainty or unresolved ambiguity.

More extensive descriptive profiles, detailed source comparison, comprehensive provenance displays, and sophisticated confidence information are possible future extensions.

The information presented should reflect what can be established about the Work rather than what the user thinks or feels about it.

**The User's Experiences**

This area presents the user's personal archive records, including:

- Individual Experiences and their lifecycle states.
- Evaluations and relevant evaluation dimensions.
- Personal response information and notes, where recorded.
- Experience dates and relevant history.

The user's Experiences must remain distinct from WASABI's description and interpretation of the Work. WASABI must not overwrite personal observations with externally sourced information or allow the user's evaluation to determine the Work's characteristics and genres.

**Established Connections and Findings**

This area presents relevant established findings and evidence-supported connections that help explain the Work's relationship to the user's tastes or other archived Works.

Connections should be explainable rather than presented as unsupported similarity claims. Their relevant evidence and limitations should remain inspectable.

The initial Work Profile should not become a full relationship-exploration interface. More extensive bidirectional exploration, tentative connections, and complex relationship visualization remain future 2.x possibilities.

**C. Coverage, Uncertainty, and Evolving Information**

The Work Profile should communicate the important limitations of WASABI's understanding without implying that every Work can be described with equal completeness.

Profiles may contain substantial information, partial information, competing interpretations, or very little established information. These differences should be represented honestly.

The profile should distinguish between established information, WASABI interpretations, unresolved ambiguity, and information that remains unknown where those distinctions affect the user's understanding.

As new evidence becomes available, Work information and established connections may change. The Work Profile should reflect the current available understanding while preserving relevant provenance.

Updates to information about a Work must not alter the user's original archive record or recorded Experience.

**D. Inspection and User Authority**

Users should be able to inspect important information and interpretations presented in a Work Profile and, where appropriate, correct or exclude information.

The profile should support a clear distinction between:

- Correcting descriptive information about a Work.
- Correcting an important characteristic or interpretation associated with a Work.
- Excluding information that is inaccurate or irrelevant.
- Editing the user's own archive record or personal Experience information.

These actions represent different kinds of intervention and must not be conflated.

The user retains authority over their personal archive and should be able to inspect, correct, and exclude important information in a Work Profile. These capabilities apply to information about an individual Work and do not constitute a general feedback mechanism for confirming, rejecting, or refining discovery-family conclusions.

Substantive feedback on discoveries and feedback-driven refinement of analytical interpretations remain deferred to 2.x.

**E. Connections and Relationship Scope**

In 2.0, Work Profiles may present relevant established, evidence-supported relationships and findings that contribute to understanding an individual Work.

The initial Work Profile is not intended to be a full relationship-exploration interface or a replacement for the Relationships discovery family.

The following capabilities remain deferred to 2.x:

- Tentative, emerging, or provisional connections.
- Richer bidirectional relationship exploration, including connections based on contrast, indirect relationships, and less obvious associations.
- User-created relationships, allowing users to manually connect Works based on their own observations or interpretations.
- Extensive relationship visualization and network exploration.

These capabilities may expand how users explore relationships without changing the Work Profile's role as a central destination for understanding an individual Work.

**F. Design Principle**

A Work Profile should be useful as an independently inspectable reference while also serving as a supporting destination for discoveries and other features.

Users should be able to explore it when interested, but ordinary use of WASABI should not require them to browse or manually maintain profiles.

The Work Profile is intended to make WASABI's important understanding of individual Works accessible, transparent, and useful throughout the application without making profile management a prerequisite for receiving value from the intelligence system.

---

# 10. Guiding Product Ambition

WASABI 2.0 is built around three connected ambitions:

**Archive:** Provide a reliable, flexible, and user-controlled record of the Works someone has experienced and their individual Experiences with those Works.

**Discovery:** Develop an evidence-supported understanding of the user's tastes and experiences by identifying affinities, relationships, changes over time, and exceptions—and by combining these perspectives when doing so produces additional insight.

**Recommendation:** Use established discoveries, particularly learned affinities, to identify movies outside the user's archive that the user may enjoy, while explaining the positive and negative evidence behind each recommendation.

The central ambition is:

**WASABI should help people discover, understand, and explore patterns in their own relationship with media that they might never have recognized on their own—and use those discoveries to find movies they might love.**

It should be capable of independent investigation, transparent about its evidence, open to user context and interpretation, and careful about the distinction between what it knows and what it merely suspects.

The product should not simply tell users what they like.

It should help them discover _how_, _when_, and _in what ways_ they respond to the things they experience—and give them meaningful ways to explore those discoveries further.

**Working principle: WASABI can tell you what it sees, show you why it sees it, and use what it learns to help you discover what to experience next.**
