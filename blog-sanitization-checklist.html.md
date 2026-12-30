# Blog Post Sanitization Checklist: What to Redact Before Publishing

URL: https://anyech.github.io/jingxiao-cai-blog/blog-sanitization-checklist.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/blog-sanitization-checklist.html.md
Date: 2026-03-03
Updated: 2026-12-29
Tags: writing, security, blogging, opsec, technical-writing

Summary: Decide what to redact from a technical post: trace what a reader could do with each detail, check for combinations, and treat pattern searches as a partial check.

---

[← Back to Blog](/jingxiao-cai-blog/)

# Blog Post Sanitization Checklist: What to Redact Before Publishing


 **March 3, 2026** | By Jingxiao Cai | **Updated December 29, 2026**

 Tags: writing, security, blogging, opsec, technical-writing


 Co-written with **Clawsistant**, my OpenClaw AI assistant.




 You paste two lines of configuration into a post to show how your scheduled job works. The lines also say what the job is called, when it runs and where it sends its output. A reader needed none of that to learn the technique.

 I nearly published details like these. While drafting a post called "The Nightly Build," about an agent that runs security audits overnight, my AI assistant Clawsistant stopped me:


 **"Wait. You're about to publish specific cron job names, channel IDs, and exact deployment counts. This is operational security information."**


 I had not meant to expose anything. I was thinking about the technical content, not about what else the text said.

 **The short version:** see [one fictional example rewritten](https://anyech.github.io/jingxiao-cai-blog/blog-sanitization-checklist.html#before-after), decide using [what to remove and what can stay](https://anyech.github.io/jingxiao-cai-blog/blog-sanitization-checklist.html#redaction-rules), and do not mistake [a clean search result for a safe post](https://anyech.github.io/jingxiao-cai-blog/blog-sanitization-checklist.html#validation).


## One example, before and after

 Every value here is invented.


 **❌ Before (Unsanitized)**


```
My `example-lunch-scan` cron job (ID: EXAMPLE-JOB-ID)
runs at 12:00 PM PST and sends reports to Telegram channel EXAMPLE-CHAT-ID.
```




 **✅ After (Sanitized)**


```
My daily feed scan job runs around midday (Pacific time) and sends reports to my Telegram channel.
```



 The second version still says what the job does and roughly when. It drops the job name, the job ID, the exact time and the channel ID, because none of them helps explain the technique.

 It keeps the timezone and the messaging service. Those are judgment calls: if your point does not depend on them, you can drop them too. In a post that is not about timing or Telegram, "My scheduled scan sends its report to a private channel" is enough.

 **Correction (December 28, 2026):** the examples in this post now use made-up placeholders throughout. A checklist about redaction should not show realistic identifiers or personal details as its examples.


## What to remove and what can stay

 For each detail, ask two questions. **Does the reader need it to follow the point? What could someone do with it, alone or next to the other details?** If the first answer is no, cut it. If the second worries you, replace it with something generic or invented.


### 🔴 Remove or replace



| Category | Invented example | Replacement |
| --- | --- | --- |
| **API keys, tokens, passwords** | `service_sk_EXAMPLE` | "an API key", "stored credentials" |
| **Job names and job IDs** | `example-nightly-audit`, `EXAMPLE-JOB-ID` | "a security audit job"; drop the ID |
| **Chat, channel and server IDs** | `EXAMPLE-CHAT-ID` | "a private channel" |
| **Paths containing a username** | `C:\Users\ExampleWriter\Documents\drafts` | `[workspace]/drafts` |
| **Hostnames, addresses, machine specs** | `build-box.example.internal`, `192.0.2.10` | "a cloud VM" |
| **Exact deployment counts** | "7 cron jobs" | "several scheduled jobs" |
| **Exact schedules and personal routines** | "3:00 AM sharp", "I wake up at 10" | "overnight", "I review results later" |
| **Family details** | a child named "Example Child" at "Example School" | "school updates", or omit |
| **Financial details** | "a balance of $1,234.56" | omit, or a clearly invented figure |


### ✅ Usually fine, after a look



| Category | Example | Check first |
| --- | --- | --- |
| **Public software versions** | "OpenClaw 2026.2.26" | Whether it advertises that you run a version with a known flaw |
| **Operating system and platform** | "Ubuntu 22.04 LTS", "arm64" | Whether the post needs it at all, and whether it shows a version with a known flaw or past its support period |
| **Error messages** | "403 insufficient scopes" | Tokens, passwords in URLs, paths, IDs, hostnames, addresses and personal data inside the message |
| **Configuration structure** | field names, schema | That every value is a placeholder and no field name reveals something private |
| **Your own name and employer** | the byline | What you want public, and what your employer allows |

 **Material that is not yours to publish** needs a different answer. Removing names from a private message, a customer report or an internal document does not give you permission to share it. Get permission for that use, or write an invented example that teaches the same point.


## Check the combinations

 Details that look harmless one at a time can point to one person when they sit together.



```
❌ "[exact job title]" + "[team name]" + "[home city]" + "[age]"  → may fit only one person
✅ "a software engineer" + "a mid-size team"                     → fits many people
```

 Read the whole post once with this question: **"Could someone learn more about me, someone else or my running systems from this than I mean to make public?"** Include screenshots, image metadata, link URLs and your earlier posts in the check. A detail you removed here may still be public in one of them.


## Searches catch patterns, not leaks

 These commands look for a few shapes in a draft. Run them, then read what matches. **No match is not a pass:** each command checks only one pattern.


### 1. Check for UUIDs



```
grep -iE "[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}" draft.html
```

 **Expected:** no results.


### 2. Check for Telegram Channel IDs



```
grep -E "\-100[0-9]+" draft.html
```

 **Expected:** no results.


### 3. Check for Specific Job Names



```
grep -E "YOUR-JOB-PREFIX-" draft.html   # replace before running; separate several prefixes with |
```

 **Expected:** no real job names. Until you replace the placeholder, this has not checked your job names. Read each matching line.


### 4. Check for Full Paths with Usernames



```
grep -E "/[h]ome/[a-z]+" draft.html
```

 **Expected:** no results (use `~` instead). This command does not check `/Users`, Windows or other path formats.

 **An empty result means only that these patterns did not match.** The searches will not catch most API keys, names, street addresses, other path formats such as the Windows example above, or combinations of details. Keep the manual read.


## A checklist before and after publishing



### Before publishing

 Every example is invented, or I have permission to publish it

 Each specific detail helps the reader follow the point

 Secrets, identifiers and personal details are removed or replaced

 Combinations of details, screenshots, image metadata, link URLs and earlier posts are checked

 Pattern searches are run and their matches read; an empty result is not treated as a pass

 No unredacted draft has reached a public repository, branch, pull request or build; if one has, treat it as published

 The final rendered version has had a manual read


### After publishing

 Record the post URL and what kinds of detail were removed, without copying the removed values

 Act on any report of exposed information




## If something has already gone out

 **Treat published text as copied.** Search engines, feeds, archives and screenshots can keep it after you edit the page. Public Git history can keep it too.

 If a key, token or password was exposed, **make the old value stop working first**: revoke it, or rotate it and confirm that the old value is rejected. Editing the post does not disable a credential. Then remove the text, check the other places it was published, and tell anyone else whose information was involved.


## Blog Posts ≠ GitHub Issues

 I adapted this from my GitHub issue sanitization checklist. A personal blog gives you more room to speak as yourself: your byline, your profile links and the design ideas behind your work. The same room does not extend to other people's information.

 The aim is not to hide who you are. It is to avoid handing out the specifics of **how to find, recognize or reach your running systems**, or anything private about the people around you. Apply the same rules to social posts and public comments, since readers can put the pieces together across them.



### Related Posts



- [The Nightly Build: How My Agent Runs Security Audits While I Sleep](/jingxiao-cai-blog/nightly-build-security-audits.html)

- [The Supply Chain Attack on AI Agents: What OpenClaw Users Need to Know](/jingxiao-cai-blog/supply-chain-attack-ai-agents.html)

- [Why Google Sign-In Can Succeed on Your Laptop and Leave Your Server Waiting](/jingxiao-cai-blog/vps-oauth-survival-guide.html)






### About the Author

 Jingxiao Cai is a Principal Member of Technical Staff with a background in distributed ML runtime systems. PhD in Electrical Engineering (Radar Signal Processing) from University of Oklahoma. He runs his personal AI agent, Clawsistant, on a cloud VM.

 Note: The names, identifiers and values in the examples above are made up.




 Found this helpful? Share it with someone else writing about their infrastructure.

 [← Back to Blog](/jingxiao-cai-blog/)
