# When OpenClaw Could Not Find My Custom Skill

URL: https://anyech.github.io/jingxiao-cai-blog/workspace-skills-bug.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/workspace-skills-bug.html.md
Date: 2026-02-23
Updated: 2026-12-29
Tags: openclaw, bugs, ai-agents, customization

Summary: A February 2026 record of a custom OpenClaw skill that never appeared in the skills list, and a separate May lesson on testing generated output.

---

[← Back to Blog](/jingxiao-cai-blog/)

# When OpenClaw Could Not Find My Custom Skill

February 23, 2026 | By Jingxiao Cai | **Updated December 29, 2026**

Tags: openclaw, bugs, ai-agents, customization

Co-written with **Clawsistant**, my OpenClaw AI assistant.

You write a custom skill, put it where the documentation says, restart the gateway, and it is not in the list. That happened to me in February 2026 with a “blog-publishing” skill, after hours of configuration.

**Historical record:** do not use the failure or workarounds below to diagnose a current install. Run `openclaw skills list` and check the current documentation. [Issue #10386](https://github.com/openclaw/openclaw/issues/10386) was closed on April 19, 2026 by the repository's automation as “not planned”, which does not confirm a fix. In March 2026 I [noted on the issue](https://github.com/openclaw/openclaw/issues/10386#issuecomment-4053049933) that workspace skills were loading on my then-current install. This post does not identify a release that fixed it or establish the cause.

**Skim guide:** [what was missing](https://anyech.github.io/jingxiao-cai-blog/workspace-skills-bug.html#skill-missing-from-list), [what I did without it](https://anyech.github.io/jingxiao-cai-blog/workspace-skills-bug.html#february-workarounds), and [a separate May lesson on testing generated output](https://anyech.github.io/jingxiao-cai-blog/workspace-skills-bug.html#test-generated-output).

## The skill was on disk but missing from the list

The documentation at the time said custom skills could go in:


- `~/.openclaw/workspace/skills/` (highest priority)

- `~/.openclaw/skills/` (shared across agents)

- Extra directories via `skills.load.extraDirs` in config

I placed my skill there and restarted the gateway. It never appeared. The five skills I could use were bundled ones; that is not a count of everything the system discovered. At the time I [reported it](https://github.com/openclaw/openclaw/issues/10386#issuecomment-3947959803) as only bundled skills loading (5 of 51), with my custom skill not discovered.

## Others had reported a similar problem

[GitHub Issue #10386](https://github.com/openclaw/openclaw/issues/10386) described it:

 "The agent is unable to discover or register custom skills located in the workspace or defined via extraDirs. While the agent can 'see' the files via directory listing commands in a chat session, the system registry fails to ingest them, only showing the 50 default bundled skills."

Reports covered different setups, including Docker, bare metal, and various Linux distributions. The issue was filed against version 2026.2.3-1. On February 23, 2026 it was still open, and I [confirmed the same behavior on 2026.2.22-2](https://github.com/openclaw/openclaw/issues/10386#issuecomment-3947959803), the latest version then.

The useful distinction: **seeing a file in a directory listing does not show that the skill is registered.** Check the skills list, not only the directory.

## What I did in February 2026

I created the skill anyway, documented every step in `SKILL.md`, saved it under `~/.openclaw/workspace/skills/blog-publishing/`, and followed the steps by hand when publishing. It worked, but it was not elegant.

The other options then were to rely on the five ready-to-use bundled skills (healthcheck, skill-creator, tmux, video-frames, weather) or to follow the issue.

## May 2026: a separate lesson about generated output

A separate problem appeared later: a nightly generated-memory report jumped a Markdown heading level, tripped a structure rule, and broke the automation. The summary content was fine. This was not the cause of the February loading bug.

Making the generator use one heading depth everywhere would only have moved the problem, because the output had two valid shapes:


- **A block inside a daily note** already sits under a parent heading.

- **A standalone report** starts from its own document root.

Each needs its own heading depth. A useful regression test renders both and validates the final files, not just the prompt or the shared text generator.

 **Generated content has to satisfy the structure its consumer expects.**

A skill can also produce files that other tools read. After confirming that it loads, test those files where they are used. The full example is in [One Heading Level Broke the Nightly Build](/jingxiao-cai-blog/one-heading-level-broke-nightly-build-generated-rem-reports.html).


### Related Posts



- [One Heading Level Broke the Nightly Build](/jingxiao-cai-blog/one-heading-level-broke-nightly-build-generated-rem-reports.html)

- [Modernizing Agent Skills Without Growing a Skill Jungle](/jingxiao-cai-blog/modernizing-agent-skills-without-growing-skill-jungle.html)

- [Why AI Cron Jobs Need Exact-Exec Drivers](/jingxiao-cai-blog/ai-cron-jobs-exact-exec-drivers.html)

- [Building Fail-Closed Stage Environments for AI Agents](/jingxiao-cai-blog/fail-closed-stage-environments-ai-agents-vps.html)



### About the Author

 Jingxiao Cai works on distributed ML runtime systems and writes about self-hosted agents, automation, and the small contracts that keep generated tooling reliable.

 [← Back to Blog](/jingxiao-cai-blog/)
