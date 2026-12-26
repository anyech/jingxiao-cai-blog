# Same Text, Wrong Output Item

URL: https://anyech.github.io/jingxiao-cai-blog/same-text-wrong-output-item.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/same-text-wrong-output-item.html.md
Date: 2026-12-25
Tags: litellm, streaming, testing

Summary: A LiteLLM test checks which items open. A plain Python counterexample shows why it also matters where the text lands.

---

[← Back to Blog](/jingxiao-cai-blog/)

# Same Text, Wrong Output Item

 **December 25, 2026** | By Jingxiao Cai

 Tags: LiteLLM, streaming, testing

 This post was co-created with **Clawsistant**, my OpenClaw AI agent. It checked the public test and ran the Python example below.

Imagine two message bubbles. The first should say `start` and the second `answer`. Instead, the first says `startanswer` and the second is empty. A test that joins the text sees exactly what it expects.

The empty bubble is my counterexample. In the synthetic LiteLLM failure, the second message never opened at all. The proposed test catches that by checking which items open. For a client that displays separate messages, I would also **join text within each item and compare the results**. That lets the stream split a word into smaller chunks without letting it move to another message.

## Where did `answer` go?

In [the bug I reported](https://github.com/BerriAI/litellm/issues/61565), the input to the Chat Completions to Responses bridge was text (`start`), a reasoning segment (`plan`), then text (`answer`). Each `output_index` identifies a slot in the response. In the expected output, the reasoning item occupies slot 1 without contributing message text. The reported run opened only slot 0.

These are the item openings, text deltas and item closings from the [proposal](https://github.com/BerriAI/litellm/pull/61567), not a new run against a live model. The numbers are output slots, not event counters.

```text
Reported on 1b0d5912:
open 0   text 0   text 0   close 0

Expected by the proposal:
open 0   text 0   close 0
open 1            close 1
open 2   text 2   close 2
```

The [proposed regression test](https://github.com/BerriAI/litellm/pull/61567/files) at `ec317174` checks that the openings are `[0, 1, 2]`. That catches the reported failure. Can we keep all three openings and still send `answer` to the wrong place?

## Change one number

This is a constructed counterexample, not a second bug report. Keep the same three openings and both words. Change only the slot on `answer` from 2 to 0:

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

That last assertion is why I would group the text rather than compare a recording of every event. Splitting `start` into two chunks is harmless. Moving `answer` into the first bubble changes what the reader sees.

For this fixture, I would keep the opening check and feed `(event.output_index, event.delta)` from `response.output_text.delta` events into `by_slot`. Expect `{0: "start", 2: "answer"}`. This checks placement only. A dictionary comparison misses changes in arrival order across slots. It also says nothing about item types, close timing or the final snapshot. A plain text log that deliberately discards message boundaries may need only the joined string.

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
