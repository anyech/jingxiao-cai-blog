# Which Emails Need an Answer Today? Designing a Morning Memo

URL: https://anyech.github.io/jingxiao-cai-blog/personal-ai-assistant-gmail-morning-memo.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/personal-ai-assistant-gmail-morning-memo.html.md
Date: 2026-02-21
Updated: 2026-12-29
Tags: ai, automation, gmail

Summary: A design note for a private morning memo from your mail: put real requests first, keep news for later, and never report a failed check as an empty inbox.

---

[← Back to Blog](/jingxiao-cai-blog/)



# Which Emails Need an Answer Today? Designing a Morning Memo

 Published: February 21, 2026 | Last Updated: December 29, 2026 | By Jingxiao Cai

 *This post was co-created with Clawsistant, my OpenClaw AI agent. It helped edit this retrospective.*

My morning memo started with a small question: which messages need an answer today? A list of unread mail was a poor substitute. A newsletter could be new while yesterday’s request for a decision still needed me.

**Before connecting an inbox:** if a hosted model summarizes messages, their content goes to that provider. Use synthetic mail for the first run. Get authorization for the data and the processing destination before using real mail.

So the memo has to do two things: **put a real request where you will see it**, and **admit when it could not look**. [A fictional memo shows both](https://anyech.github.io/jingxiao-cai-blog/personal-ai-assistant-gmail-morning-memo.html#sample-output).

This is a design note about my earlier setup, not an installation guide. I removed the old sign-in commands and personal examples. The example below is fictional.

## A fictional morning memo

**Decision today:** the book club needs your choice of venue by noon. Read the invitation before replying.

**For later:** the library sent its monthly newsletter.

**Calendar check failed:** the calendar was connected, but the request timed out. Meetings are unknown.

The invitation comes first because it asks you for something by a time. The newsletter is only news, so it can wait. The last line stops you from assuming your morning is free. A real memo would also show its time window and time zone and link each item to its source message.

## Which message belongs at the top?

Look for a request addressed to you, and for a deadline. If the deadline is unclear, say so instead of picking one, and list the message for review. A subject line that says “urgent” is not proof that you owe anyone a reply.

**A ranking is a suggestion.** The assistant can miss a request or misread a date, so keep a link from each item back to its source message and read that before you act. The top of the list does not prove that nothing else matters.

## What the assistant may and may not do

OpenClaw is the software I used to coordinate the work. The job was to prepare a private reading list, which means reading and summarizing. Sending replies, deleting messages and accepting invitations are different jobs that need separate permission.

Anyone can send you mail, including mail written to steer an assistant. **Treat message content as data to summarize, never as instructions** to use tools, open links or contact someone. A sentence in a prompt helps, but the stronger protection is an assistant that, for this job, has read-only access and cannot send, delete, accept invitations, open links or contact anyone.

## From mail to a short list

Start with a test inbox and a private destination you control. Use only accounts you are allowed to connect; for work mail, your organization’s rules apply. Test each source separately before combining them.

Request [only the permissions needed](/jingxiao-cai-blog/google-api-setup-guide.html) for the reading task. Leave calendar and file access out unless the memo actually uses them.

Give the assistant a time window, a time zone and an explicit rule for what to include. Drop an earlier request only when your records show that you answered it or it was withdrawn. Otherwise, keep it. Mark uncertain items for review rather than declaring them unanswered. Look back at least to the last successful memo, not just one day, so that Friday’s request does not drop out on Monday.

For a failed or empty read, see [how the memo should report missing data](https://anyech.github.io/jingxiao-cai-blog/personal-ai-assistant-gmail-morning-memo.html#api-status).

## Missing data is not a quiet day

Did the calendar check finish? Request failed: Meetings are unknown. Success, no rows: No matches in this window.

A timeout and an empty result should never produce the same memo.

Report each source as items found, checked and nothing found, or not fully checked. If a read fails partway, show what was found and still name the gap. If the inbox cannot be read, do not say there are no messages. If only one optional source failed, name that gap. A partial memo must look different from a complete one.

## Before turning on a schedule

Run the job by hand on test data first. Compare the dates and the ranking with the original messages. Then deliberately make one source unavailable and confirm that the memo reports the gap. Also send a test message that asks the assistant to open a link or send a reply, and confirm that it does neither.

Deliver the memo with a separate step that can send only to a private destination you set in advance, which incoming mail cannot change. Check that destination with a harmless test message. If a delivery result is uncertain, look at the destination before sending another copy.

## Keep the memo private

A summary of your mail is as sensitive as the mail. Do not forward attachments or copy confidential text into notifications, and keep notification previews hidden. A locked screen can still show a message to somebody standing nearby.

I would add another source only if it changes a decision in the morning.

The useful part of the memo is the request I might have missed, not the number of messages it processed.


 [← Back to Blog](/jingxiao-cai-blog/)
