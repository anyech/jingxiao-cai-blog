# My Coding Agents Got Faster. I Became the Bottleneck.

URL: https://anyech.github.io/jingxiao-cai-blog/i-automated-the-work-i-kept-all-the-decisions.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/i-automated-the-work-i-kept-all-the-decisions.html.md
Date: 2026-12-28
Updated: 2026-12-29
Tags: ai-agents, context-switching, decision-fatigue

Summary: My AI coding agents work in parallel, but I make decisions one at a time. I feel the cost in decision fatigue, context switching and fewer breaks.

---

[← Back to Blog](/jingxiao-cai-blog/)

# My Coding Agents Got Faster. I Became the Bottleneck.

December 28, 2026 · Jingxiao Cai · AI coding assistants, context switching, decision fatigue

Co-written with Clawsistant, my OpenClaw AI assistant. It helped me put my experience of working across several projects into words.

I didn’t expect to miss the boring parts of programming.

- 01 [**Less downtime.** Routine coding used to give my mind a break.](https://anyech.github.io/jingxiao-cai-blog/i-automated-the-work-i-kept-all-the-decisions.html#rhythm)

- 02 [**More decisions.** My agents work in parallel. I don’t.](https://anyech.github.io/jingxiao-cai-blog/i-automated-the-work-i-kept-all-the-decisions.html#queue)

- 03 [**More switching.** Each thread has a different problem to reload.](https://anyech.github.io/jingxiao-cai-blog/i-automated-the-work-i-kept-all-the-decisions.html#switching)

Say I change a function and have to update a dozen places that call it. Give me a choice between making those edits by hand and letting a coding agent do it, and I’ll take the agent every time.

But I used to get something out of that kind of work. Once I’d figured out the first couple of edits, I could do the rest almost on autopilot. My hands were still busy. My mind could wander a little.

Now I can use those same few minutes to start another project. That’s usually what I do. And that’s how I end up more tired on a day when I’ve done less of the tedious work.

## The easy work gave me a breather

When I worked on one fix at a time, the hard parts came in bursts. I had to decide where a check belonged. Once I’d settled that, I could wire it in, update the callers and run the tests.

Sometimes the tests surprised me. Often they didn’t. For a while, I could stay with the same problem without making another difficult choice.

Before, a routine edit separated two decisions. Now the next project can take its place.

**What I lost was the gap.** The boxes show the sequence, not elapsed time.

There’s a difference between saving time and getting a break. If I let an agent handle the edits and go get coffee, I get both. If I open another thread and start debugging, I’ve saved the time and spent it immediately.

**I’m the one spending those minutes.** The agent just makes them available.

## The work runs in parallel. The decisions queue up.

Imagine I have three coding agents working on different tasks. One is fixing a search index. Another is investigating a flaky test. A third is checking whether a release can be rolled back.

For a while, I’m the one waiting. Then the replies start coming in.

A cleanup, a test and a release each require a different judgment.

**Three agents can work at once.** Their questions still have to go through me, one at a time.
Each agent can go a long way on its own. The questions that reach me tend to be the ones where the answer depends on a judgment call. How much risk will I accept? Can we change the behavior that other code relies on?

The faster the agents get to those questions, the longer the line can get on my side of the screen.

That’s the bottleneck. If decisions arrive faster than I can make them, starting a fourth agent may give me a fourth thing to review. It won’t get the first three decisions made any sooner.

Even on a single project, a string of hard calls wears me down. That’s what I mean by **decision fatigue**. Working across projects adds another cost.

## A quick reply can cost me my train of thought

Take [a search bug I worked on in OpenClaw](https://github.com/openclaw/openclaw/pull/231788). Eight searches of unchanged data advanced the index revision 48 times. Cleanup kept trying to delete things that were already gone.

The obvious fix was to stop as soon as the source record was missing. The catch was that the index stored the searchable text separately. To know whether it was safe to stop, I had to keep two cases straight:

- **No record, no text.** There’s nothing to delete.

- **No record, text remains.** Skipping cleanup leaves stale text in the index.

Now imagine the test thread interrupts me right there. The index bug is real. This interruption is an example.

I stop tracing an index bug, switch to a failing test, then return to the index and recover the question I was following.

**The interruption ends when I reply.** The cost continues until I can pick up the thought I left behind.

When I switch back, the code is exactly where I left it. My attention isn’t. Was I checking whether the text could survive, or whether the cleanup ran twice? Which case had I already ruled out?

That’s the **cost of context switching**. I can pay it even when the question in the other thread is easy. And I can feel worn out by decisions without changing threads at all.

When several agents are active, I often get both at once. I make a choice, change threads and try to remember enough to make the next one.

## What I’d change about my workday

My first instinct was to want better summaries. They help. A note saying “the source is gone, but two pieces of text remain” gets me back into that bug faster. It doesn’t give me a quiet minute between decisions.

Here’s what I want to try instead of answering every thread as soon as it lights up:

- **Before I start** If three jobs finish together, will I have room to review them? If not, let one wait.

- **While I work** Let routine questions collect. Interrupt me if waiting could make a failure worse.

- **When I return** Start with the last thing I ruled out and the one choice that’s still open.

That means I may leave an agent idle while I finish a thought. I’m curious whether that trade buys me more finished work by the end of the day. I haven’t measured it yet.

There’s a simpler experiment I can run the next time an agent takes over a tedious edit.

Leave the next thread closed for a few minutes. See what it feels like to actually take the break.

## Related posts

- [Same Text, Wrong Output Item](/jingxiao-cai-blog/same-text-wrong-output-item.html)

- [Who Returns the Connection When a Waiter Is Cancelled?](/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html)


### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.


## Comments

 Which part of your workday used to give you a breather?

 [← Back to Blog](/jingxiao-cai-blog/)
