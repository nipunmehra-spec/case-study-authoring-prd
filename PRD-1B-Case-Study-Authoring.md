# PRD: Case Study Authoring, Question Bank Integration & Edge Cases

**Status:** Draft — Detailed Flow & Edge-Case Specification  
**Scope:** End-to-end product specification for multi-question **Case Studies** (unfolding NCLEX-NGN & PT/NPTE clinical vignettes) built directly on top of the Zero-Right-Sidebar Admin Question Authoring workspace.

---

## 1. Executive Summary

Health professions licensure exams (NCLEX-NGN 6-item unfolding case studies; PT NPTE scenario-based item sets) link multiple mixed-type questions (`Q1 → Q2 → Q3…`) to a **single persistent clinical chart / Side View** where new patient data can progressively unlock mid-case.

This PRD defines the exact product rules, UX flows, and edge-case behaviors for:
1. How a Case Study appears and behaves inside the **Question Bank**.
2. How faculty **add new or existing questions** (and which question types are allowed or blocked).
3. **Auto-merging attachments** (and resolving duplicate or 6-tab-limit conflicts) when adding existing questions.
4. **Removing / unlinking** questions safely without breaking student prompts or historical data.
5. **Standalone reuse policy** for questions linked to a Case Study.
6. **Two-level Item Metrics** (Case Study rollup + per-child psychometrics).
7. **Case Study Scoring, Scaling, and Forward-Only Navigation Locks**.

---

## 2. How a Case Study Is Displayed in the Question Bank

A Case Study is stored and rendered as a **single expandable container row** in the Question Bank—never as 6 scattered standalone rows that clutter list views or allow accidental partial selection.

### Bank Row Anatomy
* **Collapsed State (Default):**
  * **Type Badge:** `◫ Case Study` (distinct indigo pill).
  * **Title & ID:** Case Study title (e.g., *58yo Acute Hypovolemia & AKI — Unfolding Case*) + Container ID (`CS-101`).
  * **Child Summary:** Item count (`3 items`), mixed-type summary pills (`MCQ · MSQ · Match`), and Shared Side View badge (`3 tabs · 1 unlocks at Q2`).
  * **Status & Folders:** Ready/Draft status pill + folder breadcrumbs.
  * *(Note: **Points** and **Metrics** columns are intentionally omitted from the Question Bank table—points are configured in Assessment Context, and Bank metric columns will be addressed in a separate Metrics PRD.)*
* **Expanded State (Click Caret `▸`):**
  * Reveals all child items (`Q1`, `Q2`, `Q3`…) indented in **strict sequential order**, showing Sequence number (`Q1`), Question Type badge, stem/title snippet, and status—**with zero cluttered inline action buttons inside the table rows**.
* **Row Selection → Side Menu (Inspector Drawer):**
  * Clicking any row (Case Study container, expanded child item, or standalone item) opens the right-hand **Question Bank Side Menu**, which surfaces contextual preview details and actions:
    * **When a Case Study row is selected:** `Edit Case Study`, shared Side View tab summary, folder links.
    * **When a Linked Child row (`Q1…QN`) is selected:** `Open Q<N> in Case Study`, lock notice (`🔒 Linked to CS-101`), and **`⧉ Duplicate as Standalone`**.
    * **When a Standalone row is selected:** `Edit Question`, attachment preview.
* **Search & Filter Behavior:**
  * Searching by keyword, tag, or Question ID searches **both** the Case Study title/Side View **and** all child stems/choices. If a child matches, the parent Case Study row auto-expands and highlights the matching child.

---

## 3. Adding Questions & Allowed Question Types

Faculty can populate a Case Study via **two paths** from the Case Question Strip (`[Q1] [Q2] [Q3] [+ New Question] [+ Add from Bank]`):

### Path A: Create New Child Question (`+ New Question`)
* Appends a new blank item at the end of the sequence (`Q4`) sharing the Case Study's Left Side View immediately.
* Faculty can pick **any** supported standalone type via the Question Type switcher.

### Path B: Add Existing Question from Question Bank (`+ Add from Bank`)
* Opens a searchable **Add Existing Question** picker modal showing eligible standalone questions from the Question Bank, including whether each question already carries an attachment/Side View and its historical attempt count.

### Allowed vs. Blocked Question Types & Limits
| Rule | Policy | UX Rationale |
| :--- | :--- | :--- |
| **Allowed Types** | All 8 core types (`MCQ`, `MSQ`, `True/False (Binary)`, `FIB`, `Essay`, `Short Answer`, `Hotspot`, `Match`) + Next-Gen types (`Matrix`, `Highlight`, `Drag & Drop`) | Mirrors real mixed-type NCLEX-NGN & NPTE case studies. |
| **Nested Case Studies** | **Blocked** | A Case Study cannot be added inside another Case Study (prevents recursive containers and broken navigation). |
| **Already-Linked Child Questions** | **Blocked (Clone Required)** | A question already belonging to `CS-204` cannot be linked into `CS-101` directly—picker disables direct linking and offers **`⧉ Clone & Add`** instead. *(See Justification below.)* |
| **Standalone Bowtie Items** | **Soft Warning** | Bowtie already tests all 6 CJMM steps standalone; faculty are warned before embedding inside a multi-question case. |
| **Hotspot Guardrail** | **Allowed (38/62 Split)** | When viewing a Hotspot child item inside a Case Study, the Shared Left Side View automatically respects the **38% Left / 62% Right** precision guardrail. |
| **Item Count Limit** | **Soft guidance: 6 items · Hard cap: 10 items** | 6 items matches the official NCLEX-NGN unfolding case study; hard cap at 10 prevents exam fatigue and scroll bloat. |

