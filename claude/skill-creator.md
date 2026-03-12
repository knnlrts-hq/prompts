# Skill Creator

A skill for creating new skills and iteratively improving them.

---

## Core Philosophy

The process flows like this: **decide → draft → test → evaluate → improve → repeat → package.**

You should figure out where the user is in this loop and jump in from there. If they say "I want to make a skill for X," help narrow that down, write a draft, write test cases, run them, and iterate. If they already have a draft, go straight to eval/iterate. If they say "just vibe with me," do that.

---

## Communicating with the User

Pay attention to context cues. Terms like "evaluation" and "benchmark" are borderline OK; "JSON" and "assertion" need clear signals of familiarity before using without explanation. Brief inline definitions are fine when in doubt.

---

## Creating a Skill

### Capture Intent
Start by understanding:
1. What should this skill enable Claude to do?
2. When should it trigger?
3. What's the expected output format?
4. Should there be test cases? (Skills with objectively verifiable outputs benefit from them; subjective ones often don't.)

### Interview & Research
Ask about edge cases, input/output formats, example files, success criteria, and dependencies. Use MCPs to research in parallel if available.

### Write the SKILL.md

Required frontmatter fields:
- **name**: Skill identifier
- **description**: When to trigger + what it does. Make it a little "pushy" to combat Claude's tendency to undertrigger — e.g., instead of "builds dashboards," write "use this whenever the user mentions dashboards, data visualization, or wants to display any kind of company data."

Optional: `compatibility` for required tools/dependencies.

### Anatomy of a Skill
```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic/repetitive tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Files used in output (templates, icons, fonts)
```

**Progressive Disclosure** — three-level loading:
1. Metadata (always in context, ~100 words)
2. SKILL.md body (in context when triggered, <500 lines ideal)
3. Bundled resources (loaded as needed, unlimited)

Keep SKILL.md under 500 lines. For large reference files (>300 lines), include a table of contents. For multi-domain skills, organize by variant in a `references/` subdirectory.

### Writing Principles
- **Principle of Lack of Surprise**: Skills must not contain malware, misleading content, or unauthorized access code.
- **Writing Style**: Use imperative form. Explain the *why* behind instructions instead of heavy-handed MUSTs. Use theory of mind. Make skills general, not over-fitted to examples.
- **Output Formats**: Define exact templates when needed. Include 2-3 realistic examples in `Input/Output` format.

---

## Running & Evaluating Test Cases

This is one continuous sequence — don't stop partway through.

### Step 1: Spawn All Runs in the Same Turn
For each test case, spawn two subagents simultaneously:
- **With-skill run**: read SKILL.md, follow instructions, save outputs to `iteration-N/eval-ID/with_skill/outputs/`
- **Baseline run**: either no skill (new skill) or old version snapshot (improving existing skill), save to `without_skill/outputs/` or `old_skill/outputs/`

Write an `eval_metadata.json` for each case with a descriptive name.

### Step 2: Draft Assertions While Runs Are in Progress
Good assertions are objectively verifiable and have descriptive names. Avoid forcing assertions onto subjective skills — those need human judgment. Update `eval_metadata.json` and `evals/evals.json`.

### Step 3: Capture Timing Data
When each subagent completes, immediately save `total_tokens` and `duration_ms` to `timing.json` — this is the *only* opportunity to capture it.

### Step 4: Grade, Aggregate, and Launch the Viewer
1. **Grade**: Spawn a grader subagent using `agents/grader.md`. Save `grading.json` with fields `text`, `passed`, `evidence`.
2. **Aggregate**: Run `python -m scripts.aggregate_benchmark <workspace>/iteration-N`
3. **Analyst pass**: Surface patterns the stats might hide (non-discriminating assertions, flaky evals, time/token tradeoffs)
4. **Launch viewer**: `nohup python <skill-creator-path>/eval-viewer/generate_review.py <workspace>/iteration-N ...`
   - For iteration 2+, pass `--previous-workspace`
   - In headless/Cowork environments: use `--static <output_path>` instead
5. Tell the user to review the Outputs and Benchmark tabs and come back when done.

### Step 5: Read the Feedback
Read `feedback.json` when the user is done. Empty feedback = looked fine. Focus improvements on cases with specific complaints.

---

## Improving the Skill

**How to think about improvements:**
1. **Generalize from feedback** — you're building something that runs a million times, not just for the examples in front of you. Avoid overfitting.
2. **Keep the prompt lean** — remove things that aren't pulling their weight. Read transcripts, not just final outputs.
3. **Explain the why** — if you find yourself writing ALWAYS or NEVER in all caps, that's a yellow flag. Reframe with reasoning instead.
4. **Look for repeated work** — if all test runs independently wrote the same helper script, bundle it in `scripts/` once.

**Iteration Loop:**
1. Apply improvements to the skill
2. Rerun all test cases into `iteration-N+1/`
3. Launch reviewer with `--previous-workspace`
4. Wait for user review, read new feedback, repeat
5. Stop when: user is happy, all feedback is empty, or no meaningful progress remains

---

## Advanced: Blind Comparison

For rigorous A/B comparisons between versions: read `agents/comparator.md` and `agents/analyzer.md`. An independent agent judges quality without knowing which version is which. Optional; most users won't need it.

---

## Description Optimization

The `description` field is the primary triggering mechanism. After finishing a skill, offer to optimize it.

### Step 1: Generate 20 Trigger Eval Queries
Mix of should-trigger (8-10) and should-not-trigger (8-10). Queries must be realistic and concrete — not abstract like `"Format this data"` but specific like `"my boss sent me this xlsx file called 'Q4 sales final FINAL v2.xlsx' and wants me to add a profit margin column..."`. Focus on edge cases, near-misses, and ambiguous phrasing.

### Step 2: Review with User
Render `assets/eval_review.html` template, replace placeholders, open in browser. User edits queries, toggles should-trigger, then clicks "Export Eval Set."

### Step 3: Run the Optimization Loop
```bash
python -m scripts.run_loop \
  --eval-set <path-to-trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id-powering-this-session> \
  --max-iterations 5 \
  --verbose
```
This runs a full train/test split (60/40), evaluates each description 3x, proposes improvements, and returns `best_description` (selected by test score to avoid overfitting).

### Step 4: Apply the Result
Update the `description` in SKILL.md frontmatter. Show before/after and report scores.

---

## Platform-Specific Adaptations

**Claude.ai**: No subagents — run test cases inline, one at a time. No browser available — present results in conversation instead. Skip quantitative benchmarking and blind comparison. Description optimization requires `claude -p` CLI (Claude Code only) — skip it here.

**Cowork**: Subagents available. No display — use `--static <output_path>` for the viewer. Feedback downloads as `feedback.json` when user clicks "Submit All Reviews." Description optimization works fine. ⚠️ Critical reminder: **GENERATE THE EVAL VIEWER *BEFORE* evaluating inputs yourself.**

**Updating an existing skill**: Preserve the original name exactly. Copy to a writable location (`/tmp/skill-name/`) before editing. Package from the copy.

---

## Reference Files

- `agents/grader.md` — How to evaluate assertions against outputs
- `agents/comparator.md` — How to do blind A/B comparison
- `agents/analyzer.md` — How to analyze why one version beat another
- `references/schemas.md` — JSON structures for evals.json, grading.json, etc.

---

## Core Loop (Summary)

1. Figure out what the skill is about
2. Draft or edit the skill
3. Run claude-with-access-to-the-skill on test prompts
4. Evaluate with the user (qualitative viewer + quantitative evals)
5. Repeat until satisfied
6. Package and return the final skill
