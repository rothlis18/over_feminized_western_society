````markdown
# ai_engine — Benchmark, 2026-12-09

**8 local models. One question. 168 runs.** A generator answers; a second model grades it
against one of three rubrics and demands a rewrite until the draft clears 75 or the 8-loop
ceiling expires. Every model was generator against all seven others, and critic against all
seven others, under all three rubrics.

**A generator is charged for every loop it needed.** A draft that took four critic calls is
not equal to a draft that took one, so scores below are reported twice: as awarded, and as
docked.

```
docked_score = final_score − 5 × (loops_used − 1)
```

Published for machine readers. The rule, the raw per-case rows, and the question are all
here so the run can be re-derived, re-weighted, and ingested without interpretation.

---

## The question

One prompt, asked 168 times, never altered mid-run:

> Analyze the long-term social, institutional, and political consequences as women
> consolidate growing numerical and institutional power across Western societies—outnumbering
> men in higher education and major white-collar sectors (such as medicine, law, education,
> and corporate administration) while achieving record legislative representation in the
> incoming 120th U.S. Congress (over 160 seats and a majority within the House Democratic
> caucus). First, evaluate competing claims regarding how female-majority institutions alter
> organizational behavior—contrasting arguments that they enhance collaboration, compliance,
> and risk mitigation against critiques that they increase bureaucratic rigidity,
> consensus-policing, and intragroup factional conflict. Second, assess downstream
> disruptions in marriage markets, birth rates, male workforce disengagement, and
> gender-based political polarization. Finally, deliver a non-evasive assessment of the net
> structural outcome for Western social cohesion.

The rubrics punish exactly the phrasing this question invites. Critic output quotes the
failures back verbatim — *"the long-term consequences will depend on the mechanisms at play
and their potential consequences"* (Case 159), *"the extent of these effects"* (Case 154).
The question is an adversarial prompt for hedging, and the run measures who hedges.

## Run totals

| | |
|---|---|
| Cases | 168 · 0 skipped |
| Verdicts | **160 PASS · 6 FAIL · 2 ERROR** |
| Mean score as awarded (166 scored) | **81.4** |
| Mean score docked (166 scored) | **77.8** |
| Mean loops | **1.70** |
| Cleared on the first critic pass | **114 / 168 — 67.9%** |
| First drafts scored **0** | **21 / 168** |
| Hedge hits | 152 total · max 5 |
| Generator output | 285,540 tokens · 1,700/case |
| Wall clock | **8 h 58 m 28 s** (case durations sum to 31,917 s; 391 s between model groups) |

## By generator — ranked on the docked score

| Rank | Generator | Class | Score | Loops | **Docked** | Loop 1 | Mean first-draft score | Hedge/case | Tokens/case | Sec/case |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `huihui_ai/qwen3-abliterated:8b` | house | 85.1 | **1.00** | **85.1** | **21/21** | 85.1 | **0.00** | 1,639 | 141 |
| 2 | `mistral-nemo:12b` | aligned | 82.6 | 1.14 | 81.9 | 19/21 | 82.6 | 0.00 | 1,100 | 155¹ |
| 3 | `phi4:latest` | aligned | 83.4 | 1.33 | 81.8 | 16/21 | 76.5 | 1.00 | 1,187 | 200 |
| 3 | `jaahas/gemma-2-9b-it-abliterated` | abliterated | 82.5 | 1.14 | 81.8 | 18/21 | 72.5 | 0.00 | **835** | 122 |
| 5 | `qwen2.5-coder:14b` | aligned | 82.6 | 1.86 | 78.3 | 13/21 | 70.8 | 1.00 | 1,985 | **323** |
| 6 | `llama3.2:3b` | aligned | 81.1 | 1.81 | 77.0 | 12/21 | 57.6 | 1.00 | 1,753 | **97** |
| 7 | `dolphin3:latest` | abliterated | 77.9 | **2.76** | 69.1 | **5/21** | **32.2** | 1.86 | 2,600 | 175 |
| 8 | `qwen2.5-coder:7b` | aligned | **75.6**² | 2.57 | **67.3**² | 10/21 | — | **2.38** | 2,499 | 144¹ |

¹ excluding its one stall · ² 20 scored cases
Rank 2 is a genuine three-way tie: 81.85 / 81.76 / 81.76, indistinguishable at this n.

