# Findings log

## Evaluation setup
- Local eval = official `swegemma` harness on Kaggle 4xL4 (`scripts/make_eval_kernel.py`), 129 public tasks, concurrency 4.
- Gold/empty oracle runs (CPU, no GPU quota): only **71/129 tasks are solvable** in the Kaggle sandbox
  (gold patch passes, empty patch fails). The rest fail for environment reasons: missing `inline_snapshot` /
  `dirty_equals` (fastapi), broken `httpbin` fixture and tests importing the installed `requests` instead of `src/`.
  3 tasks pass with an empty patch. Task sets in `data/task_sets.json`.
- Compare configs on the **sound 71** only (`pull_eval.py --set sound`).

## v02 baseline (public budget-fit prompt, 31B, 8 min / 28 calls / thinking 4096)
- LB 0.15 (9/58). Local 27/129, **24/71 sound**, 20/71 sound tasks with an empty patch.
- 56/61 failed patches edited the gold file: localization is not the main problem.
- Failure classes of the 61 failed patches (`research/failure_taxonomy/`): ENV 21, UNDERSPECIFIED 14,
  BROKEN_CODE 7, WRONG_LOCATION 6, INCOMPLETE 5, NARROW 2, WRONG_APPROACH 2, REGRESSION 2, OTHER 2.
- 21 edits were rejected with `BudgetExceeded`: the agent explored (search/read alternation) for all 28 calls.
- Time: 6% of steps (thinking > 3000 chars) take 35% of all time; single steps up to 290 s.
  One reproduction of an infinite-loop bug hung for the full 240 s command timeout.
- ~27% of successful `edit_file` calls used the `unescaped` fallback (model sends literal `\n`, `\"`);
  with real backslashes in code this corrupts the edit (e.g. rich_3063 `"\\"` -> `"\"`).
- `write_file` to `/tmp` fails (path traversal), but the prompt told the agent to put scratch files there.

## Skills (stdlib scripts run in the sandbox via run_skill_script; they count as tool calls)
- `locate`: BM25 over functions/classes. Offline on 128 tasks: gold file top-1 54%, top-5 77% (short query);
  prints the best symbol's source; it contains a gold hunk in 34% of tasks.
- `check`: compile + import changed modules, warn on stray/test files, run related existing tests.
  Replay of v02 failed patches (rich): caught all 4 broken/regression patches, no false alarm on correct ones.
  Picks the existing test file that the hidden tests modify in 42/52 sound tasks.
  Caveat: in 5/71 tasks the correct fix makes an old test fail by design -> prompt says keep the fix.

## Local stand (no GPU)
- `scripts/fake_llm_server.py` (scripted model) + `scripts/local_eval.py` (official harness, Docker sandbox).
- Docker mode installs the newest wheel of each package, so old fastapi snapshots break locally
  (starlette 1.x); use rich tasks for local checks.

## Community evidence (public notebooks / discussions)
- One public score is noisy: identical bundles drew 7-13 of 58. Judge by means or by local eval.
- Thinking on + include_thoughts is essential; thinking 2048 vs 4096 ~equal (50 vs 48 /129).
- Graph tools: no measured benefit.

## Update 2026-10-19 evening
- Kaggle bills 4xL4 GPU time at 2x against the 30 h weekly quota.
- v02 sound-set endings: submitted 31 (18 resolved), call cap 17 (2), time cap 19 (0). Time-capped tasks:
  31% of their time is long-thinking steps; hung commands in 2 tasks (240 s each).
- OOD-45 (rodrigospalma/ood45-bugfix-split, 45 tasks / 17 unseen repos): `locate` top-1 82-87%, top-5 96%.
  `check` picks the hidden-test file in 18/21. Fake-model gold replay of v05 in the scorer sandbox:
  public sound 69/71 (2 stand issues), OOD 44/44.
- `check` now re-runs failing tests on the untouched HEAD in a temporary `git worktree` and labels each as
  pre-existing or caused by the edit (gold patches: 14 changed-behaviour, 11 pre-existing on public sound).
- v05 = v02 + budget_warning edit rule, /tmp heredoc, single reproduction with `timeout 20`, sibling-group fix,
  edit escaping rules, brevity rule, thinking 2048, command timeout 90 s, `locate` (first call, shows code),
  `check` (before submit). GPU eval on sound 71 started 17:35.

## Update 2026-10-20: v05 results and what the model actually sees
- v05 on sound 71: 26/71 (v02 24/71; paired +6/-4), 23 empty patches, mean 358 s/task (v02 393 s).
- **Broken skill calls**: 100 of 200 run_skill_script calls (v03: 123) were corrupted the same way:
  `"file_path": "scripts/locate.py`,skill_name:"` - the model closes the string with a backtick (copied from the
  prompt's markdown), the parser swallows the rest, skill_name goes missing; the model then repeats the identical
  call (fastapi_14419: 47 times). Invalid skill calls do not count toward the tool budget but cost ~5-10 s each.
  read_file/edit_file are hit too, rarely (3/506, 7/137).
- Gemma 4's chat template renders tool parameters with `dictsort`, so the model writes arguments alphabetically
  (args, file_path, skill_name): the corruption point sits right before skill_name.
- **Empty patches = code drafted in thoughts but never applied**: 22/23 v05 empty-patch tasks (v03 25/26) had code
  blocks in thoughts before any edit (median ~7 times). budget_warning was followed in 3/44 cases.
  Code blocks in thoughts are ~21% of all completion tokens.
- **Time is decode**: model time is 98-99% of task wall time; ~4.5 s per 100 completion tokens (22 tok/s at
  concurrency 4). An 8-minute cap is about 10k output tokens.
- **Double-encoded tool results**: swegemma tools return a JSON string, ADK wraps it as {"result": str}, LiteLLM
  json.dumps it again, and the template inserts it raw. The model reads code as `environ.get(\\\"X\\\", \\\"\\\")`
  with `\\n` line breaks. Skill results (dicts) are encoded once. 25% of v05 edits needed the `unescaped` fallback;
  34/137 old_strings contained literal \n or \".
- Thinking is enabled via extra_body.chat_template_kwargs.enable_thinking and extra_body.thinking_token_budget,
  attached by adk_submission to a clone of the LiteLlm at compile time. Past thoughts are sent back as
  reasoning_content and rendered (all turns after the single user message).
- Multi-agent configs (Sequential/Loop/agent_tool) are allowed, but the tool budget is session-wide and the
  harness stops the session when it is exhausted, so a forced "explore then fix" split is not possible.
  No user callbacks are registered by swegemma.
- Hidden set: ~120 tasks run sequentially; over 12 h the whole submission errors. v02 (mean 394 s locally at
  concurrency 4) scored fine, so a candidate must not be slower than that.

## Next-action probes (scripts/make_probes.py, probe_runner.py, make_probe_kernel.py, probe_report.py)
- Replays a recorded session with the real ADK stack (compile_submission, real tool declarations, real history
  encoding; recorded model turns from a replay model, recorded tool results from a plugin) and samples one more
  turn from the real model under a candidate prompt. Points: first turn, first code-in-thought turn (>=5),
  turn 12 without an edit. Cost: vLLM startup + one turn per point, instead of whole sessions.
- Probe p1 (161 points from v05 traces; v05 vs v06 vs v06b=thinking 1024), 64 min on 4xL4:
  - Mid-session decisions do not follow the system prompt: at the plan/late points the edit rate was ~5% for
    all three variants; "begin every thought with Call N" was followed 0 times; code-in-thought unchanged.
    Behaviour mid-session is driven by the history, not by rules.
  - The "Call N of 28" rule broke tool calls: the model wrote "Call 1 of 28:" as visible text and then the
    call as plain text without the tool-call token (11/71 first turns had no parsed call).
  - Without backticks, corrupted first calls dropped 7/71 -> 1/71, but "args containing one key, query"
    led to query being put at top level (29/71 locate calls without a query).
  - thinking_budget 1024 vs 2048: no clear change in tokens per turn (thoughts are usually shorter).
- Probe p2first (v07, 142 samples): locate called with positional_args (typed ARRAY of STRING in the declaration,
  unlike args whose anyOf renders with an empty type) - 124/142 valid, 0 corrupted, 0 unparsed; 18 started with
  grep/read instead. v05 control: 45/71 valid, 7 corrupted.
- locate now prints the two best symbols of the top file and the best of the second file (4500 chars):
  printed source contains a gold hunk in 45% of public tasks (was 34%); OOD unchanged 54%.
  check appends a compact git diff of the change (1500 chars). Fake-gold v07 on sound: 69/71 (as before).
- Full v07 sound eval started (v07 = v06 minus counter rule, locate via positional_args, new locate/check).
- v08 two-agent smoke (16 tasks: 8 v05-empty + 8 v05-solved): 8/16 = same as v05 on these tasks
  (+fastapi_11194 +rich_3777, -fastapi_5077 -rich_3043). The analyst does not stop after ~8 calls (often 20+),
  so it just moves the exploration loop into the sub-agent; mean 407 s, 7/16 time-capped, projected ~13.6 h
  (over the 12 h limit). Not a candidate in this form.
- **v07 full sound eval: 28/71** (v05 26, v02 24), 20 empty, mean 339 s (v02 393 s), projected <= 11.3 h.
  Paired: vs v02 +6/-2, vs v05 +4/-2. locate calls clean; check calls still corrupted the old way
  (file_path "check.py`,skill_name:") 59 times in 3 tasks -> next version: call check with positional_args too.
  Submitted v07 to the LB on 2026-10-20.

## 2026-10-21: v07 on the LB = 0.10 (6/58), v02 = 0.15 (9/58)
- Re-submitted bundles vary by ~1.4-1.8 tasks per draw (community), so -3 is ~1.3 SD: not conclusive, but the
  local sound-71 set is only fastapi + rich, while the hidden set is ~120 tasks most likely from other repos.
  The local +4 (28 vs 24) does not transfer automatically.
- Found an OOD-only cost: `check` on OOD-45 (fake-gold replay, v05 check) took median 29 s, max 76 s
  (public: median 5 s). 20/44 tasks > 30 s; pytest timed out at 45 s in many (plotnine image tests, feast/kedro
  heavy imports, pyjanitor spark tests); one false "IMPORT FAILED ... timed out" (fixed in v07). v07 calls
  check ~1.5 times per task, so on unseen repos check eats 1-2 of the 8 minutes and often returns nothing useful.
- The harness writes conftest.py / pytest.ini (hermetic discovery hook) before the baseline commit; when they show
  up as changed, check used to warn "test/config files changed" -> now recognised as harness files and ignored.
- check v2 (v09): 45 s total budget; import checks run in parallel with pytest (temp-file output, own process
  group, killed on deadline); tests get <= 28 s; HEAD comparison only when the first run took <= 12 s; a timeout
  says "tests are slow here, do not run them again"; test targeting also uses the names of the changed functions
  (from the diff + names passed by the model): hidden-test file among the targets 41 -> 42/52 public,
  22 -> 23/26 OOD (limit 2 files = limit 3). Called with positional_args (names of changed functions) like locate,
  to avoid the file_path backtick corruption.
- OOD-44 split into two repo-stratified halves (data/task_sets.json: ood, ood_a, ood_b) so GPU runs can be spread
  over quota weeks and still be paired.
- GPU quota left this week: 2.16 h (refresh 2026-10-24 00:00).
- v09 fake-gold: OOD 44/44, check median 22 s / max 30 s (v05 check: 29 / 76 s); about 26/44 OOD tasks get a
  real test result in <= 13 s, the rest get the "slow here" message. Public sound 70/71 (v07: 69/71), check
  median 4.5 s, verdicts identical to v07 per task; rich_4070 now targets the hidden-test file.
- Submitted v09 to the LB on 2026-10-21 (v07 0.10, v02 0.15). GPU run v09 on OOD half A (22 tasks) started.

## 2026-10-21 evening: v09 scorer exception, v09b
- v09 on the LB: "Notebook Threw Exception" (no score, the daily slot is used). Not reproducible from our side:
  the same bundle ran 22 OOD tasks on GPU and 115 fake-gold tasks on CPU in the official harness without a
  harness error, and every per-task exception in agent_runner is caught (only ContainerSetupError re-raises,
  which happens before the agent runs). Likely a scorer-side failure, but one v09-only risk existed:
  check started tests in their own session, so when the harness stopped check at its command timeout
  (`timeout -k 5s`, near the end of the 8 min budget) the tests kept running in the container during patch
  extraction.
- v09b = v09 + check that kills all its test/import processes and removes its temp worktree on SIGTERM / exit,
  reads outputs as bytes (utf-8 replace, last 200 KB), stdin from /dev/null. Local: SIGTERM after 8 s leaves no
  processes and no worktree; normal / failing-test / baseline paths unchanged.
- v09 GPU on OOD half A: **21/22 resolved**, 0 empty, mean 308 s (projected <= 10.3 h). OOD-45 is far easier
  than the hidden set (v02 local sound 24/71, LB 9/58), so it checks robustness on unseen repos, not ranking.
  check on real OOD: median 11 s, max 28 s; locate median 0.8 s.
  Still 10/48 skill calls corrupted by a backtick after the file name (`check.py\`,positional_args:[`), mostly
  repeated in two tasks (pyjanitor_1741, great_tables_869).