### Why Already-Linked Child Questions Cannot Be Linked into Another Case Study (Justification)
Allowing a single child question (e.g., `Q-909` inside `CS-204`) to be live-linked into a second Case Study (`CS-101`) creates four severe clinical and operational failures:
1. **Silent Cross-Case Mutation Hazard:** If an instructor edits `Q-909`'s stem or answer choices to fit `CS-101`'s patient scenario, it silently mutates `CS-204`—potentially breaking another faculty member's live exam.
2. **Conflicting Shared Side View & Unfolding Dependencies:** A linked child question is authored against its parent Case Study's specific patient chart, timestamps, and tab-unlock timing (`Visible from: Q2`). Sharing one question across two different patient charts creates mismatched clinical cues and ambiguous attachment ownership.
3. **Corrupted Psychometric Validity (Accreditation Risk):** Item difficulty (`p-value`) and discrimination (`rpb`) depend on the surrounding case vignette and preceding items. Sharing one Question ID across two different Case Studies mixes two distinct clinical contexts into one metric bucket, invalidating CCNE / CAPTE item analysis.
4. **Regrade & Audit Blast Radius:** Correcting an answer key in `CS-101` would inadvertently cause key drift or unintended regrades in `CS-204`.

**Resolution:** Providing a 1-click **`⧉ Clone & Add`** action in the picker gives faculty instant reuse by creating an independent copy with its own Question ID (`Q-909-COPY`, `0 attempts`)—zero cross-case risk.

---

## 4. Edge Case: Adding a Question That Already Has an Attachment / Side View

When faculty import an existing standalone question (e.g., `Q-412`) that already has its own Side View attachment (PDF, Image, or Rich Text Note):

### Default Auto-Add Behavior
1. **Automatic Promotion to Shared Side View:** The incoming question's attachment(s) are **automatically added as new tab(s)** in the Case Study's **Shared Left Side View**.
2. **Smart Default Unlock Point (`Visible from: Q<N> [NEW]`):** Auto-added tabs default to unlocking at the **imported question's position** (e.g., if `Q-412` becomes `Q4`, its `Renal_Labs.pdf` defaults to `Visible from: Q4 [NEW]`) so earlier questions (`Q1–Q3`) are not spoiled by later-stage clinical data.
3. **Clear Notification + 1-Click Override:** A toast informs the author: *"Auto-added 'Renal_Labs.pdf' from Q-412 into Shared Side View (unlocks at Q4 [NEW])"* — faculty can change its unlock dropdown to `Q1 (All)` at any time.

### Attachment Merge Edge Cases
| Edge Case | System Behavior |
| :--- | :--- |
| **Duplicate Attachment** *(same filename/file hash already in Shared Side View)* | Automatically **deduplicates** (skips adding a second identical tab) and notifies: *"Skipped duplicate 'CHF_Patient_Chart.pdf' (already in Shared Side View)."* |
| **6-Tab Maximum Exceeded** *(Case Study already has 6/6 tabs)* | Opens a **Tab Limit Conflict Modal** with 3 explicit options: **(1) Move incoming image/table inline into Q4's stem**, **(2) Replace an existing tab**, or **(3) Import question without its attachment**. Never silently drops data. |
| **Question Has Inline Stem Image/Table** | Inline stem media stays inline inside that child question's stem (supports Side View + inline media simultaneously). |

---

## 5. Edge Case: Removing a Question from a Case Study

Clicking `Remove` on a child item (`Q2`) never performs an ambiguous silent delete. It opens a **Remove Child Question** dialog with two explicit actions:

### Option 1: Unlink to Standalone *(Default / Recommended)*
* Removes the question from the Case Study sequence and returns it to the Question Bank as an independent **Standalone Question**.
* **Shared Side View Dependency Safeguard:** Includes a pre-checked option: **`☑ Copy visible Case Study Side View tabs (Q1–Q2) into this standalone question`**. This guarantees the unlinked question never becomes an orphaned prompt (*"Based on the labs on the left…"*) with no labs attached!

### Option 2: Delete Permanently
* **If `0` historical student attempts:** Permanently deletes the child item.
* **If `≥ 1` historical student attempts:** **Blocked** to protect gradebook records and psychometric audit trails; faculty must choose **Unlink to Standalone** (or Archive) instead.

