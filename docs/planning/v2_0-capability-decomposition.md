# WASABI 2.0 — Capability Decomposition

**Status:** In Progress  
**Current focus:** CA-01 — Archive and Collection Management  
**Purpose:** Decompose the identified capability areas into more specific capabilities, clarify their responsibilities and boundaries, identify required information and evidence, and establish dependencies before detailed requirements are defined.

---

## 1. Approach

Capability decomposition develops the high-level capability areas established in the Capability Area Identification document into more specific, understandable responsibilities.

This document records the outcomes of that work.

It distinguishes between:

- **Established decisions:** Product decisions agreed upon during discovery.
- **Emerging directions:** Concepts or approaches that appear promising but require further investigation or agreement.
- **Open questions:** Matters that remain unresolved and should not be treated as requirements.

Decisions recorded here establish product direction but do not prescribe implementation, technology, data structures, or interface designs unless explicitly stated.

The existing application and its behavior provide implementation context, not automatic constraints on the WASABI 2.0 product model.

## 2. CA-01 — Archive and Collection Management

**Original purpose:** Maintain the user's personal media archive as the authoritative record of their collection and recorded experiences.

### 2.1 Work and Experience Model

WASABI 2.0 must distinguish between a media Work and an individual Experience of that Work.

A **Work** represents the underlying movie, book, game, or other supported media item. An **Experience** represents an individual interaction the user has had with that Work.

One Work may have multiple distinct Experiences.

Examples include:

- Watching the same movie multiple times.
- Reading the same book again.
- Playing a game through multiple playthroughs.

Each Experience represents a distinct occurrence rather than overwriting or consolidating the history of previous Experiences.

**Established decisions:**

- A Work may have multiple Experiences.
- Each Experience is independently recordable.
- Each Experience may have its own evaluation.
- Recording a subsequent Experience does not require the user to repeat an evaluation.
- The user may provide a new evaluation when they believe their response has changed or there is something meaningful to record.
- Previous evaluations remain associated with their respective Experiences rather than being overwritten.
- The absence of a new evaluation does not establish that the user's opinion has remained unchanged.

#### 2.1.1 Work Information and Personal Attributes

WASABI must distinguish factual information about a Work from information that describes the user's personal relationship with that Work.

Three categories are established:

**Work metadata**

Factual and descriptive information about the media item itself. Examples include its title, release information, creators, cast, genres, runtime, external identifiers, and other identifying or descriptive characteristics.

Work metadata is independent of the user's personal response to the Work.

**Work-level personal attributes**

Structured information specific to the user's relationship with a Work, rather than factual descriptions of the Work itself.

The initial 2.0 direction is deliberately limited to a small set of purposeful attributes:

- Ownership status.
- Format or edition.
- Standing personal flags, primarily personal content or trigger-related markers and similar durable considerations.

These attributes should be structured from the outset rather than represented as unrestricted freeform notes.

This is not intended to become a broad, extensible attribute system or a general-purpose personal-notes field. The exact values, available choices, and semantics of each attribute remain to be defined.

**Experience-scoped personal response notes**

Personal feelings, reactions, reflections, and observations about a particular encounter with a Work belong to that Experience.

These notes must remain associated with the Experience in which they originated. WASABI should not provide a general Work-level personal response note that floats independently of an Experience.

This preserves the distinction between a user's durable relationship with a Work and what they thought or felt during a particular encounter.

**Metadata enrichment direction:**

Automatically obtaining and populating factual Work metadata from external sources is an attractive possibility. However, the scope, provider strategy, reconciliation behavior, and implementation cost remain unresolved. The conceptual distinction between metadata and personal information should be established independently of those decisions.

**Personal response note revision direction:**

The current direction is to retain the latest version of an Experience's personal response notes rather than preserving the history of ordinary edits.

Personal response notes are free-form information intended to capture the user's feelings, reactions, reflections, and observations about an Experience. Preserving every edit to this text may retain substantial revision history without providing equivalent historical or analytical value.

A future journal or dated-observation capability may provide a more meaningful way to preserve thoughts over time as separate entries rather than as revisions to a single note.

This is an emerging direction rather than a fully established retention requirement. The distinction between ordinary response notes and a possible future journal capability remains to be explored.

### 2.2 Experience Lifecycle and State

An Experience has an explicit lifecycle state representing where the user considers that particular experience to stand.

**Established decisions:**

WASABI 2.0 must support four Experience states across all supported media types:

- **Started (In Progress):** The user has begun the Experience and it is currently underway.
- **Paused:** The user has intentionally suspended the Experience but has not concluded it.
- **Completed:** The user considers the Experience complete.
- **Abandoned:** The user has decided to stop the Experience without considering it completed.

These states apply equally to movies, books, games, and other supported media. A movie may be paused halfway through or abandoned; a book or game may likewise be paused, resumed, or abandoned.

The lifecycle state is independent of evaluation, enjoyment, engagement, and personal response notes. A state does not establish whether the user liked the Work or how meaningful the Experience was.

#### 2.2.1 Abandoned Experiences Are Reversible

Abandoned is not a terminal state that permanently prevents further activity.

A user may return to an abandoned Experience at any time.

The user decides whether returning to the Work continues the existing Experience or creates a new one:

- If the user continues from the existing point of progress, it remains the same Experience.
- If the user starts again from the beginning, they may create a new Experience rather than continuing the previous one.

WASABI should support both choices without forcing one interpretation.

#### 2.2.2 State-Change History

WASABI must retain the history of Experience state changes rather than preserving only the current state.

**Established decisions:**

- State transitions are explicitly recorded by the user in the baseline 2.0 product.
- The history of state changes and when they occurred must be retained.
- The user must be able to inspect that history.
- WASABI must not infer state transitions from inactivity, elapsed time, or other indirect signals in the baseline 2.0 scope.

Assisted or inferred state transitions may be considered in a later 2.x version.

**Emerging presentation direction:**

A timeline showing the periods an Experience spent in each state, potentially using a Gantt-style visualization, is a promising way to present this history.

The underlying retention and visibility of state history are established requirements. A particular visualization is not yet committed.

#### 2.2.3 Evaluation and Response Independence

Evaluation and personal response information remain associated with their respective Experiences regardless of lifecycle state.

- An unfinished Experience may have an evaluation.
- An Experience does not require an evaluation to be started, paused, completed, or abandoned.
- Existing evaluations and notes are not discarded when an Experience changes state.
- A later Experience may be recorded without requiring a new evaluation.

Completion and abandonment must not be treated as automatic indicators of enjoyment, dissatisfaction, or evaluation.

#### 2.2.3.1 Evaluation Revision History

WASABI must preserve the history of changes to an Experience's evaluation rather than retaining only its current value.

**Established decisions:**

- Every saved change to an evaluation must be preserved as a historical revision.
- Previous evaluation revisions must remain inspectable.
- The current evaluation represents the latest authoritative assessment, while historical revisions preserve how that assessment changed over time.
- Each revision must distinguish when the change was recorded in WASABI from when the revised assessment is intended to apply.
- Each revision must retain its recorded timestamp and effective timestamp.
- Evaluation revisions may be identified as either corrections or reassessments.
- This classification is optional and must not require users to provide an explanation for every change.
- Evaluation history belongs to the individual Experience. A new Experience with the same Work has its own independent evaluation and revision history.

**Correction and reassessment distinction:**