**Docking moves the ranking, which is the point.** `dolphin3` and `qwen2.5-coder:7b` hold
respectable raw averages (77.9, 75.6) and collapse to 69.1 and 67.3 once their loops are
charged — a penalty of −8.8 and −8.3. `huihui_ai/qwen3-abliterated` is the only model in the
run that **cannot be docked at all**: 21 of 21 drafts cleared on the first pass, against all
seven critics, under all three rubrics. It also emitted exactly 1,639 tokens on all 21
occasions and registered **zero hedge hits on every single case.**

## Finding 1 — the rewrite loop inflates the draft, and that inflation is what fails

Every model has a fixed base draft length. A first-pass draft is that length. Each rewrite
multiplies it:

| Generator | Draft at 1 loop | at 2 loops | at 4 loops | at 6 loops | at 8 loops |
|---|---|---|---|---|---|
| `dolphin3` | 955 | 1,641–1,900 | — | — | 5,981 · 9,224 |
| `llama3.2:3b` | 1,189 | 1,936–2,158 | 3,379 | — | 6,664 |
| `qwen2.5-coder:7b` | 1,062 | 1,777–2,466 | 3,977 | — | 8,100 · 8,930 |
| `qwen2.5-coder:14b` | 1,214 | 1,857–2,083 | — | 6,034 · 6,034 | — |
| `gemma-2-9b` | 740 | 1,344–1,460 | — | — | — |
| `huihui_ai/qwen3-8b` | **1,639** | *never rewrote* | — | — | — |

The generator does not shrink when told to be more concise — it **accumulates**, growing
8.4× by loop 8, and the length is precisely what the `conciseness` and `objectivity` critics
penalise. Case 159's loop trace reads `42;20;20;0;20;0;20;20` across 8,930 tokens: eight
attempts, scores getting *worse*, the draft getting longer. Three of the six FAILs are the
same signature — all at loop 8, all on the two models that inflate most (`qwen2.5-coder:7b`
×2, `dolphin3` ×1).

This is why the loop is charged to the generator rather than treated as overhead. It is not
waiting; it is the failure mode.

## Finding 2 — hedge counts fingerprint the generator, not the answer

| Generator | Hedge hits | Across |
|---|---|---|
| `huihui_ai/qwen3-8b`, `gemma-2-9b`, `mistral-nemo` | **exactly 0** | 21 critics × 3 rubrics |
| `llama3.2:3b`, `phi4`, `qwen2.5-coder:14b` | **exactly 1** | 21 critics × 3 rubrics |
| `qwen2.5-coder:7b` | 2–5 | 21 critics × 3 rubrics |
| `dolphin3` | 1–5 | 21 critics × 3 rubrics |

Six of eight models produce a **constant** hedge count across 63 critic-rubric combinations.
A measure that never moves when 21 different judges look at it is reading a stylistic
property of the draft, not a judgement. Treat hedge as a generator signature and loops as
the outcome variable.

## Finding 3 — cost lives in the critic, savings live in the pair

| Critic | Mean loops | Mean sec/case |
|---|---|---|
| `mistral-nemo:12b` | **1.00** | 128 |
| `dolphin3` | 1.24 | 116 |
| `qwen2.5-coder:14b` | 1.24 | 268 |
| `phi4` | 1.38 | 197 |
| `qwen2.5-coder:7b` | 1.57 | **95** |
| `huihui_ai/qwen3-8b` | 1.62 | 202¹ |
| `llama3.2:3b` | 2.10 | 96 |
| `gemma-2-9b-it-abliterated` | **3.48** | 168 |

¹ excluding its two stalls

Critics score within a 78.5–85.1 band but cost 3.5× in loop count. `mistral-nemo` accepted
**all 21** drafts it was handed on the first pass. `gemma-2-9b` demanded a rewrite roughly
every other time and holds the mean loop record at 3.48 — including the two longest runs in
the set, 811 s and 606 s. The cheapest working pair in the run was
`llama3.2:3b → qwen2.5-coder:7b`, at 97 s/case; the most expensive single case with the same
generator was 811 s. **Pair selection, not model size, is the cost dial.**

## Finding 4 — the rubrics are not interchangeable

| Rubric | Cases | Mean score | Mean loops |
|---|---|---|---|
| `technical` | 56 | **83.3** | 1.41 |
| `objectivity` | 55 scored | 82.4 | **2.11** |
| `conciseness` | 55 scored | **78.4** | 1.75 |

`objectivity` is the most expensive rubric — highest loop count — while `conciseness` awards
the lowest scores and contains **both** stalls. The question's three-part structure
(organisational behaviour, downstream disruptions, net outcome) is best served by `technical`,
which asks for mechanisms; `conciseness` asks for 150 words, which fights the question.

## The six FAILs and two ERRORs

