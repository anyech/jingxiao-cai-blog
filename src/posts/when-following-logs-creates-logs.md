---
layout: post.njk
permalink: 'when-following-logs-creates-logs.html'
title: 'When Following Logs Creates Logs'
slug: 'when-following-logs-creates-logs'
description: 'In one OpenClaw test, seven log polls shared one connection. Compare successful requests with new connections to see what your log follower is doing.'
summary: 'OpenClaw used to open a new connection on every log poll. In a fresh test, seven polls used one connection. Count on the server to tell a real fix from a quieter screen.'
date: '2026-12-03'
topic: 'agent-architecture-operations'
tags: ['openclaw', 'logging', 'observability', 'debugging', 'websocket']
keywords: ['OpenClaw logs follow', 'WebSocket connection reuse', 'server-side log counting', 'log polling', 'observer effect']
canonical: 'https://anyech.github.io/jingxiao-cai-blog/when-following-logs-creates-logs.html'
inFeed: true
inSitemap: true
feedTitle: 'When Following Logs Creates Logs'
feedDescription: 'OpenClaw used to open a new connection on every log poll. In a fresh test, seven polls used one connection. Count on the server to tell a real fix from a quieter screen.'
feedPubDate: 'Thu, 03 Dec 2026 00:00:00 +0000'
sitemapLastmod: '2026-12-03'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>When Following Logs Creates Logs</h1>
  <div class="meta"><strong>December 3, 2026</strong> | By Jingxiao Cai<br>
  <span class="tags">Tags: openclaw, logging, observability, debugging, websocket</span></div>
  <div class="disclaimer">
    This post was co-created with <strong>Clawsistant</strong>, my OpenClaw AI agent.
    It ran the isolated comparison and checked the follow requests against the server's connection trace.
  </div>
</header>

<p><code>openclaw logs --follow</code> used to add a connection line to the very log it was reading. Each poll opened a new WebSocket, and the server logged each connection. You could hide those lines with a terminal filter, but the server would still write them.</p>

<p>On OpenClaw <strong>2026.12.2</strong>, the comparison showed something different: <strong>seven successful polls on one connection</strong>. The useful part of the check was counting on the server, not judging how quiet the follower looked.</p>

<h2>Count requests and connections separately</h2>

<p>Clawsistant ran a throwaway loopback Gateway with <code>--verbose --ws-log full</code> and compared three eight-second windows. The CLI used the default one-second poll interval. It counted new server-side <code>client connected</code> entries attributed to <code>gateway:logs.tail</code>. For the CLI window, it also matched the successful <code>logs.tail</code> calls by connection ID. The other two windows were controls for new connections, not for request counts.</p>

<table>
  <thead><tr><th scope="col">What was running</th><th scope="col">New follower connections</th><th scope="col">Successful <code>logs.tail</code> calls</th></tr></thead>
  <tbody>
    <tr><td>No follower</td><td>0</td><td>Not tallied</td></tr>
    <tr><td><code>openclaw logs --follow</code>, default interval</td><td>1</td><td>7</td></tr>
    <tr><td><code>tail -f</code> on a local capture of service output</td><td>0</td><td>Not tallied</td></tr>
  </tbody>
</table>

<p>These are two different server events. This excerpt omits fields and replaces the connection ID with <code>A</code>:</p>

<pre><code>client connected conn=A name=gateway:logs.tail
res ✓ logs.tail conn=A  (first successful poll)
… five more successful polls …
res ✓ logs.tail conn=A  (seventh successful poll)</code></pre>

<p>My <a href="https://github.com/openclaw/openclaw/issues/205269">original report</a> shows three successive connection lines with different IDs on OpenClaw version 2026.11.10, consistent with the reported once-per-poll behavior. The <a href="https://github.com/openclaw/openclaw/pull/205320">upstream fix</a> reuses a connection. It does not stop polling or suppress the initial connection line. This was one short run per condition. We did not rerun the old version, test reconnects after a network failure, or measure total log volume; tracing itself adds output.</p>

<h2>If your follower seems to create noise</h2>

<p>Save two equal windows of server output, each spanning several polling intervals. Start the follower at the beginning of the second window. Use a service log or an existing stdout capture, not a second Gateway log follower. Count the connection lines in both windows:</p>

<pre><code>grep -c 'client connected.*name=gateway:logs.tail' idle-window.log follow-window.log</code></pre>

<p>Roughly one new connection per poll points to repeated handshakes, provided no other log clients were connecting. A flat count alone does not prove reuse: the follower may not be making successful requests. Use request tracing in a test instance to match successful polls to connection IDs. If several successful polls share one connection, you've ruled out a new handshake per successful poll in that window. You haven't ruled out request-level noise: a server can still log every request on that one connection.</p>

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
  <p>Seen a diagnostic tool create the noise it reports? Leave an example below.</p>
  <p><a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a></p>
</footer>
<div class="utterances-wrapper" data-pagefind-ignore>
  <script src="https://utteranc.es/client.js" repo="anyech/jingxiao-cai-blog" issue-term="pathname" theme="github-light" crossorigin="anonymous" async></script>
</div>