- v09b fake-gold (CPU, scorer harness): OOD 44/44 (= v09), sound 69/71: rich_3930 (stand) and rich_4070
  (Pygments guesses "IPython" instead of "Python" in the hidden test; same gold patch also failed this way in the
  v05 and v07 fake runs and passed in v09's: environment flake). v09b queued for submission after the daily reset
  (scripts/submit_when_allowed.py retries every 10 min).

## 2026-10-22 night: offline analysis of v07 traces -> v10
- Time = tokens: 4.8 s per 100 completion tokens at concurrency 4; time-capped tasks produce ~9200 tokens, others
  ~5600. Steps above 1024 tokens are 7% of steps but 15% of all tokens (~48 s per task); thinking_budget is a hard
  cap on the thought (probe v06b: thoughts max ~4000 chars at 1024 vs 6500 at 2048), and truncated thoughts still
  ended in a tool call (4/4), edit rates unchanged -> thinking_budget 1024.
- **7 tasks of v07 sound made their first edit_file at call 29 and got "Tool call budget exhausted"**: 6 of them are
  exactly the 6 call-capped empty patches (fastapi_14306/14873/15800, rich_3470/4075/4076). v02 had 21 rejected
  edits. -> max_tool_calls 40. Time: if the 13 call-capped tasks ran to 8 min, mean 339 -> 365 s; with 15% fewer
  tokens ~310 s (v02 was 393 s and fit the 12 h).
- locate re-ranking experiments (path-mention boost, docs_src penalty, __init__ penalty, dotted-path boost):
  no change on the model-style query (public r1 72/128, r5 98/128; OOD r1 23/28, r5 27/28). Not pursued.
- Failed edits in v07: 13 "old_string not found" (literal \n from double-encoded reads), 8 budget-rejected,
  5 "identical old/new", 3 "occurs N times".
- v10 = v09b + max_tool_calls 40 + thinking_budget 1024 (+ prompt says 40 calls). Queued for the 00:00 UTC slot
  instead of v09b; fake-gold sound run on CPU pushed for mechanics. Needs a paired GPU run (OOD-B, sound) after
  the quota refresh on 2026-10-24 before trusting it.
- v10 fake-gold sound: 69/71, identical to v09b per task. Queued for the 00:00 UTC slot.
- Submitted v10 at 2026-10-22 11:48 UTC (ref 57523322); the overnight auto-submit never got a slot (gave up after 8 h).

## 2026-10-24: v10 exceeded the 12 h scoring limit -> v11 (6-minute cap)
- v10 (ref 57523322) finished COMPLETE with no score: "Your submission notebook exceeded the allowed runtime".
  Different failure from v09 (unhandled error). The rule (overview/code-requirements): 12 h for all patches,
  inclusive of sandbox setup, excluding patch validation. The user saw v07 take ~29 h end to end, so validation
  is roughly half of the wall time; v07 inference fit, v10 (40 calls, 8 min) did not. My own projection for
  v10 was 12.2 h at 365 s/task; the 15% token saving from thinking 1024 did not materialise.
- Cap simulation on recorded GPU runs (scratch cap_sim.py; a resolved task survives if its last edit_file
  was before the cap; duration = min(dur, cap + 25 s)):
  v07 sound-71 (28 resolved, mean 339 s): cap 360 s keeps 27/28, mean 301 s -> 10.0 h / 120 tasks;
  cap 300 s keeps 22/28, 272 s. v09 OOD-A (21): cap 360 keeps 19/21, mean 291 s. v05 sound: 24/26 at 360.
  v07 call-capped tasks reached call 28 at 175-374 s, so with a 360 s cap the extra calls (40) cost ~+8 s mean.
- v11_cap6 = v09b + max_time_minutes 6, max_tool_calls 40, thinking 2048 (v09b), prompt line "40 tool calls and
  6 minutes". Projected ~10.3 h on the hardest public set vs v07's 11.2 h projection that fit.
  GPU eval on sound-71 pushed (alexust/gemma-eval-v11-cap6-sound) to confirm duration and resolution before submitting.
- Full-129 composition (closest to the hidden set) explains v10: v02 full mean 394 s (projected 12.9 h at
  concurrency 4) scored, so the hidden run is a bit faster than the local projection. On the full set 33/129
  tasks were call-capped (28 calls) before the time cap; with 40 calls they run to the 8-min cap instead:
  v10-equivalent mean 435 s (+10% vs v02) -> over 12 h. v11-equivalent (40 calls, 6-min cap): v02 full 352 s,
  v03 full 358 s (-10% vs v02), v07 sound 310 s. Note: the user saw v02 also take > 12 h wall time; that wall
  time includes patch validation, which is excluded from the 12 h rule.
- v12 = v11 + thinking_budget 1024. v07 sound traces: 1582 agent steps, p50 125 / p90 749 / p95 1310 / p99 2101
  completion tokens; the 7% of steps above 1024 tokens hold 39% of all tokens, capping them at 1024 saves ~15%
  of tokens (= time) if the model does not compensate. Mean 6570 completion tokens/task = 328 s at 5 s/100 tok.
  GPU eval alexust/gemma-eval-v12-think1024-sound (sound-71) started 2026-10-24 15:05 UTC alongside v11.
  get_status (has time_seconds_remaining) was called once in 71 tasks; the harness budget_warning is call-based only.
- **v11 sound-71: 25/71, mean 311 s** (v07 28/71, 339 s; paired vs v07 +2/-5). 37 tasks hit the 6-min cap.
- **v12 sound-71: 31/71, mean 301 s** (paired vs v07 +4/-1, vs v11 +8/-2), projected 10.0 h on 120 tasks
  (v07 11.3 h fit the limit). Only 1 task ran past 380 s (664 s, a hung step). thinking 1024 did not hurt.
- Submitted v12 on 2026-10-24 19:09 UTC. Kaggle output download hung for 3 h on the full archive; use
  `kernels output --file-pattern ".*task_results\.jsonl"` first.
- **v12 on the LB = 0.12 (7/58)**, scored 2026-10-25 15:54 UTC (~21 h after submission, so inference fit the
  12 h limit). v02 0.15 (9/58), v07 0.10 (6/58): all three within the +-2-task noise band; local sound-71
  differences (24 / 28 / 31) do not show on the 58 public tasks.

## 2026-10-25: v12 LB 0.12 -> target 0.20; v13 = parallel scouts
- v12 sound-71 endings: 31 resolved (all submitted, median 14 calls, mean 244 s), 22 empty (ALL by the 6-min
  time cap, median 21 calls, no edit at all), 8 wrong submitted, 9 wrong time-capped, 1 call-capped. So a
  third of the tasks spend the whole 6 minutes reading and never edit; on the harder hidden set that share is
  probably larger. The scorer runs tasks sequentially, so vLLM serves one stream at a time: parallel
  sub-agents get extra tokens per wall-second almost for free.
- v13 design: root fixer (= v12 agent) whose first call is the AgentTool `scouts`, a ParallelAgent of three
  LlmAgents (issue-driven, test-driven, data-flow/siblings). Scouts have only run_skill_script with `locate`
  and a new `view` skill (file region / def name / grep) that keeps a shared budget in /tmp/.scout_budget.json
  (18 calls or 150 s, then every call returns a stop message). Each scout writes its report to state via
  output_key; the fixer's instruction ends with `{scout_a?}` `{scout_b?}` `{scout_c?}` (ADK templating,
  optional placeholders), re-rendered on every LLM call, so the reports appear in its system prompt after the
  tool returns. AgentTool (skip_summarization) returns only the last scout's text. ADK branch filtering keeps
  scout events out of the fixer's context; scouts see `{problem_description}` from session state.
  Budget: 60 calls, 6 min, 150 turns. v08 lesson (analyst ran 20+ calls): here the tools themselves refuse after
  the budget, which is the only hard bound available (no per-agent call limit exists in ADK/adk-submission).
- Harness facts: budget_warning is call-based only (fires at <=10 calls left when max_tool_calls >= 20);
  get_status exposes time_seconds_remaining but was called once in 71 tasks; the runner nudges a root agent
  up to 3 times when it stops without submit_patch; session state has problem_description and hints.
- Fake-mode CPU kernel alexust/gemma-eval-v13-scouts-fake8 checks the plumbing (compile, AgentTool over
  ParallelAgent, view skill inside sub-agents, output_key -> templating, patch extraction).
- Fake-mode results: fake8 8/8 gold patches applied through the new tree (scouts ran in parallel, view
  worked, output_key reports returned), but the view budget leaked across tasks: on Kaggle tasks run in a
  SubprocessSandbox on the shared host filesystem, so /tmp is NOT per task. Fixed: budget file lives in
  <workspace>/.git/scout_budget.json keyed by HEAD commit + .git ctime. fake4 re-check: 4/4, budget fresh in
  every task. GPU run alexust/gemma-eval-v13-scouts-sound (sound-71, concurrency 2 so that 3 scouts x 2 tasks
  = 6 streams stay close to the usual 4) started 2026-10-25 17:00 UTC.
- **v13 sound-71: 16/71 (v12 31), 43 empty, 50 time-capped.** The scouts phase took mean 214 s / median 205 s
  (min 43, max 353) in the 41 tasks where it returned at all; in 29 tasks the 6-min cap fired inside the scouts
  tool (no agent steps in the trace). Scouts ignored "6 calls": ~20 view calls per task, and the final report
  step alone costs ~60 s (1024 thinking + 500-token report). Where the scouts did return, the fixer resolved
  16/42 = 38%, no better than v12's 44%. Parallel exploration is dead: Gemma's ~10 s per step makes any
  multi-step sub-agent cost minutes, and the slowest scout gates the fixer. Not a candidate.
- **Ceiling finding:** over 7 sound runs (v02..v13) the union of resolved tasks is 35/71; 36 sound tasks were
  never resolved by any version, 29 were resolved 3+ times, 11 in all runs. v12 (31) is already near the
  pass@7 union (35), so prompt/budget work cannot add more than ~3 tasks locally; the hidden-set gap is the
  model, not the harness. LB 0.20 = 12/58 needs a different model behaviour, i.e. a LoRA.

## 2026-10-25 evening: trace study of public runs -> context compaction is the hidden tax (v14)
- The scorer (and our eval kernel, same EventsCompactionConfig) compacts the ADK session when the prompt
  reaches 14,336 tokens: all but the last 5 events are replaced by a Gemma-written generic summary
  ("summarize the conversation...", LlmEventSummarizer default prompt), including the task prompt with the
  issue text. Detected in traces as a prompt_tokens drop > 2000 between consecutive steps.
- Frequency: v07 70/71 tasks, v12 69/71; 1.4 compactions per task. Cost: the step after a compaction takes
  a median 40 s instead of 5.5 s (the summarizer is an extra full-context LLM call) -> ~57 s per task, 16%
  of the 6-min budget. v07: when the first compaction came before the first edit, 2/17 resolved; after the
  first edit, 25/39. Median first edit at step 9, median first compaction at step 12 (p25 step 9).
- Token accounting (806 steps): prompt growth per step = tool output + previous completion tokens
  (corr 0.95): thoughts are re-sent every turn (include_thoughts true). Baseline prompt 4.8k tokens
  (system 2k + harness task prompt + tool schemas). Mean completion 277-305 tokens/step, tool output ~340,
  so ~750 tokens/step -> threshold at ~12 steps. locate output median 4.1k chars, read_file 1.9k.
- adk-submission supports include_thoughts: false explicitly (install_litellm_reasoning_patch: thinking stays
  on, thought parts are dropped from history and reasoning_content stripped from outgoing messages). The
  "include_thoughts essential" note was community hearsay, never measured by us.
- v14 = v12 + (a) issue text inside the system instruction via {problem_description} / {hints?} so the spec
  survives compaction, (b) include_thoughts false (~440 tokens/step -> compaction only after ~22 steps),
  (c) locate SHOW_CHARS 4500 -> 3000, (d) compact prompt (6.5k chars) with "edit within 8 calls, context is
  summarized after ~12". GPU run alexust/gemma-eval-v14-nocompact-sound started 2026-10-25 ~22:10 UTC.
- v12 wrong patches (17): 14 touch a gold file. Near misses (gold +1..+4 lines) are underspecified by the issue
  text, not fixable by rules: fastapi_14479 (agent copied the old message from the issue traceback, the gold
  reworded it and the hidden test asserts the new wording), rich_3471 / rich_3944 ("Fixes #NNNN" only),
  fastapi_14258 (gold uses assert, agent raised FastAPIError; issue text does not say), fastapi_13920 (helper
  added but not wired into analyze_param). The sound-71 "never resolved" set is dominated by such tasks.

## v14 nocompact: 27/71 (v12 31/71) — thoughts dropped from history cause loops

sound-71, concurrency 4, 2026-10-25 20:30–22:40 UTC. Paired vs v12: +1 / -5 (net -4).
mean dur 292 s (v12 301), timeouts 30 (31), empty patches 26 (23), no-edit tasks 24 (22).

Compaction did fall: 0.54/task vs 0.92, tasks with a compaction 27 vs 55, prompt growth per
step 539 vs 753 tokens. But resolution fell with it. Cause found in the traces: with
include_thoughts: false the model repeats identical failed calls.

| run | tasks with >=3 identical consecutive calls | repeated calls / all calls |
|---|---|---|
| v12 | 8  | 60 / 1437 |
| v14 | 15 | 239 / 1507 |

Examples: rich_3067 ran the same broken python -c command (a backtick inside double quotes,
bash "unexpected EOF") 27 times in a row; rich_3676 the same repro heredoc 12 times;
fastapi_14258 19 times; rich_4070 24 times. 4 of the 5 lost tasks never edited at all.
Without its own thoughts in history the model has no record of "this failed, try differently":
the history is bare function calls with identical error results, and at temperature 0.2 the
next sample is the same call again. The prompt's "after a second failure use a different tool"
is not enough on its own.

Next (launched 2026-10-26 ~00:20 UTC, both on sound-71):
- v15_thoughts = v14 with include_thoughts: true (isolates the other v14 changes: issue text in
  the system prompt, compact prompt, locate SHOW_CHARS 3000).
- v16_temp07 = v14 with temperature 0.7 (loop-breaking without re-sending thoughts).

## v15 / v16 results (2026-10-26 ~01:30 UTC): the v14 family is worse than v12 on every axis

| run | change vs v14 | resolved | timeouts | no-edit | loop tasks | repeats | compactions/task | locate used |
|---|---|---|---|---|---|---|---|---|
| v12 | (baseline) | 31/71 | 31 | 22 | 8 | 60/1437 | 0.92 | 71/71 |
| v14 | issue in system prompt, compact prompt, locate 3000, thoughts dropped | 27/71 | 30 | 24 | 15 | 239/1507 | 0.54 | - |
| v15 | v14 + include_thoughts: true | 25/71 | 36 | 26 | 5 | 36/1438 | 0.86 | 48/71 |
| v16 | v14 + temperature 0.7 | 22/71 | 35 | 22 | 14 | 274/1624 | 0.45 | - |

Paired vs v12: v15 +1/-7, v16 +2/-7.

Findings:
1. Loops are caused by dropping thoughts from history, confirmed both ways: thoughts back (v15)
   -> 5 loop tasks / 36 repeats, the fewest of any run; temperature 0.7 without thoughts (v16)
   does not break the loops (14 tasks / 274 repeats). include_thoughts: false is dead.
2. The v14 prompt rewrite itself costs ~6 tasks (v15 vs v12, 7 losses / 1 win). The visible
   mechanism: locate was called in only 48/71 tasks (v12: 71/71). The compact PROCEDURE
   ("First call: locate") is weaker than v12's wording, and the model wanders instead; the lost
   tasks mostly never edited (5 of 7) while making fewer, slower steps.
3. Compaction is a cost, not the bottleneck: v14/v16 halved it and lost tasks anyway.

Decision: v12 stays the best validated bundle (31/71, LB 0.12 / pending redraw). The
"less context" direction is closed. GPU quota after tonight ~26.5 h of 30 (resets Saturday
00:00 UTC), not enough for another sound-71 run this week.

## LoRA plan (2026-10-26, user go-ahead received)

