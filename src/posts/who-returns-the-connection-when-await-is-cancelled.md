---
layout: post.njk
permalink: 'who-returns-the-connection-when-await-is-cancelled.html'
title: 'Who Returns the Connection When a Waiter Is Cancelled?'
slug: 'who-returns-the-connection-when-await-is-cancelled'
description: 'Cancelling an asyncio waiter after assignment can strand a connection. A model of python-oracledb #638 and its test; the reported 26.2.0 fix was not retested.'
summary: 'Cancelling an asyncio waiter after assignment can strand a connection. A model of python-oracledb #638 and its test; the reported 26.2.0 fix was not retested.'
date: '2026-12-23'
topic: 'distributed-runtime-systems'
tags: ['python', 'asyncio', 'connection-pools', 'cancellation']
keywords: ['python-oracledb 638', 'asyncio cancellation', 'connection pool exhaustion', 'resource handoff']
canonical: &articleUrl 'https://anyech.github.io/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html'
citationUrl: *articleUrl
inFeed: true
inSitemap: true
feedTitle: 'Who Returns the Connection When a Waiter Is Cancelled?'
feedDescription: 'Cancelling an asyncio waiter after assignment can strand a connection. A model of python-oracledb #638 and its test; the reported 26.2.0 fix was not retested.'
feedPubDate: 'Wed, 23 Dec 2026 00:00:00 +0000'
updated: '2026-12-29'
sitemapLastmod: '2026-12-29'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>Who Returns the Connection When a Waiter Is Cancelled?</h1>
  <div class="meta"><strong>December 23, 2026</strong> | By Jingxiao Cai | Updated December 29, 2026<br>
  <span class="tags">Tags: Python, asyncio, connection pools, cancellation</span></div>
  <div class="disclaimer">This post was co-created with <strong>Clawsistant</strong>, my OpenClaw AI agent. It ran the Python model below and checked the public issue.</div>
</header>

Your Python `asyncio` application stops getting database connections. Each request for one times out, yet the pool reports that none is in use. Connections have been disappearing one at a time, and restarting the process brings them back.

