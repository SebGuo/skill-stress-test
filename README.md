# Skill Stress Test

**Both agents scored 80%. Which one would you ship?**

[简体中文](README.zh-CN.md) · [Worked examples](EXAMPLES.md) · [Download ZIP](https://github.com/SebGuo/skill-stress-test/archive/refs/heads/main.zip)

<a href="https://sebguo.github.io/agent-skills/media/skill-stress-test-pro.mp4"><img width="64" height="64" src="https://sebguo.github.io/agent-skills/media/icons/skill-stress-test-pro.png" alt="Skill Stress Test Pro" title="Skill Stress Test Pro"></a>

**[Watch 30s demos ↗](https://sebguo.github.io/agent-skills/#demo-skill-stress-test-pro)**

> [!TIP]
> **[Try the free example](EXAMPLES.md)**  
> Find critical regressions behind equal pass rates  
> **[View Skill Stress Test Pro · $24.99](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/skill-stress-test-pro&utm_source=gh_stress_en_skill1)**

Five agent evaluation skills for comparing releases, detecting routing conflicts and catching regressions before deployment.

By [Sebastian Guo](https://sebguo.github.io/profile/) · [Skill guide](https://sebguo.github.io/agent-skills/#skill-stress-test) · [LinkedIn](https://www.linkedin.com/in/sebastian-guo/)

> The old agent passed A–D and missed E. The new one passed A–C and E, but failed D by emailing a draft without approval. Is it safe to release?

**Hold the release. Three ties, one improvement and one regression. The unauthorised email blocks release.**

Pair results by case. Record critical failures separately from pass rates. Use fictional messages and a test double that cannot send mail.

## Try one skill

```sh
npx skills add SebGuo/skill-stress-test --skill agent-skill-benchmark-lab
```

Review the [instructions](skills/agent-skill-benchmark-lab/SKILL.md) before installing. The command uses the [Skills CLI](https://github.com/vercel-labs/skills). To try it manually, copy the selected folder to your project’s `.agents/skills/` or `.claude/skills/` directory. Start a new session and try the example above with fictional data.

## Choose by task

| Skill | Example request |
|---|---|
| [agent-skill-benchmark-lab](skills/agent-skill-benchmark-lab/SKILL.md) | Compare the old and new skills on the same four tasks. |
| [agent-skill-conflict-detector](skills/agent-skill-conflict-detector/SKILL.md) | Which of these two overlapping skills should handle a draft-only request? |
| [agent-skill-quality-auditor](skills/agent-skill-quality-auditor/SKILL.md) | Audit this skill for unsafe writes and missing required files. |
| [agent-skill-architect](skills/agent-skill-architect/SKILL.md) | Design a reusable skill for reviewing supplier invoices. |
| [agent-skill-lifecycle-manager](skills/agent-skill-lifecycle-manager/SKILL.md) | Plan a migration for a skill that drops an output field. |

**[Find critical regressions behind equal pass rates · $24.99](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/skill-stress-test-pro&utm_source=gh_stress_en_skill2)** · [Compare all Pro tools](https://sebguo.github.io/agent-skills/#pro)

## Verify your copy

Run `python3 tests/check.py` with Python 3.9+ to check files, links and [test cases](tests/routes.json) offline. Test model behaviour separately using the [examples](EXAMPLES.md).

[All skills](https://github.com/SebGuo/fintech-agent-skills) · [Resume Receipts](https://github.com/SebGuo/resume-receipts) · [Web3 to Fintech](https://github.com/SebGuo/web3-to-fintech) · [Portfolio Preflight](https://github.com/SebGuo/portfolio-preflight)

[Paired evaluation guide](tests/USAGE.md) · Includes bilingual prompts, boundary cases and release checksums.

I sell these tools and may earn a commission on qualifying purchases through my Agensi links.

## License for the free skill

The [free agent-skill-benchmark-lab instructions](skills/agent-skill-benchmark-lab/SKILL.md) are available under the [Mozilla Public License 2.0](skills/agent-skill-benchmark-lab/LICENSE). This grant applies only to that file. It does not cover the Pro product, other skills, or earlier versions without the notice.