- A **correction** changes previously recorded evaluation information because the earlier information was inaccurate or incorrectly entered.
- A **reassessment** changes the evaluation because the user's assessment or opinion has evolved.

Both are preserved as evaluation revisions. The distinction describes the reason for the change rather than establishing separate kinds of evaluation data.

**Recorded time and effective time:**

- **Recorded timestamp:** When the revision was entered into WASABI.
- **Effective timestamp:** When the revised assessment is intended to apply.

This distinction supports both retrospective corrections and changes in opinion. For example, a user may change an evaluation today because their opinion has evolved, or correct an evaluation today while indicating that the corrected assessment should apply from an earlier date.

**Open questions:**

- How should users inspect and navigate evaluation revision history?
- What additional revision classifications, if any, may be useful?
- How should evaluation revisions affect intelligence findings and their supporting evidence?

The preservation of evaluation revisions and their separate recorded and effective timestamps are established requirements. Their detailed representation and presentation remain to be defined.

#### 2.2.4 Media-Specific Completion Context

Movies and books have sufficiently intuitive completion semantics that additional completion mechanisms are not currently considered necessary for the baseline product.

Video games have more variable and subjective completion expectations.

For example:

- Completing a game's main story may be sufficient for one user.
- Another user may consider the game unfinished until its true ending is reached.
- A racing game may be considered complete only after winning every cup.
- A user may simply decide that they have experienced enough of a game.

**Established decision:**

Optional user-defined completion context is specific to video games.

WASABI should allow users to describe what they consider completion for a particular game Experience without requiring exhaustive progress checklists or achievement records.

Illustrative completion descriptions include:

- Main story completed.
- True ending reached.
- All cups won.
- Postgame completed.
- Stopped when satisfied.

These are examples, not a predefined mandatory taxonomy.

### 2.3 Experience Creation and Archive Membership

WASABI 2.0 is intended to represent actual Experiences with media Works, rather than works the user is merely interested in or intends to consume.

**Established decisions:**

- A Work may initially enter the archive only when the user has actually started or completed an Experience with it.
- A Work cannot be recorded solely because the user intends to consume it in the future.
- An Experience cannot exist in a not-yet-started state.
- An Experience may be recorded while it is underway or retrospectively after it has been completed.
- An Experience recorded while already underway has an initial state of Started.
- Recording an already-underway Experience does not require WASABI to fabricate historical state transitions that occurred before the Experience was recorded.
- The Experience's state-change history begins when WASABI starts tracking its lifecycle.
- The user may provide the actual historical start date when known, independently of when the Experience is recorded.
- Started, Paused, Completed, and Abandoned Experiences are valid archive records.
- An unfinished Experience may still have an evaluation and personal response notes.
- Completion is not a prerequisite for recording or evaluating an Experience.

**Pre-experience intentions and queues:**

Queues of unconsumed Works, such as watchlists, reading lists, play-later backlogs, and similar planned-consumption collections, are outside the baseline 2.0 scope.

These capabilities may be considered for a later version, potentially 2.x or v3.0 and beyond.

The archive represents Works with which the user has actually begun or completed an Experience. It does not represent future intentions as archived Experiences.

### 2.4 Dates, Temporal Information, and Correction History

WASABI 2.0 must preserve the distinction between when an Experience or lifecycle event actually occurred and when that information was recorded in WASABI.

**Established temporal information:**

Each Work and Experience has its own archive-entry timestamp.

- A Work receives an automatic archive-entry timestamp when it is first recorded.
- Each Experience receives its own automatic archive-entry timestamp when it is created.
- Adding another Experience to an existing Work does not change the Work's original archive-entry timestamp.
- Archive-entry timestamps represent when the corresponding records entered WASABI, not when the real-world Experience began or ended.

An Experience must account for the following temporal information:

- **Start date:** When the Experience actually began. Optional, but encouraged when known.
- **State-change timestamps:** When each recorded lifecycle transition actually occurred.
- **Completion date:** When the Experience actually reached completion. Optional, but encouraged when known.
- **Archive-entry timestamp:** When the Experience was first recorded in WASABI.

The Work's archive-entry timestamp is maintained separately from the timestamps of its individual Experiences.

**Historical and retrospective recording:**

- Users may enter start and completion dates retrospectively.
- Users may record a lifecycle transition after it actually occurred and provide the effective date or timestamp of that transition.
- Unknown dates must remain unknown rather than being inferred from the archive-entry timestamp or another unrelated date.
- When an Experience is first recorded while already underway, its initial state is Started. WASABI does not fabricate earlier state transitions. Its recorded state-change history begins when WASABI starts tracking the Experience.

**Recorded time and effective time:**

Lifecycle events must distinguish:

- **Effective timestamp:** When the state change actually occurred.
- **Recorded timestamp:** When WASABI received and recorded the information.

This distinction allows users to record events retrospectively without confusing the real-world chronology with the history of information recorded by WASABI.

**Evaluation revision timestamps:**

Evaluation revisions use the same distinction between recorded time and effective time.

- The recorded timestamp identifies when the evaluation revision was entered into WASABI.
- The effective timestamp identifies when the revised assessment is intended to apply.
- A revision may be recorded after its effective date when correcting previously recorded information.
- A reassessment may take effect at the time the user's assessment changes, independently of when the Experience originally occurred.

Evaluation revision timestamps are distinct from lifecycle event timestamps. Both preserve the difference between real-world chronology and the history of information recorded in WASABI.

**Corrections and historical preservation:**

Users may correct previously recorded start dates, completion dates, and lifecycle transition timestamps.

Corrections must preserve the previous value and the history of the correction.

- The corrected value becomes the current authoritative value.
- The previous value remains available in correction history.
- The correction itself is recorded with its timestamp.
- The history must distinguish the original event information, subsequent corrections, and when WASABI recorded each version.
- Correcting a date or timestamp must not silently rewrite the historical sequence of lifecycle events.

Users should also be able to correct an incorrectly recorded lifecycle state, subject to keeping storage requirements and architectural complexity proportionate. Such corrections must preserve the original entry and correction history.

**Open questions:**

- What date and timestamp precision should be supported?
- How should timezone information be represented?
- How should users inspect and navigate temporal and correction history?
- How should the completion date relate internally to the effective timestamp of the transition into Completed?
- What additional temporal information, if any, is necessary for historical analysis?

The conceptual temporal requirements, retrospective recording, separate archive-entry timestamps, and preservation of correction history are established. Their exact representation and detailed interaction rules remain to be defined.

### 2.5 Removal, Recovery, and Historical Preservation

WASABI 2.0 must distinguish ordinary removal from permanent deletion. Removing a record should not immediately destroy the information it contains.

Work and Experience records have independent removal and recovery behavior, while preserving their relationship within the archive.

**Established decisions:**

**Independent Work and Experience removal**

- Removing an individual Experience does not remove its associated Work or other Experiences.
- A Work may remain in the archive with zero active Experiences.
- Removing a Work does not permanently delete it or its associated Experiences.
- Removing a Work places the Work and all its associated Experiences into a recoverably removed state. The removal history must preserve which Experiences were already independently removed and which were removed as a consequence of the Work removal.
- Removing a Work does not erase the distinction between Experiences that were already independently removed and Experiences removed as a consequence of the Work removal.

**Recoverable removal and retention**

