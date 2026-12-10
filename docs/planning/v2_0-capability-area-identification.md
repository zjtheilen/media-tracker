# WASABI 2.0 — Capability Area Identification

**Status:** Approved Capability Area Map and 2.0 Scope Baseline  
**Purpose:** Define the major capability areas required to realize the WASABI 2.0 Product Vision & Discovery Design and establish the approved scope boundary for the initial 2.0 release.

**Scope authority:** This document records the approved first-pass release scope for CA-01 through CA-13. Detailed requirements and implementation decisions may further refine these boundaries but must not silently expand the 2.0 commitment.

## 1. Purpose and Scope

This document identifies the major areas of capability that WASABI 2.0 must support.

It serves as an intermediate planning step between the product vision and detailed requirements discovery. It establishes the responsibilities of the product at a conceptual level without prescribing implementation, technology, architecture, or specific interface designs.

The capability areas are derived from the accepted Product Vision & Discovery Design. They represent the responsibilities of the complete product, not merely its intelligence and discovery functions.

The capability areas describe what WASABI must ultimately be able to support. They do not imply that every capability or feature within an area belongs in the initial 2.0 release.

The approved 2.0 scope boundary for each area is established in Section 5. Capabilities identified as 2.x or later remain part of the broader product direction where appropriate, but are not commitments for the initial release.

Detailed requirements discovery may refine how an approved 2.0 capability is fulfilled. It must not silently promote deferred capabilities into the initial release or remove an established core responsibility.

### WASABI 2.0 Product Pillars

WASABI 2.0 is organized around three complementary product pillars:

1. **Archive** — Maintain a reliable, user-controlled personal media archive representing the user's Works, individual Experiences, and associated information.
2. **Discovery** — Learn from the archive to uncover meaningful, evidence-supported patterns and relationships in the user's tastes.
3. **Recommendation** — Use those learned patterns to identify movies the user might enjoy, with explanations grounded in the user's archive.

These pillars describe the product's central responsibilities and value. They are not additional Capability Areas; the thirteen areas below define the capabilities that collectively deliver them.

The defining promise of WASABI 2.0 is:

> WASABI 2.0 is a personal media archive that learns from what you experience, uncovers meaningful patterns in your tastes, and uses those discoveries to recommend movies you might love — explaining why.

## 2. Capability Area Overview

| ID    | Capability Area                             | Primary Responsibility                                                                                                                               |
| ----- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| CA-01 | Archive and Collection Management           | Maintain the user's personal media archive as the authoritative record of their Works, Experiences, and associated personal information.             |
| CA-02 | Work Identity and Content Understanding     | Identify archived works and develop an enriched understanding of their content and characteristics.                                                  |
| CA-03 | Shared Evidence and Knowledge Foundation    | Organize evidence, information, provenance, uncertainty, and derived findings in a consistent shared foundation.                                     |
| CA-04 | Media Experience and Response Modeling      | Represent and interpret Experience lifecycle, evaluations, enjoyment, engagement, and other aspects of the user's responses without conflating them. |
| CA-05 | Affinity Intelligence                       | Investigate recurring relationships between the user's responses and characteristics of media works.                                                 |
| CA-06 | Relationship Intelligence                   | Identify meaningful connections, similarities, contrasts, and associations among works and characteristics.                                          |
| CA-07 | Evolution Intelligence                      | Identify how the user's interests, attention, and responses change over time.                                                                        |
| CA-08 | Exception Intelligence                      | Identify unusual works and deviations from established patterns that may reveal something meaningful.                                                |
| CA-09 | Cross-Family Intelligence and Synthesis     | Combine independently established findings into broader and potentially emergent discoveries.                                                        |
| CA-10 | Intelligence Lifecycle and Reassessment     | Keep intelligence current as archive records, enriched information, and supporting evidence change.                                                  |
| CA-11 | Discovery Experience and Exploration        | Present discoveries and provide meaningful ways to navigate, investigate, and explore intelligence findings.                                         |
| CA-12 | Work Profiles and User Agency               | Provide unified work-level experiences and preserve the user's ability to inspect, manage, and interpret information.                                |
| CA-13 | External Media Discovery and Recommendation | Identify and recommend external media works using established affinity evidence, with transparent explanations of recommendation rationale.          |

### Interpreting the Capability Areas

The thirteen Capability Areas describe the broader responsibilities of WASABI. Their inclusion does not mean that every responsibility listed in their definitions is required for the initial 2.0 release.

The release boundary for each area is defined in Section 5:

- **2.0 Core** identifies the minimum capabilities required for a coherent and worthwhile initial release.
- **2.x** identifies valuable capabilities that can follow without undermining the initial product.

A Capability Area may therefore contain responsibilities distributed across multiple release stages. The scope classification applies to the capabilities described, not to the existence or importance of the Capability Area itself.

These capability areas collectively represent the product's responsibilities. They are conceptually distinct but interconnected, and they should not be interpreted as independent technical modules or a prescribed implementation architecture.

## 3. Capability Area Definitions

### CA-01 — Archive and Collection Management

**Purpose:** Maintain the user's personal media archive as the authoritative record of their Works, Experiences, and associated personal information.

This area is responsible for the integrity, completeness, organization, preservation, and continued maintenance of the archive. It manages the records representing individual Works and the user's distinct Experiences with those Works, while preserving the separation between factual information, personal attributes, and Experience-specific responses.

Its capability responsibilities include:

- Maintaining records across supported media types.
- Maintaining distinct Work and Experience records, including support for multiple Experiences associated with one Work.
- Recording and maintaining factual Work metadata separately from the user's personal information.
- Recording and maintaining structured Work-level personal attributes, including ownership status, format or edition, and standing personal flags.
- Recording and maintaining personal response notes associated with individual Experiences rather than as general Work-level notes.
- Maintaining Experience lifecycle information, including Started, Paused, Completed, and Abandoned states.
- Preserving the history and temporal context of Experience state changes.
- Supporting Experience evaluations, evaluation dimensions, optional completion context, and other recorded Experience information without requiring every Experience to be evaluated.
- Distinguishing incomplete, missing, unknown, and intentionally unrecorded information.
- Supporting correction and maintenance of existing Work and Experience records.
- Identifying and addressing duplicate, inconsistent, or incomplete archive records.
- Preserving the distinction between the user's original records and information subsequently enriched or interpreted by WASABI.
- Supporting the continued evolution of the archive without treating historical records as immutable.
- Supporting reliable archive backup and full restoration so the user's collection, Experiences, and essential archive history can be preserved and recovered.
- Supporting usable data export so the user retains control over and can take their archived information beyond the application.
- Supporting safe archive maintenance, including basic duplicate detection, correction, and preservation of important record history.
- Supporting external data import and reconciliation as broader archive capabilities. Their detailed workflows, supplementary information handling, and advanced import management are not required for the initial 2.0 release.

**Boundary:** The archive is the authoritative source for the user's recorded Works, Experiences, and personal information. It maintains the records and their history but does not independently determine what an Experience means or how the user's response should be interpreted. Those conceptual responsibilities belong to Media Experience and Response Modeling (CA-04). Factual Work understanding and external enrichment belong to Work Identity and Content Understanding (CA-02). Missing archive information must not be silently interpreted as a neutral response or representative evidence.

### CA-02 — Work Identity and Content Understanding

**Purpose:** Establish and maintain an enriched understanding of the media works represented in the archive.

This area is responsible for identifying the works represented in the user's archive and developing a structured, evidence-supported understanding of their content and characteristics. Identification and evaluation of external candidate works for recommendation are addressed separately by External Media Discovery and Recommendation (CA-13).

Its capability responsibilities include:

- Reliably identifying the actual work associated with an archived entry.
- Maintaining sufficient descriptive information to distinguish and understand archived works.
- Maintaining core descriptive metadata, including titles, media types, creators, and relevant release information.
- Identifying and organizing the characteristics needed to support meaningful discovery and movie recommendations.
- Supporting shared characteristics across media types and media-specific characteristics where appropriate.
- Preserving the distinction between known information, unknown information, conflicting claims, and inferred characteristics.
- Preserving the provenance of important externally sourced or inferred information.
- Allowing the user to inspect and correct important information associated with an individual work.
- Providing a sufficiently consistent understanding of archived works to support the product's intelligence and recommendation capabilities.

**Boundary:** Understanding a work does not establish how the user feels about it. External information can describe a work, but it cannot independently establish the user's enjoyment, evaluation, or engagement. This area establishes work-level understanding; the Shared Evidence and Knowledge Foundation governs how that information and its provenance are made available to the rest of the product.

### CA-03 — Shared Evidence and Knowledge Foundation

**Purpose:** Provide a common, inspectable foundation through which WASABI's capabilities can access, organize, and reason about evidence and information.

This area supports the integrity, consistency, traceability, and appropriate use of information throughout the product.

Its capability responsibilities include:

- Making archive evidence, enriched work information, user-originated information, and derived findings distinguishable.
- Preserving the provenance and origin of information, including its source and how it was obtained.
- Representing uncertainty and the reliability of underlying information.
- Distinguishing source reliability from WASABI's confidence in an interpretation.
- Distinguishing the strength of an observed association from confidence in the finding.
- Preserving the distinction between source claims, WASABI-generated interpretations, user-provided context, observations, and established findings.
- Supporting shared and media-specific characteristics and their semantic relationships.
- Maintaining the distinction between observations, interpretations, and established findings.
- Supporting evidence inspection and explanations of how findings were reached.
- Preventing repeated claims from a common underlying source from being treated as independent corroboration.
- Making relevant evidence and information available to the appropriate capabilities without erasing its origin, limitations, or intended meaning.
- Allowing the evidence foundation to evolve as the archive and enriched information change.

**Boundary:** This is a shared foundation, not a fifth discovery family or an independent source of conclusions. It supports the evidence and reasoning needs of the product's capabilities while preserving the distinctions between their responsibilities. Sharing evidence does not make family-specific reasoning interchangeable, and information available to one capability does not automatically establish a conclusion for another.

### CA-04 — Media Experience and Response Modeling

**Purpose:** Represent and interpret the user's individual Experiences with media works, including their lifecycle, evaluations, enjoyment, engagement, and other aspects of personal response.

This area is responsible for establishing a coherent conceptual model of what constitutes an Experience and how its different aspects should be understood. It preserves distinctions between lifecycle state, evaluation, enjoyment, engagement, and personal response while accounting for differences across supported media types.

Its capability responsibilities include:

- Defining and maintaining the conceptual distinction between a Work and an individual Experience of that Work.
- Supporting multiple distinct Experiences of the same Work without conflating their individual histories or responses.
- Representing the four Experience lifecycle states: Started, Paused, Completed, and Abandoned.
- Accounting for the reversible nature of Abandoned Experiences and the user's authority to resume an existing Experience or begin a new one.
- Representing the history and temporal progression of an Experience, including its start, state changes, and completion where applicable.
- Representing evaluation and its individual dimensions.
- Representing enjoyment independently of evaluation.
- Representing engagement independently of evaluation and enjoyment.
- Representing completion as a distinct behavioral or Experience signal rather than as a measure of evaluation or enjoyment.
- Supporting optional evaluations and personal response information without requiring them for every Experience or lifecycle transition.
- Preserving the association between evaluations and the individual Experiences to which they belong.
- Accounting for media-specific differences in how Experiences are evaluated, interpreted, and considered complete.
- Supporting optional, user-defined completion context where a medium has subjective or variable completion expectations, particularly video games.
- Supporting the interpretation of incomplete, inconsistent, or changing responses.
- Preserving temporal context where it matters to understanding an Experience and the user's response to it.
- Distinguishing the absence of a recorded response from an explicitly neutral or negative response.
- Preventing missing measurements from being treated as negative, neutral, or representative evidence.
- Providing a coherent conceptual basis for interpreting recorded Experiences across the product's intelligence capabilities.

**Boundary:** Experience lifecycle, evaluation, enjoyment, engagement, and personal response are related but distinct aspects of an Experience. WASABI must not assume that one can automatically substitute for another. Completion does not establish enjoyment, and an unfinished or abandoned Experience does not necessarily indicate a negative response.

CA-04 establishes the conceptual meaning of Experience and response information. Archive and Collection Management (CA-01) is responsible for maintaining the corresponding Work and Experience records, including their recorded state and history. CA-04 does not own archive organization, Work metadata, or general Work-level personal attributes.

The addition of new enjoyment or engagement measurements, and the precise way those experiences should be captured, remain open design questions.

### CA-05 — Affinity Intelligence

**Central question:** What do I consistently respond to?

**Purpose:** Identify and explain recurring relationships between the user's responses and characteristics of the works they experience.

Affinity Intelligence investigates how the user's evaluations, enjoyment, and engagement relate to characteristics established through the shared understanding of media works.

Its capability responsibilities include:

- Investigating associations between work characteristics and the user's recorded responses.
- Identifying positive, negative, conditional, neutral, and mixed associations.
- Distinguishing insufficient evidence from evidence of no demonstrated association.
- Identifying emerging associations and distinguishing them from more established recurring affinities.
- Evaluating associations across individual evaluation dimensions and, where sufficient information exists, enjoyment and engagement.
- Investigating pairs and smaller combinations of characteristics.
- Examining how associations vary across genres, media types, contexts, and other relevant conditions.
- Identifying inconsistent responses without forcing an unsupported explanation.
- Detecting and explaining changes in established affinities over time.
- Supporting comparisons across media types and within individual media types.
- Considering both positive and negative affinity evidence when investigating potential recommendations.
- Communicating the evidence, association strength, confidence, and limitations behind findings.
- Providing the primary learned preference intelligence used by External Media Discovery and Recommendation (CA-13), including evidence of both positive and negative affinities.

**Boundary:** Affinity concerns the user's responses to characteristics of works. It is not simply a measure of which works are similar, nor should it equate low evaluation with dislike or high evaluation with enjoyment.

A response to an individual work does not, by itself, establish a positive or negative affinity. Established affinities require recurring supporting evidence, and negative affinities must not be treated as automatic exclusion rules. The absence of a demonstrated positive association does not necessarily establish a negative one.

Association strength and confidence must remain distinct. A finding may have a strong observed association while still having limited confidence because of the amount, quality, or consistency of its supporting evidence.

### CA-06 — Relationship Intelligence

**Central question:** What do seemingly unrelated things have in common?

**Purpose:** Identify and explain meaningful relationships among works and their characteristics, independently of whether the user responded positively or negatively to them.

Relationship Intelligence investigates connections within the archive, using the shared understanding of works and their characteristics to reveal similarities, contrasts, clusters, and less obvious associations.

Its capability responsibilities include:

- Identifying similarities among works based on their content and characteristics.
- Identifying meaningful contrasts and differences between works.
- Identifying clusters and recurring associations among works and characteristics.
- Investigating relationships among individual characteristics and combinations of characteristics.
- Identifying connections that may not be apparent from conventional genre or category labels.
- Supporting both within-media and cross-media connections where sufficient evidence exists.
- Explaining why works or characteristics are considered related and identifying the evidence supporting those relationships.
- Distinguishing meaningful relationships from superficial overlap or coincidental similarity.
- Supporting the exploration of relationships from the perspective of individual works, characteristics, and broader groups.

**Boundary:** Relationship Intelligence investigates connections among works and characteristics. It does not establish that the user enjoys, prefers, or identifies with the connected works. Those questions belong to Affinity Intelligence.

Relationships are internal to the user's archive. Discovering external works that the user might want to experience belongs to External Media Discovery and Recommendation (CA-13), even when existing relationships provide useful context for understanding a recommendation.

### CA-07 — Evolution Intelligence

**Central question:** How have my interests, attention, and priorities shifted over time?

**Purpose:** Identify and explain meaningful changes in the user's media interests, consumption, and experiences.

Evolution Intelligence investigates how patterns develop, persist, change, disappear, and recur throughout the user's history with media.

Its capability responsibilities include:

- Identifying trends and changes in media consumption and attention.
- Identifying meaningful phases in the user's media interests.
- Distinguishing sustained trends from temporary phases and isolated fluctuations.
- Identifying gradual and abrupt transitions in interests and activity.
- Supporting recurring and potentially overlapping phases that do not necessarily align with fixed calendar periods.
- Examining changes in the composition of interests over time.
- Investigating changes in evaluation, enjoyment, and engagement where sufficient evidence exists.
- Distinguishing changes in consumption or attention from changes in personal response or appreciation.
- Supporting both cross-media and media-specific analysis.
- Examining how established affinities and other patterns develop or change over time.
- Explaining the evidence behind detected changes, trends, and phases while communicating uncertainty and limitations.

**Boundary:** Changes in consumption do not automatically establish changes in preference, enjoyment, or appreciation. A period of increased activity does not necessarily indicate stronger interest, and reduced activity does not necessarily indicate that an interest has ended.

Evolution Intelligence identifies and explains observed changes but must not assign causal explanations without supporting evidence. More extensive causal interpretation remains outside the baseline 2.0 commitment.

### CA-08 — Exception Intelligence

**Central question:** What doesn't fit my usual patterns, and what can I learn from it?

**Purpose:** Identify and explain unusual works and meaningful deviations from established patterns in the user's archive and recorded experiences.

Exception Intelligence investigates observations that stand apart from what would otherwise be expected, including individual works that are unusual and responses that diverge from established patterns.

Its capability responsibilities include:

- Identifying outliers within the archive.
- Identifying works and responses that diverge from established patterns.
- Distinguishing unusual entries from genuine exceptions to a known pattern.
- Examining why a work or response differs from an established affinity, relationship, or other observed pattern.
- Identifying individually meaningful exceptions and broader observations.
- Investigating whether an apparent exception reflects a meaningful distinction, insufficient evidence, or an unresolved inconsistency.
- Explaining why an exception is distinctive and what evidence supports that interpretation.
- Preserving uncertainty when an unusual observation cannot yet be interpreted reliably.

**Boundary:** Statistical rarity alone does not establish meaningfulness. An outlier is not necessarily an exception, and an exception is not necessarily statistically rare. An unusual individual response must not automatically be treated as evidence of a broader change in preference or an established negative affinity.

The initial scope emphasizes investigation within individual media categories. Broader cross-media exception analysis and more extensive recurring exception patterns remain future possibilities.

### CA-09 — Cross-Family Intelligence and Synthesis

**Purpose:** Combine independently established findings from the discovery families into broader, more complete, and potentially emergent discoveries.

Cross-Family Intelligence and Synthesis investigates how findings from different analytical perspectives relate to one another and what additional understanding may emerge from their interaction.

Its capability responsibilities include:

- Combining findings from multiple discovery families.
- Identifying how separate findings support, qualify, contextualize, or contradict one another.
- Identifying broader patterns that emerge from interactions among independently established findings.
- Distinguishing genuinely emergent discoveries from coincidental overlap or simple aggregation.
- Preserving the provenance, evidence, confidence, and limitations of contributing findings.
- Accounting for differences in the strength and confidence of contributing findings.
- Explaining how a synthesized discovery was reached and how its contributing findings support the interpretation.
- Preserving uncertainty or unresolved disagreement when contributing findings do not support a unified conclusion.

**Boundary:** Synthesis is an overarching capability, not a fifth discovery family.

Each family must establish its own findings through its own evidence and reasoning. Synthesis may combine those findings, but one family's conclusion cannot substitute for another family's independent evidence assessment. A synthesized discovery must not imply greater certainty than its supporting findings justify.

More extensive chains of derived findings are not a baseline 2.0 requirement.

### CA-10 — Intelligence Lifecycle and Reassessment

**Purpose:** Keep WASABI's derived intelligence consistent with the latest saved archive information while preserving the user's control over when updated results are calculated.

This area is responsible for identifying when changes to the archive make updated analytical results available and coordinating their refresh.

Its capability responsibilities include:

- Identifying when saved archive changes mean updated analytical results are available.
- Communicating that updated results are available without implying that previously calculated results were necessarily incorrect.
- Allowing the user to explicitly request a refresh of derived intelligence.
- Calculating refreshed results from the latest saved archive information.
- Maintaining consistency across analytical outputs so that outputs presented together reflect the same underlying archive state.
- Keeping existing results available until the user chooses to refresh them.
- Updating or withdrawing findings that are no longer supported by the latest archive information.
- Ensuring that refreshed analytical outputs use a consistent underlying archive state.

**Boundary:** Derived intelligence represents the current state of the archive from which it was calculated. The archive remains the authoritative source of recorded information; scores, findings, affinities, relationships, rankings, and other analytical outputs are derived interpretations rather than independent authoritative records.

**Boundary:** Intelligence lifecycle management coordinates when derived results are refreshed; it does not own the analytical reasoning or conclusions of individual discovery families. Each family remains responsible for evaluating its own evidence, while Cross-Family Intelligence and Synthesis remains responsible for combining independently established findings.

The user-triggered refresh model allows users to record multiple changes before requesting updated results. Existing results remain available until that refresh occurs.

The product must not present analytical outputs based on inconsistent archive states as though they describe the same current understanding.

Internal caching, precomputation, and other performance optimizations may be used, provided they do not change this conceptual model.

Sophisticated dependency tracking, granular automatic reassessment, complex finding histories, and advanced background analysis management remain outside the baseline 2.0 commitment.

### CA-11 — Discovery Experience and Exploration

**Purpose:** Make WASABI's intelligence findings accessible, understandable, and meaningfully explorable.

This area is responsible for how discoveries are presented to the user and how the user navigates between findings, supporting evidence, and related works.

Its capability responsibilities include:

- Presenting discoveries through a coherent and unified intelligence experience.
- Supporting both proactive discovery and user-directed exploration.
- Organizing and prioritizing discoveries in ways that balance unexpected revelation with useful confirmation.
- Making discovery significance understandable without relying solely on recency, rarity, or numerical scores.
- Presenting the evidence, reasoning, uncertainty, and limitations behind individual discoveries.
- Supporting navigation between discoveries, contributing findings, relevant characteristics, and associated works.
- Providing contextual exploration of relationships and broader patterns.
- Exploring appropriate visual representations that help users understand connections without overwhelming the experience.
- Supporting optional discovery management, such as saving, dismissing, or marking discoveries as interesting.
- Communicating when discoveries or their supporting findings have changed following reassessment.
- Providing a consistent experience for exploring findings from different discovery families and cross-family synthesis.
- Providing basic ways to filter, narrow, and explore discoveries without requiring a comprehensive analytics workbench.

**Boundary:** This area is responsible for presenting and exploring intelligence findings, not generating or validating their analytical conclusions. Discovery prioritization and presentation must not silently alter the underlying evidence, findings, or their significance.

User actions such as saving, dismissing, or marking discoveries as interesting are forms of personal curation. They must not affect analytical conclusions, scoring, or significance prioritization. General feedback on discovery-family findings and feedback-driven learning remain future 2.x capabilities.

External media recommendations are a distinct capability area (CA-13), although their presentation and exploration may share appropriate interaction patterns with the broader discovery experience.

### CA-12 — Work Profiles and User Agency

**Purpose:** Provide a unified, inspectable experience for individual works while preserving the user's authority over their archive and work-level information.

This area is responsible for bringing together information about a work and the user's recorded experience with it, while allowing the user to understand, maintain, and interpret that information.

Its capability responsibilities include:

- Providing a unified Work Profile for each archived work.
- Bringing together descriptive work information, enriched characteristics, the user's recorded experience, and established connections.
- Making the profile's information and its origins understandable and inspectable.
- Communicating missing information, uncertainty, and unresolved identity or enrichment issues.
- Allowing users to inspect, correct, or exclude work-level information.
- Preserving the distinction between original archive records, enriched work information, and derived intelligence findings.
- Making established, evidence-supported relationships accessible through Work Profiles.
- Providing appropriate ways to navigate between a work and its established connections or related discoveries.
- Preserving the user's ability to interpret discoveries without requiring them to accept WASABI's conclusions.
- Providing sufficient context to understand how a work relates to the user's recorded Experiences and established taste patterns.
- Providing basic controls to exclude information the user considers inaccurate or irrelevant.

Boundary: Work Profiles bring together information and established findings but do not independently generate or validate intelligence conclusions. Correcting or excluding work-level information is not the same as providing general feedback on whether a discovery-family conclusion is valid.

General discovery feedback, user confirmation or rejection of family findings, and feedback-driven learning remain future 2.x capabilities. Tentative or emerging relationships, user-created relationships, and richer bidirectional relationship exploration also remain outside the baseline 2.0 commitment.

### CA-13 — External Media Discovery and Recommendation

**Central question:** What should I try next, and why might it be right for me?

**Purpose:** Identify and recommend external media works that may meaningfully align with the user's established interests, supported by transparent and inspectable explanations.

This area is responsible for discovering candidate works beyond the user's existing archive, evaluating their relevance using established intelligence findings, and explaining why they may be worth experiencing.

Its capability responsibilities include:

- Identifying and assembling candidates from external media catalogs and information sources.
- Evaluating candidate works against established positive and negative affinities.
- Considering negative affinities as contextual evidence rather than automatic exclusion rules.
- Supporting recommendations justified by a single strongly established affinity or by multiple supporting affinities.
- Distinguishing established affinity evidence from emerging, weak, or insufficiently supported associations.
- Using available external information about candidate works to evaluate relevance and connect recommendations to known characteristics, without requiring candidates to have complete archived-work profiles.
- Explaining why each candidate was recommended by connecting it to specific established affinities and inspectable supporting evidence.
- Communicating potential mismatches or conflicting affinity evidence where relevant.
- Presenting recommendations as an unranked collection without implying unsupported comparative precision.
- Allowing users to save recommendations for later, view saved recommendations, and remove them.
- Keeping saved recommendations distinct from archived works and recorded media experiences.
- Keeping recommendation generation separate from routine intelligence reassessment while allowing it to consume the latest available established findings.
- Matching external movie candidates against the characteristics associated with the user's learned affinities rather than relying solely on conventional genre or category matching.
- Excluding works already recorded in the user's archive from the initial recommendation candidate set.
- Keep recommendation organization separate from the archive and from intelligence learning; saving or removing a recommendation does not itself influence WASABI's intelligence.

**Baseline 2.0 scope:** Recommendations are limited to movies that have not previously been recorded in the user's archive. Recommendations are grounded in established affinities and may reflect either positive or negative evidence. Exploratory recommendations intended to challenge or broaden established taste, recommendations for previously recorded works, and recommendations for books or games remain outside the baseline 2.0 commitment.

Saved recommendations are organizational only. Saving or removing a recommendation does not establish a preference, influence affinities, affect future candidate selection, or train WASABI's intelligence. A recommendation becomes part of the archive only when the user actually records the work and their experience with it.

**Boundary:** External Media Discovery and Recommendation identifies potential future experiences; it does not manage the user's existing collection or establish archive-internal relationships. It consumes established intelligence findings rather than independently determining the user's preferences. External metadata can describe and characterize a candidate, but cannot establish that the user will enjoy it.

