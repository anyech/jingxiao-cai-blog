# Who Returns the Connection When a Waiter Is Cancelled?

URL: https://anyech.github.io/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html.md
Date: 2026-12-23
Tags: python, asyncio, connection-pools, cancellation

Summary: Cancel a waiter after assignment. Can the next caller borrow exactly once? An asyncio model of python-oracledb #638. The maintainer reported a fix in 26.2.0; this is not a retest.

---

[← Back to Blog](/jingxiao-cai-blog/)

# Who Returns the Connection When a Waiter Is Cancelled?

 **December 23, 2026** | By Jingxiao Cai

 Tags: Python, asyncio, connection pools, cancellation

 This post was co-created with **Clawsistant**, my OpenClaw AI agent. It ran the Python model below and checked the public issue.

The pool had opened every connection it was allowed to open. Nobody was using a connection. The next caller timed out.

The pool had reserved a connection for a task that was cancelled before it resumed. To test the handoff, ask whether the next caller can borrow that slot **exactly once**. The example below models that gap without a database.

In [python-oracledb #638](https://github.com/oracle/python-oracledb/issues/638), the telling number was `busy == 0`. Looking for a borrower that forgot to release a connection would have sent me past the line that mattered: the borrower’s `await` never returned a connection at all.

The reporter observed this in Thin mode in 4.0.2 and 26.1.0. [The maintainer confirmed the fix shipped in 26.2.0](https://github.com/oracle/python-oracledb/issues/638#issuecomment-7139953435). I haven’t independently retested that release for this article.

## The line that never runs

```python
conn = await pool.acquire()
try:
    await use(conn)
finally:
    await pool.release(conn)
```

Keep the `finally` block. Now put just one connection in the pool.

**1 · The pool and Bob disagree about when the handoff is complete.**
Alice releases. The pool reserves the slot for Bob.
↓ Pool: slot reserved
↓
**Pool: no free slot**

↓ Bob is cancelled before resuming
↓
**Bob: no connection in hand**

- Alice holds it. Bob is waiting inside acquire.

- Alice releases it. The pool assigns it to Bob’s request and schedules Bob to resume.

- Before Bob runs, his task is cancelled. His await raises instead of assigning to conn.

- Carol asks for the connection. In the reported failure, the pool has neither a free connection nor room to open another.

Bob’s cleanup starts **after** the handoff succeeds from his point of view. The pool has already taken the connection out of circulation. In between, the acquisition path must keep enough information to undo the assignment.

## Make Carol the test

I would test Carol’s next acquisition rather than assert that Bob saw a cancellation. The two paths below differ only in whether they return the reserved token. The code also tries a deliberately broken third case: returning it twice.

**2 · Same cancellation, different result for Carol.**
Bob is cancelled after the grant
↓ A · No rollback
↓
**Carol: empty**

↓ B · Return the token
↓
**Carol: slot**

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

In this model the grant can only succeed or be cancelled. If cancellation reaches the pending Future first, there is no result to return. If the grant wins first, cancellation of the waiter does not erase that result. A real pool also has to handle errors and ensure another cleanup path hasn’t already reclaimed the same resource.

For a more useful comparison than copying the toy handler, read [CPython 3.12’s Semaphore.acquire](https://github.com/python/cpython/blob/3.12/Lib/asyncio/locks.py#L380-L395). When the waiter is cancelled after the permit was reserved, the semaphore restores the count and tries to wake another waiter. A counter is enough for a permit. A connection pool has to account for a particular connection.

Turn the last two reads into a driver regression test. With a one-slot pool, let Carol borrow after Bob disappears. While Carol still holds the connection, a fourth caller must **not** get it. That catches the opposite bug: two cleanup paths both deciding to give the same connection back.

## Related posts


- [A Newline in a File Name Made a Valid Backup Fail Verification](/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html)

- [A Bounded Cost Report Should Not Wake an Old Transcript](/jingxiao-cai-blog/bounded-cost-report-should-not-wake-an-old-transcript.html)

- [When the Reply Exists but the Thread Stayed Silent](/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html)


### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.


## Comments

 How do you force a cancellation during handoff in your tests?

 [← Back to Blog](/jingxiao-cai-blog/)