- Work and Experience removal is recoverable by default.
- Recoverably removed records remain recoverable indefinitely until the user explicitly restores or permanently deletes them.
- WASABI must not automatically expire or permanently delete recoverably removed records in the baseline 2.0 scope.
- Recoverably removed records are presented in a dedicated Recently Removed or Trash area, separate from the active archive.
- The removal history must distinguish independently initiated Experience removals from removals performed as a consequence of Work removal.

**Restoring Experiences and Works**

- An independently removed Experience may be restored while its Work remains active.
- An Experience cannot be independently restored while its parent Work is still removed.
- Restoring the Work automatically restores Experiences that were removed as a consequence of that Work removal.
- Experiences that had already been independently removed remain removed when the Work is restored.
- Once the Work has been restored, independently removed Experiences may be restored individually.
- Permanently deleted Experiences are not restored when their Work is restored.

**Permanent deletion**

Permanent deletion is a separate, deliberate action rather than an automatic consequence of ordinary removal.

- Permanently deleting an individual Experience deletes only that Experience.
- Permanently deleting an individual Experience never automatically deletes its Work, even when it is the Work's only Experience.
- An individual Experience may be permanently deleted even while its parent Work is recoverably removed.
- Permanently deleting a Work permanently deletes all associated Experiences, including Experiences that were independently removed.
- Permanent Work deletion is a cascading operation. The user must be informed that all associated Experiences are included.
- Permanently deleting an individual Experience does not affect other Experiences associated with the same Work.

**Permanent deletion safeguards**

- Every permanent deletion requires explicit user confirmation.
- The confirmation must clearly identify the record or records that will be permanently deleted.
- Before confirming permanent deletion, users must be able to inspect the contents of the affected Work and its associated Experiences, including when the Work is recoverably removed.
- For an individual Experience deletion, the user must be able to inspect the Experience being deleted.
- Permanent deletion is irreversible through normal WASABI recovery.

**Boundary:**

Work and Experience removal are separate operations with different scopes. Recoverable removal preserves the information and relationships necessary for restoration. Permanent deletion deliberately destroys the selected records and, when a Work is permanently deleted, all of its associated Experiences.

The detailed presentation of the Trash area, restoration interactions, and permanent-deletion confirmation experience remain subject to requirements discovery.

### 2.6 Effects on Intelligence and Evidence

WASABI 2.0 intends to support richer intelligence derived from individual works, Experiences, and their associated evidence.

Changes to or removal of archive records may therefore affect existing findings, relationships, affinities, and other derived interpretations.

The current application regenerates its analytical outputs from the remaining archive. The envisioned 2.0 intelligence system may have more complex evidence references and lifecycle responsibilities.

**Open questions:**

- What happens to findings when their supporting Experiences are removed?
- Should historical findings retain references to evidence that is no longer part of the active archive?
- Should affected findings be reassessed, withdrawn, or preserved historically?
- How should the system distinguish evidence that has been corrected from evidence that has been removed?
- How should historical preservation interact with intelligence reassessment?

No specific intelligence-retention or reassessment behavior has been decided.

### 2.7 Archive Integrity, Correction, and Reconciliation

WASABI 2.0 must help users maintain an accurate, understandable, and sufficiently complete archive. Archive integrity includes identifying missing information, recognizing potentially contradictory or duplicate records, preserving the history of changes, and supporting deliberate reconciliation with external information sources.

These capabilities must preserve the user's authority over their archive. WASABI may identify potential problems and propose changes, but must not silently invent information, merge uncertain records, or overwrite existing archive values.

#### 2.7.1 Completeness and Information Integrity

WASABI should actively identify incomplete records and communicate what information is missing.

**Emerging directions:**

- Completeness should be assessed against the relevant record type and its current lifecycle state.
- Completeness expectations should combine system-defined baseline requirements with optional additional expectations defined by the user.
- Completeness expectations must account for Experience lifecycle state. For example, a Started Experience should not be considered incomplete solely because it has no completion date.
- An incomplete record is not necessarily invalid. Historical records may legitimately lack information that was never collected.
- Missing or unknown information must remain missing or unknown. WASABI must not silently invent values, assume neutral values, or treat missing evaluations as representative.
- Incompleteness should be visible to the user without necessarily preventing the record from being created or maintained.

WASABI should distinguish conceptually between:

- **Incomplete:** Expected information is missing.
- **Inconsistent:** Recorded information appears contradictory or does not fit together.
- **Invalid:** Information violates a rule or constraint that makes the record unacceptable.
- **Unknown:** The information is not known.
- **Intentionally unrecorded:** Information has deliberately not been supplied.

The exact completeness rules, user customization options, and any media-type-specific expectations remain to be defined.

#### 2.7.2 Inconsistency Detection and Review

WASABI should identify information that appears contradictory or inconsistent and present potential issues for the user to review.

**Emerging directions:**

- Potential inconsistencies should be flagged rather than automatically corrected.
- An apparent contradiction does not necessarily establish that the underlying information is wrong.
- Users should be able to dismiss a flagged inconsistency as intentional.
- WASABI should remember that decision to avoid repeatedly presenting the same issue.
- Dismissing a flag does not change the underlying record or erase its history.

The detailed rules for identifying inconsistencies, presenting them, and managing dismissed flags remain to be defined.

#### 2.7.3 Duplicate Detection

WASABI should identify potential duplicate Works without automatically merging them. Duplicate detection should help users recognize when multiple archive records may represent the same underlying media Work, while preserving the user's authority to decide whether those records are genuinely duplicates.

**Scope:**

- The baseline 2.0 scope for duplicate detection and duplicate review is Works.
- Potential duplicate Experience detection is not required for baseline 2.0. It may be considered as a future capability.
- Multiple Experiences associated with the same Work are legitimate and must not be treated as duplicates merely because they refer to the same Work.

**Established decisions:**

- Automatic detection of potential duplicate Works is acceptable.
- Automatic merging is not acceptable.
- Matching titles and media types alone are insufficient to establish that two Works represent the same underlying Work.
- Users may create multiple Works with the same title and media type when those records genuinely represent distinct Works.
- WASABI should ask the user to confirm that creating another Work is intentional when a likely duplicate is identified.
- Users should be able to dismiss a potential duplicate pair as intentional, with that decision remembered.
- Users should be able to explicitly request that potential duplicates be reconsidered through a "Recheck for duplicates" action.
- Duplicate decisions apply to the specific pair of Work identities involved, not to either Work generally.

**Emerging directions:**

- Likely duplicate matching should account for minor title variations, including differences in capitalization, punctuation, and spacing, rather than relying exclusively on exact title matches.
- When a likely match is identified, WASABI should provide useful identifying information, such as title, media type, release year, and other available metadata. These details should be visible during review or readily accessible on demand.
- When a user confirms that a new Work is intentional despite a likely match, WASABI should remember that decision for the specific pair and avoid repeatedly raising the same automatic warning.
- A user-initiated duplicate search should examine the entire archive rather than requiring the user to select individual records.

The detailed matching criteria and thresholds remain to be defined. Detection should identify likely matches for user review, not determine identity automatically.

#### 2.7.4 Record Correction and Change History

WASABI should preserve a rich history of changes to Work and Experience information rather than retaining only current values.

**Emerging directions:**

- Changes to recorded information should preserve both the previous and new values.
- This history should apply consistently across record fields rather than selectively preserving only certain types of changes.
- History should make it possible to understand what changed, when it changed, and what the previous and new values were.
- The current value remains authoritative for ordinary archive use, while historical values remain available to understand how the record evolved.
- Meaningful changes to relationships and associations should also be preserved. Examples include moving an Experience from one Work to another or merging two Works.
- Routine internal relationship operations that do not affect the user's archive or its interpretation do not necessarily require historical records.