Advanced recommendation feedback, personalization based on user choices, exploratory recommendations, user-triggered refresh, streaming availability, and recommendations for additional media types remain future 2.x possibilities.

## 4. Cross-Cutting Capability Expectations

The following expectations apply across the capability areas. They are not separate product modules or discovery families; they are standards that the capabilities must collectively uphold.

### 4.1 Evidence and Explainability

Findings should be grounded in identifiable evidence, and the user should be able to understand why WASABI reached an interpretation.

### 4.2 Provenance and Uncertainty

Information should retain its origin and appropriate uncertainty. Source reliability, model confidence, and finding strength must remain distinguishable.

### 4.3 Separation of Concepts

WASABI must preserve distinctions between:

- Archive observations and inferred interpretations.
- Work characteristics and user responses.
- Evaluation, enjoyment, engagement, and completion.
- Similarity and affinity.
- Outliers and exceptions.
- Family findings and synthesized discoveries.
- User curation and analytical feedback.

### 4.4 Independent Reasoning

Each discovery family must retain its own purpose, evidence assessment, and reasoning. Shared information should enable collaboration without erasing those distinctions.

### 4.5 Reassessment and Reversibility

Findings should be revisable as evidence changes. New information should not silently overwrite the user's original archive records or experience.

### 4.6 User Interpretive Authority

WASABI should communicate what it observes and how it reached its conclusions while leaving the user authority over what those conclusions mean personally.

### 4.7 Consistency and Usability

The product should provide a coherent experience across capability areas, with consistent presentation, understandable interactions, and appropriate feedback when users perform actions.

Visual language, interaction patterns, terminology, and navigation should remain consistent without preventing individual capabilities from presenting information in ways appropriate to their purpose.

### 4.8 Accessibility

The product should support accessible interaction and presentation across its capabilities. Information should not depend exclusively on color, visual position, or other single modes of communication, and interactive elements should remain usable through appropriate accessibility mechanisms.

### 4.9 Reliability and Resilience

The product should remain understandable and usable when information or intelligence is incomplete, unavailable, or undergoing reassessment.

Failures or limitations in external information sources, enrichment, analysis, or other supporting capabilities should not silently compromise the archive or make unrelated capabilities unusable. Partial results and unavailable information should be communicated honestly rather than presented as complete or authoritative.

### 4.10 Performance and Responsiveness

The product should provide responsive interactions and timely access to archive information, work profiles, discoveries, and other core experiences.

Computationally intensive or potentially lengthy operations should not unnecessarily prevent users from interacting with unrelated parts of the application. Delays, ongoing operations, and completion or failure states should be communicated appropriately.

### 4.11 Privacy, Security, and Data Control

The user's archive, recorded experiences, and personal intelligence should be treated as private user-owned information.

The product should protect personal information, provide appropriate control over how it is stored and used, and avoid exposing or sharing user data without the user's authorization. External information services and integrations should not undermine the user's control over their personal archive and information.

## 5. Approved 2.0 Release Scope

This section establishes the approved first-pass release boundary for all thirteen Capability Areas.

The classifications reflect the scope review of CA-01 through CA-13. They distinguish the capabilities required for a coherent and worthwhile initial 2.0 release from valuable extensions that can follow.

The capability definitions in Section 3 describe the broader responsibilities of WASABI. This section determines which portions of those responsibilities are included in the initial release.

### 5.1 CA-01 — Archive and Collection Management

**2.0 Core:**

- Separate Work and individual Experience records, including multiple Experiences associated with one Work.
- Recording Experience status, dates, evaluations, and personal response information.
- Essential archive editing, correction, and preservation of important record history.
- Basic duplicate detection and safe archive maintenance.
- Reliable backup and full archive restoration.
- Usable archive export to preserve user ownership and portability.

**2.x:**

- Complex Work merging and comprehensive undo behavior.
- Advanced duplicate-review workflows.
- Selective restoration and elaborate recovery options.
- Comprehensive external data import, reconciliation, and supplementary metadata handling.
- Automated cloud backups and advanced backup management.

### 5.2 CA-02 — Work Identity and Content Understanding

**2.0 Core:**

- Reliable identification of archived Works.
- Core descriptive metadata, including titles, media types, creators, and relevant release information.
- Sufficient structured characteristics to support useful affinity analysis and movie recommendations.
- The ability to inspect and correct important Work information.
- Clear distinctions between known, unknown, conflicting, and inferred information.
- Support a consistent understanding of Works across supported media types, with sufficient shared and media-specific characteristics for the initial intelligence capabilities.

**2.x:**

- Extensive metadata enrichment from multiple external providers.
- Sophisticated identity resolution across conflicting sources.
- Detailed source comparison and reliability scoring.
- Advanced classification and interpretation of ambiguous characteristics.
- Broad automated enrichment workflows.

### 5.3 CA-03 — Shared Evidence and Knowledge Foundation

**2.0 Core:**

- Preserve the source and provenance of important imported or enriched information.
- Trace discovery and recommendation explanations to the information and patterns supporting them.
- Distinguish established information from uncertain or inferred information.
- Avoid treating repeated claims from the same underlying source as independent evidence.
- Provide enough transparency to understand why WASABI reached a conclusion.

**2.x:**

- A comprehensive generalized evidence-management framework.
- Sophisticated confidence and reliability scoring across all information sources.
- Advanced evidence dependency and lineage management.
- Extensive interfaces for inspecting and managing evidence.

### 5.4 CA-04 — Media Experience and Response Modeling

**2.0 Core:**

