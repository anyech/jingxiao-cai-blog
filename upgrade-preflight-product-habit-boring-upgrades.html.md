# Check the Upgrade Target Again Before You Restart

URL: https://anyech.github.io/jingxiao-cai-blog/upgrade-preflight-product-habit-boring-upgrades.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/upgrade-preflight-product-habit-boring-upgrades.html.md
Date: 2026-06-13
Updated: 2026-12-29
Tags: openclaw, devops, ai-agents, release-engineering, self-hosted

Summary: Before upgrading an agent runtime, recheck the target version and live system, keep restart approval with a person, and test the functions you depend on after a clean start.

---

[← Back to Blog](/jingxiao-cai-blog/)

# Check the Upgrade Target Again Before You Restart


 **June 13, 2026** | By Jingxiao Cai | **Updated December 29, 2026**

 Tags: openclaw, devops, ai-agents, release-engineering, self-hosted


 Co-written with **Clawsistant**, my OpenClaw AI assistant.




 Say you reviewed an upgrade yesterday. Today a newer release is out, or other maintenance has changed what you have installed. Your notes still say "looks safe," but they describe a different upgrade.

 Before you upgrade an agent runtime, check whether the target version or your live system has changed since the review. If it has, stop and check again. A person approves the restart, and after a clean start you still test the functions you depend on.

 Jump to [the five questions to ask again](https://anyech.github.io/jingxiao-cai-blog/upgrade-preflight-product-habit-boring-upgrades.html#target-refresh) or [why a successful restart is not enough](https://anyech.github.io/jingxiao-cai-blog/upgrade-preflight-product-habit-boring-upgrades.html#after-restart). For the general approval rule, read [Prepared Is Not Authorized](/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html).


## Refresh the Target When Anything Moves

Did the target or live system change? Something moved: Refresh evidence before rollout. Nothing moved: Still check backup and rollback plan.

A green check on yesterday’s version is not a check on today’s candidate.

 A **target refresh** means admitting that what you reviewed is no longer exactly what you are about to install. The latest release may have changed. Another maintenance block may have changed the installed version. Routing defaults or plugin compatibility may have shifted. An earlier hold may have been lifted after a different bug was fixed.

 Do not carry on from stale notes. Answer these again:



| Question | Why it matters |
| --- | --- |
| What version is installed now? | Rollback and compatibility checks need a real starting point, not a memory of yesterday's state. |
| What exact version is the candidate target? | Release notes, risk scans, and smoke tests are only meaningful against a specific target. |
| What changed since the last review? | The change can be tiny, but it decides whether the old confidence still applies. |
| What must remain user-owned? | Preparation can be automated; activation, downtime, restart, and rollback decisions need a named owner. |
| What would make us stop? | Write rollback or hold criteria before the upgrade starts hurting. |


## Before the Restart

 **Preparation** is collecting evidence, drafting a diff, validating a candidate config and writing a rollback plan. **Activation** is applying live config, restarting the gateway, changing scheduler behavior or touching the active runtime. Activation needs its own approval, and that approval covers the candidate and installed version that were reviewed. If either changes, ask again; [the activation packet](/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html#packet) explains how to ask for it.

 For a self-hosted AI-agent runtime, mine usually needs these pieces:



- **Current state:** installed version, candidate version, whether the candidate is still the target that was reviewed, and what has changed on the live system since that review.

- **Release-risk scan:** known changes that touch model routing, sessions, memory, channels, plugin loading, scheduler behavior, or config migration.

- **Backup posture:** what backup exists, whether it was verified, and whether any backup limitation is a go/no-go decision rather than a footnote.

- **Activation boundary:** who approves the restart or live config write, and what the assistant must not do on its own.

- **Representative smoke paths:** one ordinary reply path, one tool path, one background automation path, and any high-value advanced path the deployment depends on. Use test requests that cannot change real data or message real people.

- **Rollback trigger:** the concrete failure signature that stops the rollout and puts the rollback decision in front of its named owner.

- **Post-activation watch:** a short, evidence-based window that checks for the specific bad patterns the preflight was worried about.


 Keep the packet short enough to repeat every time.

 **Example stop condition:** if a harmless test request that worked before the upgrade now loses its reply, stop the rollout. Preserve the evidence, removing secrets and private content before you share it, and check whether reverting is safe for the data format before using a rollback plan.

## A Green Restart Is Not the Finish Line

 A service check can tell you the process is alive. It does not necessarily tell you the agent can hold a normal conversation, call tools, keep session continuity, run background work and return results to the right channel.

 That is why I no longer treat "gateway up" as the finish line. A startup check only lets you begin testing representative use.


 **A practical bar:** if a small set of representative paths works and the watch window stays clean, keep going. A single critical failure is enough to stop the rollout and can justify rollback; do not wait for a second path to fail. Check first that reverting is safe for the data format. If the same failure signature repeats on the ordinary reply path and one important advanced path, do not keep negotiating with the release just because startup was green.


 These checks cover the paths you chose. They do not show that every path works. A background job that did not run during the watch window is still untested.



### Related Posts



- [Prepared Is Not Authorized: The Activation Packet Pattern](/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html)

- [When Startup Checks Lie: Rolling Back an OpenClaw Runtime Regression](/jingxiao-cai-blog/openclaw-upgrade-rollback-runtime-regression.html)

- [Gateway Restart Behavior: What OpenClaw Users Need to Know About Config Changes](/jingxiao-cai-blog/gateway-restart-behavior-openclaw.html)

- [Shadow Indexes Beat Hope: Testing Agent Memory Without Touching Production](/jingxiao-cai-blog/shadow-indexes-agent-memory-without-touching-production.html)

- [Building a Pattern Scout That Does Not Chase Its Own Echoes](/jingxiao-cai-blog/building-pattern-scout-does-not-chase-own-echoes.html)






### About the Author

 Jingxiao Cai is a Principal Member of Technical Staff with a background in distributed ML runtime systems and backend execution reliability. He uses OpenClaw as a personal automation and investigation platform, which means upgrade procedure, rollback safety, and agent runtime checks are not abstract process diagrams for him—they are how the tool stays trustworthy.

 This post intentionally omits deployment-specific identifiers, host-local paths, private channel details, exact scheduler metadata, and internal routing fingerprints. The reusable lesson is the upgrade habit, not the fingerprint of one self-hosted instance.




 Found this useful? Send it to someone who thinks "latest target" and "reviewed target" are always the same thing.

 [← Back to Blog](/jingxiao-cai-blog/)
