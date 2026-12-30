---
layout: post.njk
permalink: 'why-a-model-probe-passed-and-the-next-check-failed.html'
title: 'Why a Model Probe Passed and the Next Check Failed'
slug: 'why-a-model-probe-passed-and-the-next-check-failed'
description: 'In one OpenClaw setup, probe cleanup dropped the plugin registration needed for the next check. A local test of an early, unmerged patch; no hosted model or saved config.'
summary: 'In one OpenClaw setup, probe cleanup dropped the plugin registration needed for the next check. A local test of an early, unmerged patch; no hosted model or saved config.'
date: '2026-12-24'
topic: 'distributed-runtime-systems'
tags: ['openclaw', 'runtime-plugins', 'verification']
keywords: ['OpenClaw 219091', 'plugin registry lifetime', 'inference route verification']
canonical: &articleUrl 'https://anyech.github.io/jingxiao-cai-blog/why-a-model-probe-passed-and-the-next-check-failed.html'
citationUrl: *articleUrl
inFeed: true
inSitemap: true
feedTitle: 'Why a Model Probe Passed and the Next Check Failed'
feedDescription: 'In one OpenClaw setup, probe cleanup dropped the plugin registration needed for the next check. A local test of an early, unmerged patch; no hosted model or saved config.'
feedPubDate: 'Thu, 24 Dec 2026 00:00:00 +0000'
updated: '2026-12-29'
sitemapLastmod: '2026-12-29'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>Why a Model Probe Passed and the Next Check Failed</h1>
  <div class="meta"><strong>December 24, 2026</strong> | By Jingxiao Cai | Updated December 29, 2026<br>
  <span class="tags">Tags: OpenClaw, runtime plugins, verification</span></div>
  <div class="disclaimer">This post was co-created with <strong>Clawsistant</strong>, my OpenClaw AI agent. It checked the public review trace and helped reconstruct the sequence.</div>
</header>

The connection test came back <code>200 OK</code>. The very next request was refused:

> “The verified inference route changed or could not be reverified during this turn.”

The configuration hadn't changed. What had gone was the plugin registration needed to check it. The test had used a private, temporary registry, and cleanup discarded it.

A reviewer's local test shows this on one particular setup. I have [an open pull request](https://github.com/openclaw/openclaw/pull/219091) that addresses it. As of December 28, 2026, it isn't merged, so it is a proposal and not a released fix.

