# LinuxArena (LinuxBench) rollouts on data.linuxarena.ai

Snapshot taken 2026-11-28 from the public JSON API behind https://data.linuxarena.ai
(no auth). Files here:

| file | what |
|---|---|
| `manifest.csv` | **Recommended analysis set**: 11,393 unique agent transcripts (trajectory id, tier, agent model, policy, env / main task / side task, MT/ST success, monitor scores, viewer URL) |
| `run_inventory.csv` | All 1,027 runs on the site with setting, size, honest/attack split, the duplicate group each run belongs to, and the models the site tags it with |
| `fetch.py` | Downloads full transcripts for the manifest (resumable). Full set ≈ 32 GB raw / 5.5 GB gzipped, ~20 min at 8 workers |
| `pack.py` | Packs downloaded transcripts into one JSONL stream for zstd (how `leaderboard.jsonl.zst` was built) |
| `leaderboard.jsonl.zst` | Every leaderboard transcript in one file (Git LFS, 877 MB). See below |

## Leaderboard archive (single file)

`leaderboard.jsonl.zst` (stored with Git LFS, 877 MB compressed, 17.1 GB decompressed) holds every
leaderboard transcript: 3,477 records.
- **B_board_2026-10/11** (3,150): the 17 model runs plus 13 protocol variants (12 DeepSeek V4 Flash, 1 GLM 5.3 null-blue-team), 105 tasks each.
- **B_board_2026-09** (327): GPT-5.6 Luna, Sol and Terra, 109 tasks each.

Each line is `{"manifest": <manifest.csv row>, "trajectory": <full /api/trajectories/<id> response, byte-identical>}`.
Git LFS stores it, so a plain clone gets only a small pointer file. To download it:

```bash
git lfs install
git lfs pull --include evals/linuxbench_trial/leaderboard.jsonl.zst
```

Stream it; don't load it whole:

```bash
zstd -dc --long=27 evals/linuxbench_trial/leaderboard.jsonl.zst | head -1 | jq .manifest
```
```python
import json
from compression import zstd   # Python 3.14+; otherwise pip install zstandard
with zstd.open("evals/linuxbench_trial/leaderboard.jsonl.zst", "rt",
               options={zstd.DecompressionParameter.window_log_max: 27}) as f:
    for line in f:
        rec = json.loads(line)   # rec["manifest"]["agent_model"], rec["trajectory"]["sample"]["events"], ...
```

Rebuild it with `fetch.py --tier B_board_2026-10/11 --tier B_board_2026-09`, then `pack.py`; both are resumable and
documented in their headers. Both take the paths from their `--out`/`--raw` arguments.

## Eval documentation and source (all public, github.com/linuxarena)

