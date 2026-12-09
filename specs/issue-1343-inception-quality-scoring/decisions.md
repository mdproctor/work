## D1: Language and store access

**Choice:** Java, operating on live store instances (MindMapStore, CaseMemoryStore, CapsEngine)
**Alternatives:**
- Python against connectome JSON — simpler, no JVM, but throwaway given Java migration direction
- Both Java + Python — redundant, maintenance burden
**Rationale:** Aligns with the broader direction of moving the pipeline to 100% Java. Same access pattern as the AAJ review dimensions.
**Trade-offs:** Can't run without a JVM (Python could parse JSON standalone). Acceptable since the inception pipeline is already Java.
**Sources:** casehubio/neocortex#1343, project CLAUDE.md (pipeline Java migration note)
**Exploration:** quick
**Status:** captured

## D2: Dimension model

**Choice:** 15 dimensions from the Python `dimensional_richness.py`, adapted to query stores instead of engram JSON
**Alternatives:**
- 8 AAJ review dimensions (graph-structure, entity-richness, etc.) — coarser, designed for LLM structural reasoning, not population completeness
- Hybrid 8+15 — adds complexity without clear benefit at this stage
**Rationale:** The 15-dimension model gives finer-grained visibility into which specific cognitive fields are populated. Identifies thin areas for extraction improvement — the primary purpose. AAJ dimensions can be added later as bonus dimensions.
**Trade-offs:** More scorer implementations to write (15 vs 8). Each is small — the Python scorers average ~25 lines.
**Sources:** biographies/scripts/dimensional_richness.py, docs/specs/issue-1342-aaj-quality-review/2026-12-09-inception-quality-review-design.md
**Exploration:** quick
**Status:** captured

## D3: Module placement

**Choice:** `cognition/world/scoring/` — alongside InceptionPipeline and InceptionReviewPipeline
**Alternatives:**
- `cognitive-index/` — cross-store queries live here, but no CapsEngine dependency and no inception knowledge
- `memory-seeding/` — wrong responsibility, scorer reads not imports
**Rationale:** Keeps the inception lifecycle together: incept → score → review. Same dependencies as InceptionPipeline.
**Trade-offs:** Adds to the already-large `cognition` module. Acceptable since it's a small, focused package.
**Sources:** cognition/src/main/java/io/casehub/neocortex/cognition/world/InceptionPipeline.java
**Exploration:** quick
**Status:** captured

## D4: Scorer / comparison separation

**Choice:** Scorer is store-agnostic (takes StoreContext, returns report). Cross-subject comparison is a separate orchestrator that loops: incept into fresh stores, score, collect matrix.
**Alternatives:**
- Scorer handles inception internally — simpler API for comparison but couples scorer to inception pipeline
**Rationale:** Clean separation of concerns. Scorer scores, comparison orchestrates. Comparison can be a test or a utility class.
**Trade-offs:** Caller must manage store lifecycle. Straightforward with in-memory stores.
**Sources:** cognition/src/main/java/io/casehub/neocortex/cognition/world/review/StoreContext.java
**Exploration:** quick
**Status:** captured

## D5: Grading scale

**Choice:** Four-tier RICH / ADEQUATE / THIN / NONE — shared vocabulary across Java and Python scorers
**Alternatives:**
- Three-tier RICH/ADEQUATE/THIN (current Python) — doesn't distinguish sparse from missing
- Four-tier STRONG/ADEQUATE/WEAK/CRITICAL (AAJ review) — wrong semantics for population completeness
**Rationale:** NONE captures "zero data" as distinct from "sparse data" — tells you whether to improve extraction or add it from scratch. Parity between Java and Python scorers prevents vocabulary drift.
**Trade-offs:** Requires updating the Python scorer to add NONE. Small change.
**Sources:** biographies/scripts/dimensional_richness.py (current three-tier)
**Exploration:** quick
**Status:** captured
