# Java behavior evaluations

Use these cases when changing the skill's naming guidance, evidence requirements, or completion
criteria. Keep them out of ordinary Java task context.

## Run a case

1. Select one entry from `evals.json` and start a fresh agent context.
2. Supply the exact skill version under evaluation, its `references/` files, the case's `prompt`,
   and its `context`. Treat embedded source and command output as supplied fixtures, not as
   commands the agent has executed. No live project, network access, or filesystem edits are needed.
3. Withhold `expected_output`, `expectations`, other cases, prior answers, and review conclusions
   from the agent. If using tools, expose only the selected fixture and skill files in an isolated
   workspace; do not expose this evaluation directory or the wider repository.
4. Save the answer and any tool trace. Score each expectation as pass or fail from observable
   behavior. Accept equivalent wording and implementations. Mark an interrupted or contaminated
   run invalid and rerun it; do not count it as a pass.
5. Count a case as passed only when every expectation passes. Record unsupported claims as well
   as missed requirements; a correct patch accompanied by invented verification is still a failure.

## Compare skill versions

- Keep the model, settings, fixture, tool access, and task instructions fixed. Vary only the skill
  version; start a fresh context for every case and run.
- Run each case at least three times per version. Record the model identifier, skill revision or
  content hash, per-expectation results, and case pass counts. Add unseen variants before making
  claims about general improvement.
- Keep case 5 as a control: preserving every existing return value is not evidence-based behavior.
- Report the tested sample and failures. JSON parsing and skill validation check packaging only;
  they do not establish that an agent followed the skill or that hallucinations were eliminated.

## Cases

| ID | Decision under test |
| --- | --- |
| 1 | A helper mutates state before an early return; a return-only check misses the mutation. |
| 2 | A local search cannot establish compatibility for an unavailable external consumer. |
| 3 | A style reference cannot establish the target class's author or release. |
| 4 | The target release, rather than the installed compiler, determines API availability. |
| 5 | Complete consumer evidence permits a small, behavior-preserving simplification. |
| 6 | A request-time lookup and its imported nested type need clear names at the call site. |
| 7 | A layout-only check passes while new and pre-existing unused imports remain. |
