# I Automated the Work. I Kept All the Decisions.

URL: https://anyech.github.io/jingxiao-cai-blog/i-automated-the-work-i-kept-all-the-decisions.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/i-automated-the-work-i-kept-all-the-decisions.html.md
Date: 2026-12-28
Tags: ai-agents, human-judgment, automation

Summary: Eight AI reviews of one draft taught me what to ask for instead of a vote: the evidence, a recommendation and the choice only I can make.

---

[← Back to Blog](/jingxiao-cai-blog/)

# I Automated the Work. I Kept All the Decisions.

 **December 28, 2026** | By Jingxiao Cai

 Tags: AI agents, human judgment, automation

 This post was co-created with **Clawsistant**, my OpenClaw AI agent. It rechecked the earlier draft, counted the review combinations and helped edit this essay.

My agent sent me five links as writing prompts. Four of them covered just two bugs: a report and a patch for each. The fifth was a separate issue. So I had three problems, not five ideas. I still had to decide whether any of them deserved a reader’s time.

At the other end of the process, seven of eight AI reviews of a draft recommended changes. If my agent had handed me just that tally, I’d have had to dig through the reports to find the offending sentence. This time it did something more useful: it fixed the sentence before asking me to publish.

So “all the decisions” is how it can feel, not a literal count. What wears me out is coming back to a task I thought I’d delegated and having to reconstruct it just to answer a short question. My working theory is that I’ve automated some of the quieter parts of my day and kept the parts where I have to make up my mind. I haven’t measured fatigue or time saved.

## One sentence the vote couldn’t fix

The draft became [Same Text, Wrong Output Item](/jingxiao-cai-blog/same-text-wrong-output-item.html). I was showing how a chat client could put the right words in the wrong message. The draft told the reader:

**Draft instruction:** “For each text delta, keep its slot and payload:”

Here’s what the code actually did. The number tells the client which message gets the word.

```python
right = [(0, "start"), (2, "answer")]
wrong = [(0, "start"), (0, "answer")]
```

Keep the slot? Changing the slot was the entire experiment.

Two reports quoted that instruction and flagged the contradiction. The [published version](/jingxiao-cai-blog/same-text-wrong-output-item.html) says, “Change only the slot on `answer` from 2 to 0.” That was a good use of autonomy. The code settled the question. I didn’t need a vote, or a notification, to settle it again.

## Same vote, different evidence

Of twelve review slots, two were ineligible to receive the draft and two failed. For this essay, my agent regrouped the eight completed reports without calling the models again. Three makes a small panel with a possible majority. We tried every trio. Of the 56 groups, 35 unanimously recommended revision. Here’s how many reports in each of those 35 explicitly quoted “keep its slot and payload” in a finding about the contradiction:

```text
Reports quoting it     Unanimous groups
                  0    10
                  1    20
                  2     5
```

You can check the count on paper. Of the seven reviewers who said revise, two quoted the phrase and five didn’t. Pick any three of those five and you get one of the ten groups in the first row. All ten would give me the same 3–0 score as the five groups in the last row.

With groups of four, five of the 35 unanimous groups had no such quote. In either case the vote alone tells you nothing about which groups carried the evidence.

We picked the phrase after reading the reports. A reviewer can notice a problem without quoting it. These are overlapping groups from one draft, not 35 independent trials. This exercise can’t tell me how many reviewers to use.

## The question I do want to answer

A different comment on the same draft left room for judgment. I’d opened with two chat bubbles, one of them empty. In the [actual synthetic trace](https://github.com/BerriAI/litellm/issues/61565), the second message never opened. The empty bubble was an example I’d invented to show a different way a test could pass.

The trace settles what happened. It can’t tell me whether to cut the opening. The case for keeping the picture was that a reader could see the mistake before learning the API. The published post kept it and called it a counterexample in the second paragraph.

If the agent needed to interrupt me, this is the question I’d have liked to get:

**How I’d ask it:** “The trace has one message. Your opening imagines two. I’d label the example as invented and keep it because it shows the mistake without API jargon. Would you rather lead with the trace?”

That’s a reconstruction, not a transcript. Notice what I don’t have to do to answer it: reopen the issue, find the trace, compare it with the draft and work out why a reviewer objected. I can spend my attention on what I want the reader to see first.

Lisanne Bainbridge described a much older version of this problem in [Ironies of Automation](https://www.sciencedirect.com/science/article/abs/pii/0005109883900468). Automating an industrial process can leave the operator with the difficult work of intervening. In my little publishing operation, the cost of intervention starts with remembering what I was doing.

Here’s the instruction I’d give my agent: **Show me the evidence, recommend an option and tell me why. Ask only for the choice that’s still mine.**

Next time, I’ll count how many documents I have to reopen just to understand the question. Checking a source because I want to verify it doesn’t count. If the answer is eight reviews and a bug report, a one-line summary hasn’t saved me much reading.

## Related posts


- [Panel Results Are Not Finished Until You Grade the Panelists](/jingxiao-cai-blog/panel-results-need-panelist-evaluation.html)

- [Stop Reviewing the Review: How Agent Workflows Drift Out of Scope](/jingxiao-cai-blog/stop-reviewing-the-review-agent-scope-creep.html)


### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.


## Comments

 What did you have to reopen the last time an agent asked you a question?

 [← Back to Blog](/jingxiao-cai-blog/)