That is the failure described in [python-oracledb issue #638](https://github.com/oracle/python-oracledb/issues/638), for `AsyncConnectionPool` in Thin mode (the driver's mode that needs no Oracle client libraries), versions 4.0.2 and 26.1.0. The reporter saw `pool.opened == pool.max`, `pool.busy == 0`, and `DPY-4005` timeouts. [The maintainer said the fix shipped in 26.2.0](https://github.com/oracle/python-oracledb/issues/638#issuecomment-7139953435). I haven't retested that release.

**If this matches what you see,** test a supported release containing the fix in an isolated pool before upgrading. After the cancellation, the next borrower should get the connection, and nobody else should get it while that borrower holds it. Then check where your waits for a connection can be cancelled: `asyncio.wait_for`, `asyncio.timeout` or a direct `task.cancel()` in your code, or the pool's own `wait_timeout` with `POOL_GETMODE_TIMEDWAIT`.

The reporter traced it, by reading the driver’s code, to a [gap between assigning a connection and receiving it](#handoff-gap). To guard against it in a pool of your own, [test what the next caller can borrow](#next-caller-test).

<h2 id="handoff-gap">The line that never runs</h2>

```python
conn = await pool.acquire()
try:
    await use(conn)
finally:
    await pool.release(conn)
```

This code looks safe, and the `finally` block should stay. The problem is on the first line.

Picture a pool with just one connection and three callers. Alice has the connection, Bob is waiting for it, and Carol will ask after both.

<figure style="margin:1.5em 0"><figcaption><strong>1 · The pool and Bob disagree about when the handoff is complete.</strong></figcaption><br><div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere;margin-top:.7em">Alice releases. The pool reserves the slot for Bob.</div><div style="display:grid;grid-template-columns:1fr 1fr;gap:.6em"><div style="text-align:center">↓ <div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere">Pool: slot reserved<br>↓<br><strong>Pool: no free slot</strong></div></div>
<div style="text-align:center">↓ <div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere">Bob is cancelled before resuming<br>↓<br><strong>Bob: no connection in hand</strong></div></div>
</div></figure>

1. Alice holds the connection. Bob is waiting inside `acquire`.
2. Alice releases it. The pool assigns it to Bob's request and schedules Bob to resume.
3. Before Bob resumes, his task is cancelled. His `await` raises an exception, so nothing is ever assigned to `conn`.
4. Carol asks for a connection. In the reported failure, the pool has no free connection and no room to open another.

Bob's `finally` can't help, because his code never received anything to release. The pool has already taken the connection out of circulation. **Inside `acquire`, something has to remember the assignment long enough to undo it.** In this failure, hunting for a caller that forgot `release` leads nowhere, because no caller ever got the connection.

<h2 id="next-caller-test">Test with the next caller</h2>

Asserting that Bob saw the cancellation proves little. Ask whether Carol can then borrow the connection, and whether only one caller gets it.

The program below models that gap without a database. It is a one-token teaching model, not the driver and not a test of the driver's patch.

- A `Future` stands for the pending grant: the pool's promise of a connection to Bob.
- A queue holds returned tokens, and so plays the pool's free list.
- Setting the result schedules the waiter. The task is cancelled before the event loop gets a turn, so no guessed `sleep` is needed.

It tries returning the reserved token zero times, once and, deliberately wrongly, twice. In the code, the `try`/`except` around `await grant` plays the inside of `acquire`; the block after it plays your code.

<figure style="margin:1.5em 0"><figcaption><strong>2 · Same cancellation, different result for Carol.</strong></figcaption><br><div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere;margin-top:.7em">Bob is cancelled after the grant</div><div style="display:grid;grid-template-columns:1fr 1fr;gap:.6em"><div style="text-align:center">↓ <div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere">A · No rollback<br>↓<br><strong>Carol: empty</strong></div></div>
<div style="text-align:center">↓ <div style="padding:.55em;border:1px solid currentColor;border-radius:.45em;text-align:center;overflow-wrap:anywhere">B · Return the token<br>↓<br><strong>Carol: slot</strong></div></div>
</div></figure>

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
            if grant.done() and not grant.cancelled() and grant.exception() is None:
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

Each row shows the number of returns, then two borrow attempts in a row with nothing released between them.

- **No return (`0`):** the token sits in a completed `Future` that nobody will read.
- **One return (`1`):** correct. Carol gets the slot and the next caller gets nothing.
- **Two returns (`2`):** two callers hold the same connection.

None of the runs printed “entered borrower”. The two borrow attempts are immediate queue reads, not database timeouts.

<h2 id="real-pool">Carry this into a real pool</h2>

In the model, the grant can only succeed or be cancelled. If cancellation reaches the pending `Future` first, there is nothing to return. If the grant wins, cancelling the waiting task doesn't erase the result. A real pool also has to handle errors, and make sure no other cleanup path has already reclaimed the same connection.

[CPython 3.12's `Semaphore.acquire`](https://github.com/python/cpython/blob/3.12/Lib/asyncio/locks.py#L380-L395) is a better reference than the toy handler. When a waiter is cancelled after its permit was reserved, the semaphore restores the count and tries to wake another waiter. A counter is enough for a permit. A connection pool has to keep track of a particular connection.

**For a driver regression test,** use a one-slot pool and force this cancellation. The [script in the issue](https://github.com/oracle/python-oracledb/issues/638) does it against the real driver: it releases the only connection and calls `cancel()` on the waiting task on the next line. Run it on an affected version first, to confirm that your setup reaches the gap. Carol must be able to borrow after Bob disappears. While Carol still holds the connection, a fourth caller must **not** get it before a short timeout expires.

This explanation is for a connection lost during the handoff. If `busy` stays high, callers are still holding connections, and you should look there first.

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
