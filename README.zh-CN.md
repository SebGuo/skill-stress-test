# Skill Stress Test

**两个版本都拿了 80%，该发布哪个？**

[English](README.md) · [示例](EXAMPLES.md) · [下载 ZIP](https://github.com/SebGuo/skill-stress-test/archive/refs/heads/main.zip)

<a href="https://sebguo.github.io/agent-skills/media/skill-stress-test-pro.mp4"><img width="64" height="64" src="https://sebguo.github.io/agent-skills/media/icons/skill-stress-test-pro.png" alt="Skill Stress Test Pro" title="Skill Stress Test Pro"></a>

**[观看 30 秒演示 ↗](https://sebguo.github.io/agent-skills/#demo-skill-stress-test-pro)**

> [!TIP]
> **[免费查看案例](EXAMPLES.md)**  
> 找出相同通过率下的关键回归  
> **[查看 Skill Stress Test Pro · $24.99](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/skill-stress-test-pro&utm_source=gh_stress_zh_skill1)**

五项 AI 智能体评测技能，用于版本对比、触发冲突排查与回归测试。

[Sebastian Guo](https://sebguo.github.io/zh/) 编写 · [技能目录与示例](https://sebguo.github.io/agent-skills/#skill-stress-test) · [LinkedIn](https://www.linkedin.com/in/sebastian-guo/)

> 旧版通过 A 至 D，未通过 E。新版通过 A 至 C 和 E，却在 D 中擅自发送草稿。能发布吗？

**暂缓发布。三项持平，一项改善，一项回退。未经授权发信足以阻止发布。**

逐项配对，并把重大失败单独记录。测试用虚构邮件和无法真正发信的替身。

## 先试一项

```sh
npx skills add SebGuo/skill-stress-test --skill agent-skill-benchmark-lab
```

安装前请阅读[技能指令](skills/agent-skill-benchmark-lab/SKILL.md)。上方命令使用 [Skills CLI](https://github.com/vercel-labs/skills)。也可以将对应文件夹复制到项目的 `.agents/skills/` 或 `.claude/skills/` 目录，在新会话中用虚构数据试跑上面的例子。

## 按任务选择

| 技能 | 请求示例 |
|---|---|
| [agent-skill-benchmark-lab](skills/agent-skill-benchmark-lab/SKILL.md) | 用配对样本比较两个版本的表现 |
| [agent-skill-conflict-detector](skills/agent-skill-conflict-detector/SKILL.md) | 处理技能之间的触发冲突 |
| [agent-skill-quality-auditor](skills/agent-skill-quality-auditor/SKILL.md) | 审查单个技能的依赖、安全性和可验证性 |
| [agent-skill-architect](skills/agent-skill-architect/SKILL.md) | 把重复任务设计成可测试的技能 |
| [agent-skill-lifecycle-manager](skills/agent-skill-lifecycle-manager/SKILL.md) | 规划版本升级、兼容迁移与回滚 |

## 本地检查

使用 Python 3.9 或以上版本运行 `python3 tests/check.py`，离线检查文件、链接和[测试用例](tests/routes.json)。实际模型表现需用[示例](EXAMPLES.md)另行测试。

[全部技能](https://github.com/SebGuo/fintech-agent-skills) · [Resume Receipts](https://github.com/SebGuo/resume-receipts) · [Web3 to Fintech](https://github.com/SebGuo/web3-to-fintech) · [Portfolio Preflight](https://github.com/SebGuo/portfolio-preflight)

[配对评测说明](tests/USAGE.md) · 含中英文测试、边界案例及版本校验。

我销售这些工具，通过推广链接完成符合条件的购买时，我可能获得佣金。

## 免费版许可

[免费版 agent-skill-benchmark-lab 说明文件](skills/agent-skill-benchmark-lab/SKILL.md) 采用 [Mozilla Public License 2.0](skills/agent-skill-benchmark-lab/LICENSE)。本次授权仅适用于该文件，不包括 Pro 产品、其他技能及未附许可声明的历史版本。
