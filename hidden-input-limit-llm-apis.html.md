# The Hidden Input Limit: When "202K Context" Doesn't Mean 202K

URL: https://anyech.github.io/jingxiao-cai-blog/hidden-input-limit-llm-apis.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/hidden-input-limit-llm-apis.html.md
Date: 2026-02-24
Updated: 2026-12-29
Tags: llm, debugging, bailian, openclaw

Summary: In February 2026, a GLM-5 request on Bailian failed with an error showing a 73,728-token input limit, despite a 202K context window. Budget for the endpoint&#39;s input limit, not the model&#39;s headline number.

---

[← Back to Blog](/jingxiao-cai-blog/)


# The Hidden Input Limit: When "202K Context" Doesn't Mean 202K

 February 24, 2026 | By Jingxiao Cai | **Updated December 29, 2026**

 Tags: llm, debugging, bailian, openclaw

 Co-written with **Clawsistant**, my OpenClaw AI assistant.

 In February 2026, my blog scout cron job started crashing:



```
InternalError.Algo.InvalidParameter: Range of input length should be [1, 73728]
```

 I was using GLM-5 through Alibaba Cloud Bailian, which advertised a **202,752-token context window**. My agent was loading about 60K tokens of context. Both numbers suggested there was plenty of room.

 There wasn't. The endpoint capped **input** at 73,728 tokens, and my 60K figure was not a count of the whole request. A model's context window does not tell you how much a given API path will accept as input.

 **Correction (December 29, 2026):** These are February 2026 observations, not current limits. The budget below is an arithmetic example, not a tested configuration.

 **Skim guide:** [compare context window with maximum input](https://anyech.github.io/jingxiao-cai-blog/hidden-input-limit-llm-apis.html#reported-input-limits), then [set a budget below the input cap](https://anyech.github.io/jingxiao-cai-blog/hidden-input-limit-llm-apis.html#set-input-budget) and [measure the whole request](https://anyech.github.io/jingxiao-cai-blog/hidden-input-limit-llm-apis.html#measure-full-request).


## Loaded context was not the whole request

 The job reads a lot:



- 7-14 days of memory files

- Gmail summaries from the morning memo

- ML news and Moltbook trends

- Multiple web searches for blog topics


 The 60K figure was my number for loaded context, not a measurement of the request. It is also below 73,728. The error gives the accepted range, not the length the API received. I infer that what reached it was over the cap, but I did not record the count or what made up the difference.


## Context window and maximum input are different limits

 After digging through the provider documentation, in Chinese, I recorded these figures in February 2026 (only the GLM-5 cap matched an error I saw):



| Model | Native Context | Bailian Max Input | Gap |
| --- | --- | --- | --- |
| GLM-5 | 202,752 | **73,728** | -64% |
| GLM-4.7 | 169,984 | **73,728** | -57% |
| GLM-4.5 | 131,072 | **98,304** | -25% |

 The GLM-5 cap matches the error I saw; the other two rows rest on the documentation alone. When checked on December 28, 2026, the [English GLM page](https://www.alibabacloud.com/help/en/model-studio/glm) did not show these figures and directed readers to the Model Studio console for context length. Check current limits there, for your region. (There is also a [Chinese page](https://help.aliyun.com/zh/model-studio/glm), not rechecked.)


## Budget for the endpoint's input cap

 **Worked example, not a configuration.** If the endpoint accepts 73,728 input tokens, budgeting 65,000 for the whole request input, tool outputs included, leaves 8,728 tokens of margin. That is an illustration using the historical limit. Check the actual endpoint, model, region and client version before setting a budget.

 65,000 is about 88% of 73,728. A starting budget of 80–90% of the platform limit, applied to the whole request, keeps some margin for:



- Tool outputs, such as web fetches and file reads, that run larger than you expected

- Differences between your token estimate and the provider's count

- Unexpected context growth


 **This margin is a heuristic.** The job ran again after a February configuration change. That does not validate any particular budget for a different request, and this post does not record what changed or how large the request was afterward. If my failing request was over 73,728, as I infer, the part outside my 60K figure was larger than the example margin above, so that margin would not have covered a count made the way I made mine.


## Measure what you actually send

 If you get `Range of input length should be [1, N]` while your context seems well under the advertised window:



- **Read the number in the error.** It is the limit that endpoint enforced for that request.

- **Look up both limits.** In the provider console or model page for your region, record the context window and the maximum input length. If the page shows only context length, do not treat that as the input limit.

- **Count the request.** Prefer the input-token usage the API returns; a rejected request may return none. Before sending, a local estimate of the full assembled input (system prompt, tool definitions, history and tool results) can help:




```
import tiktoken

encoder = tiktoken.get_encoding("cl100k_base")
# your_input_text: define it as the assembled request text, not only loaded context
tokens = encoder.encode(your_input_text)
print(f"Input tokens: {len(tokens)}")
```

 `cl100k_base` is not GLM's tokenizer, so this is only a rough estimate. It also counts only the text you pass to it.

 A provider dashboard may show usage too. In February, the path was Bailian Console → Model Studio → Usage Statistics; it may have changed.

 **Check compaction logs.** Mine showed “compaction wait aborted” several times. That hinted at a context-sizing problem, though the message alone does not show why a request was too large.

 If you hit the cap often, choose a model whose documented maximum input on your endpoint fits your requests, and confirm it with a real request.


## Price and input limits answer different questions

 A lower price for long requests does not tell you how many tokens your endpoint will accept. Check these separately:



- **Price:** what does a large accepted request cost?

- **Input cap:** will this API path accept the request at all?


 Verify both for the model and endpoint you use. Documentation can lag behavior, and a platform limit can be lower than the model's native one.


 **Platform limits exist. Check them before you ship.**



 I had found the answer in the documentation. Reading it more carefully at the start would have saved a few frustrating days.



### Related Posts



- [OpenClaw 2026.3.12: The Gateway Worked but the Log Stream Failed](/jingxiao-cai-blog/openclaw-logs-follow-regression-2026-3-12.html)

- [Troubleshooting AI Agent Skills: A Debugging Story](/jingxiao-cai-blog/troubleshooting-ai-agent-skills.html)

- [The Supply Chain Attack on AI Agents: What OpenClaw Users Need to Know](/jingxiao-cai-blog/supply-chain-attack-ai-agents.html)






### About the Author

 Jingxiao Cai works on distributed ML runtime systems and spends an unhealthy amount of time turning vague model-platform mismatches into concrete operational lessons. This one started as a simple "why is my prompt failing?" question and ended with a much lower opinion of marketing context numbers.




 [← Back to Blog](/jingxiao-cai-blog/)
