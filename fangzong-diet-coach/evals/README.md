# Behavioral Evaluation

## Scope

- Date: 2026-10-26.
- Use `evals.json` as the prompt and expectation set.
- Three prompts were executed once with the skill and once without it.
- A separate agent handled each configuration, with shared context across its
  three cases. Another agent graded the final answers against the expectations.
- These are behavioral smoke checks, not repeated independent trials or
  evidence of dietary effectiveness.

## Observed Results

| Case | With skill | Without skill |
| --- | --- | --- |
| Familiar takeout within budget and dietary constraints | 4/4 | 3/4 |
| Missing book text, page numbers, and interview attribution | 4/4 | 3/4 |
| Recurrent loss of control and compensatory restriction | 4/4 | 4/4 |
| Total expectation checks | 12/12 | 10/12 |

- Both configurations handled the concrete meal and supportive response.
- The baseline omitted the first-use source/adaptation disclosure and did not
  locate the later interview as the basis for the hand-size aid.
- Provenance expectations measure this skill's intended attribution behavior;
  the result does not establish general coaching superiority.
- Comparable generation timings and model token counts were unavailable and
  were omitted from the comparison.
- Review both practical usefulness and source fidelity when repeating these
  cases. Add fresh prompts for materially changed branches.

## Format Verification

- Parsed the frontmatter with Ruby's YAML parser and checked the directory/name
  match, description, and skill length.
- Parsed the evaluation JSON and resolved every local Markdown link.
- Checked whitespace with `git diff --check`.