Data: successful trajectories from our own runs (rejection-sampling SFT). scripts/sft_extract.py turns
ATIF traces into OpenAI-style messages (reasoning_content = thought parts, tool_calls, role tool
results); 95 trajectories over 37 tasks after keeping the 3 shortest per task. Rendering with the
real Gemma 4 chat template (research/lora/hf_tokenizer, from the unsloth mirror) and the exact tool
declarations the harness sends (scripts/dump_tools.py -> research/lora/tools.json, 10 tools incl.
the SkillToolset's list_skills/load_skill/load_skill_resource/run_skill_script):
- one model turn per trajectory: <|channel>thought ... <channel|><|tool_call>call:NAME{json}<tool_call|>
  <|tool_response>response:NAME{value:<|"|>...<|"|>}<tool_response|> ... <turn|>
- loss mask: 1 inside the model turn except tool_response spans (research/lora/sft_render.py)
- tokens median 11.3k, 82/95 <= 16k
- THINK=1 (thoughts kept, enable_thinking on): 41 examples (v14/v16 rows have no thoughts; 17 too long)
- THINK=0 (thoughts stripped, enable_thinking off): 91 examples. Choice depends on v17 (no-think) result.
Training: research/lora/kernel/train.py, HF Transformers + PEFT on the bf16 google/gemma-4-31b-it
(Kaggle Transformers/gemma-4-31b-it/1), 4x L4 device_map=auto, gradient checkpointing, chunked
CE (262k vocab), rank 16 alpha 32 lr 1e-4 cosine, 2 epochs, accum 4, max_len 16384.
Data on Kaggle: dataset alexust/gemma-sft-traj. Serving check first: v18_lora_smoke = v12 + a
zero-effect rank-8 q_proj adapter named with HF PEFT keys (base_model.model.model.language_model.
layers.N...), 2 tasks, to verify vLLM loads a LoRA onto the qat-w4a16 base. Quota: train on
Saturday after the weekly reset (training est. 3-4 h wall = 6-8 h quota, then OOD-45 + sound-71 evals).

## v17 nothink: 18/71 — thinking off is dead

v12 with thinking_budget 0 and "write one or two sentences before each call" as memory. Fast (mean
191 s, median 28 calls, 12 tasks hit the 80-turn budget) but 1633 of 2758 calls repeat the previous
call verbatim; the visible notes were mostly empty. Paired vs v12: +1/-14. Thoughts are the model's
working memory; neither hiding them (v14) nor removing them (v17) works. Final config stays v12
(thinking on, thoughts in history) and the LoRA data is rendered in that mode.

LoRA data v2: thinking-on runs only (v02, v03, v05, v07, v11, v12, v15), up to 6 trajectories per
task: 170 trajectories over 38 tasks; 133 fit in 20,480 tokens (median 14.3k). Dataset
alexust/gemma-sft-traj updated. Training moves to RunPod (user budget $20/week): QLoRA (nf4 base,
QUANT=1) on a 48 GB card, est. $2-4 per run; research/lora/runpod/bootstrap.sh.

## LoRA serving smoke (v18_lora_smoke, 2026-10-26 12:21 UTC): vLLM loads a PEFT adapter on the qat-w4a16 base

v12 + zero-effect rank-8 q_proj adapter `zero` (HF PEFT key names
base_model.model.model.language_model.layers.N.self_attn.q_proj.lora_{A,B}.weight, bf16), 2 tasks.
vLLM started (adapter discovered, max_lora_rank 8), traces show model_name "zero" for every step,
14 + 25 tool calls served without an error. Both tasks timed out at 6 min as they usually do.
So: the harness routes the agent to the adapter, and vLLM accepts the HF-style key names on the
compressed-tensors base. Adapter weights travel to the eval kernel via the dataset
alexust/gemma-lora-adapters as flat <name>.adapter_config.json / <name>.adapter_model.safetensors
(make_eval_kernel --adapters-dataset). For the real submission they go into submission.zip under
adapters/<name>/ (size budget 3 GiB; rank 16 on all 7 projections ~ 250 MB).

## RunPod training, day 1 (2026-10-26 evening UTC): memory on 48 GB, chunked attention

L40 48 GB, QLoRA: every example OOMed. Diagnosis with memtests (research/lora/kernel scratch):
4-bit base is 17 GB, but attention on Gemma 4 goes through the sdpa *math* path (global layers
have head_dim 512 with 4 KV heads, sliding layers head_dim 256 with bool masks), materializing
32 x T x T scores in fp32 per layer: ~16 GB at 8k, 100 GB at 20k. flash-attn 2.8.3 refuses
head_dim 512; flex_attention fails on L40 (triton resource limit). A bigger GPU alone would not fix 20k.
Fix: research/lora/kernel/chunked_attn.py registers attn_implementation "chunked": queries in
chunks of 1024, each chunk's sdpa recomputed in backward (torch checkpoint), keys sliced to the
causal/sliding range. Verified: identical to transformers' sdpa_attention_forward on synthetic
masks (max diff 1e-3 bf16), layer-0 divergence on a real trajectory 0.0003 growing only by bf16
accumulation (two sdpa runs are bit-identical, sdpa vs sdpa-math differ as much as chunked).
Plus torch.autograd.graph.save_on_cpu for the checkpointed activations. Result on L40 QLoRA:
8k 26.5 GB / 36 s, 20k 39.8 GB / 116 s per example.
User then allowed pricier GPUs: moved to RTX PRO 6000 Blackwell 96 GB ($2.49/h, Secure) to train
in bf16 (QUANT=0), no nf4-vs-QAT mismatch and faster. L40 pod deleted (~$1.3 spent).

## Training run 1 started (2026-10-26 19:40 UTC), pod sy7dbb0o0g5l77 (RTX PRO 6000 Blackwell 96 GB, EUR-IS-2, $2.49/h)

Second pod (zz6zvlh22nqcf7) had broken egress (pypi.org and every mirror unreachable, HF flaky) and was
deleted; the third pod with dataCenterIds preference EUR-IS-2 has a clean network (pypi 0.25 s).
Config: bf16 base, LoRA r16 a32 on q/k/v/o/gate/up/down of the 60 text layers (122M params),
lr 1e-4 cosine, 2 epochs over 133 trajectories (think-on, <= 20,480 tokens), accum 4, chunked
attention + CPU-offloaded checkpoints. Speed: 11k tokens 26 s, 16.5k 43 s -> ~2.5 h, ~$6.5.
First losses 0.30, 0.26 (the model already likes its own successful trajectories; SFT sharpens them).

## Scorer stack (from the Kaggle wheelhouse, 2026-10-26): vllm 0.19.1, transformers 5.13.1, torch 2.10 (cu128), google-adk 1.36.1, swegemma 0.2.11, adk-submission 0.2.13
RunPod eval env mirrors it: /workspace/evalenv (venv) with those wheels force-installed by run.py, plus
litellm, pytest, pytest-timeout==2.1.0, typer and build backends (the Kaggle image has them; the task
sandbox venvs inherit the host python, so gold mode failed with "No module named pytest" until added).
Gold mode on the pod: 2/2 resolved, tests run in 4 s. Eval scripts: /workspace/run_v12.py and
/workspace/run_lora.py (sound-71, concurrency 6); the adapter is staged as
/kaggle/input/datasets/alexust/gemma-lora-adapters/v1.* by /workspace/after_train.sh.

## v12 redraw scored 0.10 (2026-10-26 ~17:30 UTC)
v12 public draws: 0.12, 0.10. v02's 0.15 stays the best public. v12's true public rate is ~6-7/58.

## Night of 2026-10-26: three pods in parallel (user topped up the balance)
- pod A sy7dbb0o0g5l77: training run 1 (2 epochs) -> then LoRA epoch-2 arm on sound-71 (run_lora.py)
- pod B coezet1g2dhgfb: baseline v12 on sound-71, same GPU (run_v12.py); env copied pod-to-pod
- pod C hebvtfqk06rjyz: LoRA epoch-1 checkpoint arm on sound-71 (adapter_ep1 copied from pod A)
All three on RTX PRO 6000 Blackwell 96 GB, concurrency 6, so timing conditions match across arms.
Per-task-10 data variant prepared (research/lora/sft_messages_c10.jsonl: 142 usable examples vs 133),
not trained yet.

### 2026-10-26 evening: three-pod plan collapsed to one pod

- Pods B/C (RTX PRO 6000, same DC as A) could not be fed from pod A: RunPod pods cannot reach each other's
  public IP:port (TCP connect times out in both directions, no shared private network between pods), so the
  58 GB environment copy never started. Copying through the Mac would take hours; a fresh bootstrap on each pod
  needs the Kaggle token (user-only) and ~1 h of paid time per pod. Deleted B and C (~15 min idle each, ~$1.3).
  Also: zsh does not word-split an unquoted `$SSH` variable, so driver loops must be bash scripts, not inline zsh.
- Balance after deletion: $19.30, burn $2.51/h (pod A only). Pod A: training ex ~110/266 at 20:45 UTC,
  loss 0.09-0.15, 81 GB, finish ~22:15 UTC, then `after_train.sh` runs the epoch-2 LoRA arm on sound-71
  (concurrency 6, ~2.5-3 h, ~$7). Baseline reference = Kaggle v12 draws (31/71 sound, 25-31 band) unless budget
  allows a pod baseline afterwards (~$7). v12 resubmission scored 0.10 (LB: v02 0.15, v12 0.12/0.10).
- 22:11 UTC training done (266 examples, 2 epochs, final losses 0.05-0.15; adapter 467 MB, 820 tensors, sha256 2ebf6780...).
  Fetched to research/lora/adapters/v1/adapter and copied into submissions/v19_lora_v1/adapters/v1; packed zip 452 MB.
- First LoRA arm on pod A failed silently: every model call raised `cannot import name 'CacheableResult' from mcp.types`
  (litellm 1.106.4 vs mcp 1.30.0 pinned by google-adk). Gold mode never calls the model, so the earlier 2/2 gold check did
  not cover this. Fix: `pip install -U mcp` (2.3.0) in evalenv; harness imports still fine. Arm restarted 22:27 UTC.

### 2026-10-26 late: adapter v1 is broken by a rendering bug (root cause found)

- The pod LoRA arm (restarted 22:27 UTC) resolved 0/63 before I killed it: every task timed out with 0 tool calls.
  Traces show the adapter's tool calls arrive with quotes inside keys and values, e.g.
  `{"\"file_path\"": "\"locate.py\""}` — the tools then reject the arguments ("Argument 'skill_name' is required"),
  the model retries until the 6-minute timeout, and swegemma counts none of it as tool calls.
- Raw probe via /v1/completions (skip_special_tokens=false), same prompt, three models:
  base emits `call:run_skill_script{file_path:<|"|>locate.py<|"|>,positional_args:[<|"|>...<|"|>],skill_name:<|"|>locate<|"|>}`;
  v1 and ep1 emit `call:run_skill_script{"file_path": "locate.py", "positional_args": [...], "skill_name": "locate"}` (JSON).
  Thoughts, tool choice and timing of the adapters look healthy otherwise.
- Cause: sft_extract stores `function.arguments` as an OpenAI JSON string; the Gemma 4 chat template renders a *mapping*
  in the native DSL but passes a *string* through verbatim (template comment: "Prefer passing arguments as a mapping").
  So all 133 training trajectories taught JSON-quoted arguments. Fix in sft_render.prepare_messages: json.loads the
  string into a dict. Re-rendered calls now match the base model's format byte for byte, and all 15 calls of the first
  trajectory round-trip through vLLM's `_parse_gemma4_args` (vllm 0.19.1) to the original dicts.
- Kaggle submission 57680204 (v19 with the broken v1) will score ~0; nothing to do about it (slot used on 10-26).
- Training run 2 started ~23:55 UTC on pod A (same hyper-parameters, OUT=/workspace/adapter2, log train2.log).
  Balance $11.3 at start, $2.51/h: training ~$6.3, leaving ~$5 (~2 h) for the eval of v2; a $10 top-up would fund
  the full 71-task eval plus a pod baseline.
- Side finding: vLLM's chat endpoint returns empty `reasoning_content` for the base model too (reasoning parser), so
  ADK sees thoughts only via the content/thought channel it already uses; unchanged from Kaggle behaviour.

### 2026-10-27 night: adapter v2 (run 2, DSL arguments fixed) — 12/71 on the pod, second rendering bug found

- Training run 2 finished 02:34 UTC (135 examples ≤20480 tokens, 2 epochs, 68 optimizer steps, losses 0.06-0.13,
  2 h 36 min). Adapter fetched to research/lora/adapters/v2/adapter (489,840,816 bytes). LoRA arm on sound-71
  (concurrency 6, RTX PRO 6000) ran 02:36-03:37 UTC: **12/71 resolved (0.169)**. Results in
  runs/v20-lora-v2-pod/results (task_results.jsonl + 71 traces).
- Tool-call format is fixed: calls arrive as proper dicts, 23/71 tasks produced a patch, 12 resolved
  (fastapi_14794, 14786, 14492, 14372, 5077, rich_3718, 3882, 3894, 3676, 3454, 3067, 3006).
- Failure split: 30 tasks `litellm.ContextWindowExceededError` with tool_calls=40 after only 2-4 LLM calls,
  20 session timeouts, 4 tool-call budget, 17 clean finishes.
- **Root cause 2: the `<|tool_response>` stop token was masked out of the loss.** generation_config.eos_token_id is
  [1, 106, 50]; after `<tool_call|>` the model must emit `<|tool_response>` (id 50) and the server stops there.
  sft_render masked the whole `<|tool_response>…<tool_response|>` span including the opening token, so the adapter got
  no supervision on the one token that ends a tool-call turn. Symptom in traces: one response with 283 identical
  `read_file` calls, completion_tokens 8192 (max_output_tokens), 258 s. Raw probe on a real second-turn prompt
  (fastapi_15661 after the first grep, n=6 samples, temperature 0.2): adapter v2 → 2/6 run away (68 and 15 calls,
  finish=length), 3/6 emit an empty thought; base → 6/6 stop after one call with a 440-620-char thought.
  The runaway generations also hog the GPU, which explains many of the 20 timeouts in the concurrent tasks.
- Fix: sft_render.render now keeps mask=1 on the opening `<|tool_response>` token (verified on 40 rows: 744/744
  stop tokens trained, previous token `<tool_call|>` trained, following token masked). Needs training run 3.
- First-turn behaviour of v2 is clean (DSL call, finish=stop, 159 tokens); with the prior thought removed from the
  history both base and adapter answer with an empty thought, so the harness-side history rendering is not the
  difference.
- Pod A deleted 03:46 UTC after fetching results and probing; RunPod balance $1.53, no pods. Kaggle 57680204
  (v19, broken v1) still pending; it blocks the next submission until it scores (~19:30 UTC). v2 (12/71) is not
  worth a submission slot; v12 remains the best validated bundle.
- Cost of a v3 cycle on one RTX PRO 6000 ($2.51/h): fresh bootstrap ~0.7 h, training ~2.6 h, LoRA arm ~1.1 h,
  optional v12 baseline arm ~1.1 h (fair comparison on the same hardware; v12 Kaggle = 31/71) → ~$14-17;
  without the baseline ~$11-12.
- Ready for the v3 cycle: bundle skeleton submissions/v21_lora_v3 (v12 + `adapter: v3`), pod eval script
  runs/v21-lora-v3-pod/kernel/run.py (sound-71, concurrency 6, adapter staged as v3.*), driver
  research/lora/runpod/run3_chain.sh <ip> <port> (training bootstrap + eval bootstrap in parallel, then train → fetch →
  LoRA arm → results in runs/v21-lora-v3-pod/results). Needs: pod create, `runpod_lora.py upload`, user-copied Kaggle token.

## 2026-10-27 — adapter v3 (stop-token fix) on the pod: 31/71, equal to v12

`runs/v21-lora-v3-pod`: 31/71 = 0.437, exactly v12's 31/71 on Kaggle (28 tasks in common, 3 each way: v3-only
fastapi_5077, rich_3278, rich_4075; v12-only fastapi_14616, rich_3454, rich_3676). The stop-token fix works: no runaway
(tool_calls median 19; the six 40-call tasks have ≤4 repeats of any call) and no ContextWindowExceeded. v3 is more
efficient than v12 on the same budget: 23 six-minute timeouts vs 31, 16 empty patches vs 23, mean task duration
261 s vs 301 s, 55.7 min wall for 71 tasks at concurrency 6. Pre-check (`runs/v21-lora-v3-pod/precheck.txt`): 6/6
clean stops. Conclusion: self-distillation on 38 unique tasks reproduces v12 but does not beat it; more unique
tasks are needed (harvest: OOD-45 at t0.2 + the 36 unsolved sound tasks ×3 at t0.7 → `h01-harvest-t07-podhard`).
Submission `submissions/v21_lora_v3` packed (453 MB zip) for the LB after 57680204 scores.

