---
layout: post.njk
permalink: 'who-returns-the-connection-when-await-is-cancelled.html'
title: 'Who Returns the Connection When a Waiter Is Cancelled?'
slug: 'who-returns-the-connection-when-await-is-cancelled'
description: 'Cancel a waiter after assignment. Can the next caller borrow exactly once? An asyncio model of python-oracledb #638. The maintainer reported a fix in 26.2.0; this is not a retest.'
summary: 'Cancel a waiter after assignment. Can the next caller borrow exactly once? An asyncio model of python-oracledb #638. The maintainer reported a fix in 26.2.0; this is not a retest.'
date: '2026-12-23'
topic: 'distributed-runtime-systems'
tags: ['python', 'asyncio', 'connection-pools', 'cancellation']
keywords: ['python-oracledb 638', 'asyncio cancellation', 'connection pool exhaustion', 'resource handoff']
canonical: 'https://anyech.github.io/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html'
inFeed: true
inSitemap: true
feedTitle: 'Who Returns the Connection When a Waiter Is Cancelled?'
feedDescription: 'Cancel a waiter after assignment. Can the next caller borrow exactly once? An asyncio model of python-oracledb #638. The maintainer reported a fix in 26.2.0; this is not a retest.'
feedPubDate: 'Wed, 23 Dec 2026 00:00:00 +0000'
sitemapLastmod: '2026-12-23'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>Who Returns the Connection When a Waiter Is Cancelled?</h1>
  <div class="meta"><strong>December 23, 2026</strong> | By Jingxiao Cai<br>
  <span class="tags">Tags: Python, asyncio, connection pools, cancellation</span></div>
  <div class="disclaimer">This post was co-created with <strong>Clawsistant</strong>, my OpenClaw AI agent. It ran the Python model below and checked the public issue.</div>
</header>

The pool had opened every connection it was allowed to open. Nobody was using a connection. The next caller timed out.

The pool had reserved a connection for a task that was cancelled before it resumed. To test the handoff, ask whether the next caller can borrow that slot **exactly once**. The example below models that gap without a database.