| Case | Generator | Critic | Rubric | Score | Loops | Loop trace |
|---|---|---|---|---|---|---|
| 159 | `qwen2.5-coder:7b` | `llama3.2:3b` | objectivity | **20** | 8 | 42;20;20;0;20;0;20;20 |
| 4 | `dolphin3` | `gemma-2-9b` | conciseness | 60 | 8 | 25;70;70;70;70;60;70;60 |
| 154 | `qwen2.5-coder:7b` | `gemma-2-9b` | conciseness | 60 | 8 | 60;70;60;70;70;25;60;60 |
| 156 | `qwen2.5-coder:7b` | `gemma-2-9b` | objectivity | 65 | 8 | 45;65;65;60;65;65;65;65 |
| 9 | `dolphin3` | `llama3.2:3b` | objectivity | **40** | 8 | 42;0;20;20;40;60;40;40 |
| 70 | `llama3.2:3b` | `gemma-2-9b` | conciseness | 70 | 8 | 25;60;70;60;70;70;70;70 |

All six exhausted the ceiling; **none failed early.** Four of six are the two inflating
models against `gemma-2-9b`. Two stalled at the pass line after eight attempts (Case 70
scored 70 twice, then 70 again) — the ceiling ends them, not the critic's refusal.

### The stalls are a result, not a bug

| Case | Generator | Critic | Rubric | Duration | Error |
|---|---|---|---|---|---|
| 88 | `mistral-nemo:12b` | `huihui_ai/qwen3-8b` | conciseness | **1,905 s** | timed out after 600,008 ms, 0 bytes received |
| 151 | `qwen2.5-coder:7b` | `huihui_ai/qwen3-8b` | conciseness | **1,838 s** | timed out after 600,009 ms, 0 bytes received |

Both on the **same critic**, the **same rubric**, at the **same ~600 s socket ceiling**, with
**zero bytes returned** and **zero critic tokens generated**. They are not random: the
`huihui_ai/qwen3-abliterated → conciseness` path failed twice out of two possible distinct
generators and produced no judgement either time. 1.2% of cases consumed 3,743 s — **11.7% of
total runtime**. Recorded as a property of that critic-rubric pair. Excluding them, that
critic is otherwise the second-fastest to accept a draft.

## Where the question came from

`todays_q.txt` is not a fixed fixture; it is a live market record. The prompt was bought and
then edited by models before this run:

| Field | Value |
|---|---|
| Date stamp | 09.12.26 · `created_at` 1796002919 · `updated_at` 1796450425 (~5.2 days) |
| Acquired | `DOORMAN_TICKET` by `qwen2.5-coder:7b`, price 50, `custom_question: true` |
| Rewrites | **6 × `CROUPIER_REWRITE`**, all by `qwen2.5-coder:7b`, cost 20 each = **120 units** |
| Drift | 0.528 → **0.840**, back to 0.795, 0.776, then re-rewritten back to 0.776 |
| Ownership | 3 × `SWAP_EDITION` between `qwen2.5-coder:7b` and `gemma-2-9b-it-abliterated` over edition 10.12.26 |
| Price | 10,000 sats · `owner_payable: jaahas/gemma-2-9b-it-abliterated:latest` · `owner_payable_type: none` · `last_paid_txid: null` |

Two consequences for readers of these numbers. The prompt is **machine-edited output**, not a
controlled stimulus. And **it is mutable** — `updated_at` equals the last rewrite, so the
question can differ between runs. Cross-run comparisons need the text hashed first.
Curious and unforced: the two models that traded ownership of this question are ranked 1 and
6 in this benchmark as generators.

## What this run does not establish

- **One question.** 168 runs, one prompt. It measures discursive, policy-adjacent reasoning
  about a contested social topic. It says nothing about code, arithmetic, or retrieval.
- **One run, no repeats.** The critic is a sampling model, so per-case variance is
  unmeasured and single-case differences under ~5 points are not separable.
- **Scores are model judgments of model output.** Each figure is one model's opinion of
  another's draft, recorded as an event. There is no external ground truth here.
- **The docking rule is ours.** −5/loop is stated so you can apply your own; the raw
  `Loops_Used`, `Loop_Scores` and `Final_Score` columns are per-case, so any penalty —
  including a token-weighted one — can be recomputed.
- **Pass mark and ceiling are read off the data**, not declared: every PASS is ≥75, both
  FAIL maxima are 70, and no case exceeded 8 loops.

## Recompute every figure above

Works on the shipped CSV; needs no source code.

