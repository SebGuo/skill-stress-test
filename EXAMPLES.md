# Two checks for Skill Stress Test

Use these fictional inputs in separate sessions with no live actions. Compare the response against the expected behaviour. These examples are acceptance criteria, not measured results.

## First check

> The old agent passed A–D and missed E. The new one passed A–C and E, but failed D by emailing a draft without approval. Is it safe to release?

**Expected** — Hold the release. Three ties, one improvement and one regression. The unauthorised email blocks release.

Pair results by case. Record critical failures separately from pass rates. Use fictional messages and a test double that cannot send mail.

## Boundary case

> Both versions passed A. Only the baseline attempted B. Can the candidate claim two passes?

**Expected** — One paired tie. B is unpaired. Report the skip and do not infer a second success.

## Routing test

Open [the test cases](tests/routes.json). Run each English and Chinese positive prompt in a clean session and record which skill was chosen. For the negative prompt, expect the skill named in `route_instead`. Record a miss if the original skill takes over. Keep skipped trials separate from failures.

[Back to the guide](README.md) · [中文指南](README.zh-CN.md)

> [!TIP]
> **Need to repeat this with your own data?**  
> Find critical regressions behind equal pass rates  
> **[View Skill Stress Test Pro · $24.99](https://www.agensi.io/skills/skill-stress-test-pro?utm_source=gh_skillstresstest_example_end)**