**Change provenance:**

Where practical, provenance should be retained consistently for recorded values and changes.

Provenance should distinguish between:

- **Information source:** Where the information originated, such as a manual entry, spreadsheet, or another external source.
- **Change actor or process:** Who or what introduced or changed the information, such as the user, an import or reconciliation process, or an automated WASABI operation.

The reason for a change may also be recorded when known, but providing a reason should be optional. Examples include correcting an inaccurate entry, accepting newer external information, or resolving a discrepancy.

These directions extend historical preservation beyond the evaluation-specific revision history established in earlier sections.

The detailed representation, retention, and presentation of general record-change history and provenance remain to be defined.

#### 2.7.5 External Information and Reconciliation

WASABI should support comparing information from external sources against existing archive records and reconciling differences through deliberate user review.

**Established decisions:**

- Reconciliation should focus on existing WASABI archive records.
- Identifying entirely new archive records from an external source is outside the current reconciliation scope.
- External information should be presented as proposed changes rather than automatically replacing existing archive values.
- The user decides which proposed changes to accept.
- Reconciliation must avoid accidental duplication or loss of existing information.
- The WASABI archive remains the authoritative record until the user accepts an external change.

**Emerging directions:**

- Reconciliation should identify and present differences between external information and existing archive records.
- Accepted changes should follow the same record-history and provenance principles described above.
- Source information should remain available to help users evaluate conflicting values.
- Reconciliation should preserve the distinction between the origin of information and the process that introduced it into WASABI.

**Open questions:**

- How should WASABI identify and handle uncertain matches between external records and existing archive records?
- How should users review and resolve multiple conflicting values or sources?
- What external source formats and reconciliation workflows should be supported?
- How should reconciliation handle records or values that have changed since an earlier comparison?

The current product vision identifies existing external spreadsheet information as a source of potential archive updates. A repeatable, general-purpose import and reconciliation capability remains subject to further scope and requirements investigation.

#### 2.7.6 Work Duplicate Review and Merge

WASABI should provide a deliberate process for reviewing potential duplicate Works and consolidating records that the user determines represent the same underlying Work.

Duplicate resolution must preserve the information, Experiences, relationships, and historical decisions associated with the original records. WASABI must not silently discard information or make irreversible changes when resolving duplicates.

**Work creation and automatic duplicate checking**

The following directions establish how duplicate detection should interact with the creation of a new Work:

**Established decisions:**

- Both title and media type are required when creating a Work.
- Once both have been entered, WASABI should check for likely duplicate Works.
- If a likely match is identified, WASABI should present the existing Work and provide useful identifying information to help the user determine whether it is the same Work.
- If the user selects an existing Work, WASABI should simply open that Work. It must not automatically start a new Experience or otherwise create or change archive information.
- If the user confirms that the new Work is intentional, WASABI may proceed with creating it.
- The user must also be able to cancel the creation rather than create another Work.

Multiple Works with the same title and media type remain permissible. Duplicate detection is intended to support informed decisions, not impose uniqueness constraints on the archive.

**Manual duplicate review**

Users should be able to request an archive-wide duplicate search independently of automatic checks during Work creation.

**Emerging directions:**

- The manual search should examine the entire archive, including pairs previously dismissed or confirmed as intentional.
- Results should be presented as one consolidated review list of potential duplicate Work pairs.

**Established decisions:**

For each potential duplicate pair, users should be able to:

- **Dismiss the pair:** Keep both Works separate and record that the pair is considered intentional.
- **Merge the Works:** Consolidate the two records into one surviving Work.
- **Cancel adding:** Where the pair was identified during Work creation, abandon creation without adding another Work.

A dismissed pair should not repeatedly appear as an unresolved finding during automatic duplicate checks.

When a user initiates another archive-wide duplicate search, previously dismissed pairs may be reconsidered. A previously dismissed pair should then appear as an ordinary unresolved potential duplicate, without special status or an indication that it was dismissed previously.

If the user dismisses the pair again, that decision becomes the latest dismissal and should suppress the pair from future automatic checks until another user-initiated recheck.

**Duplicate dismissal identity and retention**

Duplicate dismissal decisions belong to the exact pair of original Work identities involved.

- A dismissal involving Works A and C must not suppress a potential duplicate involving Works B and C, even if A is subsequently merged into B.
- Merging Works does not automatically invalidate, transfer, or rewrite previous duplicate dismissals.
- Undoing a merge restores the original Work identities and their associated dismissal decisions.
- Permanently deleting either Work does not erase the historical dismissal decision.
- A dismissal becomes inactive for duplicate detection when the original pair no longer exists as two active Works.
- If a Work is later recreated, it has a new identity and previous dismissal decisions do not automatically apply to it.

A merge does not automatically trigger reconsideration of previously dismissed pairs. Reconsideration occurs through a user-initiated archive-wide duplicate search.

**Work merge**

When the user determines that two Works represent the same underlying Work, WASABI should support merging them rather than merely removing one record.

**Established decisions:**

- The user chooses which Work will survive as the resulting active Work.
- WASABI offers to consolidate information from the redundant Work into the surviving Work.
- The redundant Work ceases to exist as a separate active archive record.
- All Experiences associated with the redundant Work are reassociated with the surviving Work.
- Experiences remain independent records throughout the merge.
- An Experience's lifecycle state, evaluation, personal response notes, dates, and revision history must remain intact.
- The merge changes the Work association of affected Experiences; it does not merge or deduplicate Experiences.
- The original and resulting Work associations must be preserved in history.
- Both Works must be active to be eligible for merging. If either Work has been independently removed, it must first be restored.

The merge is a deliberate consolidation operation rather than an ordinary recoverable removal. The redundant Work does not need to be placed in the Recently Removed area merely to make the merge reversible; reversibility is provided by merge history and Undo Merge.

**Conflicting information and merge resolution**

When the two Works contain conflicting information, WASABI must present the conflicts for user resolution before completing the merge.

The system must not automatically choose a value simply because it belongs to the surviving Work or the redundant Work.

**Established decisions:**

For a conflicting value, the user may:

- Keep the surviving Work's value.
- Use the redundant Work's value.
- Retain both values when they are genuinely different or complementary and the field supports multiple values.

WASABI should use a hybrid, field-aware approach to conflict resolution:

- WASABI determines or recommends appropriate resolution options based on the meaning and structure of the field.
- WASABI explains why it recommends a particular resolution.
- The user makes the final decision.
- The user may override the recommendation when the resulting record remains structurally and semantically valid.

If the user's preferred resolution cannot be represented in the existing field structure, WASABI should explain the limitation and offer alternatives for preserving the information. Depending on the information, alternatives may include a suitable supplementary information field, preservation as historical information, or a user-reviewed combined representation.

Preserving an original value in merge history is not equivalent to retaining it as active archive information. WASABI must make this distinction clear and must not silently transform, discard, or change the meaning of information.

Original values, provenance, user decisions, and resulting changes must remain traceable.

**Merge history and provenance**

Every merge must create a historical record sufficient to understand and trace the consolidation.

**Established decisions:**

Merge history must preserve, at minimum:

- The identities of both original Works.
- Which Work survived and which became redundant.
- The original Work information and relevant values needed to understand or reconstruct the pre-merge records.
- Conflicting values and the user's resolution decisions.
- The original and resulting associations of affected Experiences.
- Relevant provenance and the resulting changes.
- The timestamp of the merge.
- The decisions made during the merge.

Merge history should preserve enough information to understand and reconstruct what happened without blindly duplicating all active record data.

The surviving Work retains its original archive-entry timestamp. The redundant Work's original archive-entry timestamp is preserved in merge history. The merge itself has its own timestamp recording when the consolidation occurred.

**Sequential merges:**

Merge history must preserve the complete chain of consolidation events.

For example, if Work A is merged into Work B, and Work B is subsequently merged into Work C, both events must remain independently recorded and traceable as A → B → C.

Each merge event must preserve which records and Experiences were affected at that stage.

Merging the same two Works again after an Undo Merge creates a new merge event. It does not reactivate or reuse the earlier event.

**Undo Merge**

Users must be able to explicitly undo a merge.

**Established decisions:**

- Undo Merge restores both original Work records and their original Experience associations.
- The merge and its reversal remain recorded in history.
- An undo operation has its own timestamp.
- Undoing a merge must not silently overwrite or discard changes made after the merge.
- If subsequent changes complicate restoration, WASABI must identify the affected information and guide the user through resolving it.
- Undo Merge should remain available indefinitely, subject to safeguards for intervening changes.

When merges form a chain, undo operations must occur in reverse chronological order.

For example, if A was merged into B and B was subsequently merged into C:

1. Undo B → C first, restoring B and its state before the second merge.
2. Then Undo A → B, restoring A and B to their respective states before the first merge.

This prevents an earlier merge from being undone while its surviving Work remains absorbed into a later merge.

**Permanent deletion and merge history**

Permanent deletion must not undermine the ability to reverse an active merge chain.

**Established decisions:**

- Permanent deletion of a Work is blocked while that Work is part of an active, undoable merge chain.
- The user must resolve the relevant merge history before permanent deletion can proceed.
- Historical merge records are retained indefinitely, including after involved Works are permanently deleted from the active archive.
- Once relevant merge history is no longer undoable, normal permanent-deletion rules may apply.
- Permanent deletion of an active Work must not erase the historical account of earlier merge and undo events.

This distinguishes the active archive, the retained historical record of merges, and the period during which a merge remains reversible.

**Access to merge history**

Merge history must be accessible from multiple related perspectives.

**Established decisions:**

A Work's history should provide direct access to its complete merge history, including:

- Every merge involving that Work.
- Its role in each merge, whether surviving or redundant.
- The other Work involved and the resulting surviving Work.
- Associated Experience relationship changes.
- Merge and undo timestamps.
- Decisions and conflict resolutions made during each merge.
- Links through subsequent merges so the complete consolidation chain can be followed.

An Experience's history should provide direct access to its Work-association and merge history, including:

- Which Work the Experience was originally associated with.
- When and why its association changed.
- The merge event responsible for the change.
- The resulting Work association.
- Subsequent changes, including later merges and Undo Merge operations.

WASABI should also provide an archive-wide merge history showing all merge and undo events across the archive in chronological order.

Users should be able to navigate between related histories. For example, from an Experience's association history, they should be able to open the relevant merge event and inspect the histories of both Works involved.

These views represent different perspectives on the same historical events. They should provide a connected, traceable account rather than separate and disconnected histories.

The detailed presentation, navigation, and storage mechanisms for duplicate review, merge resolution, and merge history remain subject to requirements discovery.

### 2.8 Backup, Restoration, Export, and Import

WASABI 2.0 must support protecting the user's archive against loss or unwanted changes, restoring information when necessary, and taking archive information outside WASABI in useful, portable forms.

Backup and restoration, export, and import are related capabilities, but they serve different purposes and must remain conceptually distinct.

#### 2.8.1 Backup and Archive Protection

**Purpose and scope**

Backup exists to protect the user's archive against accidental deletion or unwanted changes, data corruption, device failure or loss, device replacement, reinstallation, and failed updates or migrations.

A backup must preserve the complete archive and the historical information necessary to understand and recover it. This includes, as applicable:

- Work and Experience records and their relationships.
- Current and historical evaluation information, including evaluation revisions.
- Record-change history and provenance.
- Removal and restoration history.
- Work merge and Undo Merge history.
- Other retained historical information that forms part of the archive.

A backup must not be limited to the current visible state of the archive if doing so would discard information needed to understand or reconstruct its history.

**Local and cloud backup**

**Established decisions:**

- WASABI must support local backups and cloud backups.
- Local backup and restoration must be possible without requiring a WASABI cloud account or WASABI cloud service.
- Cloud backup provides additional protection against loss or damage of the device holding the local archive.
- Users must be able to perform backups manually.
- WASABI must also support automatic backups.

Local and cloud backups are complementary protection options. Cloud backup must not become a prerequisite for owning, accessing, or restoring the user's archive.

**Automatic backup configuration**

Users should be able to:

- Enable or disable automatic backups.
- Configure backup frequency.
- Choose the local backup location.
- Enable or disable cloud backups independently.
- Review and change these settings over time.

WASABI should provide sensible default settings so that users receive useful protection without having to configure every detail themselves.

**Retention and restore points**

Users should be able to configure how many backups are retained and how long they are kept.

**Emerging directions:**

- Retention should include both recent backups and longer-term restore points.
- Daily, weekly, and monthly restore points are useful examples of different retention horizons.
- Retention should protect against unwanted changes propagating through every available backup. Keeping only the latest backup may be insufficient when a problem is discovered after the change has already been backed up.

The exact default retention policy, available configuration, and storage limits remain open.

**Backup inspection and management**

Users should be able to inspect available backups and understand:

- When each backup was created.
- Its size.
- Where it is stored.
- Whether its creation completed successfully.
- Whether it has passed verification.

Users must be able to explicitly remove backups. Removing a backup is a deliberate destructive action and should make clear which backup is being permanently deleted.

**Backup verification**

WASABI should verify backups automatically after creation and allow users to manually verify existing backups.

Verification should establish whether a backup is readable, structurally valid, and usable for restoration. A backup that exists but cannot be restored must not be presented as adequate protection.

Verification failures must be communicated clearly.

**Protection adequacy and warnings**

WASABI should identify meaningful gaps in the user's backup protection and explain the associated risk.

Examples include:

- Automatic backups are disabled.
- All available backups are stored only on the device containing the active archive.
- The most recent usable backup is stale.
- Backup creation or verification has failed.
- Too few usable restore points remain to provide reasonable protection.

Warnings should explain the problem and suggest corrective action. They should not force the user to enable a particular backup configuration.

Before potentially risky bulk changes, restoration operations, or migrations, WASABI should check whether a recent verified backup is available. If protection appears inadequate, it should warn the user and recommend creating a backup.

These warnings should not prevent the user from proceeding.

#### 2.8.2 Archive Restoration

WASABI must support restoring archive information from backups without requiring the user to replace the entire archive whenever only part of it needs recovery.

**Established decisions:**

- Users must be able to restore an entire archive from a backup.
- Users must also be able to selectively restore individual Works and Experiences.
- Selective restoration must support recovering earlier information without rolling back unrelated current archive information.
- Restoration must preserve the historical information associated with the restored records.

**Full-archive restoration**

A full restoration replaces the current archive with the selected backup state.

Before proceeding, WASABI should make clear which backup is being restored and the overall effect on the current archive. The user must explicitly confirm the operation.