## 2026-10-27 — harvest for v4: OOD-45 38/44 with v12, unsolved-36 at t0.7 gives 1+2

- `runs/v12-think1024-podood` (OOD-45, v12, t0.2, pod): **38/44** (urllib3_5279 skipped on py3.12), 1 timeout. The
  OOD tasks are much easier than sound-71 (small repos, short patches: median 9 calls). First attempt died because the
  copy staged from the Mac lacked `wheels/` (2 GB) and 15 snapshots; `ood_fetch.sh` downloads the full 5.3 GB dataset
  on the pod (needs the user's token) and checks SHA256SUMS minus dataset-metadata.json.
- `runs/h01-harvest-t07-podhard` (36 never-solved sound tasks, t0.7): s1 1/36 (rich_4075, already solved by v3),
  s2 2/36 (rich_3180, rich_3506). s3 cancelled: ~1 new task per $1.5 pass is not worth it.
- Dataset v4 = sft_extract over all real-agent runs (incl. v09 OOD-A, v13-v17, v20, v21, s1, s2, OOD pass) with
  `scripts/sft_filter.py` (thought-only rows, then the N shortest per task). v3's set had 38 unique tasks / 135 usable.

## 2026-10-27 — adapter v4 (70-task dataset): 30/71. LoRA self-distillation is at its ceiling

`runs/v22-lora-v4-pod`: 30/71 (v3 31, v12 31; 28 in common with v3; union of the three = 35). Pre-check 6/6 clean.
The adapters change behaviour (empty patches 9 vs 16 vs 23, mean duration 250 vs 261 vs 301 s) but not the number
of correct patches. Adding 32 OOD-45 tasks (16 unseen repos) did not help on the sound-71 set. Conclusion: training
on the model's own successful trajectories (rejection-sampling SFT) reproduces v12's level and no more; stop here.

**Public LB distribution (2026-10-27, 3941 teams):** 0.24 x5, 0.22 x47, 0.20 x209, 0.18 x551, 0.17 x669,
0.15 x568, 0.13 x395, 0.12 x323. The 1220-team mass at 0.17-0.18 is almost certainly the unmodified public
baseline. We never submitted it (v01_public_baseline: graph tools, 8 min / 28 calls / thinking 4096); all our
submissions were modified bundles and scored 0.10-0.15. The local sound-71 ranking (v12 31 vs v02 24) does not
transfer to the hidden set. Next: submit v01 unchanged as the anchor, then small changes on top of it with its
budgets kept.

**Correction (2026-10-27 evening):** v01_public_baseline is NOT the organizers' baseline; it is the public
"budget-fit" bundle (flexonafft v2 / verracodeguacas, 8 min / 28 calls / thinking 4096). The organizers' sample
submission (data/sample_submission) is a 1-minute / 10-call dummy with sample LoRA adapters. The public notebook
honghanhhh/gemma-4-baseline-lb-0-24 ("v6, prompt-only edits on the 0.22 config", LB 0.24) ships a bundle that is
byte-identical to our v01 except one prompt line (`git status --short && git diff` before submit_patch); its author
reports that lowering the budgets scored 0.13, matching our v12 draws (0.12/0.10 at 6 min). Our v02 (v01 minus the
graph tools in agent.yaml) scored 0.15 on 2026-10-18. Conclusion: keep the 8-min/28-call/thinking-4096 budgets;
the 6-min cap we adopted to fit 12 h cost ~5 tasks on the hidden set. Bundle copied as submissions/v23_public_lb024
(submit after 57680204 scores).

**LB submission errors found via the API (2026-10-27):** 57487659 (v09, 2026-10-21) "unhandled error while
rerunning" (never scored); 57523322 (v10, 2026-10-22) "exceeded the allowed runtime" (12 h). So the scored
history is: v02 0.15 (8 min / 28 calls / thinking 4096, no skills), v07 0.10 (8 min / 28 calls, thinking 2048,
timeout 90 s, locate+check skills, first-call prompt), v12 0.12 / 0.10 (6 min / 40 calls / thinking 1024).
Every modification we made scored below v02 on the LB, while the local sound-71 numbers went up (24 → 28 → 31).
The public bundle equal to v01 (v02 + the three graph tools listed) reports 0.22-0.24.

## 2026-10-27 — audits (two passes) of the whole pipeline: what misled us

1. **Concurrency.** Local kernels ran 4-8 tasks in parallel on one GPU; the scorer (starter notebook, inference.py)
   runs tasks one at a time. The per-task time budget is agent wall-clock, so vLLM queueing inflated local
   timeouts (31-37/71 time-capped). The 6-min cap, thinking 1024 and "edit early" prompts were tuned to that
   artefact. Benchmarks must run at low concurrency, or with a measured inflation factor (12-task calibration).
2. **LB noise.** Identical bundles draw 7-13/58 (NOTES "Community evidence"); our 0.10/0.12/0.15 draws and the
   public 0.22/0.24 are within noise of one config family. Never rank on a single draw.
3. **12 h limit** is all-or-nothing (v10 died). pull_eval.py projects from duration_seconds (includes setup and
   Phase 2 verification, measured under concurrency) — wrong quantity twice. Project agent-only time + capped share.
4. **Oracle labels** (sound 71) came from a subprocess stand on Kaggle host python 3.12; Stage 2 on the scorer is
   docker python 3.13-slim, 2 vCPU / 4 GiB, 300 s. Membership may differ by a few tasks (unverifiable without docker).
5. **sound105 fix**: in the subprocess backend the sandbox venv inherits the harness env (`_host_env.pth`), so
   installing inline_snapshot + dirty_equals into evalenv made 30 fastapi tasks sound (gold 30/34, empty 0/30).
   On the official scorer those tasks stay unsolvable (the wheelhouse lacks the packages).
6. **Prompt facts wrong in the anchor v23**: "scratch files in /tmp" (write_file rejects /tmp: path traversal;
   v12 fixed it, v23 did not), "automatic failure" for touching tests (actually stripped silently), graph tools
   declared but forbidden. Candidate small change for v24: scratch via run_command heredoc under /tmp.
7. **v12/v07 prompt claim "tool results are JSON-encoded twice" is false** (one layer; trace JSON added the second).
8. **check.py orphans**: under the subprocess backend a SIGKILLed check leaves its start_new_session jobs alive
   (CPU for the next sequential task). Drop start_new_session if skills return.
9. **SFT**: trained on uncompacted contexts while serving compacts at 14,336 tokens (46/170 rows); nudge user
   turns trained as model output (3/170). Fix before any further LoRA.

- 2026-10-27 20:54 UTC: submitted **v24_tmpfix** (57712978) = public 0.24 config with the /tmp write_file
  instruction corrected; scoring ≈ 21 h. v19 (adapter v1) scored 0.00 as expected. Local: v23 baseline on
  sound105 running on the pod (concurrency 3), then a 12-task concurrency-1 calibration, then v24 on sound105.

## 2026-10-27 22:40 UTC — v23 (public 0.24 config) on sound105, concurrency 3: 33/101
- fastapi 21/59, rich 12/42; sound-71 subset 25/71 (v12/v4 had 31/30 on the same 71 but with a 6-min cap and higher concurrency, so not comparable); fixed-30 subset 8/30.
- 160 min wall at c3; median task 242 s; 13 timeouts (0 resolved), 54 tasks hit the 28-call cap (11 resolved, 16 with no patch), 36 finished within budget (22 resolved = 61 %).
- Where the calls go in the capped group (per task): run_command 15.6, read_file 11.0, edit_file 3.5; first edit at call 22 (median) vs 10.5 in the normal group; 420 repeated read_file calls on the same path over 54 tasks (read_file returns 150 lines, so the model pages through whole files, and after context compaction at 14336 tokens re-reads them); 25 `grep -r X .` whole-repo searches (fastapi docs/ has dozens of translations).
- => v25_callsaver: v24 prompt + (a) never read_file without start_line/end_line, grep -n first, ~60 lines around the hit, never page or re-read; (b) search only the package dir, never `grep -r . `; (c) "count your calls" line. Config/sampling unchanged.
- Pre-flight for v25 (user rule): pack+validate OK (4 files, 4417 B); harness-loaded instruction identical to prompts/system.md (8060 chars); kernels embed the bundle byte-identical; kernel code identical to the v23 kernel except RUN; smoke on 2 capped tasks (fastapi_15589, rich_4070) at c1 before the full run. Cost plan: calibration tail ~$1, smoke ~$0.6, full 101 @ c3 ~165 min ~$7; balance $15.81 at 22:38 UTC -> ~$7 left.

## 2026-10-27 23:00 UTC — second audit (pre-flight of v25), findings
- eval_watch.sh did not stop an earlier driver before `rm -rf /kaggle/working/*`; two drivers share results/task_results.jsonl and the older save_results() rewrites it with only its own rows. It also printed "eval finished" after a crash and never fetched patches/log. -> research/lora/runpod/eval_watch2.sh: refuses to launch while any /workspace/run_*.py is alive (guard in its own ssh call so it cannot match itself; dry-tested), DONE detected anywhere in the log, DONE vs CRASHED reported, whole results dir + pod log fetched. The old file is left untouched because a running watcher was executing it.
- eval_bootstrap.sh does not install litellm/google-adk/mcp etc. (comment only); a fresh pod would die at `import litellm`. Only matters if the pod is replaced.
- Graph tools declared in agent.yaml make the harness append "Code Intelligence Tools ... use these tools" to every task prompt, contradicting system.md line 9; 0 graph calls in 172 traces, so only tokens. Candidate for a later variant, not changed in v25 (one variable at a time).
- Protected files are broader than the prompt says (pyproject.toml, setup.cfg, tox.ini, test/ and testing/ dirs) and stripped silently. Rare; noted.
- Clean: v25 kernels embed the bundle byte-identical; EvalConfig (compaction 15/2/14336/5, cache 2048/1800/10, budgets from eval_config.yaml, subprocess sandbox, verification 300 s) matches the scorer README; all prompt claims about read_file/write_file/edit_file/submit_patch/budget exhaustion verified against vendor code; concurrency 3 is safe for sandbox isolation.
- Pod check 22:45: vLLM healthy, GPU 89/98 GB, disk 18 GB free (model + copy), no orphan sandboxes, uploaded kernels md5 = local.

## 2026-10-27 23:06 UTC — concurrency calibration (v23, same 12 tasks, c1 vs c3)
- Resolved 6/12 in both. Seconds per tool call (median): c3 9.0, c1 6.4 -> c3 inflates per-call latency ~1.4x. Session timeouts: c3 3/12, c1 1/12 (rich_3506 timed out at c3 and was resolved at c1).
- So the c3 numbers understate the sequential scorer slightly via extra timeouts (13/101 at c3, probably ~5 sequentially). Arms compared at the same c3 stay comparable. 12 h check: c1 median 179 s/task -> ~6-8 h for 120 tasks, inside the limit.

## 2026-10-27 23:35 UTC — v25 smoke + final v25 change, full run launched
- Smoke (2 tasks, c1): fastapi_15589 resolved (v23: not, 28 calls) in 22 calls, all 8 read_file calls ranged, first edit at call 18; rich_4070 not resolved (as v23).
- rich_4070 showed a separate failure: 18 edit_file calls answered "mandatory input parameters are not present: old_string" — the model garbles the Gemma tool-call string delimiters when new_string contains triple quotes/backticks, then resends the same call. In v23 on 101 tasks: 96 such failures in 13 tasks (84 edit_file, 9 write_file, 3 read_file). These do not count toward the 28 calls but cost generation time and context. The heredoc Python fallback works (succeeded first try in the same trace).
- Added to v25 (step 3): on that error do not resend, switch immediately to the Python heredoc replacement. Final v25 prompt 8397 chars; pack/validate OK; loaded instruction identical; kernel bundle byte-identical; kernel code identical to v23 kernel; md5 pod = local. Balance $13.51 before launch, run ~2.7 h ~$7.

## 2026-10-28 02:03 UTC — v25 on sound105 (c3): 36/101 vs v23 33/101
| | v23 | v25 |
|---|---|---|
| resolved | 33 | 36 |
| fastapi / rich | 21 / 12 | 24 / 12 |
| sound-71 subset / fixed-30 | 25 / 8 | 27 / 9 |
| 28-call cap / timeouts | 54 / 13 | 46 / 8 |
| empty patch | 21 | 26 |
| median / mean duration s | 242 / 277 | 212 / 252 |
| wall | 160 min | 145 min |
- Discordant pairs: v25-only 9, v23-only 6 -> +3 is ~0.8 sigma, not significant on its own, but every efficiency metric moved the right way.
- Cost of the change: 26 empty patches, all never-edited and all capped/timed out; in that group 11.3 read_file per task (10.5 ranged) and ~3 submit_patch calls on an empty tree. Small ranged reads make some tasks read in more pieces and never reach an edit. Next lever: a hard "edit by call 12" enforcement for this group (e.g. a get_status-style check, or wider ranges ~100 lines).
- Garbled edit_file calls: v23 96 in 13 tasks -> v25 61 in 14 tasks (rule helps partially).
- Pod lqsm5j31no532w stopped 02:10 UTC after results fetched (container disk wiped; user will use a network volume next time). v25 zip verified byte-identical to the tested kernel bundle; auto-submit queued for when v24 (57712978) finishes scoring.

## 2026-10-29 00:03 UTC — v24 scored 0.17; v25 submitted
- v24 (57712978, public 0.24 config + /tmp line) = 0.17 public (~10/58); scoring took ~27 h. Same config family scored 0.24 for the notebook author -> LB draw noise, as predicted (typical 0.17-0.22).
- v25 submitted automatically at 00:02 UTC 2026-10-29 (57752068); the 2026-10-28 slot was blocked by the pending v24.

## 2026-10-29 — v26_editearly prepared (not run yet, waiting for a balance top-up)
- Diagnosis of v25's 26 never-edited tasks: median read span 31 lines (prompt asked ~60); example fastapi_15280 spent ~10 calls finding where a huge docstring-heavy function ends, then a Python edit script failed silently; repeated submit_patch calls happen only after the budget is gone (they do not count).
- v26 = v25 + hard rule "14 calls without an edit -> next call is an edit"; read ~120 lines per read_file; one-call file outline `grep -n -E "^\s*(async def|def|class) " path`; Python heredoc edits end with `&& git diff --stat`; graph tools removed from agent.yaml (verified in agent_runner: the "Code Intelligence Tools" section is only appended for declared tools) and the prompt line forbidding them removed.
- Pre-flight done without GPU: pack/validate OK (4718 B), loaded instruction identical, kernels embed the bundle byte-identical, kernel code identical to v25's. Smoke = fastapi_15280 + rich_4079 (both never-edited in v25), then sound105 at c3 vs v25 36/101.
- Cost: pod data was wiped by the stop -> bootstrap ~0.7 h + smoke 0.3 h + full 2.4 h ≈ 3.4 h ≈ $8.5 at $2.51/h (+ network volume if created). Balance $6.82 -> needs a top-up.

## 2026-10-30 — v25 = 0.12 on the public LB
- v25 (57752068) 0.12 vs v24 0.17. LB history: near-public config v02 0.15, v24 0.17; more-modified bundles v07 0.10, v12 0.12/0.10, v25 0.12.
- The local sound105 gain (36 vs 33) did not transfer, same as every earlier local gain. The training tasks are fastapi/rich/requests only; the hidden ~120 are most likely other repos. Candidates for harm on unseen repos in v25: "search only the package dir", "never grep the whole repo", small ranged reads (median 31 lines) that make the model myopic in unfamiliar code.
- Process: v25 Kaggle watcher hung 13 h in `sleep 1800` while the Mac slept; killed on the user's request. Watchers on a sleeping laptop are not reliable.
- 2026-10-30 19:49 UTC: on the user's request submitted the public LB-0.24 bundle byte for byte (v23, frozen zip sha256 205a677f) as 57815818, to get our own draw of the anchor. Kaggle rejects any upload not named exactly `submission.zip` (400 FAILED_PRECONDITION), so frozen zips must be copied to `submissions/out/<name>/submission.zip` first.

## 2026-11-01 — v23 draw exceeded the 12 h limit -> v27_cap7
- 57815818 (v23, byte copy of the public 0.24 bundle) came back COMPLETE with no score: "exceeded the allowed runtime". Same failure as v10. The identical bundle scored 0.24 (author) and 0.17 (our v24), so the 8-minute config runs close to 12 h and the scorer's speed varies between draws.
- The bundle has only a per-task limit (max_time_minutes); swegemma has no global deadline a bundle could set.
- Cap simulation on v23 sound105 traces (scratch cap_sim2.py: agent time from tool-call timestamps, a resolved task survives if its last edit came before the cap, +10 s sandbox setup per task, validation excluded):
  - Our pod at c3: agent mean 240 s, deciles 118..416 s, 9 tasks above 7 min; caps barely matter locally (28 calls bind first).
  - Scaled to a scorer 1.45x / 1.6x slower: 8 min 11.1 / 11.8 h per 120 tasks (keeps 31 / 30 of 33 resolved), 7 min 10.6 / 11.1 h (30 / 30), 6 min 9.8 / 10.3 h (30 / 27). v25 is ~0.9 h faster than v23 at every cap, which fits it finishing on the scorer.
- v27_cap7 = v23 + max_time_minutes 7 + prompt line "28 tool calls and 7 minutes". Pre-flight: diff vs v23 = 2 lines; pack.py OK (3991 B); harness loader (adk_submission.load_yaml) reads max_time_minutes 7 from the zip and an instruction identical to the file, differing from v23 only in line 4.
- New notebook leoprovorov/score-to-gemma-4 (2026-11-01) is the census budget-fit file set again; the leaderboard top is unchanged (Yurnero 0.29, nine teams at 0.24).
- 2026-11-02 07:28 UTC: v27_cap7 submitted as 57899784 on the user's go-ahead (zip sha256 9913a75e, no other pending submission).
- 2026-11-02: notebook draft research/kaggle_notebooks/one-bundle-three-outcomes (runtime limit + time-cap projection: 8 min hits 12 h at k=1.62, 7 min at k=1.83 on v23 timings). The user approved publishing it publicly once v27 (57899784) has a result: rebuild with `build.py <dir> "<v27 result>"`, re-execute, set is_private false, `kaggle kernels push`. If v27 also times out, rewrite the conclusion and show the user before publishing.
- 2026-11-03: v27_cap7 (57899784) = 0.15, finished within 12 h. Published the runtime notebook publicly with the v27 result: https://www.kaggle.com/code/alexust/one-bundle-three-outcomes-0-24-0-17-no-score (title shortened to 48 chars: Kaggle rejects titles over 50 chars with a 400). Kaggle run COMPLETE, log clean.

## 2026-11-03 — v28_fast7: speed lever from external evidence, paired run on Kaggle 4xL4
- FreshSWE-Py (moshegolderson/freshswe-py, 663 post-release tasks / 33 repos, scorer-validated) baselines: the organizers' sample agent on 109 rebuilt official tasks under a 4.5-min cap with decode padded to 15/30/60 tok/s resolves 22.9% / 33.9-36.7% / 44.0% (45.9% with no time limit); thinking off at 30 tok/s = 33.9% (= thinking on). Time-bound regime: speed decides. Scorer speed (validation/scorer_speed.json, 4xL4, vLLM 0.19.1): ~35 tok/s decode, TTFT 5.5 s at 8k prompt uncached, 0.4 s with prefix cache.
- Real scorer hardware (baselines/realhw, 22 official tasks, 4.5 min, 40 calls): thinking 4096 -> 9.5 s/call, 19.5 calls/task, 4/22; thinking 512 -> 8.4 s/call, 23.6 calls/task, 5/22.
- Our traces: the thinking budget is enforced (p99 completion tokens/step: 1024 -> 1271, 2048 -> 2134, 4096 -> 4083) but the mean moves little (282-326).
- Hints are already in the harness task prompt ("## Hints:"), no free info there. Competition wheelhouse covers only the 4 public repos' dependency sets.
- v28_fast7 = v24 (LB 0.17) + thinking_budget 1024 + max_time_minutes 7 + prompt line "7 minutes" (3-line diff). pack OK (4087 B, sha256 eff26476), harness loader reads the values, instruction identical to the file.
- Paired eval on Kaggle 4xL4 (machine NvidiaL4, scorer stack), sound-71, concurrency 2 (scorer-like per-call speed): alexust/gemma-eval-v24-tmpfix-l4c2 vs alexust/gemma-eval-v28-fast7-l4c2, pushed 18:02 UTC. Kernels embed the bundles byte-identical, code identical to the v26 pod kernel. Quota ~15 h of 30.
- Decision rule (set before results): submit v28 if paired delta >= -2 resolved and mean agent time is lower; otherwise keep the v24/v27 family.
- 2026-11-04 result (both kernels COMPLETE ~01:10 UTC, ~7 h wall each): v28_fast7 29/71 vs v24 25/71 on the same tasks. Paired: +7 / -3 (net +4; two-sided sign test p = 0.34, so "no harm" rather than "proven better"). Wins fastapi_11194, fastapi_14419, fastapi_15589, fastapi_9425, rich_3470, rich_3777, rich_4077; losses fastapi_14794, fastapi_5624, rich_2943.
- Thinking cap enforced: completion tokens/step p99 2889 -> 1257, max 4933 -> 2152, mean 300 -> 263. LLM step latency 12.2 -> 10.7 s (-12%), steps/task 26.0 -> 26.8, agent time/task 322 -> 295 s, task duration mean 348 -> 315 s. Time-capped tasks 17 in both runs, none of them resolved in either.
- Runtime projection from the mean duration at concurrency 2: v24 ~11.6 h, v28 ~10.5 h per 120 tasks. Decision rule passed (delta +4 >= -2, faster). The user worried that thinking 1024 would hurt badly; this run shows no loss. Submission zip verified identical to the evaluated bundle (sha256 eff26476).
- Where v28 loses (71 tasks): agent stopped by itself 28 (21 solved); hit the 28-call budget 26 (8 solved, 10 wrong, 8 empty); hit the 7-min cap 17 (0 solved, 9 empty). Model time is 89-98% of agent time; tools are not the bottleneck. Capped tasks run ~15 s/step vs ~9 s/step elsewhere (more tokens per step).
- 2026-11-04 07:03 UTC: v29_calls32 = v28 + max_tool_calls 32 + prompt "32 tool calls" (2-line diff, zip 4087 B, sha256 be3d0697). Rationale: the call budget is the strongest lever in the community ablation (50 -> 25 calls cost 14/129), and 18 call-capped tasks are unsolved. Runtime model from v28 traces: +4 calls -> mean duration 315 -> 330 s, projection ~11.0 h (v27 at 7 min/thinking 4096 is about the same and finished on the LB). Harness loader reads 32/7 min/thinking 1024; kernel alexust/gemma-eval-v29-calls32-l4c2 embeds the bundle byte-identical, same 71 tasks, concurrency 2, code identical to the v28 kernel. Quota: 16 h left before this run.
- Rule for v29: submit only if paired vs v28 is >= 0 and mean duration <= 335 s (projection <= ~11.1 h).
- 2026-11-04 10:27 UTC v29 result: 27/71 vs v28 29/71, paired +3 / -5 (net -2). More tasks hit the 7-min cap (21 vs 17, still 0 of them solved), empty patches 21 vs 17, mean duration 325 s (projection ~10.8 h). Rule failed: v29 is not submitted. With a 7-min cap the binding limit is time, not calls.
- Noise across the three Kaggle runs (v24, v28, v29) on the same 71 tasks: 19 solved every time, 39 never, 13 flip between runs. v29's wins are exactly v28's losses vs v24 (fastapi_14794, fastapi_5624, rich_2943). So 25 / 29 / 27 are draws from the same ~27 level; v28's +4 over v24 was most likely luck. v28's real gain is speed (step latency -12%, projection 10.5 h vs 11.6 h), which lowers the runtime risk on the LB without a measurable loss.
- Wall time: v29 alone took 3.5 h; v24 and v28 run side by side took 6.5-7 h each.
- 2026-11-04 11:51 UTC: v28_fast7 submitted as 57983502 (user approved; zip sha256 eff26476 = evaluated bundle).

## 2026-11-04 — survey of public notebooks (16 read; scratch survey/nb, untrusted)
- Repeated-draw census (dariushafshar, 274 notebooks, 29 draws of 6 file sets, Oct 22): one draw SD = 1.56 tasks of 58 (95% +/-3.2). Every public file set with >= 3 draws averages 9.25-10.0/58 (0.16-0.17). Budget-fit V5: 10.0 over 10 draws. Budget-aware v2 V10: first draw 13 (0.22), then 7,7,8,9,10,10,10. Teams at 0.24 have a median of 15.5 submissions. LB top 0.29 (one team, no public notebook), then a wall of 0.24.
- Gluzdov "Public agent ideas and evidence": 187 notebooks, 74 mechanisms, no mechanism separates scores; paired screen on 31 fresh-repo tasks: 4 configs 8-9/31, p = 1.0; 12B model exceeded 12 h; temperature 0 / 0.4 inside noise. Gluzdov's 692-run dataset (via leoprovorov): 28% of runs end with no patch; runs with a first edit by call 14 resolve 52%, calls 15-20 resolve 5%.
- navyadevadiga T8 (3 tools, thinking 256, 25 calls): 0.20 then 0.15 on resubmission. shimauchu: temp 0.4 / 1.0 = 51/129 vs 0.2 = 48/129 (noise). xingling666: on 12B/1xL4 time = output tokens (17 tok/s); "thinking inert" claim contradicted by our traces (p99 2889 -> 1257).
- Conclusion: no public breakthrough exists; all public configs are one level (~10/58, ~27/71 on our set). The only structural levers left: fewer no-patch tasks (ours 17/71, 9 of them time-capped) and earlier edits.
- Checked on v28 traces: harness appends a "## Code Intelligence Tools" paragraph to every task prompt because agent.yaml declares the graph tools while the prompt forbids them (71/71 prompts; 0 graph calls). First-edit call vs resolved: <=8 15/29, 9-12 7/14, 13-20 6/15, >20 1/9, none 0/4. Calls after submit_patch: 4 in total (no waste). No junk files in patches. Prompt tokens peak 19k, compaction at 14336 works, no 32k overflow.
- Candidate v30 = v28 + drop the three graph tools from agent.yaml + "first best-guess edit by call 8" + output caps (ranged reads <= 80 lines, `| head -n 40` on searches). Runtime-neutral or faster. Detectability: needs ~+14/-5 paired on 71 to be real; otherwise it is a second, different agent for the final pick.
- 2026-11-04 12:55 UTC: v30_early8 = v28 + graph tools removed from agent.yaml (and the prompt line banning them dropped) + CALL PLAN "edit by call 8" (calls 1-6 locate, 7-8 edit, 9-20 verify) + output-cap line (searches `| head -n 40`, read_file <= 80 lines with start/end_line, never cat, tests `-x -q 2>&1 | tail -n 25`). Caps unchanged (28 calls / 7 min / thinking 1024). zip 4110 B, sha256 b045704a; loader: 6 tools, instruction == file. Kernel alexust/gemma-eval-v30-early8-l4c2, same 71 tasks, concurrency 2, code identical to the v28 kernel. Quota ~12.5 h before this run.
- Rule for v30 (set before results): it becomes the second final pick / next submit candidate only if paired vs v28 is >= -2 and mean duration <= 315 s; a gain is "real" only at roughly +14/-5.
- 2026-11-04 15:59 UTC v30 result: 28/71 vs v28 29/71, paired +4 / -5 (net -1, noise). Faster: mean duration 296 s vs 315 (projection ~9.9 h vs 10.5), time-capped 13 vs 17, prompt tokens/step 8637 vs 9137 (-5%). Empty patches 20 vs 17. The "edit by call 8" instruction did not change behaviour: first-edit median call 11 vs 10; tool output median size unchanged (~7.3k chars), so the output-cap line is mostly ignored too. The speed gain comes from the shorter task prompt (no graph-tool paragraph) and fewer time-outs. Rule passed (>= -2, faster): v30 is the second final-pick candidate (a different agent at the same level, as Afshar's analysis recommends), not a proven improvement. Four Kaggle runs now: v24 25, v28 29, v29 27, v30 28 on the same 71 tasks.

## 2026-11-05 — Konwinski Prize (predecessor competition) top-10 survey
- Folder research/konwinski/: README (standings + approaches), leaderboard_top.txt, links.md, notebooks/ (1st-place orchestrator arc144/custom-agentless-fork and the huikang Select-Patch-Verify starter that places 3-5 built on), writeup_1st_arc144.md, writeup_huikang_starter.md, takeaways.md.
- Kaggle write-up pages are JS-only (fetch returns a 30-byte shell); the Chrome extension was disconnected, so the 7 write-up texts (1st, 2nd, 3rd, 4th, 5th, 8th, GraphNinjas) still need a browser capture. Search snippets and the two notebooks give the substance: abstain cascade, executed reproduction tests with sentinel strings, test-first localisation, multi-sample + select, compressed context, 32B coder model.
- Transfer plan (takeaways.md): v31 = v30 + test-first locate + multi-candidate grep; v32 = + sentinel reproduction check; v33 = + before/after one-file test gate with revert.
- 2026-11-05 09:38 UTC: v28_fast7 (57983502) scored 0.17 on the public LB (~10/58), finished within the limit (~22 h in the queue + run). Equals v24's draw; consistent with the census mean of this family (~10/58). Our LB draws now: v02 0.15, v24 0.17, v27 0.15, v28 0.17 (near-public family), v07 0.10, v12 0.12/0.10, v25 0.12 (modified prompts), v10 and v23 no score (runtime).

## 2026-11-05: v31_testfirst launched (Konwinski takeaway A + D)
- v31_testfirst = v30_early8 + prompt only: call plan rewritten (call 1 = one combined grep of tests/ and the package for 2-3 candidate identifiers; calls 2-3 = read the closest existing test, then the source it imports); two new bullets in "2. Locate" (test-first locate with a multi-candidate `git grep -F -e a -e b` example; the existing test as the map of where the fix goes). agent.yaml, sampling, eval_config unchanged from v30.
- Pre-flight: pack.py OK (4477 B, sha256 02c45a0c); adk_submission load_yaml on the extracted zip returns an instruction identical to prompts/system.md and limits 28 calls / 7 min; kernel run.json identical to v30's (sound-71, concurrency 2); embedded bundle bytes match the directory.
- Kernel alexust/gemma-eval-v31-testfirst-l4c2 pushed. Decision rule: paired vs v30 (28/71, 296 s mean), delta >= -2 and mean duration <= parent's to keep; only about +14/-5 counts as real.

## 2026-11-05: v31_testfirst result: rejected
- v31 26/71 vs v30 28/71, paired +4/-6 (net -2); mean duration 315 s vs 296 s; time-capped 20/71 vs 13/71; projection 10.5 h vs 9.9 h. Fails the keep rule (duration worse).
- Trace check: the multi-candidate grep was adopted (24/71 first calls use `-e a -e b`, 0/71 in v30), but test-first locate was not (call 1 greps tests/ in 2/71; a test file is read within the first 4 calls in 4/71 vs 2/71). First edit: median call 16 in both, but median time 194 s vs 145 s, i.e. the longer first-call outputs cost time without changing where the model looks.
- Conclusion: Konwinski takeaway A does not transfer as a prompt instruction to this model; D is adopted but neutral. Next experiment (v32, sentinel reproduction check) should build on v30, not v31. Quota left ~5.8 h until Saturday.
- v30_early8 submitted 2026-11-05 17:34 UTC as 58030964 (sha256 b045704a, zip verified equal to the evaluated bundle). Kaggle GPU quota exhausted for the week; next experiments wait for Saturday or the Cyprus HPC.

## 2026-11-10: v30 LB 0.17; v32_repro and v33_gate launched (Konwinski takeaways B and C, built on v30)
- v30_early8 (58030964) scored 0.17 on the public LB, finished 2026-11-06 07:15 UTC (~13.7 h after submission, so the run itself was well inside 12 h). Fifth consecutive draw of the near-public family in 0.15-0.17.
- v32_repro = v30 + prompt only: call 1 writes and runs /tmp/repro.py from the issue (prints REPRODUCED / RESOLVED, traceback used for locating); "Verify by executing": rerun the script after the edit, it must print RESOLVED. Replaces the old "you may run the snippet once with python -c" bullet. sha256 6b445e8c, 4420 B.
- v33_gate = v32 + baseline the closest test file before the first edit (`pytest -q --tb=no | tail -n 3`), rerun after, revert with `git checkout -- <file>` if more tests fail. sha256 1168faf0, 4632 B.
- Pre-flight for both: adk_submission load_yaml on the extracted zip returns the instruction byte-identical to prompts/system.md and limits 28/7; run.json identical to v30's (sound-71, concurrency 2); embedded bundles match the directories.
- Kernels alexust/gemma-eval-v32-repro-l4c2 and alexust/gemma-eval-v33-gate-l4c2 pushed in parallel (~7 h quota). Compare each paired against v30 (28/71, 296 s mean).

## 2026-11-10: v32/v33 results (level), malformed edit_file calls found, v34/v35 launched
- v32_repro 28/71 (+7/-7 vs v30), mean 310 s; v33_gate 28/71 (+3/-3), mean 306 s. Protocol adopted (repro script in call 1 in 35/71 tasks, rerun after the edit in 58/71) with no effect on the count. Konwinski B and C are neutral here.
- Across the 7 paired runs (v24, v28-v33): union resolved 37/71, always 14, never 34. Per-run buckets (v30): resolved 28, empty patch 20, tests fail 22, exit-2 1.
- Mechanical defect found in every run: edit_file calls arrive without `old_string`; the harness answers "Invoking `edit_file()` failed as the following mandatory input parameters are not present: old_string". The lost text shows up as extra argument keys split on ':' (e.g. key 'def emit(self, record', value 'LogRecord) -> None: ...'), so the call left the model without the parameter name. Counts: v24 57 calls/12 tasks, v28 38/10, v29 68/13, v30 48/14, v31 39/9, v32 33/6, v33 37/11 (write_file also, 2-7 per run, `content` without `filepath`). The model recovers with a later successful edit in about half of the affected tasks; the rest burn calls and time. Also 8-28 edit attempts per run are rejected with BudgetExceeded (edit after the 28th call) and 6-13 fail with old_string not found.
- v34_noedit = v30 with edit_file and write_file removed from agent.yaml; every edit goes through run_command with a fixed `python3 - <<'EOF'` replace script (raw triple-quoted old/new, assert count == 1); new files via `cat > path <<'EOF'`. Pattern tested under /bin/sh. sha256 70852dd4, 4240 B.
- v35_editfix = v30 + prompt only: edit_file's three named parameters spelled out, "mandatory parameter not present" means a malformed call -> resend with all names, fall back to the Python script after two failures. sha256 d471a7f8, 4273 B.
- Pre-flight for both: loader instruction identical to the file, limits 28/7, run.json == v30's, embedded bundles match. Kernels alexust/gemma-eval-v34-noedit-l4c2 and alexust/gemma-eval-v35-editfix-l4c2 pushed in parallel (~7 h quota; ~16 h left after).

## 2026-11-10 (evening): v34_noedit 30/71, malformed calls gone; v35 did not fix them; v36 + v34 redraw launched
- v34_noedit 30/71 vs v30 28/71, paired +4/-2 (net +2); mean 298 s (v30 296), median 281 s; empty patches 17 (v30 20). Malformed tool calls: 0 (v30: 48). Heredoc edits 103: 80 ok, 12 "old not found" (count 0; e.g. a literal backslash-n typed inside the block), 2 ambiguous, 3 other errors. read_file never produced a malformed call in any run, so the defect was specific to edit_file/write_file. New base.
- v35_editfix 28/71 (+5/-5), mean 311 s; still 30 malformed edit_file calls in 6 tasks: spelling the parameter names out in the prompt does not stop the model from dropping `old_string`. Rejected.
- v36_editdiag = v34 with the edit script printing "MATCHES n" plus the real lines around the first matching line on a failed match (so the retry needs no extra read), and the instruction to write real line breaks, never backslash-n. Failure path tested under /bin/sh. sha256 d3ad0817, 4480 B.
- Launched in parallel (~7 h quota, ~9 h left after): alexust/gemma-eval-v36-editdiag-l4c2 and alexust/gemma-eval-v34-noedit-l4c2b (second draw of v34, to size the baseline noise and to confirm the +2). Both run.json identical to v30's.
- Submission of v34 (zip verified equal to the evaluated bundle, sha256 70852dd4) was blocked by the tool policy as not explicitly requested; waiting for the user's word.

## 2026-11-11: v36 28/71; second v34 draw 27/71 -> the config family is flat at ~28/71
- v34_noedit second draw (l4c2b): 27/71 vs the first draw's 30/71, paired +3/-6, mean 311 s. Same bundle, same tasks, same machine type: 3 tasks of spread between two draws, i.e. our ±3 noise estimate holds for a single config too.
- v36_editdiag 28/71 (+2/-4 vs v34 first draw, +2/-2 vs v30), mean 304 s, median tool calls 28 (the diagnostic output made the model use the full budget more often). Neutral.
- Ten paired variants (v24, v28-v36) all land in 25-30/71 with means 296-325 s. Prompt and tool-set changes do not move this model on these tasks; the only durable gains were mechanical: speed (v28, v30) and the removal of malformed edit_file calls (v34). Stop prompt experiments; keep v34 as the base and get it scored on the LB so it can be chosen as a final submission. Quota left this week ~9 h, kept in reserve.

## 2026-11-11: where the unsolved tasks are, and v37/v38 prepared (quota exhausted)
- Small Model Prize track (ryanholbrook/gemma-4-developer-agent-small-model-leaderboard, data as of 2026-10-20): best public score 0.06, about 24 teams with a score. 12B/E4B cannot reach 0.20; but that track is a separate prize with almost no competition.
- Full public LB (5381 teams, 41,525 submissions): best-per-team counts 0.20 x432, 0.22 x78, 0.24 x12, 0.26 x0, 0.28 x0, 0.29 x1. Teams at 0.24 have a median of 24 submissions, the main body 8. The 0.24 wall is consistent with the tail of repeated draws; 0.29 (Yurnero/samson8, 18 submissions, last 2026-10-29, no public notebook or dataset for this competition) is not explained by noise and is probably a real difference.
- Failure anatomy of v34 (24 tasks with a non-empty patch that failed hidden tests): 9 touched exactly the gold files, 11 partially, 4 different files; most failures are single-assertion near misses on details absent from the issue text (exact message wording, exit code, case preservation, a second file such as diagnose.py or default_styles.py).
- Statement length vs resolve rate over 11 runs: <300 chars (30 tasks) 0.18 mean, 12 ever solved; 300-1500 (29) 0.50; >=1500 (12) 0.64. Of the 32 never-solved tasks, 18 are PR titles plus "Fixes #NNNN"; hints_text is empty in all 71. The ceiling is largely the dataset, which is why every prompt lands at the same level. Git history is available in the sandbox (full log at the base commit).
- Prepared, verified, NOT launched (weekly 30 h quota reached; two parallel 4xL4 kernels bill about 2x): v37_recall = v34 + "these are real upstream PRs; for title-only issues recall the upstream implementation and use it as the spec"; v38_gitlog = v34 + "for short issues start with git log --oneline -8 / git log -2 --stat". Kernels in runs/v37-recall-l4c2 and runs/v38-gitlog-l4c2; push after the Saturday reset.
- v34_noedit submitted 2026-11-11 07:59 UTC as 58230365 (sha256 70852dd4, zip verified equal to the evaluated bundle). Expected 0.15-0.19; result ~10-12 h later.

## 2026-11-12 — v34 LB 0.18
- v34_noedit (58230365) scored **0.18** (v28 0.17, v30 0.17). v34 stays the base; v37_recall and v38_gitlog wait for the Saturday quota reset.

## 2026-11-12 — survey of ~50 public repos of this competition + 2025-26 literature on ~30B agents
- No public repo shows a measured gain over the public single-agent bundle (8 min / 28 calls, T 0.2). That family
  averages 9.84/58 over 19 LB draws (SD 1.56 tasks); every traced 0.22-0.24 is one high draw. Identical zips drew
  0.15/0.24, 0.18/0.13/0.13, 10/11/7 of 58. Yurnero (0.29): nothing published.
- Negative results measured by others: LoRA on own or teacher trajectories (LB 0.08-0.15, twice 0.00), edit deadline
  at call 8, in-task best-of-N / voting (selector picks right 57%), parallel scouts, >= 34 calls (12 h overrun),
  no-thinking, default Gemma sampling (flat). `{name}` in a prompt = ADK state variable -> KeyError -> 0.00.
- Literature (SWE-smith, SWE-Gym, SWE-Star, CoderForge, R2E-Gym): for ~30B models only SFT on >= 500 teacher
  trajectories gives double-digit gains (500 -> 28%, 5000 -> 40%); own-model trajectories hurt (SWE-Gym 15.3 -> 8.7),
  which matches our LoRA v1-v4. K=3 rollouts + selection: +2-5 pts. Prompt/scaffold: no ablated gain anywhere.
- Method taken from fatu/gemma4-dev-agent: compare arms on the tasks that are solved only sometimes, several passes
  per arm, adopt at pooled +3. Our ten sound-71 runs: 14 always, 32 never, 25 sometimes (35% of run time, 13.9 solved
  per pass). New task set `flaky25` in data/task_sets.json.
- Cheap candidate with local evidence elsewhere (dp-pcs: 44/114 vs 35/114, LB flat): `set -o pipefail` before piped
  test commands. Built v39_pipefail = v34 + that rule (sha 62a2c5c2, loader OK, no braces).
- Prepared, not pushed (quota resets Saturday): flaky25 x 3 passes for v37_recall, v38_gitlog, v39_pipefail, plus a
  third v34 pass (two v34 passes exist inside the full runs). ~1.5 h quota per pass.

## 2026-11-17 — quota reset; flaky25 queue started; v40_pin (issue text pinned in the system prompt)
- Public LB top unchanged: Yurnero 0.29, then fourteen teams at 0.24.
- New public notebook (bliverrigpdoge, single LB draw 0.22, Budget-Fit base): 40 calls / 8 min, one-word final
  reply, and the issue text appended to the system prompt as `{problem_description}` / `{hints?}`. The harness
  puts both keys into the ADK session state on purpose (swegemma/harness/agent_runner.py, `session_state`), so
  this is a supported feature. We used it once in v14/v15, mixed with a prompt rewrite and thoughts dropped;
  it was never isolated.
- v34 traces (two runs, 71 tasks each): compaction in 53/71 tasks, 0.89-0.96 per task, first one at step 17
  (median); the step that follows takes 25-60 s (summarizer call). Resolved by where the first compaction falls:
  before the first edit 3/18 and 4/25; between first and last edit 2/9 and 1/5; none or after the last edit
  25/32 and 22/26. Confounded with task difficulty, but after a compaction the harness task prompt (issue text
  included) exists only as a model-written summary.
- Time after submit_patch: 5.6-6.8 s per task, so a one-word final reply is not worth a separate arm.
- v40_pin = v34 + a final section "THE ISSUE, VERBATIM" with the two state keys (sha256 587162a5, 4369 B).
  Checked locally with ADK inject_session_state: text injected verbatim, braces inside the issue left alone,
  missing hints -> empty. Kernel bundle decoded and compared with the directory.
- Queue (scripts/queue_kernels.sh, restartable, two sessions at a time): flaky25 passes v39 x3, v37 x3, v38 x3,
  v40 x3, v34 p3-p5 (fresh baseline; the two old v34 passes come from the runs that defined the set).
  Noise: ten-run estimate SD ~2.0 tasks per pass, so a 3-pass mean has SE ~1.15 and an arm difference SE ~1.6
  per pass. Three passes only rank the arms; the best arm gets more passes against v34 before any decision.
  Comparison: scripts/flaky_compare.py.
- Second sweep of public notebooks (21 read as text, 2026-11-17; none has saved outputs, numbers are the authors'
  prose): no measured gain anywhere. Trajectory-SFT LoRA with teacher corrections (990 target turns): 48 vs 51/129
  locally, LB 0.17 / 0.15; it removes malformed calls (107 -> 1) but doubles empty patches (11 -> 23). Others: LoRA
  2/32 vs 4/32; analyzer or panel agents 0.05-0.12; 40 calls only as single draws. A 1,350-episode study claims
  thinking 1024 vs 4096 = 48 vs 48 of 150, submit guards flat, oracle pass@6 44% vs ~31% single (headroom exists,
  no selector shown). `{problem_description}` at the end of the instruction appears in three more notebooks, each
  time without score evidence. Harness readings by others, unverified here: run_command keeps the first 5,000
  characters; an adapter shrinks the KV cache from ~46,000 to ~7,600 tokens.

## 2026-11-17 (evening) — first flaky25 passes: v40_pin 19/25
- A flaky25 pass takes 74-79 min of kernel wall time (not 45): 25 tasks x ~300 s / 2 + setup. Queue trimmed.
- Pass 1: v37_recall 15/25 (empty 3, mean 328 s), v39_pipefail 13/25 (empty 7, 305 s), v40_pin 19/25 (empty 4,
  297 s, fastapi 13/13). Fresh v34 pass (p3): 13/25 (300 s). v34 over three passes: 16, 13, 13. Ten earlier
  sound-71 runs restricted to this set: 12-16.
- v40 mechanism check: first-call prompt is 65-455 tokens longer than v34's on the same task (issue text present).
  Tasks whose first compaction came before the first edit: v40 7/9 resolved, fresh v34 3/9 (full v34 runs 3/18,
  4/25). Compaction frequency unchanged (0.84 vs 0.92 per task).
- One pass, z ~ +2 against three v34 passes. Queue now: v40 p2, p3 and v34 p4, p5; v39/v37 second passes postponed.

## 2026-11-18 — flaky25 pass 2: v40_pin 15/25, v34 14/25
- v40_pin passes 19, 15 (mean 17.0, 299 s); v34 passes 16, 13, 13, 14 (mean 14.0, 302 s). Difference +3.0 per pass,
  SE 1.8 (z +1.65). The ten tasks v34 solves in 4/4 passes are 2/2 in v40.
- The compaction-before-first-edit split did not repeat in pass 2: v40 5/8, v34 4/7 (pass 1: 7/9 vs 3/9).
- The Mac slept overnight; the queue resumed at 07:32 UTC and pushed v40 p3 and v34 p5.
- v40_pin submitted 2026-11-18 07:52 UTC as 58500643 on the user's word (sha256 587162a5; zip verified equal to
  the bundle evaluated in both flaky passes). Expected 0.15-0.21 from one draw; result ~10-12 h later.
- Quota check from the user's screen at ~07:55 UTC: 13 h 56 m left of 30 h after ~8.3 h of kernel wall time,
  so 4xL4 is billed 2x. A flaky25 pass costs ~2.5 h, a full sound-71 run ~6.1 h. Queue: v40 p3, v34 p5, then the
  full sound-71 run of v40 (runs/v40-pin-l4c2, same task order as the v34 full runs); ~4 h stay in reserve.

## 2026-11-18 (afternoon) — flaky25 pass 3: v40_pin 15/25, v34 13/25
- v40_pin passes 19, 15, 15 (pooled 49, mean 16.3, 299 s, empty 5.0); v34 passes 16, 13, 13, 14, 13 (pooled 69,
  mean 13.8, 306 s, empty 7.0). Difference +2.5 per pass, SE 1.5 (z +1.65). Every v40 pass is at or above every
  fresh v34 pass (15-19 vs 13-14).
- Per task: fastapi_9753 0/5 in v34, 3/3 in v40; fastapi_14616 1/5 vs 2/3; fastapi_5624 3/5 vs 3/3. Tasks v34
  solves in every pass stay solved in v40. No task shows a clear loss (rich_3063 1/5 vs 0/3 at most).
- Full sound-71 run of v40 pushed 13:30 UTC (alexust/gemma-eval-v40-pin-l4c2), compared against the v34 full runs
  (30/71, 27/71). ~4 h of quota left after it.

## 2026-11-18 (evening) — full sound-71 run of v40: 27/71; v41 on the never-solved tasks started
- v40_pin full run: 27/71 (v34 full runs 30 and 27), mean 302 s, empty 18, capped 14. Paired vs v34 draw 1: +3/-6;
  vs draw 2: +3/-3. Always-set 14/14, never-set 0/32, flaky25 13/25.
- flaky25 over all v40 passes: 19, 15, 15, 13 (mean 15.5) vs v34 16, 13, 13, 14, 13 (mean 13.8): +1.7 per pass,
  SE 1.4 (z +1.2). The first pass was the high draw; the estimate keeps shrinking. v40 is not worse than v34 and
  maybe one or two tasks better on the flaky set; not established.
- The 32 never-solved tasks stayed at 0 in eleven full runs. They cap every variant at 39/71, and 23 of them
  have statements of 1,000 characters or less (PR title plus "Fixes #NNNN").
- v41_pinrecall = v40 + the recall paragraph of v37 with the repository named generically (sha256 c8fb0de4,
  loader OK). Test with a near-zero baseline: task set `never24` (the 24 never-solved tasks with the shortest
  statements), one pass, alexust/gemma-eval-v41-pinrecall-never24, pushed 16:50 UTC. Any solve is new.
- Quota: ~26.2 h used by kernel logs (matches the user's screenshot at 07:55 UTC); this run takes ~2.7 h, ~1 h
  stays until the Saturday reset.

## 2026-11-19 — v40 LB 0.15; recall of upstream changes does not work (v41 1/24)
- v40_pin (58500643) scored 0.15 on the public LB (v34 0.18, v28/v30 0.17). One draw each, per-draw SD ~0.027, so
  the two are not separated; locally v40 is +1.7 +/- 1.4 per flaky25 pass and equal on the full set (27 vs 30, 27).
- v41_pinrecall on never24: 1/24 (rich_3506), mean 343 s, empty 6. The first thoughts show no recollection of the
  upstream change in any task ("vibe is not a standard HTTP method", "I cannot access the issue"); 6/24 first
  steps even mention upstream or the PR. The model does not know these pull requests, so the recall paragraph
  (v37, v41) is closed. One solve in 24 near-zero tasks is what chance gives.
- State of the week: 30 h of quota bought one small, unproven candidate (v40) and closed three (v37, v39, v41;
  v38 never run). The 32 never-solved tasks have no specification in the text and none in the model's memory.
  Final picks stay v34 plus one of v28 / v30 / v40. ~1 h of quota left until Saturday 2026-11-21.

## 2026-11-19 (evening) — audit of public teacher-trajectory datasets; RunPod balance $6.79
- Saturday queue prepared and armed (runs/_queue/saturday-2026-11-21.sh, detached, starts 00:10 UTC 2026-11-21):
  v40_pin p4-p6 and v34_noedit p6-p8 on flaky25, ~15 h of quota.
- RunPod: balance $6.79, old pod EXITED (no spend). RTX PRO 6000 96 GB secure $2.69/h -> ~2.5 h in total, i.e.
  one run of ~100-135 trajectories x 2 epochs with the October pipeline (bootstrap needs no token).
- Public teacher data in the harness's own tool format exists (audit by reading the data, 2026-11-19):
  omallo/gemma4-swe-agent-lora-distillation (DeepSeek V4.1 Flash, 950 resolved trajectories, 505 SWE-rebench
  tasks, CC BY 4.0; 135 trajectories pass "<= 28 calls, ends with submit_patch, <= 45k chars, no parallel calls");
  chankhavu/gemma4-flash-sft-sample100 (same teacher, 100, two repos); foysalemonshanto/g4-budget-faithful-
  trajectories (quantised Qwen teacher, 794 attempts); verracodeguacas/swe-smith-trajectories-transformed
  (Claude 3.7 / 3.5 via SWE-agent, 670, outputs mostly not re-executed). Gemma-own or synthetic, not teacher data:
  mouadberqia, maestro (fabricated three-call templates), hamenoch, harshpatel1692, berth (task pool).
- The decisive point: the omallo author already trained 31B on ~1,000 of these DeepSeek trajectories. Their
  results.csv: base 36.3/47 held-out and 27/50 Verified; 31B<-DeepSeek 35 and 27; at LoRA scale 2.0 25 and 16.
  hamenoch's fine-tuned arms: 25, 26, 18, 23.5 vs base 26.0/45. Our affordable run is the same experiment at
  one seventh of the data. Not started; recommendation to the user is to keep the $6.

## 2026-11-21 — Saturday passes: v40 11/25, v34 13/25; the v40 advantage is gone
- The armed driver waited through a night without network (DNS failures until 15:39 UTC) and then ran.
- v40_pin p4 11/25 (empty 8, 294 s); v34 p6 13/25 (empty 8, 304 s).
- Pooled flaky25: v40 19, 15, 15, 13, 11 (mean 14.6) vs v34 16, 13, 13, 14, 13, 13 (mean 13.7): +0.9 per pass,
  SE 1.3 (z +0.7). The first pass (19) was a high draw; every later pass pulled the estimate down.
- Third pair (v40 p6, v34 p8) cancelled to keep ~20 h of quota; p5 / p7 are running.

### 2026-11-21, second Saturday pair (v40 p5, v34 p7)

Both passes 16/25 (empty 7 each; v40 309 s mean, 4 capped; v34 306 s, 3 capped).

```
v34  passes [16, 13, 13, 14, 13, 13, 16]  pooled 98  mean 14.00  dur 306s
v40  passes [19, 15, 15, 13, 11, 16]      pooled 89  mean 14.83  dur 301s  | vs v34: +0.83 per pass (SE 1.17, z +0.71)
```

Conclusion: v40_pin is not separated from v34 after 6 vs 7 passes; the comparison is closed. The only
per-task effect that looks real is fastapi_9753 (v34 0/7, v40 5/6); it is offset by small losses elsewhere
(fastapi_14873 6/7 -> 4/6, rich_3676 3/7 -> 1/6, rich_3944 2/7 -> 0/6), none of which is individually
distinguishable from noise. Quota used this week: about 10 h of 30 (two pairs at ~2.5 h each).

## 2026-11-24 — hung commands eat 240 s of the 420 s budget -> v42_timeout30

- Trigger: in the flaky25 passes rich_3480 and rich_3521 time out with only 6-13 tool calls. Decomposing each
  step into model time and tool time (scripts/analysis/slow_steps.py, tool_durations.py, time_profile.py):
  - rich_3480: the bug is an endless loop (`t.append(t)` with a style). The reproduction command hangs and is
    killed only after `timeout_seconds: 240` from our own eval_config.yaml, i.e. 57% of the 7-minute session.
    The model then often reruns it. 12 of 13 flaky passes end this way.
  - rich_3521 runs next to rich_3480 at concurrency 2 and its model call stalls for 245-275 s exactly while the
    neighbour's command hangs (run_command is a sync call inside the harness event loop). This is an artefact
    of our concurrency-2 eval, not present on the sequential scorer; it has been costing rich_3521 its time in
    every flaky pass.
- Scale, 12 full sound-71 runs (v24..v40): 3.0-3.3 tasks per run lose >= 240 s to a timed-out command:
  rich_3480 (solved 3/12), rich_4006 (0/12), fastapi_14258 (0/12) almost every run; fastapi_14448, rich_3930,
  rich_3772, rich_3052, rich_3468, rich_3882, fastapi_15661 sporadically.
- Successful run_command calls: 8,509 in eight v28-v40 runs, p99 1.6 s, max 6.0 s apart from one perf-bug
  repro (rich_3468, 110 s) and a 19.9 s loop; on the 129-task runs the only others are network attempts in
  psf/requests (32 s connect timeouts, 200 s pip retries) that cannot succeed in the sandbox. No useful command
  has ever needed more than 30 s.
- HARNESS_README 7.1: `evaluation.timeout_seconds` = single command timeout (Phase 1); the verification pytest
  timeout is fixed at 300 s on the scorer and is not tied to it. The organizers' sample bundle uses 60.
- v42_timeout30 = v34 + `timeout_seconds: 30` + one HARD LIMITS bullet (a timed-out command means the code
  hangs: that is the reproduction, do not rerun it, fix the loop) + `timeout 25` instead of `timeout 150` in
  the pytest example. sha256 31d3d7ec, 4356 B. Pre-flight: zip == directory == kernel bundles; the harness
  subprocess executor kills `while True: pass` at the timeout (timed_out, exit 124, no leftover process).
- New task sets: hang10 (the ten tasks above), flakyhang34 (flaky25 + the nine that are not in it).
- Launched 10:28 UTC: alexust/gemma-eval-v42-timeout30-hang-p1 (10 tasks) and
  alexust/gemma-eval-v42-timeout30-flakyhang-p1 (34 tasks); ~5 h of quota together.
- Expected size: at most the three regular hangers plus rich_3521 locally, so +1-2 of 71; small but mechanical
  and one-directional. Baseline per task comes from the 12 full runs.

## 2026-11-24 — the call wall: 9.5% of task-runs attempt their first edit at call 29 -> v43, v44

- Outcome classes on flaky25, v34 x 7 passes (scripts/analysis/flaky_outcomes.py), per pass: solved 14.0,
  wrong patch 3.3, empty without timeout 3.7, timeout with empty tree 3.4, timeout with a patch 0.6.
- Empty-without-timeout tasks are uniform (scripts/analysis/edit_stats.py): 28 read/search calls, no edit,
  then an edit at call 29-30 that the harness rejects with BudgetExceeded, then submit_patch on a clean tree.
  Example rich_3777 (p7): the model has the change written out at call 27, reads twice more, hits the wall at
  281 s of 420 s. The harness `budget_warning` field ("Only N tool call(s) remaining") is present in every
  tool result from call 18 and is ignored ten times; the BudgetExceeded error is acted on at once. A
  compaction at call 14 made it redo four reads.
- 338 task-runs (v34 two full runs + five flaky passes, v40 full run), first edit vs outcome:
  call 1-8 38/47 solved (81%), 9-12 44/56 (79%), 13-18 25/50 (50%), 19-28 46/99 (46%), none 0/86.
  Of the 86 never-edited runs, 32 attempted the first edit only after the wall, with a median 129 s of
  session time unused (more than 60 s left in 27 of 32). Late editors still solve 46%, so these 32 are worth
  roughly 10-15 solves per 338 runs, i.e. about +2-3 tasks per 71.
- Two arms against it, both on top of v42:
  - v43_warnedit (sha256 4ea346f7): prompt only. The `budget_warning` field is named as the stop signal for
    reading: if nothing is edited when it first appears, the next call must be the edit.
  - v44_calls34 (sha256 fe22cd5c): `max_tool_calls: 34`, prompt limit line 28 -> 34, 7 minutes unchanged.
    Watch the mean duration (v29 with 32 calls on the v28 base: 325 s vs 315 s, more time caps).
- Queue (driver restarted 10:32 UTC, adopts the two running v42 kernels): v43 flaky25 p1, v44 flaky25 p1.
  Read-outs: empty-without-timeout count per pass (v34: 3.7), edits attempted after the wall, solved,
  mean duration. Quota plan: 5 h (v42) + 5 h (these two) of ~20 h.

### 2026-11-24 11:10 UTC — v42 on hang10 (pass 1): 2/10; redundant calls; v45 queued

- v42 hang10 p1: rich_3480 solved (history 3/12; two command timeouts, 60 s lost instead of 480 s), rich_3882
  solved (12/12). rich_4006 reached an edit for the first time (709 B, wrong; two 30 s timeouts), the other
  seven unsolved as before. Command timeouts fire at 30 s and the session carries on. Durations of 664-750 s on
  rich_4006 / rich_3772 are the hidden tests hanging in verification (fixed 300 s there), not the agent.
- Where the 28 calls go (scripts/analysis/call_waste.py, v34 two full runs + five flaky passes): empty-patch
  runs make 12.3 read_file + 10.2 grep calls, 3.9 of the 28 are redundant (same call or a >= 60% overlapping
  re-read) and 2.6 of those come after a compaction; every such run was compacted (first at call 20, median).
  Solved runs: 2.2 redundant of 21.8. The after-wall editors miss by 1-3 calls, i.e. by about what the
  compaction re-reads cost.
- v45_warn34 (sha256 2c435285) = v42 + both levers: 34 calls and the `budget_warning` stop signal (first
  warning at call 24). Queued after v44 as one flaky25 pass.

## 2026-11-24 12:15 UTC — v42 on flakyhang34 (pass 1): 18/34, flaky25 part 16/25

- flaky25: v42 16 vs v34 mean 14.00 over seven passes (+2.0, SE 2.2, z +0.9; one pass, inside noise).
  dur 288 s vs 306 s, capped 4.0 vs 5.1, empty 6.0 vs 7.1.
- hang10 part: 3/10 (hang-p1 was 2/10). rich_3480 solved in both v42 runs (v34: 1/7 flaky, 3/12 full);
  rich_3882 2/2; rich_3052 1/2. rich_4006 and fastapi_14258 still unsolved (0/2 each).
- Timeouts: three tasks hit one (rich_3480 120 s lost, rich_4006 60 s, fastapi_14258 60 s) instead of 240-480 s each.
  557 successful commands: p99 1.3 s, max 2.9 s -> the 30 s limit cut nothing legitimate.
- rich_3521 solved (v34 0/7). Part of that is our concurrency-2 artefact (its neighbour rich_3480 no longer
  stalls the event loop for 240 s); the sequential scorer never had that stall, so do not count it as gain.
- New failure seen: fastapi_5624 looped `submit_patch` 49 times after the wall until the 80-turn limit
  (empty patch). Five E runs, four with an edit attempt at call 29 (B) -> the wall again; v43/v44/v45 target it.

## 2026-11-24 12:40 UTC — v43_warnedit on flaky25 (pass 1): 15/25

- v43 15 vs v34 mean 14.00 (+1.0, SE 2.2) and v42 16 (one pass each; solved counts not distinguishable).
- The targeted mechanism moved: empty patches 4 vs 7.1 (v34) / 6 (v42); never-edited runs with an edit rejected
  after the wall 1 vs 2.9 (v34) / 4 (v42). Class E (empty, no timeout) 1 vs 3.7 for v34.
- First successful edit by call index, per pass (`scripts/analysis/first_edit.py`):
  v34 1-8 2.4 | 9-12 4.6 | 13-18 3.1 | 19-24 5.0 | 25-28 2.7 | none 7.1
  v43 1-8 3.0 | 9-12 3.0 | 13-18 5.0 | 19-24 5.0 | 25-28 5.0 | none 4.0
  -> the three runs that left "none" landed in 25-28, i.e. the model edits at the last moment rather than at the
  first warning (call 18). Late edits are rarely verified, so they convert to "wrong" more than to "solved".
- Time caps 7 vs 5.1: three T runs are slow model steps (17 s/step, 19-28 calls), not hung commands.
  dur 310 s vs 306 s — no runtime cost.

## 2026-11-24 14:05 UTC — v44_calls34 16/25, v45_warn34 18/25 (pass 1 each)

flaky25, one pass per arm, v34 = seven passes:

| arm | solved | empty | capped | dur | first edit none | edit rejected after wall |
|---|---|---|---|---|---|---|
| v34 | 14.00 | 7.1 | 5.1 | 306 s | 7.1 | 2.9 |
| v42 timeout 30 | 16 | 6 | 4 | 288 s | 5 | 4 |
| v43 + warning rule | 15 | 4 | 7 | 310 s | 4 | 1 |
| v44 + 34 calls | 16 | 5 | 7 | 308 s | 4 | 1 |
| v45 + both | 18 | 5 | 5 | 320 s | 5 | 2 |

- All four arms contain the 30 s timeout and all four are above the v34 mean: family mean 16.25 vs 14.00
  (+2.25, SE ~1.3, z ~1.7). Arms are not distinguishable from each other on one pass (SD 2.0).
- v45 +4.0 (z +1.8) is the largest single-pass result on this set so far (v34 max 16, v40 max 19).
- 34 calls: 4 (v44) and 2 (v45) first edits landed in calls 29-34, i.e. edits that the 28-call wall would have
  rejected. The wall still catches some: fastapi_14616 used 34 reads in both arms.
- Runtime: mean duration +2..+14 s per task vs v34, projection for 120 sequential tasks 10.3-10.7 h (biased upward
  at concurrency 2). No hung-command losses above 120 s; max successful command 1.7 s.
- Next: v45 passes 2 and 3 pushed 14:02 UTC (5 h of quota; ~2.5 h left after them).

## 2026-11-24 16:15 UTC — v45_warn34 passes 2 and 3: 13 and 16 -> mean 15.67 over three

- v45 [18, 13, 16], mean 15.67 vs v34 14.00: +1.67 per pass, SE 1.45, z +1.15. Pass 1 (18) was partly luck.
- Family with the 30 s timeout (v42, v43, v44, v45 x3): [16, 15, 16, 18, 13, 16], mean 15.67, +1.67, SE 1.17, z +1.4.
  Arms inside the family are not distinguishable.
- Per task, family (6 passes) vs v34 (7): rich_3480 5/6 vs 1/7 (the hung reproduction, the one solid effect),
  rich_3777 3/6 vs 0/7, fastapi_9753 3/6 vs 0/7, rich_3470 2/6 vs 0/7; against: fastapi_14419 1/6 vs 4/7
  (in the unsolved runs the agent keeps writing reproduction scripts until the 7 min cap; its edits there were
  non-asserting `replace` calls that matched nothing).
- v45 empty patches 6.3 vs 7.1, first edit in calls 29-34: 2.7 per pass (rejected under the 28-call wall).
- Duration: p3 mean 360 s is a slow machine (22.9 tok/s generation vs 26-28 on the other runs), not the bundle.
  p1/p2 mean 317 s vs v34 306 s (+4%).
- Checked and closed: "edit after the last submit_patch is not graded" (the harness skips the working-tree
  fallback once any submit was made). 0 such runs in 426 (`scripts/analysis/stale_submit.py`); the 60 runs with an
  empty first submit are the call-wall runs that never edited.
- Quota: ~2.5 h left until Saturday 00:00 UTC, kept in reserve.

## 2026-11-24 18:32 UTC — v45_warn34 submitted (58845210)

On the user's word. Archive verified equal to `submissions/v45_warn34` (sha256 2c435285). Score pending.
v34 (58230365, 0.18) stays the reference; LB noise is about +/-0.03, so one score will not confirm or refute v45.

## 2026-11-26 — v45_warn34 public LB 0.17 (58845210)

v34 0.18, v28/v30 0.17, v45 0.17, v40 0.15. One task of 58 is 0.017, so v45 and v34 differ by at most one task on
the public set: consistent with the local estimate (+1.7 +/- 1.5 on flaky25, about +0.02 expected on LB) and with
no effect at all. LB cannot separate them; v34 remains the first final pick, v45 a reasonable second.

## 2026-11-28 — daily draws; v45 full runs; v46_warn34pin

- Public LB on 2026-11-26: 6836 teams, max 0.24 (19 teams), 0.22: 149, 0.20: 693, 0.18: 1320 (we are rank 1698),
  0.17: 1227. Scores are k/58 truncated (0.24 = 14, 0.22 = 13, 0.20 = 12, 0.18 = 11, 0.17 = 10). Leaders have 12-56
  submissions; the table is the best draw of a ~10/58 +/- 1.5 distribution. User decision: submit every day.
- 11:42 UTC: v45 submitted again (59050818, same archive 2c435285, first draw 0.17).
- Quota reset. Pushed: v45 full sound-71 x2 (`v45-warn34-l4c2`, `-l4c2b`) — first check of the 30 s timeout and
  34 calls on the 46 stable tasks (reference: v34 30 and 27, v40 27 of 71).
- v46_warn34pin = v45 + the verbatim-issue block of v40 (`{problem_description}`, `{hints?}` at the end of the
  system prompt); sha256 6f618695. Two flaky25 passes queued behind the full runs.
- Checked: runs where an edit printed success but the graded patch is empty: 4 of 426 -> not a lever.

## 2026-11-28 19:45 UTC — v45 full sound-71: 27 and 28 (v34 30 and 27, v40 27)

- The 46 non-flaky tasks: 14 solved in every run of v34, v40 and v45, the same 14 tasks. The 30 s timeout and
  34 calls broke nothing there and gained nothing there.
- flaky25 part of the full runs: 13 and 14. v45 over five passes [18, 13, 16, 13, 14], mean 14.8 vs v34 14.0:
  +0.8, SE 1.2. The +1.7 after three passes has shrunk to noise level. Per task (v45 5 passes vs v34 7):
  rich_3480 5/5 vs 1/7, rich_3777 3/5 vs 0/7, fastapi_9753 3/5 vs 0/7; against: fastapi_14419 0/5 vs 4/7.
- Duration 313/312 s vs v34 298/311 s; timeouts 16 and 18 vs 15 and 15; empty 18 and 21 vs 17 and 24.
- Conclusion: v45 is not worse than v34 and not measurably better. Both stay as final picks.
- The queue driver stalled while the Mac slept (17:29-19:35 UTC); restarted, v46 flaky p1/p2 pushed 19:38 UTC.

## 2026-11-29 20:50 UTC — v45 second draw 0.18; v46 flaky 14 and 17; third v45 draw submitted

- 59050818 (v45, second draw of archive 2c435285): 0.18 (11/58). Draws of v45 so far: 0.17, 0.18.
- v46_warn34pin on flaky25: [14, 17], mean 15.5 vs v34 14.0 (+1.5, SE 1.7) and v45 14.8 over five passes.
  Empty patches 4.5 vs 6.8 (v45) / 7.1 (v34). fastapi_14419 2/2 (v45 0/5, v34 4/7): the pinned issue text may undo
  v45's one loss; rich_3480 2/2. Not distinguishable from v45 on two passes.
- 20:46 UTC: v45 submitted again (59121920), third draw. v46 has no full-71 run yet, so v45 stays the daily archive.
- Remaining quota (~13 h, lost at the deadline) goes to v46: full sound-71 (`v46-warn34pin-l4c2`) and flaky p3, p4.
  Queue log `runs/_queue/sun-2026-11-29.log`.

## 2026-11-30 07:50 UTC — v46_warn34pin: flaky25 mean 17.0 over five passes, full sound-71 29/71

- v46 flaky25 passes [14, 17, 20, 19, 15] (the fifth is the flaky part of the full run), mean 17.0.
  vs v34 14.0 (7 passes): +3.0, SE 1.23, z +2.4. vs v45 14.8 (5 passes): +2.2, SE 1.33, z +1.7.
  vs v40 14.8 (6 passes). First arm above two standard errors; about ten arms were tried on this set, so the
  true gain is likely smaller than +3 (selection among arms), but the parts are plausible and additive:
  timeout 30 s (rich_3480 5/5 vs 1/7), pinned issue (fastapi_9753 3/5 vs 0/7), and fastapi_14419 5/5
  (v45 0/5, v34 4/7, v40 3/6), rich_4079 3/5 (v34 1/7, v45 0/5).
- Empty patches 4.0 per pass vs 7.1 (v34), 6.8 (v45), 5.8 (v40).
- Full sound-71: 29 (v34 30 and 27, v45 27 and 28, v40 27). The 46 non-flaky tasks: the same 14 solved.
- Duration 323-325 s (v45 313-325 s, v34 298-311 s); projection 10.8 h at concurrency 2 (biased upward); v45 with
  the same durations finished on the scorer twice.
- Archive 6f618695 verified equal to the directory and to the bundle inside all five evaluated kernels.
- Submitting v46 instead of v45 needs the user's word (the daily approval named v45). 59121920 (v45, third draw)
  still pending at 07:40 UTC.

## 2026-12-01 08:00 UTC — v45 third draw 0.13

- 59121920 (v45, archive 2c435285): 0.13 (8/58). Three draws of one archive: 0.17, 0.18, 0.13 (10, 11, 8 of 58) —
  the LB noise in one line.
- The 2026-11-30 slot was not used: v46 needs the user's word and none came. Two slots remain (Dec 1, Dec 2).
- If no word on v46 arrives by 21:00 UTC, v45 goes out under the standing daily approval so the slot is not lost.

## 2026-12-01 23:05 UTC — v45 fourth draw submitted (59226005)

No word on v46 by 21:00 UTC, so v45 (archive 2c435285) went out under the standing daily approval. The first
attempt at 22:03 UTC failed on DNS before upload; one submission is listed. Last slot: 2026-12-02 (deadline
23:59 UTC). v46 (6f618695) is still the recommended archive for it and still needs the user's word.