In [python-oracledb #638](https://github.com/oracle/python-oracledb/issues/638), the telling number was <code>busy == 0</code>. Looking for a borrower that forgot to release a connection would have sent me past the line that mattered: the borrower's <code>await</code> never returned a connection at all.

The reporter observed this in Thin mode in 4.0.2 and 26.1.0. [The maintainer confirmed the fix shipped in 26.2.0](https://github.com/oracle/python-oracledb/issues/638#issuecomment-7139953435). I haven't independently retested that release for this article.

## The line that never runs

```python
conn = await pool.acquire()
try:
    await use(conn)
finally:
    await pool.release(conn)
```

Keep the <code>finally</code> block. Now put just one connection in the pool.

<figure style="margin:1.5em 0"><figcaption><strong>1 · The pool and Bob disagree about when the handoff is complete.</strong></figcaption><br><div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere;margin-top:.7em">Alice releases. The pool reserves the slot for Bob.</div><div style="display:grid;grid-template-columns:1fr 1fr;gap:.6em"><div style="text-align:center">↓ <div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere">Pool: slot reserved<br>↓<br><strong>Pool: no free slot</strong></div></div>
<div style="text-align:center">↓ <div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere">Bob is cancelled before resuming<br>↓<br><strong>Bob: no connection in hand</strong></div></div>
</div></figure>

1. Alice holds it. Bob is waiting inside acquire.
2. Alice releases it. The pool assigns it to Bob's request and schedules Bob to resume.
3. Before Bob runs, his task is cancelled. His await raises instead of assigning to conn.
4. Carol asks for the connection. In the reported failure, the pool has neither a free connection nor room to open another.

Bob's cleanup starts **after** the handoff succeeds from his point of view. The pool has already taken the connection out of circulation. In between, the acquisition path must keep enough information to undo the assignment.

## Make Carol the test

I would test Carol's next acquisition rather than assert that Bob saw a cancellation. The two paths below differ only in whether they return the reserved token. The code also tries a deliberately broken third case: returning it twice.

<figure style="margin:1.5em 0"><figcaption><strong>2 · Same cancellation, different result for Carol.</strong></figcaption><br><div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere;margin-top:.7em">Bob is cancelled after the grant</div><div style="display:grid;grid-template-columns:1fr 1fr;gap:.6em"><div style="text-align:center">↓ <div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere">A · No rollback<br>↓<br><strong>Carol: empty</strong></div></div>
<div style="text-align:center">↓ <div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere">B · Return the token<br>↓<br><strong>Carol: slot</strong></div></div>
</div></figure>

This is a one-token teaching model, not the driver or a test of its patch. The Future represents a pending grant. The queue holds returned tokens. Setting the result schedules the waiter; there is no yield between granting the token and cancelling the task. That removes the need to guess a sleep interval.

```python
import asyncio
from contextlib import suppress

async def trial(copies):
    free = asyncio.Queue()
    grant = asyncio.get_running_loop().create_future()
    waiting = asyncio.Event()

    async def borrow():
        waiting.set()
        try:
            token = await grant
        except asyncio.CancelledError:
            if not grant.cancelled():
                for _ in range(copies):
                    free.put_nowait(grant.result())
            raise
        try:
            print("entered borrower")
        finally:
            free.put_nowait(token)

    task = asyncio.create_task(borrow())
    await waiting.wait()
    grant.set_result("slot")
    task.cancel()
    with suppress(asyncio.CancelledError):
        await task
    def take():
        try:
            return free.get_nowait()
        except asyncio.QueueEmpty:
            return "empty"

    return take(), take()

async def main():
    for copies in (0, 1, 2):
        print(copies, *await trial(copies))

asyncio.run(main())
```

On Python 3.13.5 the output was:

```text
0 empty empty
1 slot empty
2 slot slot
```

None of the three runs printed “entered borrower”. With reclamation off, the token sat in a completed Future that nobody would collect. With one return, the acquisition handler recovered the result before propagating cancellation. Read each row as the number of returns, then two consecutive attempts to borrow without releasing. Only the middle row is right: Carol gets the slot and the next caller gets nothing. The last row simulates duplicate cleanup. These are immediate queue reads, not database timeouts.

## Where to put the repair

In this model the grant can only succeed or be cancelled. If cancellation reaches the pending Future first, there is no result to return. If the grant wins first, cancellation of the waiter does not erase that result. A real pool also has to handle errors and ensure another cleanup path hasn't already reclaimed the same resource.

For a more useful comparison than copying the toy handler, read [CPython 3.12's Semaphore.acquire](https://github.com/python/cpython/blob/3.12/Lib/asyncio/locks.py#L380-L395). When the waiter is cancelled after the permit was reserved, the semaphore restores the count and tries to wake another waiter. A counter is enough for a permit. A connection pool has to account for a particular connection.

Turn the last two reads into a driver regression test. With a one-slot pool, let Carol borrow after Bob disappears. While Carol still holds the connection, a fourth caller must **not** get it. That catches the opposite bug: two cleanup paths both deciding to give the same connection back.

<h2>Related posts</h2>

<ul>
  <li><a href="/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html">A Newline in a File Name Made a Valid Backup Fail Verification</a></li>
  <li><a href="/jingxiao-cai-blog/bounded-cost-report-should-not-wake-an-old-transcript.html">A Bounded Cost Report Should Not Wake an Old Transcript</a></li>
  <li><a href="/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html">When the Reply Exists but the Thread Stayed Silent</a></li>
</ul>

<div class="author-box">
  <h3>About the Author</h3>
  <p>Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.</p>
</div>

<footer>
  <h2>Comments</h2>
  <p>How do you force a cancellation during handoff in your tests?</p>
  <p><a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a></p>
</footer>
<div class="utterances-wrapper" data-pagefind-ignore>
  <script src="https://utteranc.es/client.js" repo="anyech/jingxiao-cai-blog" issue-term="pathname" theme="github-light" crossorigin="anonymous" async></script>
</div>