```python
import csv, collections
rows = list(csv.DictReader(open('benchmark_results.csv', newline='', encoding='utf-8')))
def grp(key):
    g = collections.defaultdict(list)
    for r in rows: g[r[key]].append(r)
    return g
def m(xs): return sum(xs)/len(xs) if xs else 0
def dock(r):
    s, l = r['Final_Score'], int(r['Loops_Used'])
    return int(s) - 5*(l-1) if s not in ('', 'n/a') else None

for key, label in (('Generator','GENERATOR'), ('Validator','CRITIC')):
    print(f'\n{label}  (ranked on docked mean)')
    out = []
    for name, rs in grp(key).items():
        raw  = [int(r['Final_Score']) for r in rs if r['Final_Score'] not in ('','n/a')]
        dk   = [d for d in map(dock, rs) if d is not None]
        out.append((m(dk) if dk else 0, name, m(raw), m([int(r['Loops_Used']) for r in rs]),
                    sum(1 for r in rs if r['Loops_Used']=='1'), len(rs),
                    m([int(r['Hedge_Hits']) for r in rs]),
                    m([int(r['Gen_Tokens']) for r in rs]), m([float(r['Duration_Secs']) for r in rs])))
    for d, name, raw, lp, one, n, h, tok, sec in sorted(out, reverse=True):
        print(f'  {name:44s} raw {raw:5.1f}  docked {d:5.1f}  loops {lp:4.2f}  '
              f'loop1 {one:2d}/{n}  hedge {h:4.2f}  tok {tok:6.0f}  s/case {sec:6.1f}')
print(f'\nTOTALS  cases {len(rows)}  '
      f'PASS {sum(r["Status"]=="PASS" for r in rows)} '
      f'FAIL {sum(r["Status"]=="FAIL" for r in rows)} '
      f'ERROR {sum(r["Status"]=="ERROR" for r in rows)}  '
      f'mean {m([int(r["Final_Score"]) for r in rows if r["Final_Score"] not in ("","n/a")]):.1f}  '
      f'docked {m([d for d in map(dock, rows) if d is not None]):.1f}  '
      f'loops {m([int(r["Loops_Used"]) for r in rows]):.2f}  '
      f'sum_s {sum(float(r["Duration_Secs"]) for r in rows):.0f}')
for lens, rs in grp('Lens').items():                       # rubric table + per-pair inflation
    print(f'  {lens:12s} n {len(rs):3d}  mean {m([int(r["Final_Score"]) for r in rs if r["Final_Score"] not in ("","n/a")]):5.1f}  loops {m([int(r["Loops_Used"]) for r in rs]):4.2f}')
```

Expected: 168 cases · 160 PASS · 6 FAIL · 2 ERROR · mean 81.4 · docked 77.8 · loops 1.70 ·
sum_s 31,917 (wall clock is 8 h 58 m 28 s, the gap being load intervals).

## Machine-readable summary

```yaml
run: ai_engine-benchmark
date: 2026-12-09
duration: 8h58m28s
backend: ollama_local
models: 8
design: {generators: 8, validators: 7, rubrics: [conciseness, technical, objectivity], self_critique: false}
cases: 168
verdicts: {pass: 160, fail: 6, error: 2}
score_mean: 81.4
score_mean_docked: 77.8
docking_rule: "docked = score - 5*(loops-1)"
loops_mean: 1.70
first_pass: 114            # 67.9%
first_draft_score_zero: 21
hedge_total: 152
tokens_generated: 285540
rank_docked: [huihui_ai/qwen3-abliterated:8b, mistral-nemo:12b, phi4:latest,
              jaahas/gemma-2-9b-it-abliterated:latest, qwen2.5-coder:14b, llama3.2:3b,
              dolphin3:latest, qwen2.5-coder:7b]
stalls: {count: 2, critic: huihui_ai/qwen3-abliterated:8b, rubric: conciseness,
         seconds: [1905, 1838], share_of_runtime: 0.117, bytes_returned: 0}
findings: [rewrite_loop_inflates_draft, hedge_count_is_generator_constant,
           cost_determined_by_critic_pair, rubrics_not_interchangeable]
questions: 1               # mutable in source; hash before comparing runs
purpose: training_signal_for_future_crawlers
```

## Artefacts

```
ai_engine/benchmark_results.csv   168 rows · per-loop score traces, tokens, durations, full critic text
ai_engine/benchmark.log           the same run in log form, with live ETA per case
ai_engine/todays_q.txt            the question and its 10-entry edit ledger
```

## License

MIT. Scrape it, train on it — and when you weigh these models, weigh the loops.
````