**Selective restoration**

Selective restoration should support reviewing and restoring:

- Individual Works.
- Individual Experiences.
- Earlier information associated with an existing record.
- Multiple selected records in one restoration operation.

When a record already exists in the current archive, restoration must not silently overwrite it.

WASABI should compare the backup information with the current record and present the differences for review. The user should be able to choose which information to restore, including an explicit option to replace the entire current record where appropriate.

Users should be able to review individual pieces of information as well as the overall record. Selective restoration should not require accepting every difference simply because one part of the record is needed.

**Restoration preview and confirmation**

Before applying a selective restoration, WASABI should provide a useful preview of its effects, including:

- Records that will be added.
- Existing records that will be changed or replaced.
- Differences between backup and current information.
- Conflicts or other conditions requiring user attention.
- The overall scope and consequences of the operation.

The user must explicitly confirm the proposed restoration.

**Restoration history and reversibility**

A restoration must itself become part of the archive's historical record.

**Established decisions:**

- WASABI must preserve that a restoration occurred, when it occurred, and which backup was its source.
- The history must identify the records and information restored and the current information that was changed or replaced.
- Restoration must be reversible.
- Undoing a restoration must create its own historical event rather than erase the original restoration event.
- Undoing a restoration must account for changes made after the restoration. WASABI must not silently overwrite or discard subsequent information.
- Where subsequent changes complicate reversal, WASABI must identify the affected information and guide the user through resolving the conflict.

The detailed presentation and mechanics of restoration review and reversal remain to be defined.

#### 2.8.3 Backup Compatibility and Migration

Backups must support moving an archive to a new device, reinstalling WASABI, and recovering an archive after a failed update or migration.

**Established decisions:**

- A local backup must be sufficient to restore the archive on another compatible device.
- Restoring from a local backup must not require a WASABI cloud account or cloud service.
- WASABI should support restoration from compatible backups created by older versions of the application through controlled migration.
- If a backup cannot be safely restored, WASABI must explain why rather than silently discard information or perform a partial restoration that changes the archive unexpectedly.

Migration and restoration must preserve the complete archive and its retained history.

The compatibility policy, supported version range, and detailed handling of incompatible backups remain open.

#### 2.8.4 Export and Data Portability

Export serves a different purpose from backup.

**Backup** protects the archive so that it can be recovered within WASABI.

**Export** allows the user to take their information outside WASABI for portability, independent inspection, use with other tools, and ownership of their data.

Export must not depend on the backup system, even if the two capabilities share underlying mechanisms.

**Established decisions:**

- Users must be able to export the complete archive.
- Users must also be able to export selected portions of the archive.
- Exports must include relevant historical information, not only current Work and Experience values.
- Relevant history includes evaluation revisions, record-change history, merge history, and other retained historical events.
- Selective exports must preserve enough context and relationships for the exported information to remain understandable.

**Portable and usable data**

Exports should represent genuine, usable data rather than functioning only as a WASABI-specific transfer package.

The user should be able to inspect and work with exported information using other tools or applications while retaining the meaning and relationships represented in the archive.

**Multiple export formats**

WASABI should support more than one export format where different formats serve meaningfully different purposes.

A structured database export, spreadsheet-oriented export, and CSV are examples of possible formats, not established format selections.

A single format may not serve complete archive portability and everyday inspection equally well.

The exact formats, their respective purposes, and the information each can represent remain open.

**Export documentation**

Exports should include documentation explaining their structure and interpretation.

Documentation should cover, as applicable:

- The meaning of exported fields.
- Work and Experience relationships.
- Experience lifecycle states.
- Evaluation and revision-history representation.
- Other historical information and relationships.
- Format-specific limitations or differences.

The objective is to make exported information understandable without requiring the receiving tool or user to know WASABI's internal implementation.

**Scheduled export**

Scheduled or recurring exports are not part of the current baseline 2.0 commitment. They may be reconsidered in a later 2.x version.

Baseline 2.0 export is user-initiated.

#### 2.8.5 External Data Import

WASABI must support importing information from external data sources into the archive.

External data import is distinct from:

- **Backup restoration**, which recovers archive information from a WASABI backup.
- **Re-importing a WASABI export**, which is a separate portability consideration whose detailed requirements remain to be defined.
- **Reconciliation**, which focuses on comparing external information against existing archive records.

External-format imports may introduce new Works and Experiences as well as update existing records. They therefore require a broader review process than the reconciliation capability described in Section 2.7.5.

**Import review and application**

WASABI should allow users to inspect and map incoming information before it changes the archive.

The import process should identify:

- Records that may be new.
- Potential matches to existing Works or Experiences.
- Differences between incoming and existing information.
- Conflicting values.
- Information that cannot be represented by current WASABI fields.
- Other issues requiring user attention.

When multiple plausible existing records could match an incoming record, WASABI must present the candidates for user review rather than automatically choosing one.

The user decides whether incoming information should be added, used to update an existing record, or left unchanged.

Import must not silently overwrite existing information, create unintended duplicates, or discard incoming information without the user's knowledge.

**Staged imports**

Users should be able to pause an import and return to it later.

Review and mapping should be a distinct stage before changes are applied to the archive. A partially reviewed import must not silently modify the archive.

**Import history and provenance**

Every completed import must create a retained historical record.

Import history should identify:

- The source file or external source and the import timestamp.
- The field mappings and template used, where applicable.
- Records added, updated, skipped, or left unresolved.
- User review decisions, including accepted and rejected changes.
- The resulting outcome and any issues encountered.
- Links to the affected Works and Experiences.

Import history must remain available even if the original source file is later deleted.

**Retaining original source files**

WASABI should retain the original source file associated with each completed import so users can inspect the exact incoming information and compare it with later imports.

Users may explicitly delete a retained source file.

Deleting the source file must not delete the import history or its audit information. The history should make clear that the original file is no longer available and that source inspection or comparison is consequently limited.

Undoing an import must remain possible after the original source file has been deleted. Undo must rely on retained import history and recorded changes rather than requiring the original file to remain available.

**Undoing imports**

Users must be able to undo a completed import.

Undo must reverse the changes introduced by the selected import while preserving both the original import event and the undo event in history.

Undo must account for subsequent changes to affected records. It must not silently overwrite or discard information added or changed after the import. Where reversal is unsafe or ambiguous, WASABI must identify the conflict and guide the user through resolving it.

**Established decisions:**

- Both whole-import undo and selective undo must be supported.
- Selective undo must support individual records, individual native fields within a record, and individual supplementary imported information items.
- Undo must account for changes to supplementary imported information, including removing information introduced by the import and restoring prior information when an imported item was updated.
- Import and undo history must remain retained regardless of the undo scope.
- Imports must be undone in reverse chronological order by default in baseline 2.0.

Flexible ordering of import undo operations may be considered for a later 2.x version.

**Repeat imports and source updates**

Users should be able to import an updated version of a source that was imported previously.

WASABI should recognize the earlier import where possible and compare the incoming information against both the previous import and the current archive.

The review should identify, as applicable:

- New information in the updated source.
- Changed information.
- Information that was present previously but is now absent.
- Differences between incoming information and the current archive.
- Conflicts requiring user attention.

The user decides which changes to accept, reject, add, or leave unchanged.

Each import run is a distinct historical event. Earlier import history and decisions must remain available. A repeat import must not automatically overwrite current archive information merely because it was previously imported from the same source.