- Preserve the distinction between Works and individual Experiences.
- Support multiple independent Experiences of the same Work.
- Support the Started, Paused, Completed, and Abandoned lifecycle states.
- Associate evaluations with individual Experiences.
- Preserve evaluation revision history, distinguishing corrections from reassessments.
- Capture the basic personal response information needed to understand preferences.

**2.x:**

- Extensive enjoyment and engagement measurement systems.
- Detailed media-specific response models.
- Sophisticated contextual analysis of individual Experiences.
- Additional dimensions of personal response beyond what the initial recommendation engine requires.

### 5.5 CA-05 — Affinity Intelligence

**2.0 Core:**

- Identify characteristics associated with positive and negative evaluations.
- Recognize meaningful combinations of characteristics, not only isolated genres or categories.
- Distinguish strong patterns from weak or insufficient evidence.
- Account for mixed and conditional preferences.
- Explain which archive evidence supports an affinity.
- Provide the primary intelligence foundation for movie recommendations.

**2.x:**

- Sophisticated context-dependent affinity modeling.
- Advanced temporal evolution of affinities.
- Highly granular weighting and confidence systems.
- Complex interactions among many characteristics.
- Extensive affinity exploration and visualization tools.

### 5.6 CA-06 — Relationship Intelligence

**2.0 Core:**

- Identify basic relationships between Works based on shared characteristics.
- Identify meaningful similarities and contrasts.
- Provide enough relationship analysis to enrich discovery and support recommendations.
- Explain the characteristics and evidence behind a relationship.

**2.x:**

- Sophisticated clustering and network analysis.
- Extensive relationship taxonomies.
- Complex multi-step relationship discovery.
- Large-scale exploration and visualization of relationship networks.

### 5.7 CA-07 — Evolution Intelligence

**2.0 Core:**

- Identify basic trends in media activity and evaluations.
- Identify meaningful changes in preferences over time.
- Show how current affinities compare with earlier periods.
- Use evaluation history and Experience dates as supporting information.
- Avoid claiming that a change is meaningful without sufficient evidence.

**2.x:**

- Sophisticated interest-phase detection.
- Automatic identification of complex taste transitions.
- Detailed temporal affinity modeling.
- Advanced explanations of why preferences may have changed.
- Predictive modeling of future taste evolution.

### 5.8 CA-08 — Exception Intelligence

**2.0 Core:**

- Identify basic outliers in evaluations and affinities.
- Recognize that exceptions may reveal something interesting rather than invalidate an established pattern.
- Provide simple explanations of why something stands out.

**2.x:**

- A dedicated comprehensive exception-detection framework.
- Sophisticated statistical anomaly detection.
- Complex exception classification and interpretation.
- Extensive exception tracking and exploration.

### 5.9 CA-09 — Cross-Family Intelligence and Synthesis

**2.0 Core:**

- Combine findings from different intelligence areas.
- Identify straightforward, meaningful connections among findings.
- Support broader discovery and recommendation explanations.
- Avoid presenting contradictory findings as universally true.

**2.x:**

- Sophisticated multi-stage reasoning.
- Extensive chains of derived findings.
- Complex automated hypothesis generation.
- Advanced cross-family dependency and synthesis management.

### 5.10 CA-10 — Intelligence Lifecycle and Reassessment

**2.0 Core:**

- Clearly indicate when archive changes mean updated analytical results are available.
- Allow the user to request a refresh of derived intelligence.
- Refresh results from the latest saved archive information.
- Maintain consistency across analytical outputs so they reflect the same underlying archive state.
- Update or withdraw findings that are no longer supported.
- Keep existing results available until the user chooses to refresh.

**2.x:**

- Sophisticated dependency tracking between findings.
- Highly granular automatic reassessment.
- Complex finding version histories and lifecycle management.
- Advanced scheduling and background analysis optimization.

### 5.11 CA-11 — Discovery Experience and Exploration

**2.0 Core:**

- Provide a coherent experience for browsing and exploring discoveries.
- Present findings clearly, including supporting evidence and uncertainty.
- Allow navigation between related findings and the Works behind them.
- Provide basic filtering and ways to narrow exploration.
- Support simple discovery management, including saving, dismissing, or marking discoveries as interesting.

**2.x:**

- A sophisticated discovery workbench.
- Extensive visualization and customization.
- Advanced exploration tools and complex filtering.
- Proactive discovery workflows beyond the initial experience.

### 5.12 CA-12 — Work Profiles and User Agency

**2.0 Core:**

- Provide useful Work Profiles combining core Work information, personal Experiences and evaluations, relevant characteristics, and related findings.
- Allow users to inspect and correct important Work information.
- Provide basic visibility into the origins of enriched information.
- Provide simple controls to exclude information the user considers inaccurate or irrelevant.
- Provide sufficient context to understand how a Work relates to the user's tastes.

**2.x:**

- Comprehensive enrichment and source management.
- Extensive profile customization.
- Sophisticated annotation and feedback workflows.
- Confirming, rejecting, or correcting discoveries as a means of training the intelligence.

### 5.13 CA-13 — External Media Discovery and Recommendation

**2.0 Core:**

- Provide a functioning engine that recommends movies not already recorded in the user's archive.
- Ground recommendations in affinities genuinely learned from the user's archive.
- Consider both positive and negative preferences.
- Match candidates using meaningful characteristics rather than relying solely on genre matching.
- Explain recommendations by connecting them to evidence and patterns in the user's archive.
- Allow users to inspect recommendations and their rationale.
- Present recommendations as an unranked collection.
- Allow users to save recommendations for later, view saved recommendations, and remove them.
- Keep recommendation organization separate from intelligence learning; saving or removing a recommendation does not itself influence WASABI's intelligence.

