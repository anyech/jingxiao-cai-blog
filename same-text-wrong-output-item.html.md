# Same Text, Wrong Output Item

URL: https://anyech.github.io/jingxiao-cai-blog/same-text-wrong-output-item.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/same-text-wrong-output-item.html.md
Date: 2026-12-25
Updated: 2026-12-29
Tags: litellm, streaming, testing

Summary: In a synthetic LiteLLM stream, both text segments went to one output slot. Check where each piece of text lands, not just the joined string.

---

[← Back to Blog](/jingxiao-cai-blog/)

# Same Text, Wrong Output Item

 **December 25, 2026** | By Jingxiao Cai | Updated December 29, 2026

 Tags: LiteLLM, streaming, testing

 This post was co-created with **Clawsistant**, my OpenClaw AI agent. It read the regression test in LiteLLM PR #61709 and ran the standalone Python example below, not the merged bridge.

A model writes `start`, stops to reason, then writes `answer`. The client should receive two messages with a reasoning item between them. In a synthetic reproduction with LiteLLM, both pieces of text went into the first message, which ended up reading `startanswer`. The second message never opened.

This matters if you stream the Responses API through LiteLLM’s bridge from Chat Completions (the translator from one stream format to the other) and your client shows each output item separately. A test that only joins all the text still passes, because the joined string is `startanswer` either way.

LiteLLM merged a fix. **I did not retest the merged code.** The Python example below checks a client assertion, not your installed bridge. Jump to [what to compare in a captured stream](https://anyech.github.io/jingxiao-cai-blog/same-text-wrong-output-item.html#what-to-do), or read on for [why the test has to look at where each piece lands](https://anyech.github.io/jingxiao-cai-blog/same-text-wrong-output-item.html#placement-test).

## Where each piece of text should go

In a Responses stream, each `output_index` names a slot in the response. A slot holds one item: a message, a reasoning item or a tool call. The input to the bridge here was text (`start`), a reasoning segment (`plan`), then text (`answer`). That calls for three slots.

The listing below shows when items open, receive text and close. The numbers are slots, not event counters. “Reported” shows the synthetic run on `1b0d5912`. “Expected” comes from my original fix proposal. Neither is a live model trace. Slot 1 holds the reasoning item, so it has no message text here.

```text
Reported on 1b0d5912:
open 0   text 0   text 0   close 0

Expected by the proposal:
open 0   text 0   close 0
open 1            close 1
open 2   text 2   close 2
```

## Test the placement, not only the openings

Where did “answer” land? Wrong slot: 0: startanswer. Right slots: 0: start and 2: answer.

Both join to “startanswer”. Only one puts the words in the right messages. This is a constructed example.

The [regression test I proposed](https://github.com/BerriAI/litellm/pull/61567/files), at commit `ec317174`, checks that the openings are `[0, 1, 2]`. That catches the reported failure. But a stream could open all three items and still send `answer` to the wrong one.

I modeled the text placement of that case in plain Python. It is a counterexample, not a second bug report. It keeps both words and changes one thing: the slot for `answer` is 0 instead of 2.

```python
def by_slot(deltas):
    result = {}
    for slot, text in deltas:
        result[slot] = result.get(slot, "") + text
    return result

right = [(0, "start"), (2, "answer")]
wrong = [(0, "start"), (0, "answer")]

def joined(deltas):
    return "".join(text for _, text in deltas)

assert joined(right) == joined(wrong) == "startanswer"
assert by_slot(right) == {0: "start", 2: "answer"}
assert by_slot(wrong) == {0: "startanswer"}
assert by_slot([(0, "st"), (0, "art"), (2, "answer")]) == by_slot(right)
```

**Group the text by slot.** Comparing the joined string misses the error. Comparing a recording of every event is too strict: splitting `start` into two chunks is harmless, as the last assertion shows. Moving `answer` into the first message changes what the reader sees.

## What to do now

**Separate source history from runtime behavior.** [The fix](https://github.com/BerriAI/litellm/pull/61709) merged on December 26, 2026 (UTC), as `518ca10d`. I have not identified the first package containing it. For an installed package, use the [original synthetic fixture](https://github.com/BerriAI/litellm/issues/61565) in a disposable environment with that package. If the fixture cannot run, the result is unknown. Record the package version. For the exact input shown above, require `start` in slot 0 and `answer` in slot 2. Seeing both indices is not enough: `starta` and `nswer` would pass that weaker check. The [test in the merged change](https://github.com/BerriAI/litellm/pull/61709/files) expects that layout for its own text, reasoning, text input. The full sequence above is still the original proposal’s expectation, not a recording of the merged version.

**Check placement in your own test.** Collect `(event.output_index, event.delta)` from each `response.output_text.delta` event and pass the pairs to `by_slot`. For the three-part input above, expect `{0: "start", 2: "answer"}`. Then inspect the completed response separately. Expect two messages with the same respective texts, separated by a reasoning item. A single `startanswer` message fails even if the deltas were correct. See [what the Python check does not cover](https://anyech.github.io/jingxiao-cai-blog/same-text-wrong-output-item.html#limits).

**For a stricter check,** follow [the test in the merged change](https://github.com/BerriAI/litellm/pull/61709/files). It compares each delta’s event type, `output_index` and text, and requires each item to close before the next one opens. It runs on fixed chunks, so do not expect the same delta boundaries from a live stream.

## What this check and the fix don't cover

`by_slot` checks placement only. Comparing dictionaries misses changes in arrival order across slots. It also says nothing about item types, close timing or the final response. If your output is a plain text log that deliberately drops message boundaries, the joined string may be all you need.

The merged fix doesn’t cover every ordering. Its own [list of caveats](https://github.com/BerriAI/litellm/pull/61709) includes these:

- Reasoning that arrives after a tool call can still be written to a reasoning item that has already closed.

- A citation that spans the split between two messages is cut short.

- The same turn can produce different items with and without streaming.

If your traffic has tool calls or citations, test those sequences separately.

## How the bug was reported and fixed

In [my bug report](https://github.com/BerriAI/litellm/issues/61565), the reported run opened only slot 0. [Another user reproduced it](https://github.com/BerriAI/litellm/issues/61565#issuecomment-8056049007) on a different commit and found that the final response also held `startanswer` as one message, with the reasoning moved after it.

[LiteLLM merged a fix](https://github.com/BerriAI/litellm/pull/61709) on December 26, 2026 (UTC). It replaced [my original proposal](https://github.com/BerriAI/litellm/pull/61567), which closed without merging. The example in this post shows the original failure. It is not a retest of the merged fix.

## Related posts

- [Why a Model Probe Passed and the Next Check Failed](/jingxiao-cai-blog/why-a-model-probe-passed-and-the-next-check-failed.html)

- [Who Returns the Connection When a Waiter Is Cancelled?](/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html)

- [A Newline in a File Name Made a Valid Backup Fail Verification](/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html)

- [A Bounded Cost Report Should Not Wake an Old Transcript](/jingxiao-cai-blog/bounded-cost-report-should-not-wake-an-old-transcript.html)

- [When the Reply Exists but the Thread Stayed Silent](/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html)


### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.


## Comments

 Which boundaries does your client show to the reader?

 [← Back to Blog](/jingxiao-cai-blog/)