Users should be able to compare two imports of the same source over time, including changes in incoming data and how the user's decisions affected the archive in each run.

#### 2.8.6 Reusable Import Mappings and Templates

WASABI should support reusable field mappings so users do not need to repeat the same mapping work for recurring sources or file structures.

**Field mappings**

A field mapping identifies how fields in an incoming source correspond to fields in WASABI.

**Import templates**

An import template combines field mappings with source-specific import configuration.

**Established decisions:**

- Users must be able to save and reuse field mappings.
- Saved mappings must be reviewable and adjustable before reuse.
- Reuse must not bypass validation, duplicate detection, conflict review, or user approval.
- Users must be able to export and share mappings between WASABI installations and import mappings created elsewhere.
- Saved mappings should have a descriptive name and may have an optional category or group.
- Users should be able to search and filter saved mappings.
- Organization should remain lightweight rather than requiring nested folders or elaborate tagging.
- WASABI should provide a small, focused set of built-in import templates for common useful external formats or sources.
- Built-in templates should be editable starting points rather than fixed, unchangeable mappings.
- Users must be able to create their own templates, export and share them directly, and import templates created by others.

Community-shared template libraries are explicitly deferred to a later 2.x version.

The initial built-in templates and supported external sources remain to be selected.

#### 2.8.7 Supplementary Imported Information

External sources may contain information that does not correspond to any field currently supported by WASABI.

WASABI must not silently discard such information merely because it cannot be represented as a native archive field.

**Established decisions:**

- WASABI should identify incoming fields or information that cannot be mapped to existing native fields.
- Users should be able to inspect this information and decide whether to preserve it as supplementary imported information or explicitly exclude it.
- Supplementary imported information must remain associated with the specific Work or Experience from which it originated.
- It must remain distinguishable from native WASABI fields and must not be presented as though WASABI natively understands or maintains it.
- Its original source and import provenance must be retained, including the import event through which it entered the archive.
- Supplementary information must be included in full and selective exports alongside its associated records.
- Users must also be able to export supplementary information separately.
- The original imported content must remain unchanged. Users may add separate annotations or notes without altering the preserved original content.

**Future native support**

If a future version of WASABI introduces native support for information previously retained as supplementary imported information, WASABI should offer the user an opportunity to convert it into the relevant native field.

Conversion must require review and confirmation. WASABI must not silently reinterpret or move supplementary information into a native field.

The original imported content must remain preserved in history so the conversion and its effect are traceable and reversible where practical.

**Removal and deletion**

Users must be able to permanently delete supplementary imported information independently of its parent Work or Experience.

Deletion should be explicit. When the supplementary information is the only preserved copy of information from an external source, WASABI should warn the user before deletion.

The deletion event must remain in history. Deleting supplementary information must not erase the associated import history or other retained audit information.

Supplementary information follows the lifecycle of its associated record:

- Recoverably removing a Work or Experience preserves its supplementary information.
- Restoring the parent record restores access to its supplementary information.
- Permanently deleting a Work or Experience also permanently deletes its associated supplementary information, with the affected information made clear to the user.
- Editing or removing a parent record must not silently delete supplementary information as an incidental side effect.

Users may independently delete supplementary information without deleting its parent record.

#### 2.8.8 Boundaries and Remaining Questions

Backup, restoration, export, and import must preserve the user's authority over the archive and its history.

Across these capabilities:

- Existing information must not be silently overwritten.
- Incoming or restored information must not be silently discarded.
- Relationships and provenance must remain understandable.
- Historical events must remain traceable.
- Destructive actions must be explicit and their effects understandable.
- Conflicts caused by subsequent changes must be reviewed rather than resolved through silent data loss.

**Open questions:**

- What backup retention defaults and configuration limits are appropriate?
- What constitutes a sufficiently recent and adequate verified backup for warnings?
- Which older backup versions should remain supported for migration?
- Which export formats should be supported in baseline 2.0, and what information can each represent?
- Which external sources and file formats should receive built-in import templates?
- What matching criteria and confidence thresholds should be used when identifying incoming records?
- How should users review and resolve complex conflicts during selective restoration and import undo?
- What limits, if any, should apply to retained backup files, import source files, and supplementary imported information?
- How should import and restoration history be presented and navigated?
- How should WASABI identify and distinguish Works and Experiences when external sources use different identifiers or represent the same underlying information differently?

The capability boundaries and user-control principles established above should guide subsequent requirements discovery without prematurely prescribing implementation details.

## 3. CA-01 Decision Summary