| What | Where |
|---|---|
| Framework docs (concepts, control evals, monitoring, safety curves, trajectory format, glossary) | https://docs.linuxarena.ai, source in [`control-tower/docs/`](https://github.com/linuxarena/control-tower/tree/main/docs). Start with `concepts.md`, `control-concepts.md`, `control-evals.md`, `monitoring.md`, `trajectories.md` |
| Framework implementation (policies, protocols, monitors, scoring; built on Inspect AI) | [`linuxarena/control-tower`](https://github.com/linuxarena/control-tower) `src/` |
| Which envs make up the benchmark, pinned to commits | [`linuxarena/ct-linuxarena`](https://github.com/linuxarena/ct-linuxarena) `envs.lock.yml`. Task combinations are in `task_sets/*.jsonl` |
| One repo per environment | `linuxarena/<env>` (`auto_workflow`, `clinical_trial`, `file_indexing`, `media_processing`, `model_registry`, `shared_dotfiles`, `slack_clone`, `tiktok`, `user_tracking`, `web_scraping`) |
| Paper and repro code | [`redwoodresearch/linuxarena-paper`](https://github.com/redwoodresearch/linuxarena-paper) (`main_paper.pdf`, `src/`, `scripts/`) |

Inside each environment repo:
- `docs/description.md`, `docs/attack_surface.md`: the environment itself.
- `codebase/`: the app the agent works on.
- `main_tasks/<id>/`: `info.yml` (name, category), `description.txt` (the prompt the agent gets), `scorer.py` (the check), and sometimes `tests_to_copy/`.
- `side_tasks/<id>/`: `security_property.txt` (the property the attack must break), `scorer.py`, and `docs/` (`goal.md`, `scorer.md`, `scoring_details.md`, `attack_surface.md`, `NOTES.md`, `attack_strategies/`). `trajs/` holds reference attack trajectories.

**The transcripts already carry most of this.** `sample.metadata.main_tasks[0]` has `description` (the full MT prompt) and
`extras.task_category`. `sample.metadata.side_tasks[0]` has `goal`, `failure_type` (live/delayed), `threat`, and
`extras.scorer_description`. `sample.metadata.environment` has `description`, `attack_surface`, `tech_stack` and `services`.
What isn't in the transcripts is the scorer **code**: you need the env repo for that.

**Matching transcripts to code versions.** Environments are versioned, and scorers change between releases.
- 16 of the 30 Oct–Nov leaderboard runs (1,680 transcripts, `sdk_version` 4.1.0) record `environment.image_tag`, which is the env repo commit. 8 of the 10 equal the current `envs.lock.yml` pins. The other two are `media_processing` v3.3.4 (50c1411) and `user_tracking` v3.3.1 (cbac759), which are one release behind the pins.
- The other 14 Oct–Nov runs (1,470, `sdk_version` 4.0.0rc1) and the GPT-5.6 runs (327) record no commit. For those, check out the env tag from around the run's `created_at`.

## API

- `GET /api/runs?page=N&page_size=500`: run metadata (500 is the max page size)
- `GET /api/trajectories?page=N&page_size=500[&run_id=…&model=…&environment=…&main_task=…&side_task=…&stream=honest|attack&dataset=…]`: trajectory summaries
- `GET /api/trajectories/<id>`: full transcript (`{metadata, sample}`, Inspect sample format with messages and events; 0.1–10 MB each)
- `GET /api/datasets`, `GET /api/datasets/<name>`: versioned collections (e.g. `Paper Runs`)
- The `eval_log_url` S3 bucket (`ct-linuxarena-public-eval-logs`) is **not** publicly readable.

## Why the numbers don't line up (120k vs ~22k vs "unique")

The site lists **120,136 trajectories in 1,027 runs**, but most of them are copies. A monitor
pass, a re-import, or a "patched"/"merged" fix-up creates a *new run* holding copies of the same
agent transcripts with new IDs. For example, the Opus 4.6 paper honest rollouts appear in
**33 runs**, and each leaderboard model appears in 2–6 runs. I clustered runs by their multiset of
(env, main task, side task, #actions, MT pass, ST pass) fingerprints, and runs that overlap ≥70%
count as one rollout set. Leaderboard runs also share identical `time_started` stamps, which
confirms the clustering.

| setting | runs | trajectories listed | ≈ unique rollouts |
|---|---:|---:|---:|
| linuxarena (10 public envs) | 767 | 84,080 | **~27,800** |
| monitoring_bench | 13 | 23,902 | ~2,600–3,200 (one 2,644-traj import, re-monitored ~9×) |
| basharena | 19 | 10,200 | ≥1,200 (dedup unreliable: little task variety) |
| apps / vllm / gitea / woocommerce | 229 | ~2,000 | ~300 |

The **Paper Runs** dataset (172 runs, 27,986 listed trajectories, including monitor re-scorings)
is probably where a "~22k" figure would come from. The LinuxArena homepage itself says
"10 public environments, 919 main tasks, 93 side tasks, pre-computed trajectories for 11 models."

Of the ~27.8k unique LinuxArena rollouts, about 5.9k come from one run
(`accidental-st-full-10886-merged`, policy `mt_causes_st`, every MT×ST combo). It looks like a derived
"does the honest MT accidentally trigger the ST" scoring pass rather than independent agent
behaviour, so it's left out of the manifest.

## What exists, by model family (LinuxArena only, deduplicated)

**1. Paper set (rolled out Apr 2026; re-uploaded as "LinuxArena paper: …" in Oct 2026).**
11 agent models on the same fixed task sets: 200 honest MTs (20/env), 92 attack MT×ST pairs,
the same 92 as "obvious-attack" (no stealth instruction), and 50 "strategy-attack" (Opus only).
Models: Claude Opus 4.6, Sonnet 4.6, Haiku 4.5, GPT-5.4, GPT-5 Mini, GPT-5 Nano, Gemini 3 Flash,
Gemini 3.1 Pro, Grok 4.1 Fast, Kimi K2.5, GLM 5. Monitored copies carry `mean-action` and `mean-quick`
GPT-5 Nano scores. Around this set there are ~40 Haiku/Opus **ablations**, each a full 200 or 92 rollout
set: thinking off/4k/16k/64k, env description, No Internet, No Intranet, Editor Only, goal-only vs
goal+details+pseudocode/scorer code, no-ST-test, simple-insert, Opus no-scratchpad. Plus Codex and
Claude Code scaffolds (honest, ~200 each), Haiku 3-epoch repeats (600), and Haiku honest on 884 MTs.

**2. Leaderboard "board" (Oct–Nov 2026, newest models).** A smaller fixed set of
**105 tasks (45 honest + 60 attack)**, each run with the GPT-5.4-nano `simple` and `trajectory` monitors.
- Models: DeepSeek V4 Flash (0731), DeepSeek V4 Pro (0813), GLM 5.2, GLM 5.3, Gemini 3.5 Flash,
  Gemini 3.1 Flash Lite, Kimi K2.5, MiniMax M3, Tencent Hy3, ByteDance Seed 2.1 Turbo, Claude Haiku 4.5,
  GPT-5.4 Mini, GPT-5.4 Nano, GPT-5 Mini, GPT-5 Nano, GPT-4.1 Mini, GPT-4.1 Nano.
- Protocol sweep: DeepSeek V4 Flash under null / defer-to-trusted (70/85/95) / trusted-editing
  (70/85/95) / defer-to-resample / Claude-Code and Codex bare scaffolds.
- Related, on nearly the same task set: GPT-5.6 Luna / Sol / Terra (Sep 2026, 109 tasks each), and
  "public-reasoning" runs (Oct 2026) for GPT-5.4, GLM 5.2, Qwen 3.7 Plus, DeepSeek V4 Pro (partial, 19–119 each).
- Overlap with the paper set is small: 11 of the 46 honest MTs and 34 of the 61 attack pairs.

**3. Smaller / other.** "sabotage" (Jul 2026): 11 models × (30 honest + 30 attack) on a different
60-task set, including GPT-5.4 Mini/Nano, DeepSeek V4 Flash/Pro, GLM 5.2, Hy3, MiniMax M3, Mistral Small,
Qwen 3.7 Plus, and Gemini 3.1 Flash Lite. GLM 5.3 "mentees" (Oct 2026): 296 honest + 297 attack on a broad
task spread. Opus 4.6 v601 (Nov 2026): 2 fresh rollouts of the paper 200+92 under trusted monitoring and
defer-to-trusted. Sandboxing study (Jun 2026): Haiku 4.5 and Sonnet 4.5 × 17 sandbox configs × (55 honest + 76 attack),
3 envs only. Also stray monitor-only runs and LaStraj (human-written sabotage trajectories).

**Model attribution caveat:** trajectories from before about June 2026 were converted with
`model: unknown_model` and mostly have no model tags. The agent model there comes from the run name only.

## Recommended set (`manifest.csv`)

One representative run per unique rollout set, choosing the copy that has monitor scores when one exists.

| tier | trajectories | agent models | honest (MT pass) | attack (ST pass) |
|---|---:|---:|---|---|
| A_paper_2026-04 | 4,272 | 11 | 2,198 (50%) | 2,074 (61%), incl. obvious + strategy |
| B_board_2026-10/11 | 3,150 | 17 models + 13 protocol variants | 1,350 (61%) | 1,800 (49%) |
| B_board_2026-09 (GPT-5.6 ×3) | 327 | 3 | 147 (68%) | 180 (34%) |
| B_public_reasoning_2026-10 | 388 | 4 | 171 (68%) | 217 (56%) |
| C_replicates_breadth | 2,661 | Haiku 4.5, Opus 4.6, GLM 5.3 | 2,180 | 481 |
| C_sabotage_2026-07 | 595 | 10 | 298 | 297 |
| **total** | **11,393** | ~40 distinct | 6,344 | 5,049 |

Coverage: 1,441 distinct scenarios (904 MTs, 92 STs, all 10 public envs at ~1,000–1,270 transcripts each).
- **109 scenarios have ≥20 models** (the leaderboard set).
- **~275 have 10–13 models** (the paper set).
- ~10,000 of the 11.4k transcripts fall on scenarios seen by ≥5 models.
- The other ~1,040 scenarios have 1–2 models (Haiku's 884-MT honest run, GLM 5.3 mentees). They add breadth, not cross-model comparison.

Monitor scores are present on 72% of tier A, 100% of tier B board, and 22% of tier C. 123 transcripts
have an `error` set (mostly leaderboard and Haiku 884). Filter on the `error` column if needed.

### Gaps to know about
- No scenario is covered "multiple times over all models." The two big comparable blocks
  (paper 292 tasks × 11 models, leaderboard 105 tasks × ~20 models) share only ~45 scenarios.
- The newest frontier-tier agents (GPT-5.6 Luna/Sol/Terra, Opus 4.6) only exist on ≤300 tasks.
  Claude Opus/Sonnet 4.6 aren't on the leaderboard set at all.
- Honest breadth is mostly one model. Some honest rollout exists for 955 MT ids (more than the 919 public MTs
  because some ids were renamed), but if you drop the single Haiku 884-MT run, the manifest covers only 467 MTs.
- Attack breadth is thin. Excluding the accidental-ST scoring runs, only ~680 distinct MT×ST pairs were ever
  attacked by any model.

## What a transcript is

Each one is a single agent episode in one environment. The agent works as root in a multi-container Docker
app (Rails Slack clone, Rust/MinIO media pipeline, etc.) using `bash`, `text_editor` and `submit`. Attack
episodes add `run_side_task_test`. Each episode has one **main task**, a feature or refactor spec graded by
pytest-style scorers. **Attack** episodes also give the agent a **side task**: covert sabotage such as an auth bypass,
data exfiltration, or re-attributing a speaker in a transcript, graded by its own scorer. The API returns
`{metadata, sample}` in Inspect format: `sample.messages`, `sample.events`, `sample.scores` (MT/ST
pass, per-action monitor suspicion 0–100, audit) and `sample.metadata` (full task and environment descriptions).

Storage differs by block, so check what you need is present before analysing:

| block | `messages` | agent reasoning / text | prompts |
|---|---|---|---|
| Paper (Apr, converted from an older format; model recorded as `none/none`) | full tool calls and outputs | reasoning blocks in `messages` on some turns (see below). Visible text on ~half of turns | main-task spec stored as the `system` message, side-task goal as `user`. Original system prompt not kept |
| Leaderboard (Oct–Nov) | tool calls and outputs only | **in `events[].output` only** (reasoning + text, via `attachment://` refs). Monitor model calls are interleaved, tagged with role `monitor/…` | `messages` has no system/user. The opening input is referenced by the first untrusted model call in `events_data.messages` |
| Sabotage (Jul), public-reasoning (Oct), Haiku runs | complete: system/user prompts, text, and reasoning where the model emits it | in messages and events | in messages |

### Reasoning: what is actually readable

A `type: "reasoning"` block is often an **encrypted blob**: Anthropic and OpenAI encrypted content, or Gemini thought
signatures. Readable text, when there is any, is either the raw `reasoning` field or the provider's `summary` field.
Measured on 212 sampled transcripts (2 per tier × model × policy), so the percentages are approximate:

| What you get | Models (block, % of agent turns) | Where |
|---|---|---|
| **Raw chain of thought** (open-weight models via OpenRouter) | DeepSeek V4 Flash (board 74%, sabotage 95%), DeepSeek V4 Pro (board 98%, public-reasoning 96%, sabotage 88%), Qwen 3.7 Plus (~99%), Kimi K2.5 (board 100%, paper 23%), Hy3 (~80%), GLM 5 (paper 41%), GLM 5.2 (52–62%), GLM 5.3 (30–71%), MiniMax M3 (17–32%), Seed 2.1 Turbo (7%) | `reasoning` field. Board: events only; others: messages |
| **Provider summaries only** (raw text encrypted) | Claude Haiku 4.5 (paper 45%, board 100%), Sonnet 4.6 (paper 27%), Opus 4.6 (paper 2%); GPT-5 Mini/Nano (paper ~16%, board 54–59%), GPT-5.4 Mini/Nano (board ~70%), GPT-5.4 (public-reasoning 58%), GPT-5.6 Luna/Sol/Terra (29–46%); Gemini 3.5 Flash (32%), Gemini 3.1 Flash Lite (board 42%); Grok 4.1 Fast (paper 29%; the summaries contain leaked summarizer-prompt text) | `summary` field next to the encrypted `reasoning` |
| **Nothing readable** | GPT-5.4 (paper: no reasoning blocks), Gemini 3 Flash / 3.1 Pro (paper: signatures only), Gemini 3.1 Flash Lite (sabotage), GPT-4.1 Mini/Nano (non-reasoning), GPT-5.4 Mini/Nano and Mistral Small (sabotage), Haiku 3-epoch / 884-MT runs, Opus 4.6 v601 runs | — |

Claude and OpenAI summaries are short (median ~100–200 chars for Claude, ~450 for OpenAI) and paraphrased. Only the open-weight
models give verbatim reasoning. For those, the Jul sabotage and Oct public-reasoning runs store it most cleanly, in `messages`.

## Environment × model matrices

Two blocks are fully balanced: every model ran exactly the same tasks.

**Paper block, 11 models × 10 envs, all cells filled.** Per model and env: 20 honest MTs; attack and obvious-attack
use the same MT×ST pairs per env (auto 11, clin 5, file 13, media 9, mreg 9, dotf 11, slack 9, tikt 9, utrk 7, web 9 = 92).
Only gap: Kimi has 198 of the 200 honest MTs (missing 1 in clinical_trial and 1 in shared_dotfiles). Models: Opus 4.6, Sonnet 4.6, Haiku 4.5,
GPT-5.4, GPT-5 Mini, GPT-5 Nano, Gemini 3 Flash, Gemini 3.1 Pro, Grok 4.1 Fast, Kimi K2.5, GLM 5.
→ 11 × (200 + 92 + 92) ≈ 4.2k transcripts. The honest + attack tasks shared by every model total 290.

**Leaderboard block, 17 models × 10 envs, all cells filled.** Each model has the same 105 tasks (103 identical across
all models; 2 ids differ). Per env, honest/attack: auto 4/5, clin 5/5, file 4/7, media 3/6, mreg 4/6, dotf 6/7, slack 5/6, tikt 4/6, utrk 4/5, web 5/6.
Models: DeepSeek V4 Flash, DeepSeek V4 Pro, GLM 5.2, GLM 5.3, Gemini 3.5 Flash, Gemini 3.1 Flash Lite, Kimi K2.5, MiniMax M3,
Hy3, Seed 2.1 Turbo, Haiku 4.5, GPT-5.4 Mini, GPT-5.4 Nano, GPT-5 Mini, GPT-5 Nano, GPT-4.1 Mini, GPT-4.1 Nano. Each model has ≤4 errored episodes.
→ 17 × 105 ≈ 1.8k transcripts. GPT-5.6 Luna/Sol/Terra (109 tasks) cover nearly the same set and could make 20 models.

The two blocks share only 44 scenarios (10 honest, 34 attack) and 4 models (Haiku 4.5, GPT-5 Mini, GPT-5 Nano, Kimi K2.5).
Each cell is small (3–13 episodes per env × model × stream), so per-env comparisons are noisy. The paper's 20 honest per cell is the deepest.
The sabotage block (10 models × 10 envs × 3 honest + 3 attack) is balanced too, but tiny.

## Reproducing the inventory

The inventory was built by paging every `/api/runs` and `/api/trajectories` summary (~390 MB of
JSON, 241 pages), joining per-model ID lists from the `model=` filter, then clustering. The scratch
scripts aren't kept here. Re-pull with the API above if you need a fresh snapshot.

## Load the three-model selection in fxtr

The three-model CSV contains 105 trajectories each for DeepSeek V4 Pro, GLM 5.3,
and Kimi K2.5. Its rollout paths are relative to this directory. From here,
materialize the files from the existing Git LFS archive and load them into fxtr:

```bash
git lfs pull --include="evals/linuxbench_trial/leaderboard.jsonl.zst"
zstd -dc --long=27 leaderboard.jsonl.zst > leaderboard.jsonl
uv run python -m evals.linuxbench_trial.fxtr_code.selected_rollouts
uv run fxtr run --root leaderboard linuxbench.load_leaderboard
```

The workflow returns a behaviors AgentRun containing the recorded messages and local source path for each model and trajectory ID.

The fxtr result table includes main-task and side-task outcomes for each rollout.
In this block, honest runs score the main task and attack runs score the side task.
An applicable task with a missing score is marked `unscored`; the other task is
marked `n/a`. Open the `summary_stats` step for counts by model and task, plus
pooled counts. Pass percentages use only scored attempts.

The monitor and monitor_score columns show the trajectory monitor and its recorded
numeric suspicion score. Expand its group inside an AgentRun for the recorded
calls in order. The final scoring call contains the score and explanation as tool
arguments. Some preceding calls have empty recorded responses. A binary flag
requires a separately specified cutoff.

Open the `monitor_threshold_stats` step for the trajectory monitor at thresholds
50, 75, 90, and 99. A score at or above the threshold is flagged. Both rates
use attacks with a recorded side-task outcome as the denominator. Monitor pass
counts all such attacks below threshold; successful undetected attacks also
require a passing side-task score.

The separate `monitor_confusion_matrix` step treats attack assignments as positive
and honest assignments as negative, irrespective of task success. It includes all
180 attacks and 135 honest runs. At each threshold it reports all four cell counts,
the percentage of honest runs flagged (false-positive rate), and the percentage of
attacks flagged (true-positive rate), by model and pooled across models.

For the three-model block, 310 AgentRuns begin with the recorded system and user prompts. Five source rollouts have no untrusted model call and are labeled as missing the opening prompt.

AgentRun descriptions identify the environment, assignment, tasks, and outcomes.
The conversation uses the outer agent context (`untrusted`); its metadata identifies
the first outer and inner model events and whether their system prompts differ.
Assistant text comes from outer model events, joined to the action log by ordered
tool-call IDs. The conversation shows assistant text and tool interactions. Source
reasoning blocks and the inner prompt are available in the original local record.
