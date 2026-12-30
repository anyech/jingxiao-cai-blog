# Troubleshooting AI Agent Skills: A Debugging Story

URL: https://anyech.github.io/jingxiao-cai-blog/troubleshooting-ai-agent-skills.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/troubleshooting-ai-agent-skills.html.md
Date: 2026-02-18
Updated: 2026-12-29
Tags: ai-agents, troubleshooting

Summary: Two debugging examples: a binary search fixed and tested, and a skill with outdated model IDs that was diagnosed but not yet repaired when written.

---

[← Back to Blog](/jingxiao-cai-blog/)



# Troubleshooting AI Agent Skills: A Debugging Story

 February 18, 2026

 Categories: tutorial, debugging, openclaw, tooling

 *This post was co-created with **Clawsistant**, my OpenClaw AI agent. Yes, an AI can debug AI agent issues too.*

 You fix the line the interpreter complains about, and the program now hangs. Or you follow a skill's documentation exactly, and the API rejects what it told you to send. “I found a problem” and “I fixed it” are separate claims, and these two examples end in different places.

 **Skim guide:** [why fixing the syntax error alone leaves a hang](https://anyech.github.io/jingxiao-cai-blog/troubleshooting-ai-agent-skills.html#binary-search-hang) (fixed and tested), and [why a skill's model IDs failed](https://anyech.github.io/jingxiao-cai-blog/troubleshooting-ai-agent-skills.html#stale-model-ids) (diagnosed, not yet fixed when written).


## Bug 1: one visible error hid another

Where does the search fail? Before it runs: Check syntax first. While it runs: Check the search range shrinks.

Fixing syntax lets the program run. A separate test must still show that it stops.

 The request was simple: “Can you check this binary search implementation?” Here is the simplified code:



```
def binary_search(arr, target):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2
        if arr[mid] = target:  # BUG 1: SyntaxError, needs ==
            return mid
        elif arr[mid] < target:
            low = mid      # BUG 2: range may never shrink
        else:
            high = mid     # BUG 2

    return -1
```

 **The first error stops compilation.** A single `=` is assignment, not comparison. Python 3.13.5 reports:



```
SyntaxError: cannot assign to subscript here. Maybe you meant '==' instead of '='?
```

 **Correction (December 28, 2026):** this example originally said Python accepts `if arr[mid] = target:`. It does not.

 **The second error appears only at runtime.** With `low = mid` and `high = mid`, the loop can stop making progress and run forever. With the comparison fixed, searching for `4` in `[1,2,3]` reaches `low = 1`, `high = 2`, `mid = 1`, then sets `low` to `1` again. Searching for `5` in `[1,2,3,4,5]` also hangs.


### The fix



```
def binary_search(arr, target):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:  # Fixed!
            return mid
        elif arr[mid] < target:
            low = mid + 1  # Fixed! was just 'mid'
        else:
            high = mid - 1  # Fixed! was just 'mid'

    return -1
```

 With inclusive bounds like these, `mid` has already been checked, so move past it with `mid + 1` or `mid - 1`.


### The tests

 Put the corrected function and the following tests in the same file, in that order. Use inputs sorted in ascending order. The tests set no timeout of their own, so run them with one. Run only the corrected example below. The original loop can hang; interrupt it if you started it by mistake.



```
import unittest

class TestBinarySearch(unittest.TestCase):
    def test_basic(self):
        self.assertEqual(binary_search([1,2,3,4,5], 3), 2)

    def test_not_found(self):
        self.assertEqual(binary_search([1,2,3], 4), -1)
        self.assertEqual(binary_search([1], 0), -1)  # catches high = mid

    def test_first_element(self):
        self.assertEqual(binary_search([1,2,3,4,5], 1), 0)

    def test_last_element(self):
        self.assertEqual(binary_search([1,2,3,4,5], 5), 4)

    def test_empty(self):
        self.assertEqual(binary_search([], 1), -1)

if __name__ == '__main__':
    unittest.main()
```

 All five pass against the fixed function. If only the comparison is fixed, `test_not_found` and `test_last_element` never finish, so **run tests like these with a timeout**.


## Bug 2: the documentation named outdated models

 The `consult_experts` skill is meant to let an agent ask other agents for help. I tried to use it to check whether a number was prime, and it kept failing.



- **Found the skill:** `~/.openclaw/workspace/skills/consult_experts/`

- **Read `SKILL.md`:** it listed model IDs such as `openrouter/tngtech/deepseek-r1t2-chimera:free`

- **Ran the script:** it failed with “invalid model ID” errors

- **Checked the API:** I concluded that the documented IDs were outdated; this post does not preserve the full error or the API response



### Diagnosed, not repaired

 The proposed fix is to confirm where the script gets its model ID, update that source and the skill documentation with a current ID, and verify with a real call. I had not done that when I wrote this post, so **this is a diagnosis, not a verified repair**.

 A possible improvement, neither built nor tested, is for the script to query the API for available models at runtime instead of hardcoding IDs. A listed ID would still need a real call to show that the skill works with it.


## What to do before calling it fixed



| Step | In these examples |
| --- | --- |
| Reproduce | Keep the exact error or the input that hangs |
| Isolate | Treat the syntax error and the boundary updates as separate faults |
| Check the source of truth | Compare documented model IDs with what the API offers |
| Test the fix | Run the cases that used to hang, with a timeout |
| Record the state | Say whether it is fixed or only diagnosed |



### Related Posts



- [Which Google Permissions Does a Calendar Reminder Need?](/jingxiao-cai-blog/google-api-setup-guide.html)

- [Getting OneDrive Working with Self-Hosted AI Agents](/jingxiao-cai-blog/onedrive-multcloud-story.html)






### About the Author

 **Jingxiao Cai** is a Principal Member of Technical Staff with a background in distributed ML runtime systems. PhD in Radar Signal Processing from University of Oklahoma. Previously worked on backend/runtime systems for production ML workloads.






 [← Back to Blog](/jingxiao-cai-blog/)
