# Decisions — Import Quality Gate (#1352)

## D1: Architecture — three-layer quality checking

**Choice:** Three layers accumulating into a single ImportQualityReport: (B) inline checks during import phases, (A) post-import whole-graph cross-reference gate, (G) gestation-time findings from consolidation phases.
**Alternatives:**
- Post-import only — misses issues detectable at insertion time (dangling edges, name collisions)
- Pre-import JSON analysis — can't leverage graph structure, duplicates store logic
**Rationale:** Import is the first time the full graph exists. Some issues are visible per-insertion (layer B), others only when the whole graph is assembled (layer A), others only after derived content is created (layer G). All three are needed.
**Trade-offs:** More complexity in the import pipeline — each phase now has validation responsibility alongside insertion.
**Sources:** EngramImporter phases (memory-seeding), MergeDetectionPhase, EdgeInferencePhase, ExperienceConsolidationPhase (mindmap-intelligence)
**Exploration:** quick
**Status:** captured

## D2: Auto-fix above thresholds, report below

**Choice:** The import gate acts, not just observes. Auto-merge nodes ≥ 0.9 combined score, auto-resolve dangling edges with unique name match, auto-deduplicate memories with >0.95 text similarity. Everything below threshold is reported for review.
**Alternatives:**
- Report-only — safe but requires manual pass before gestation adds value
- Fix-everything — risky, false positives could corrupt the graph
**Rationale:** The extraction pipeline already makes judgment calls. The import gate should too, at the same confidence level. High-confidence actions are safe; borderline cases need human review.
**Trade-offs:** Auto-fixes could be wrong — but they're logged in the report with full provenance, so they're auditable and reversible.
**Sources:** MergeDetectionPhase thresholds (0.9 auto-merge, 0.7 flag), thin evidence guard
**Exploration:** quick
**Status:** captured

## D3: Block on critical, proceed on warnings

**Choice:** CRITICAL findings (massive dangling edges, corrupt structure) block gestation. Warnings (merge candidates, property gaps, connectivity gaps) proceed — gestation might resolve some.
**Alternatives:**
- Always proceed — risks gestating garbage
- Always block — overly conservative, most warnings are non-fatal
**Rationale:** Matches existing verification-report severity pattern. CRITICAL means the graph is too broken to process meaningfully. Warnings mean the graph is imperfect but processable.
**Trade-offs:** Threshold for CRITICAL vs WARNING needs calibration — Darwin is the calibration subject.
**Sources:** Darwin verification-report.json (CRITICAL/WARNING/INFO pattern)
**Exploration:** quick
**Status:** captured

## D4: Code location — memory-seeding

**Choice:** All quality gate code lives in memory-seeding alongside EngramImporter.
**Alternatives:**
- Separate module — cleaner separation but adds a module for a tightly coupled concern
- In mindmap-intelligence — where merge/edge detection already lives, but import is a seeding concern
**Rationale:** The quality gate is part of the import pipeline. It reads from and writes to the same stores the importer uses. Tight coupling is correct here.
**Trade-offs:** Reuses algorithms from mindmap-intelligence (MergeDetectionPhase, EdgeInferencePhase) — needs dependency or extraction of utility methods.
**Sources:** EngramImporter (memory-seeding), consolidation phases (mindmap-intelligence)
**Exploration:** quick
**Status:** captured