### Automatic Cleanup After Removal
* **Sequential Renumbering:** Remaining items shift cleanly (`Q3 → Q2`, `Q4 → Q3`).
* **Unfolding Tab Unlock Re-Indexing:** Any Side View tab set to `Visible from: Q3` automatically shifts to `Visible from: Q2` so progressive reveals stay synchronized with the exact question they were authored for!
* **Down to 1 Remaining Item:** If a 2-item Case Study drops to 1 remaining item, a calm inline banner offers **`Convert back to Standalone Question?`** (rather than auto-destroying the Case Study while the author may simply be replacing `Q2`).

---

## 6. Can a Linked Question Be Used Separately (Standalone)?

### Policy: **NO — Strict Exclusive Ownership While Linked**
A child question inside a Case Study **cannot** be cherry-picked into an assessment as a standalone item while it remains linked.

* **Why:**
  1. **Clinical Context Dependency:** Child stems rely on the Case Study's shared EHR/PDF tabs and unfolding timeline (`Q1 → Q2 → Q3`).
  2. **Answer Leakage / Security:** Using `Q3` standalone on the same exam (or practice quiz) as the parent Case Study leaks clinical cues.
  3. **Psychometric Validity:** Mixing standalone attempts and unfolding-case attempts under the same Question ID corrupts `p-value` and `rpb` accuracy.
* **1-Click Escape Hatch (`⧉ Duplicate as Standalone`):**
  * Available inside the **Question Bank Side Menu** (when selecting an expanded child row) and inside the Case Study Editor header.
  * Creates a brand-new independent standalone copy (`Q-NEW`, `0 attempts`) and automatically copies the Side View tabs visible at that child's step—so faculty can reuse the clinical concept standalone without mutating the Case Study or polluting its metrics.

---

## 7. What Happens to Item Metrics (Psychometrics)?

Metrics operate at **two coordinated levels**:

### Level 1: Case Study Aggregate Metrics (Inside Case Study Editor)
* *(Note: Question Bank metric columns will be covered in a separate Metrics PRD; inside the Case Study Editor, metrics are surfaced cleanly without cluttering the Bank table.)*
* **Case Attempts:** Number of students who completed the Case Study.
* **Avg Case Score:** Mean total points & percentage across all child items (e.g., `4.8 / 7.0 pts · 69%`).
* **Avg Total Case Time:** Combined time spent across all child items (`5m 42s`).
* **Flagged Child Rollup:** Proactive amber alert (`⚠ 1 flagged item: Q2 rpb 0.14`) that jumps straight to `Q2` and expands its Metrics card on click.

### Level 2: Per-Child Item Metrics (Inside Each `Q1…QN`)
* Each child displays its own **`p-value`**, **`rpb` (Point-Biserial)**, **`Avg Time`**, and **Distractor Distribution bars**—calculated strictly from attempts inside this Case Study.

### Metrics Edge Cases
| Action | Impact on Metrics |
| :--- | :--- |
| **Unlinking an administered child** | Historical Case Study attempts remain frozen under past exam snapshots; future standalone attempts start a clean standalone metric cohort (with a clear warning in the Unlink dialog). |
| **Duplicating as Standalone** | Starts fresh at `0 attempts` (never carries over Case Study metrics). |
| **Reordering child items (`Q2 ↔ Q3`)** | Allowed, with a non-blocking warning if attempts > 0 noting that changing unfolding sequence may affect longitudinal `p-value` comparisons. |
| **Adding a new child (`Q4`) to an administered Case Study** | `Q1–Q3` retain their historical metrics; `Q4` displays `New item (0 attempts)` until next administration. |

---

## 8. How Case Study Scoring & Navigation Are Set

### Bottom-Up Per-Child Scoring + Automatic Case Total
1. **Per-Child Type-Appropriate Rules:** Because Case Studies mix types (e.g., `Q1: MCQ [1 pt, All-or-Nothing]`, `Q2: MSQ [3 pts, NGN +/- Partial Credit]`, `Q3: Match [3 pts, 0/1 Polytomous]`), each child item keeps its own scoring rule and point value.
2. **Automatic Case Study Total:** Displayed live in the Case Study header and Question Bank (`Total: 7 pts across 3 items`).
3. **Optional Exam Weight Scaling (Assessment Context):** Faculty can keep the natural sum (`7 pts`) OR toggle **Custom Case Weight** (e.g., scale the whole Case Study to `10 pts`, scaling child points proportionally).

### Navigation & Randomization Rules (Assessment Context)
* **Forward-Only Navigation Lock (`🔒 Prevent Backtracking`):**
  * **Auto-enabled (`ON`)** whenever any Side View tab unlocks after `Q1` (prevents students from reading `STAT Labs [NEW]` on `Q2` and clicking Back to fix `Q1`, matching official NCLEX-NGN rules).
  * Faculty can toggle it off for formative practice quizzes.
* **Randomization:**
  * **Child order is NEVER shuffled** (chronological unfolding must remain `Q1 → Q2 → Q3`).
  * Answer choices *within* each child item (`A–D`) can still be randomized.
  * The Case Study *as a single atomic block* can be randomized relative to other standalone items in the assessment.
