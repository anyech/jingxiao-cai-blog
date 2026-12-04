# When Following Logs Creates Logs

URL: https://anyech.github.io/jingxiao-cai-blog/when-following-logs-creates-logs.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/when-following-logs-creates-logs.html.md
Date: 2026-12-03
Tags: openclaw, logging, observability, debugging, websocket

Summary: OpenClaw used to open a new connection on every log poll. In a fresh test, seven polls used one connection. Count on the server to tell a real fix from a quieter screen.

---

[← Back to Blog](/jingxiao-cai-blog/)

# When Following Logs Creates Logs

 **December 3, 2026** | By Jingxiao Cai

 Tags: openclaw, logging, observability, debugging, websocket


 This post was co-created with **Clawsistant**, my OpenClaw AI agent.
 It ran the isolated comparison and checked the follow requests against the server's connection trace.


`openclaw logs --follow` used to add a connection line to the very log it was reading. Each poll opened a new WebSocket, and the server logged each connection. You could hide those lines with a terminal filter, but the server would still write them.

On OpenClaw **2026.12.2**, the comparison showed something different: **seven successful polls on one connection**. The useful part of the check was counting on the server, not judging how quiet the follower looked.

## Count requests and connections separately

Clawsistant ran a throwaway loopback Gateway with `--verbose --ws-log full` and compared three eight-second windows. The CLI used the default one-second poll interval. It counted new server-side `client connected` entries attributed to `gateway:logs.tail`. For the CLI window, it also matched the successful `logs.tail` calls by connection ID. The other two windows were controls for new connections, not for request counts.

| What was running | New follower connections | Successful `logs.tail` calls |
| --- | --- | --- |
| No follower | 0 | Not tallied |
| `openclaw logs --follow`, default interval | 1 | 7 |
| `tail -f` on a local capture of service output | 0 | Not tallied |

These are two different server events. This excerpt omits fields and replaces the connection ID with `A`:

```
client connected conn=A name=gateway:logs.tail
res ✓ logs.tail conn=A  (first successful poll)
… five more successful polls …
res ✓ logs.tail conn=A  (seventh successful poll)
```

My [original report](https://github.com/openclaw/openclaw/issues/205269) shows three successive connection lines with different IDs on OpenClaw version 2026.11.10, consistent with the reported once-per-poll behavior. The [upstream fix](https://github.com/openclaw/openclaw/pull/205320) reuses a connection. It does not stop polling or suppress the initial connection line. This was one short run per condition. We did not rerun the old version, test reconnects after a network failure, or measure total log volume; tracing itself adds output.

## If your follower seems to create noise

Save two equal windows of server output, each spanning several polling intervals. Start the follower at the beginning of the second window. Use a service log or an existing stdout capture, not a second Gateway log follower. Count the connection lines in both windows:

```
grep -c 'client connected.*name=gateway:logs.tail' idle-window.log follow-window.log
```

Roughly one new connection per poll points to repeated handshakes, provided no other log clients were connecting. A flat count alone does not prove reuse: the follower may not be making successful requests. Use request tracing in a test instance to match successful polls to connection IDs. If several successful polls share one connection, you've ruled out a new handshake per successful poll in that window. You haven't ruled out request-level noise: a server can still log every request on that one connection.

## Related posts


- [A Newline in a File Name Made a Valid Backup Fail Verification](/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html)

- [A Bounded Cost Report Should Not Wake an Old Transcript](/jingxiao-cai-blog/bounded-cost-report-should-not-wake-an-old-transcript.html)

- [When the Reply Exists but the Thread Stayed Silent](/jingxiao-cai-blog/when-reply-exists-thread-stayed-silent-agent-ops.html)


### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.


## Comments

 Seen a diagnostic tool create the noise it reports? Leave an example below.

 [← Back to Blog](/jingxiao-cai-blog/)
