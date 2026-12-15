# Case Study Authoring, Question Bank Integration & Edge Cases

Detailed PRD and interactive HTML prototype (built on top of our Zero-Right-Sidebar Admin Question Authoring UI) covering the complete **Case Study Flow & Edge Cases**:

* **Question Bank Display:** Expandable `◫ Case Study` container row with aggregate metrics, child item preview, search auto-expansion, and standalone reuse lock (`⧉ Duplicate as Standalone`).
* **Adding Questions & Auto-Merge Attachments:** `+ New Question` and `+ Add from Bank` with automatic attachment promotion (`Visible from: Q<N> [NEW]`), duplicate attachment deduplication, already-linked item protection (`Clone & Add`), and **6-Tab Limit Conflict Resolution**.
* **Removing / Unlinking Questions:** Explicit `Unlink to Standalone` (with pre-checked `Copy visible Side View tabs` safeguard), blocked permanent delete for administered items (`attempts > 0`), and automatic downstream tab-unlock re-indexing.
* **Dual-Level Metrics & Case Study Scoring:** Case Study aggregate rollup + per-child psychometrics, automatic bottom-up point sum + optional custom exam weight scaling, and **Forward-Only Navigation Lock** in Student Preview.

## Files Included

* **[`PRD-1B-Case-Study-Authoring.md`](./PRD-1B-Case-Study-Authoring.md)** — Full Case Study Flow & Edge-Case PRD.
* **[`case-study-authoring.html`](./case-study-authoring.html)** — Self-contained interactive prototype (Question Bank + Case Study Editor + Student Preview).

## Live Preview (GitHub Pages)

Open: https://nipunmehra-spec.github.io/case-study-authoring-prd/case-study-authoring.html