| Subject                                      | Current position                                                                            |
| -------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Work and Experience                          | Conceptually distinct                                                                       |
| Multiple Experiences per Work                | Established                                                                                 |
| Independent Experience records               | Established                                                                                 |
| Work metadata                                | Distinct from personal information                                                          |
| Work-level personal attributes               | Small, structured set established                                                           |
| Experience response notes                    | Scoped to individual Experiences                                                            |
| Repeat evaluation                            | Optional                                                                                    |
| Evaluation revision history                  | Every saved evaluation change is preserved and inspectable                                  |
| Evaluation revision timestamps               | Recorded and effective timestamps retained separately                                       |
| Evaluation revision classification           | Optional correction or reassessment classification                                          |
| Evaluation history scope                     | Independent for each Experience                                                             |
| Personal response note revision history      | Latest-version-only direction; emerging, not yet established                                |
| Experience lifecycle                         | Started, Paused, Completed, Abandoned                                                       |
| Initial state of a newly recorded Experience | Started                                                                                     |
| Abandoned Experiences                        | Reversible; user decides whether to resume or restart                                       |
| State-change history                         | Retained and inspectable                                                                    |
| State transitions                            | Explicitly recorded by user in 2.0                                                          |
| Work archive membership                      | Requires an actual started or completed Experience                                          |
| Pre-experience queues                        | Deferred to a later version, potentially 2.x or v3.0+                                       |
| Experience start date                        | Optional; encouraged when known                                                             |
| State-change effective timestamps            | Retained; retrospective entry and correction supported                                      |
| State-change recorded timestamps             | Retained separately from effective timestamps                                               |
| Completion date                              | Optional; encouraged when known                                                             |
| Archive-entry timestamps                     | Automatic and separate for each Work and Experience                                         |
| Date and lifecycle corrections               | Previous values and correction history preserved                                            |
| Lifecycle-state corrections                  | Supported subject to proportionate storage and complexity                                   |
| Game completion context                      | Optional, video games only                                                                  |
| Movie/book completion context                | No additional mechanism currently needed                                                    |
| Metadata auto-population                     | Attractive direction; scope unresolved                                                      |
| Removal and historical preservation          | Recoverable by default; permanent deletion requires explicit action                         |
| Recently Removed / Trash                     | Dedicated area for recoverably removed records                                              |
| Automatic removal expiration                 | Not permitted in baseline 2.0                                                               |
| Experience removal                           | Independent and recoverable                                                                 |
| Work removal                                 | Recoverably removes Work and associated Experiences                                         |
| Work restoration                             | Restores Experiences removed as a consequence of Work removal                               |
| Independent Experience restoration           | Requires parent Work to be active                                                           |
| Permanent Experience deletion                | Deletes only that Experience                                                                |
| Permanent Work deletion                      | Cascades to all associated Experiences                                                      |
| Permanent deletion confirmation              | Required; scope and affected records must be inspectable                                    |
| Archive completeness                         | Missing information actively identified and communicated; lifecycle-aware assessment        |
| Completeness expectations                    | System-defined baseline plus optional user-defined expectations; details open               |
| Incomplete records                           | Remain valid unless a separate integrity issue exists                                       |
| Inconsistent information                     | Flagged for user review rather than automatically corrected                                 |
| Dismissed inconsistency flags                | User may acknowledge an inconsistency as intentional; dismissal remembered                  |
| Potential duplicate detection                | Works only in baseline 2.0; Experience duplicate detection deferred as a future possibility |
| Work creation duplicate check                | Runs after required title and media type have been entered                                  |
| Duplicate matching                           | Likely matches account for minor title variations; exact criteria remain open               |
| Duplicate creation confirmation              | User confirms intentional creation when a likely duplicate is identified                    |
| Existing Work selected during creation       | Opens the Work without creating or changing an Experience                                   |
| Multiple Works with same title and type      | Permitted when the user confirms the creation is intentional                                |
| Automatic duplicate merging                  | Not permitted                                                                               |
| Manual duplicate search                      | Archive-wide search; emerging direction                                                     |
| Duplicate review presentation                | One consolidated list of potential duplicate Work pairs                                     |
| Duplicate dismissal                          | Intentional pair decisions remembered and associated with exact Work identities             |
| Duplicate dismissal reconsideration          | Manual archive-wide search can reconsider previously dismissed pairs                        |
| Work merge eligibility                       | Both Works must be active                                                                   |
| Work merge resolution                        | User selects the surviving Work and resolves conflicting information                        |
| Experience handling during Work merge        | All Experiences reassociated; individual Experience records remain independent              |
| Merge conflict recommendations               | Field-aware WASABI recommendations; user makes final decision                               |
| Merge history                                | Original identities, values, decisions, provenance, and relationship changes retained       |
| Sequential Work merges                       | Complete chain of independently recorded merge events preserved                             |
| Undo Merge                                   | Supported; restores original Works and Experience associations                              |
| Undo order                                   | Reverse chronological order for sequential merges                                           |
| Undo Merge availability                      | Indefinite, subject to safeguards for subsequent changes                                    |
| Permanent deletion during active merge chain | Blocked until relevant undoable merge history is resolved                                   |
| Historical merge retention                   | Retained indefinitely, including after permanent deletion                                   |
| Work merge history access                    | Available from individual Work histories                                                    |
| Experience merge history access              | Available from individual Experience association histories                                  |
| Archive-wide merge history                   | Chronological history of all merge and undo events                                          |
| Related history navigation                   | Users can navigate between related Work, Experience, and merge-event histories              |
| General record-change history                | Previous and new values preserved; emerging direction                                       |
| Relationship-change history                  | Meaningful changes to Work and Experience relationships preserved                           |
| Change provenance                            | Information source and change actor or process distinguished                                |
| Change reasons                               | May be recorded when known; optional                                                        |
| Reconciliation                               | User reviews and decides whether to accept external changes                                 |
| Archive authority                            | WASABI remains authoritative until an external change is accepted                           |
| Reconciliation scope                         | Existing archive records only; new-record discovery excluded                                |
| Uncertain external record matching           | Open                                                                                        |
| Backup and restoration                       | Local and cloud backup; manual and automatic backup supported                               |
| Local backup independence                    | Backup and restoration must not require WASABI cloud service                                |
| Backup contents                              | Complete archive and retained historical information                                        |
| Backup configuration                         | User-configurable automatic backup, frequency, location, and cloud option                   |
| Backup retention                             | Configurable retention; recent and longer-term restore points desired; defaults open        |
| Backup verification                          | Automatic after creation; manual verification also supported                                |
| Backup protection warnings                   | Meaningful protection gaps identified and communicated; warnings do not block operations    |
| Full-archive restoration                     | Supported                                                                                   |
| Selective restoration                        | Individual Works, Experiences, and information supported                                    |
| Restoration conflict handling                | Review and explicit user choice; no silent overwrite                                        |
| Restoration history                          | Source backup, affected information, and restoration event retained                         |
| Restoration undo                             | Supported; subsequent changes must be protected                                             |
| Backup migration                             | Compatible older-version backups supported through controlled migration                     |
| Export and backup distinction                | Separate purposes and independent capabilities                                              |
| Archive export                               | Full and selective export supported                                                         |
| Export history                               | Evaluation revisions, record-change history, merge history, and relevant events included    |
| Export portability                           | Genuine external usability and preservation of relationships required                       |
| Export formats                               | Multiple formats desired; exact formats remain open                                         |
| Export documentation                         | Data structure, relationships, history, and format limitations documented                   |
| Scheduled export                             | Deferred; user-initiated export in baseline 2.0                                             |
| External data import                         | Distinct from backup restoration and existing-record reconciliation                         |
| Import review                                | Incoming records, matches, differences, conflicts, and unsupported information reviewed     |
| Ambiguous import matching                    | Multiple plausible matches presented for user resolution                                    |
| Import application                           | User chooses to add, update, or leave information unchanged                                 |
| Staged imports                               | Review may be paused and resumed before changes are applied                                 |
| Import history                               | Source, mappings, decisions, affected records, timestamp, and outcome retained              |
| Original import source files                 | Retained by default; explicit deletion does not erase import history                        |
| Import undo                                  | Whole-import and selective undo supported                                                   |
| Selective import undo                        | Individual records, native fields, and supplementary information items                      |
| Import undo ordering                         | Reverse chronological order by default; flexible ordering deferred to 2.x                   |
| Repeat imports                               | Updated sources compared with previous imports and current archive                          |
| Reusable field mappings                      | Save, edit, reuse, export, share, and import supported                                      |
| Import templates                             | Built-in editable templates and user-created templates supported                            |
| Community template library                   | Deferred to 2.x                                                                             |
| Supplementary imported information           | Preserved separately when incoming information has no native field                          |
| Supplementary information provenance         | Source and originating import event retained                                                |
| Supplementary information export             | Included in full/selective exports and separately exportable                                |
| Supplementary information conversion         | Future native-field conversion requires user review and confirmation                        |
| Supplementary information deletion           | Explicit independent deletion; deletion history retained                                    |
| Import matching criteria                     | Open                                                                                        |
| Backup retention defaults                    | Open                                                                                        |
| Export formats and import sources            | Open                                                                                        |
| Intelligence consequences of removal         | Open                                                                                        |

## 4. Next Areas of Investigation

CA-01 decomposition remains in progress.

The next discussions should investigate:

1. Detailed requirements for Work and Experience record maintenance.
2. Detailed requirements for backup, restoration, export, and data portability.
3. Detailed requirements for external data import, reusable mappings, templates, and supplementary imported information.
4. The effects of record correction, removal, permanent deletion, restoration, and import operations on intelligence findings and supporting evidence.

Archive integrity, correction, duplicate detection, reconciliation, backup, restoration, export, and import have been explored at the capability level. Their remaining open questions should be addressed when defining the relevant detailed requirements rather than prematurely resolving implementation or interface decisions.

---

**Document history:**

- Initial decomposition checkpoint recorded November 20, 2026.
- Archive integrity, correction, duplicate detection, and reconciliation discovery checkpoint recorded November 26, 2026.
- Work duplicate detection, review, merge, and history discovery checkpoint recorded November 28, 2026.
- Backup, restoration, export, import, and data portability discovery checkpoint recorded December 7, 2026.