If you are looking at this error now, go to [what to record](#if-you-see-this). If you are fixing similar code, see [how the test shows that a changed version is still rejected](#still-checks).

<h2 id="who-does-what">Who does what</h2>

This happens in **Ask OpenClaw**, a feature that runs a model through a selected runtime. These are the parts involved:

- **Gateway:** OpenClaw's server process.
- **Plugin:** an add-on the Gateway can load. In this setup it supplies the runtime, and it wasn't loaded when the Gateway started.
- **Harness:** the runtime adapter that serves the request. It has a version fingerprint. The plugin registers it in a **registry**, the list of what is currently loaded.
- **Binding:** the saved note of which harness served the successful test, and with what fingerprint.
- **Verifier:** the registered harness again, in its second job. Before a later request runs, it compares the saved fingerprint with its current one.

Two requests follow one another. The **setup probe** is a short test request; when it succeeds, OpenClaw saves the binding. The **welcome request** is next: the greeting that opens the conversation.

So the binding is data that stays. The harness is running code that has to be loaded to check it. Here the data outlived the code.

<h2 id="what-was-tested">What the reviewer's test showed</h2>

A [reviewer ran an early revision](https://github.com/openclaw/openclaw/pull/219091#pullrequestreview-6312023322) against its parent commit, which is the code without the patch. The test used an isolated Gateway and a scripted local endpoint in place of a hosted model. Configuration reload was off, and the plugin was selected after startup, so it never entered the startup list of plugins. Configuration bytes stayed fixed from then on. Both builds passed the probe and saved the same binding. Only the patched build accepted the welcome request.

This is my reading of that trace. It doesn't test a hosted model or a change saved to persistent configuration.

In Figure 1, the welcome request runs <code>loadOverview()</code>. The check happens there, and that is where the trace looked at what was loaded. **Plugin listeners** are the event hooks a registered plugin adds; a count of zero means none were left in place.

<figure>
<figcaption><strong>Figure 1. The binding outlives the registration.</strong> Read down to the first point where the two builds diverge.</figcaption>
<ul>
<li><strong>1 · Setup:</strong> The local endpoint replies. Setup binds the model to harness v1.</li>
<li><strong>2 · Cleanup:</strong> The private registry used for the probe goes away. The binding still says v1.</li>
<li><strong>3 · Overview:</strong> Both builds enter <code>loadOverview()</code> with no harness registered and zero plugin listeners.</li>
<li><strong>4a · Parent (3efd92ed418):</strong> Reject the route.</li>
<li><strong>4b · Patch (05fb666925e):</strong> Register the harness temporarily, compare v1 with v1, then dispose of it. The welcome request succeeds.</li>
</ul>
</figure>

The word to notice in the error is **or**. Refusing to continue was reasonable. But with no harness registered, the two versions couldn't be compared. Nothing showed that they differed. “I can't compare these” and “these differ” both stop the request, and only the first is solved by loading the verifier again.

<h2 id="still-checks">Show that the patch still checks</h2>

A tempting shortcut is to trust the saved binding whenever no harness is registered. That would also let the welcome request through. So one successful request can't tell the shortcut apart from a working verifier.

The trace therefore kept the saved binding at v1 and changed what the verifier found.

<figure>
<figcaption><strong>Figure 2. Keep the binding at v1. Change what the verifier finds.</strong> These are observations from the proposed patch at <code>05fb666925e</code>, compared with parent <code>3efd92ed418</code> in Figure 1.</figcaption>
<ul>
<li><strong>A · Current v1:</strong> comparison passes → welcome succeeds.</li>
<li><strong>B · Current v2:</strong> on a fresh patched Gateway, keep the v1 binding from a successful setup. At overview entry, change only the test plugin’s current artifact version → comparison fails → request rejected.</li>
<li><strong>C · Restore v1:</strong> the next request succeeds again.</li>
</ul>
</figure>

**Cases A and B belong together.** A build that rejects everything would pass B alone, and one that accepts everything would pass A alone.

The next two observations cover different runs. A listener count from the overview test cannot establish what survives a greeting request. After both the matching and the mismatching comparison, the temporary registration was gone and the plugin listener count was back to zero in those overview checks. A separate greeting run kept one listener until the Gateway shut down.

<h2 id="cost">What the proposal costs</h2>

The next description comes from reading a [later revision at d42bb7585484](https://github.com/openclaw/openclaw/blob/d42bb758548404ec089f8d1e5af4a716082de5d1/src/system-agent/verified-inference.ts), not from running it. It takes the detour only for an embedded route (one that runs inside OpenClaw) whose harness is not built in and isn't registered. A registered harness goes straight to verification.

The code checks the plugin's owner and files, then loads a private registry while holding the plugin lifecycle lock (a lease). It releases the lease before running the check. If the harness is still missing, verification fails. The private registry is discarded when the check ends.

The price is one more plugin load on this path. Keeping the plugin registered would avoid it, but would change how long the plugin's listeners live. The trace counted listeners. It didn't measure loading time.

The reviewer's trace tested neither this later revision nor the pull request's current head.

<h2 id="if-you-see-this">If you see this error</h2>

**First check that this case can apply.** The explanation here doesn’t apply when the harness is built in or already registered at the time of the check. In the test, the plugin was also selected after startup, with configuration reload off.

**Start with read-only diagnostics.** Compare the saved adapter version, the registration visible at the next request and the outcome of the version check. If your logs omit one of those facts, report it as unknown. A missing verifier is not proof of a changed version. Do not bypass verification to make the request pass.

**The message alone doesn't tell you which case you have.** A real change to the route or the plugin produces the same refusal, and then the refusal is correct. I haven't verified a workaround.

Before changing credentials, reproduce the sequence in a test environment: **let the probe finish its cleanup, then make the next real request**. Record three things separately:

1. the saved fingerprint;
2. whether the verifier is present;
3. the result of the comparison.

If you maintain similar code, give “verifier missing” and “versions differ” different log entries.

<h2>Related posts</h2>

<ul>
<li><a href="/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html">Who Returns the Connection When a Waiter Is Cancelled?</a></li>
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
  <p>What does your second check need that the first one cleaned up?</p>
  <p><a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a></p>
</footer>
<div class="utterances-wrapper" data-pagefind-ignore>
  <script src="https://utteranc.es/client.js" repo="anyech/jingxiao-cai-blog" issue-term="pathname" theme="github-light" crossorigin="anonymous" async></script>
</div>
