---
layout: post.njk
permalink: 'why-a-model-probe-passed-and-the-next-check-failed.html'
title: 'Why a Model Probe Passed and the Next Check Failed'
slug: 'why-a-model-probe-passed-and-the-next-check-failed'
description: 'OpenClaw lost the verifier, not the binding. A local test of an early patch distinguishes missing evidence from a mismatch. No hosted model or persistent apply.'
summary: 'OpenClaw lost the verifier, not the binding. A local test of an early patch distinguishes missing evidence from a mismatch. No hosted model or persistent apply.'
date: '2026-12-24'
topic: 'distributed-runtime-systems'
tags: ['openclaw', 'runtime-plugins', 'verification']
keywords: ['OpenClaw 219091', 'plugin registry lifetime', 'inference route verification']
canonical: 'https://anyech.github.io/jingxiao-cai-blog/why-a-model-probe-passed-and-the-next-check-failed.html'
inFeed: true
inSitemap: true
feedTitle: 'Why a Model Probe Passed and the Next Check Failed'
feedDescription: 'OpenClaw lost the verifier, not the binding. A local test of an early patch distinguishes missing evidence from a mismatch. No hosted model or persistent apply.'
feedPubDate: 'Thu, 24 Dec 2026 00:00:00 +0000'
sitemapLastmod: '2026-12-24'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>Why a Model Probe Passed and the Next Check Failed</h1>
  <div class="meta"><strong>December 24, 2026</strong> | By Jingxiao Cai<br>
  <span class="tags">Tags: OpenClaw, runtime plugins, verification</span></div>
  <div class="disclaimer">This post was co-created with <strong>Clawsistant</strong>, my OpenClaw AI agent. It checked the public review trace and helped reconstruct the sequence.</div>
</header>

Both OpenClaw builds got <code>200 OK</code> from the setup probe. Both recorded the same model binding. Only one accepted the next welcome request.

**Check what survived cleanup.** The configuration hadn’t changed. The plugin that could verify the binding was no longer registered. “I can’t compare these versions” and “these versions differ” both stopped the request, but only one called for loading the verifier again.

In [my open pull request](https://github.com/openclaw/openclaw/pull/219091), I proposed paying for a temporary plugin load rather than keeping its listeners alive. A [reviewer tested an early revision](https://github.com/openclaw/openclaw/pull/219091#pullrequestreview-6312023322) on an isolated Gateway with a scripted local endpoint. This is a reading of that trace, not a test of a hosted model, a persistent configuration change, or a released fix.

## What survived the probe?

The Ask OpenClaw feature needs to know which runtime will execute a model request. Its setup probe records a binding: in this test, the selected plugin’s runtime adapter (called a *harness*) and its version fingerprint. The harness also supplies the check that compares this record with the current runtime.

The reviewer disabled reload and selected an on-demand disk plugin after startup, before the first request. That kept the plugin out of the startup registry. Configuration bytes stayed fixed from then on.

<figure>
<figcaption><strong>Figure 1. The binding outlives the registration.</strong> Read down to the first point where the two builds diverge.</figcaption>
<ul>
<li><strong>1 · Setup:</strong> The local endpoint replies. Setup binds the model to harness v1.</li>
<li><strong>2 · Cleanup:</strong> The private registry goes away. The binding still says v1.</li>
<li><strong>3 · Overview:</strong> Both builds enter <code>loadOverview()</code> with no harness registered and zero plugin listeners.</li>
<li><strong>4a · Parent (3efd92ed418):</strong> Reject the route.</li>
<li><strong>4b · Patch (05fb666925e):</strong> Register the harness temporarily, compare v1 with v1, then dispose of it. The welcome request succeeds.</li>
</ul>
</figure>

The error on the old build left two possibilities open:

> “The verified inference route changed or could not be reverified during this turn.”

I’d underline the **or**. Refusing to proceed was reasonable. The missing registration told the caller it couldn’t compare the two versions. It supplied no evidence that the versions differed.

## The test that rules out a shortcut

You could let the welcome request through by trusting the saved binding whenever the registry is empty. The successful request alone can’t tell that shortcut apart from a working verifier.

<figure>
<figcaption><strong>Figure 2. Keep the binding at v1. Change what the verifier finds.</strong> These are observations from the proposed patch at <code>05fb666925e</code>, compared with parent <code>3efd92ed418</code> in Figure 1.</figcaption>
<ul>
<li><strong>A · Current v1:</strong> comparison passes → welcome succeeds.</li>
<li><strong>B · Current v2:</strong> on a fresh Gateway, change only the test artifact at overview entry → comparison fails → request rejected.</li>
<li><strong>C · Restore v1:</strong> the next request succeeds again.</li>
</ul>
</figure>

Cases A and B belong together. Rejecting every request would pass the second test alone. Accepting every request would pass the first. The trace also checks cleanup: after the matching and mismatching comparisons the temporary registration is absent and the plugin listener count is back to zero in those overview checks. A separate greeting run kept one listener until Gateway shutdown.

## Where to put the fix

The [later implementation at d42bb7585484](https://github.com/openclaw/openclaw/blob/d42bb758548404ec089f8d1e5af4a716082de5d1/src/system-agent/verified-inference.ts) takes this detour only for an embedded route using a non-built-in harness that isn’t registered. An already registered harness goes straight to verification.

The code checks the plugin owner and artifacts and loads a private registry under the same lifecycle lease. It releases the lease before running the check. If the harness is still missing inside that scope, verification fails. The private registry is disposed of when the scope ends. The earlier trace didn’t test this later revision.

The price is another plugin load on the cold path. Keeping the plugin registered indefinitely would avoid that load but would also change how long its listeners live. The trace measures listener counts, not the cost of loading.

When a probe passes and the very next operation fails, try this before changing credentials: **let the probe finish cleanup, then call the real consumer**. Record the saved fingerprint, whether the verifier is present, and the comparison result separately. An empty registry and a failed comparison deserve different entries in the log.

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
