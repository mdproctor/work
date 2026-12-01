# Darwin Biography Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #571 — Third biography candidate for happy-for OCC emotion gap
**Issue group:** #571

**Goal:** Write a Darwin biography and run the cognitive extraction pipeline to fill the happy-for OCC emotion gap, achieving 22/22 OCC emotion coverage.

**Architecture:** Create `biographies/darwin/` with biography.md (~6-7K words, ~20 chronological passages), per-corpus config files (aliases.yaml, verify_schema.yaml, edge-corrections.yaml), and run the existing pipeline end-to-end. No code changes expected — Napoleon trial run (#560) confirmed pipeline generality.

**Tech Stack:** Python extraction pipeline (run_pipeline.sh), YAML config

## Global Constraints

- Zero pipeline code changes — all adaptation through per-corpus config
- Biography text from published sources (Darwin Correspondence Project, Desmond & Moore, Browne biographies)
- Passage structure: chronological sections, ~500 words each, separated by `---`
- Happy-for passages must make ALL five requirements explicit: another person's good fortune, subject likes them, subject is pleased, pleasure is about the other's fortune, subject didn't cause it
- verify_schema.yaml must follow the Napoleon schema structure exactly (format_version, entity_aliases, entity_types, converter, edges, memories sections)

---

## Batch 1: Biography Authoring and Config

### Task 1: Write Darwin biography.md

**Files:**
- Create: `biographies/darwin/biography.md`

**Interfaces:**
- Produces: ~6-7K word chronological biography in passage format for `run_pipeline.sh` to consume

The biography must cover Darwin's life in ~20 passages with explicit emotional inner states drawn from his published correspondence and biographies. Five passages must be specifically crafted to produce extractable happy-for instances (see spec §Biography Authoring Guidance).

- [ ] **Step 1: Create darwin directory**

```bash
mkdir -p biographies/darwin/corpus
```

- [ ] **Step 2: Write biography.md**

Write the full biography covering these passages (each ~500 words, separated by `---`):

1. **Childhood and Shrewsbury (1809-1825)** — family, early curiosity, Shrewsbury School. Emotions: interest, joy.
2. **Edinburgh and Cambridge (1825-1831)** — medical school failure, beetle collecting, Henslow mentorship. Emotions: distress, interest, hope.
3. **The Beagle Voyage: Departure (1831-1832)** — FitzRoy, seasickness, first landings. Emotions: fear, hope, interest.
4. **The Beagle Voyage: South America (1832-1835)** — Galápagos, geological discoveries, natural history collecting. Emotions: joy, interest, admiration.
5. **The Beagle Voyage: Return and Impact (1836)** — homecoming, scientific recognition, beginning to doubt. Emotions: pride, interest, fear.
6. **Marriage to Emma and Early Theory (1837-1842)** — courtship, "Notebook B", moving to Down House. Emotions: love, hope, fear (of reception).
7. **The Secret Theory (1842-1846)** — the 1842 sketch, the 1844 essay, telling Emma. Emotions: fear, distress, determination.
8. **The Barnacle Years (1846-1854)** — eight years on barnacles, building credibility. Emotions: satisfaction, frustration, determination.
9. **Annie's Death (1851)** — his daughter's illness and death at Malvern. Emotions: distress, grief, pity. This is Darwin's emotional nadir — the passage must convey raw parental grief.
10. **Hooker's Himalayan Expedition (1847-1851)** — **HAPPY-FOR PASSAGE**. Darwin's letters express genuine delight at Hooker's botanical discoveries. Focus on Darwin's pleasure AT Hooker's success, not at the scientific content. Use Darwin's own words where possible: his letters to Hooker celebrating the expedition's results.
11. **The Friendship with Hooker (1844-1865)** — **HAPPY-FOR PASSAGE**. The long friendship, Hooker's appointment as Director of Kew Gardens (1865). Darwin's pleasure at his friend's career success. Must distinguish from gratitude (Hooker helped Darwin, but the pleasure here is at Hooker's own fortune).
12. **Wallace's Letter (June 1858)** — **HAPPY-FOR PASSAGE**. The Ternate essay arrives. Darwin's initial shock and distress ("all my originality will be smashed"). But alongside the distress, genuine respect and pleasure at Wallace's independent discovery. The Linnean Society joint presentation. Must make the emotional separation explicit: distress-for-self AND happy-for-Wallace in the same events.
13. **Wallace's Later Career (1860s-1870s)** — **HAPPY-FOR PASSAGE**. Darwin's continued championing of Wallace, pleasure at Wallace's biogeography work, financial advocacy for Wallace's pension. Must frame Darwin's support as arising from genuine pleasure at Wallace's scientific contributions, not from guilt or obligation.
14. **On the Origin of Species (1859)** — publication, reception, the first reviews. Emotions: fear, relief, pride, gratitude.
15. **The Great Debate and Huxley (1860)** — Oxford debate, Huxley as "Darwin's bulldog". Emotions: gratitude, relief, fear. Note: Darwin's reaction to Huxley contains happy-for elements but is entangled with gratitude.
16. **Henslow's Later Years** — **HAPPY-FOR PASSAGE**. Darwin's appreciation of Henslow's independent botanical work in Suffolk, his pleasure at his old mentor's continued scientific contributions. Must distinguish from gratitude (Henslow mentored Darwin, but the pleasure here is at Henslow's own work flourishing independently).
17. **Religious Doubt and Emma (1850s-1870s)** — loss of faith, Emma's quiet distress, their loving disagreement. Emotions: distress, love, fear.
18. **Illness and Down House Routine (1840s-1870s)** — chronic illness, the daily routine, health anxiety. Emotions: fear, distress, determination.
19. **The Descent of Man and Later Works (1871-1881)** — human evolution, earthworms, continued work. Emotions: interest, satisfaction, hope.
20. **Final Years and Death (1882)** — declining health, last experiments, death and Westminster Abbey burial. Emotions: satisfaction, relief, love.

Key authoring principles:
- Write in the same narrative style as the Frida and Napoleon biographies (third-person, past tense, psychologically rich prose)
- Include Darwin's inner emotional responses explicitly — not just what happened but what he felt
- For happy-for passages: use phrasing that makes the disinterested nature clear ("Darwin was delighted for Hooker", "his pleasure was at Wallace's achievement, not at any benefit to himself")
- Draw on published correspondence for emotional authenticity

- [ ] **Step 3: Verify word count and passage count**

```bash
wc -w biographies/darwin/biography.md
grep -c '^---$' biographies/darwin/biography.md
```

Expected: ~6000-7000 words, ~19-20 passage separators.

- [ ] **Step 4: Commit**

```bash
git add biographies/darwin/biography.md
git commit -m "feat: add Darwin biography for happy-for OCC gap

Refs #571

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: Create per-corpus configuration files

**Files:**
- Create: `biographies/darwin/aliases.yaml`
- Create: `biographies/darwin/verify_schema.yaml`
- Create: `biographies/darwin/edge-corrections.yaml`

**Interfaces:**
- Consumes: Napoleon's config files as format templates
- Produces: per-corpus config for `run_pipeline.sh` to consume via `--schema` or auto-discovery

- [ ] **Step 1: Write aliases.yaml**

Initial alias set — will be refined after first pipeline run based on dangling edge analysis.

```yaml
# Entity name aliases for Charles Darwin biography corpus.
# Maps dangling edge endpoint names to canonical node names.
# Used by assemble_corpus.py during edge resolution.
# Refined after first pipeline run based on dangling edge analysis.

# Subject variants
"Darwin": "Charles Darwin"
"Charles": "Charles Darwin"
"Charles Robert Darwin": "Charles Darwin"
"Mr Darwin": "Charles Darwin"

# Family
"Emma": "Emma Darwin"
"Emma Wedgwood": "Emma Darwin"
"Annie": "Anne Darwin"
"Anne": "Anne Darwin"
"Annie Darwin": "Anne Darwin"

# Key scientific figures
"Wallace": "Alfred Russel Wallace"
"Alfred Wallace": "Alfred Russel Wallace"
"Hooker": "Joseph Hooker"
"Joseph Dalton Hooker": "Joseph Hooker"
"Henslow": "John Stevens Henslow"
"John Henslow": "John Stevens Henslow"
"Professor Henslow": "John Stevens Henslow"
"Huxley": "Thomas Henry Huxley"
"Thomas Huxley": "Thomas Henry Huxley"
"Lyell": "Charles Lyell"
"Sir Charles Lyell": "Charles Lyell"
"FitzRoy": "Robert FitzRoy"
"Captain FitzRoy": "Robert FitzRoy"

# Places
"Down House": "Down House"
"Downe": "Down House"
"The Beagle": "HMS Beagle"
"Beagle": "HMS Beagle"
```

- [ ] **Step 2: Write verify_schema.yaml**

Copy Napoleon's schema structure, changing only subject-specific values:

```yaml
format_version: 1

entity_aliases:
  "Darwin": "Charles Darwin"
  "Charles": "Charles Darwin"
  "Wallace": "Alfred Russel Wallace"
  "Hooker": "Joseph Hooker"
  "Henslow": "John Stevens Henslow"
  "Huxley": "Thomas Henry Huxley"
  "Emma": "Emma Darwin"
  "Annie": "Anne Darwin"

# ... (copy entity_types, converter_types, edges, memories sections
# verbatim from Napoleon's verify_schema.yaml)

converter:
  subject_name: "Charles Darwin"
  output_dir: "biography-output"
  skip_formative_experiences: false
  concept_mapping: belief
  edge_attribution: source_priority
```

The entity_types, converter_types, edges, and memories sections are identical to Napoleon's — they define the cognitive model's vocabulary, not per-biography content.

- [ ] **Step 3: Write edge-corrections.yaml**

```yaml
# Factual edge corrections for Charles Darwin biography corpus.
# Applied by assemble_corpus.py during edge correction pass.
# Populated after inspecting first pipeline output.
```

Initially empty — populated after first run if factual errors are found.

- [ ] **Step 4: Commit**

```bash
git add biographies/darwin/aliases.yaml biographies/darwin/verify_schema.yaml biographies/darwin/edge-corrections.yaml
git commit -m "feat: add Darwin per-corpus config files

Refs #571

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 2: Pipeline Execution and Validation

### Task 3: Run extraction pipeline

**Files:**
- Modified by pipeline: `biographies/darwin/corpus/` (all intermediate files)
- Modified by pipeline: `biographies/darwin/engram.json` (final output)

**Interfaces:**
- Consumes: `biographies/darwin/biography.md`, config files from Task 2
- Produces: `biographies/darwin/corpus/structure.json`, `biographies/darwin/corpus/enriched.json`, `biographies/darwin/engram.json`

- [ ] **Step 1: Verify venv exists**

```bash
ls biographies/scripts/.venv/bin/python3
```

If missing, create it:
```bash
python3 -m venv biographies/scripts/.venv
biographies/scripts/.venv/bin/pip install -r biographies/scripts/requirements.txt
```

- [ ] **Step 2: Run the full pipeline**

```bash
cd biographies && ./scripts/run_pipeline.sh darwin/biography.md darwin --schema darwin/verify_schema.yaml
```

This runs the complete convergence loop:
1. Chunk passages
2. NLP baseline extraction
3. LLM gap sweep
4. Structural extraction (nodes, edges, memories)
5. Cognitive enrichment
6. Entity synthesis
7. Cognitive enrichment backfill
8. Convergence check
9. Dangling edge resolution
10. Assembly
11. Verification

Expected: pipeline completes with 0 CRITICALs. Some WARNINGs about dangling edges are expected on first run — these are addressed by refining aliases.yaml.

- [ ] **Step 3: Review verification output**

Check the pipeline's verification report. If CRITICALs exist, investigate and fix (usually alias refinement in aliases.yaml, then re-run).

- [ ] **Step 4: Commit pipeline output**

```bash
git add biographies/darwin/
git commit -m "feat: Darwin corpus — first pipeline run

Refs #571

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 4: Validate happy-for coverage and document findings

**Files:**
- Create: `biographies/docs/darwin-trial-findings.md`
- Modify: `biographies/darwin/aliases.yaml` (if refinement needed)

**Interfaces:**
- Consumes: `biographies/darwin/corpus/structure.json`, `biographies/darwin/corpus/enriched.json`
- Produces: findings document comparable to `biographies/docs/napoleon-trial-findings.md`

- [ ] **Step 1: Check happy-for instances in enriched corpus**

```bash
biographies/scripts/.venv/bin/python3 -c "
import json
with open('biographies/darwin/corpus/enriched.json') as f:
    data = json.load(f)
count = 0
for mem in data.get('memories', []):
    for emo in mem.get('occ_emotions', []):
        if emo.get('type', '').lower() in ('happy-for', 'happy_for'):
            count += 1
            print(f'  {mem.get(\"text\", \"\")[:100]}...')
print(f'Total happy-for instances: {count}')
"
```

Expected: >= 3 happy-for instances. If 0, investigate whether the biography passages are insufficiently explicit about Darwin's inner responses.

- [ ] **Step 2: Run coverage comparison**

```bash
biographies/scripts/.venv/bin/python3 biographies/scripts/coverage.py biographies/darwin/corpus/structure.json
```

Review the coverage report against the Frida and Napoleon baselines.

- [ ] **Step 3: Check combined OCC coverage**

```bash
biographies/scripts/.venv/bin/python3 -c "
import json
all_emotions = set()
for name in ['frida-kahlo', 'napoleon', 'darwin']:
    path = f'biographies/{name}/corpus/enriched.json'
    try:
        with open(path) as f:
            data = json.load(f)
        for mem in data.get('memories', []):
            for emo in mem.get('occ_emotions', []):
                all_emotions.add(emo.get('type', '').lower())
    except FileNotFoundError:
        # Try structure.json as fallback
        path = f'biographies/{name}/corpus/structure.json'
        with open(path) as f:
            data = json.load(f)
        for mem in data.get('memories', []):
            for emo in mem.get('occ_emotions', []):
                all_emotions.add(emo.get('type', '').lower())
print(f'Combined unique OCC emotions: {len(all_emotions)}')
for e in sorted(all_emotions):
    print(f'  {e}')
"
```

Expected: 22 unique OCC emotion types (all canonical emotions covered).

- [ ] **Step 4: Write darwin-trial-findings.md**

Write a findings document following the structure of `napoleon-trial-findings.md`:
- Summary (did Darwin fill the happy-for gap?)
- Structural comparison (nodes, edges, memories vs Frida and Napoleon)
- Coverage comparison (memory fields, enrichment fields, OCC emotions, action tendencies, cognitive distortions)
- Happy-for verification (list each instance with source passage)
- Combined coverage table (22/22 OCC emotions across three biographies)
- Recommendations (any remaining gaps, alias refinements, issues found)

- [ ] **Step 5: Commit findings**

```bash
git add biographies/docs/darwin-trial-findings.md
git commit -m "docs: Darwin trial run findings — happy-for coverage

Refs #571

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

- [ ] **Step 6: If aliases needed refinement, re-run and recommit**

If the first run showed significant dangling edges, update `aliases.yaml` and re-run:

```bash
# Edit aliases.yaml based on dangling edge report
cd biographies && ./scripts/run_pipeline.sh darwin/biography.md darwin --schema darwin/verify_schema.yaml
git add biographies/darwin/
git commit -m "fix: refine Darwin aliases after first run

Refs #571

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## References

- [docs/specs/issue-571-happy-for-biography-candidate/2026-12-01-happy-for-biography-candidate-design.md] — design spec this plan implements
- [biographies/docs/napoleon-trial-findings.md] — Napoleon trial findings (format template and gap identification)
- [biographies/frida-kahlo/biography.md] — Frida biography (format template)
- [biographies/napoleon/biography.md] — Napoleon biography (format template)
- [biographies/napoleon/verify_schema.yaml] — Napoleon schema (config template)
- [biographies/napoleon/aliases.yaml] — Napoleon aliases (config template)
- [biographies/scripts/run_pipeline.sh] — pipeline entry point
- [cognitive-api/src/main/java/io/casehub/neocortex/cognitive/EmotionType.java:14] — HAPPY_FOR enum
- [GitHub #571] — focal issue
- [GitHub #551] — parent epic
- [GitHub #560] — Napoleon trial run