**2.x:**

- Recommendations across books, games, and music.
- Broader external metadata-provider coverage.
- Advanced ranking controls and recommendation filters.
- Context-specific recommendation modes.
- Learning from explicit recommendation feedback.

### 5.14 Scope Interpretation

The 2.0 Core classifications describe the minimum capabilities required for the initial release. They do not prescribe detailed implementation or require every conceivable refinement of a capability to be completed.

A capability should not be expanded into a larger feature set merely because the broader Capability Area definition describes that possibility.

Likewise, deferring advanced functionality must not undermine the core responsibility that remains in 2.0.

The 2.x classifications represent valuable extensions, not rejected product ideas. Their eventual scope and priority may be refined as the product evolves.

The classification of a capability as 2.x does not establish a delivery date or guarantee that it will be included in a particular subsequent release.

### 5.15 Remaining Open Questions

The following subjects still require detailed requirements or design investigation. Their inclusion here does not change the approved release boundary:

- Precise completeness expectations for archive records.
- Detailed Work identity resolution and matching criteria.
- Characteristic vocabulary governance and enrichment coverage.
- Detailed interpretation of missing and incomplete information in individual analyses.
- The exact evidence and sufficiency requirements for affinity findings.
- The detailed algorithms and thresholds used by the intelligence capabilities.
- How enjoyment and engagement may be measured or captured beyond the established evaluation model.
- The detailed presentation and navigation of discoveries and Work Profiles.
- External movie candidate discovery, candidate evaluation, and the selection of suitable information providers.
- The detailed behavior and presentation of user-triggered analytical refresh.
- Detailed backup, restoration, and export formats and workflows.

These questions should be resolved through subsequent requirements discovery without reopening the approved high-level scope unless an explicit scope review is undertaken.

## 6. Capability Relationships

The capability areas are conceptually connected, but they should not be treated as interchangeable. Each area has a distinct responsibility, and information may be shared without transferring ownership of the reasoning or conclusions that a capability is responsible for establishing.

These relationships describe the responsibilities of the broader product. They do not imply that every capability described is included in the initial 2.0 release. The release scope for each area is established in Section 5.

At a high level:

1. **Archive and Collection Management (CA-01)** maintains the user's recorded collection and experiences as the authoritative archive.
2. **Work Identity and Content Understanding (CA-02)** establishes what archived works are and develops an enriched understanding of their content and characteristics.
3. **Shared Evidence and Knowledge Foundation (CA-03)** preserves the information, provenance, uncertainty, and derived findings available throughout the product.
4. **Media Experience and Response Modeling (CA-04)** provides the conceptual basis for representing and interpreting the user's responses to individual works.
5. **Affinity, Relationships, Evolution, and Exceptions Intelligence (CA-05–CA-08)** independently investigate their respective discovery questions using the shared evidence foundation.
6. **Cross-Family Intelligence and Synthesis (CA-09)** combines independently established family findings into broader and potentially emergent discoveries.
7. **Intelligence Lifecycle and Reassessment (CA-10)** identifies when updated analytical results are available and coordinates user-triggered refresh while maintaining consistency across derived outputs.
8. **Discovery Experience and Exploration (CA-11)** presents findings and provides ways for users to navigate and investigate discoveries and their supporting evidence.
9. **Work Profiles and User Agency (CA-12)** brings together information and established connections for individual works while preserving the user's ability to inspect, correct, manage, and interpret that information.
10. **External Media Discovery and Recommendation (CA-13)** identifies and evaluates external candidate works using established intelligence findings and provides transparent explanations for recommendations.

These relationships describe logical responsibilities and dependencies, not a proposed technical architecture or mandatory execution sequence.

The capability areas may exchange information and support one another, but their boundaries must remain clear. In particular:

- Shared evidence does not make family-specific reasoning interchangeable.
- Cross-family synthesis combines independently established findings rather than replacing the reasoning of individual families.
- Intelligence lifecycle management coordinates reassessment without owning the analytical conclusions being reassessed.
- Discovery presentation and exploration do not independently establish or alter analytical findings.
- Work Profiles bring together information and established findings without becoming independent intelligence systems.
- External recommendations consume established intelligence findings without becoming archive-internal relationships or independently determining the user's preferences.

The user's archive remains the authoritative record of their collection and recorded experiences. Enriched information, intelligence findings, synthesized discoveries, and recommendations build upon that foundation without silently replacing or redefining the user's original records.

## 7. Outcome of This Identification

This document establishes the thirteen Capability Areas that collectively describe the responsibilities of WASABI 2.0.

It also establishes the approved first-pass release scope for each area, distinguishing the minimum capabilities required for a coherent initial 2.0 release from valuable capabilities deferred to 2.x or later.

The capability map and scope baseline provide the foundation for subsequent requirements discovery and planning.

Detailed requirements work should:

- Refine the 2.0 Core capabilities without silently expanding their scope.
- Identify dependencies and shared information requirements between Capability Areas.
- Preserve the conceptual boundaries and responsibilities established here.
- Distinguish unresolved design questions from approved product decisions.
- Retain deferred capabilities as future possibilities without treating them as initial release commitments.

Any proposed material change to the approved 2.0 scope should be made explicitly and reflected in this document before it is treated as an established release commitment.

This document does not prescribe implementation, technology, architecture, or detailed interface design.
