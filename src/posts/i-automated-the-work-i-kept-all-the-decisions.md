---
layout: post.njk
permalink: 'i-automated-the-work-i-kept-all-the-decisions.html'
title: 'My Coding Agents Got Faster. I Became the Bottleneck.'
slug: 'i-automated-the-work-i-kept-all-the-decisions'
description: 'My AI coding agents work in parallel, but I make decisions one at a time. I feel the cost in decision fatigue, context switching and fewer breaks.'
summary: 'My AI coding agents work in parallel, but I make decisions one at a time. I feel the cost in decision fatigue, context switching and fewer breaks.'
updated: '2026-12-29'
date: '2026-12-28'
topic: 'agent-architecture-operations'
tags: ['ai-agents', 'context-switching', 'decision-fatigue']
keywords: ['AI coding assistants', 'context switching', 'decision fatigue']
canonical: &articleUrl 'https://anyech.github.io/jingxiao-cai-blog/i-automated-the-work-i-kept-all-the-decisions.html'
citationUrl: *articleUrl
inFeed: true
inSitemap: true
feedTitle: 'My Coding Agents Got Faster. I Became the Bottleneck.'
feedDescription: 'My AI coding agents work in parallel, but I make decisions one at a time. I feel the cost in decision fatigue, context switching and fewer breaks.'
feedPubDate: 'Mon, 28 Dec 2026 00:00:00 +0000'
sitemapLastmod: '2026-12-29'
---
<style>
#handoff{--risk:#984018;--risk-bg:#fff3e9;--choice:#086558;--choice-bg:#e7f6f0;--rule:#99a5b7;--paper:#f4f7fa;font-size:1.09rem;line-height:1.62}
#handoff .lead{font-family:Georgia,serif;font-size:clamp(1.25rem,2.8vw,1.52rem);line-height:1.45;color:var(--text)}
#handoff figure{margin:1.4rem 0;padding:.95rem 0;border-block:1px solid var(--border)}
#handoff svg{display:block;width:100%;max-width:29rem;margin:auto;overflow:visible;font:16px system-ui,sans-serif;color:var(--text)}
#handoff svg text{fill:currentColor;text-anchor:middle}#handoff svg .key{font-size:13px;font-weight:750;letter-spacing:1.3px}#handoff svg .heavy{font-weight:700}#handoff .cost{color:var(--risk)}#handoff .decision{color:var(--choice)}
#handoff figcaption{color:var(--text);font-size:1rem;line-height:1.5;margin:.8rem auto 0;max-width:34rem}#handoff .ask{margin:1rem 0;padding:.8rem 1.1rem;border-inline-start:4px solid var(--choice);background:var(--choice-bg);color:var(--text)}
#handoff li{margin-block:.5em}#handoff li::marker{color:var(--choice)}article[data-pagefind-body] a{text-decoration:underline;text-underline-offset:.19em}article[data-pagefind-body]>header{margin-bottom:1rem}article[data-pagefind-body] .disclaimer{font-size:.91rem;padding:.6rem .85rem}
@media(prefers-color-scheme:dark){#handoff{--risk:#ffbc90;--risk-bg:#39271e;--choice:#80e0ca;--choice-bg:#11332f;--rule:#9baabe;--paper:#202c3e}}
#handoff .trail{margin:1.1rem 0 1.6rem;border-block:1px solid var(--border);padding:.6rem 0;list-style:none;font-size:.97rem;line-height:1.42}
#handoff .trail li{display:grid;grid-template-columns:2rem 1fr;align-items:baseline;margin:.2rem 0;padding:.24rem 0}
#handoff .trail span{font:italic 1.15rem Georgia,serif;color:var(--muted)}
#handoff .trail a{color:var(--text);text-decoration:none}#handoff .trail strong{text-decoration:underline;text-decoration-color:var(--brand);text-underline-offset:.19em}
#handoff .trail a:hover,#handoff .trail a:focus-visible{color:var(--brand)}
#handoff h2{scroll-margin-top:6rem;text-wrap:balance;margin-top:2.1rem}#handoff h3{font-size:1.18rem;margin:1.5rem 0 .5rem;letter-spacing:0}
#handoff .results{list-style:none;margin:1.25rem 0;padding:.35rem 1rem;background:var(--paper);border-radius:.5rem;font-variant-numeric:tabular-nums}
#handoff .results li{display:grid;grid-template-columns:6rem 1fr;gap:.5rem;padding:.7rem 0;margin:0;line-height:1.4}
#handoff .results li+li{border-top:1px solid var(--border)}
#handoff .results strong{font-size:.92em}#handoff .results b{white-space:nowrap}
#handoff .pull{margin:1.45em 0;padding-left:1rem;border-left:3px solid var(--risk);font:1.2em/1.35 Georgia,serif;color:var(--text)}
#handoff .lead{margin:0 0 .45em}#handoff .review li{padding-left:.25rem;margin:.68rem 0}#handoff .review li::marker{font-weight:700}
#handoff .review strong{color:var(--choice)}#handoff .ask{margin-top:.55em}#handoff li::marker{font-weight:700}
@media(max-width:480px){#handoff .results li{grid-template-columns:1fr;gap:.12rem}#handoff .trail li{grid-template-columns:1.7rem 1fr}#handoff{font-size:1.02rem}article[data-pagefind-body]{padding:1rem}#handoff h2{font-size:1.45rem}}
</style>
<header>
<a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
<h1>My Coding Agents Got Faster. I Became the Bottleneck.</h1>
<div class="meta">December 28, 2026 · Jingxiao Cai · AI coding assistants, context switching, decision fatigue</div>
<div class="disclaimer">Co-written with Clawsistant, my OpenClaw AI assistant. It helped me put my experience of working across several projects into words.</div>
</header>
<div id="handoff">
<p class="lead">I didn’t expect to miss the boring parts of programming.</p>
<ul class="trail" aria-label="In this essay">
<li><span>01</span> <a href="#rhythm"><strong>Less downtime.</strong> Routine coding used to give my mind a break.</a></li>
<li><span>02</span> <a href="#queue"><strong>More decisions.</strong> My agents work in parallel. I don’t.</a></li>
<li><span>03</span> <a href="#switching"><strong>More switching.</strong> Each thread has a different problem to reload.</a></li>
</ul>
<p>Say I change a function and have to update a dozen places that call it. Give me a choice between making those edits by hand and letting a coding agent do it, and I’ll take the agent every time.</p>
<p>But I used to get something out of that kind of work. Once I’d figured out the first couple of edits, I could do the rest almost on autopilot. My hands were still busy. My mind could wander a little.</p>
<p>Now I can use those same few minutes to start another project. That’s usually what I do. And that’s how I end up more tired on a day when I’ve done less of the tedious work.</p>
<h2 id="rhythm">The easy work gave me a breather</h2>
<p>When I worked on one fix at a time, the hard parts came in bursts. I had to decide where a check belonged. Once I’d settled that, I could wire it in, update the callers and run the tests.</p>
<p>Sometimes the tests surprised me. Often they didn’t. For a while, I could stay with the same problem without making another difficult choice.</p>
<figure>
<svg viewBox="0 0 340 226" role="img" aria-labelledby="rhythm-title rhythm-desc">
<title id="rhythm-title">What happened to the pause between decisions?</title>
<desc id="rhythm-desc">Before, a routine edit separated two decisions. Now the next project can take its place.</desc>
<defs><marker id="rhythm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10Z" fill="var(--rule)"/></marker></defs>
<path d="M79 65L96 65" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#rhythm-arrow)"/>
<path d="M244 65L261 65" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#rhythm-arrow)"/>
<path d="M101 178L117 178" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#rhythm-arrow)"/>
<path d="M223 178L239 178" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#rhythm-arrow)"/>
<rect x="1" y="34" width="78" height="62" rx="9" fill="var(--paper)"/>
<rect x="98" y="34" width="144" height="62" rx="9" fill="var(--choice-bg)"/>
<rect x="263" y="34" width="76" height="62" rx="9" fill="var(--paper)"/>
<rect x="1" y="147" width="100" height="62" rx="9" fill="var(--risk-bg)"/>
<rect x="119" y="147" width="102" height="62" rx="9" fill="var(--risk-bg)"/>
<rect x="241" y="147" width="98" height="62" rx="9" fill="var(--risk-bg)"/>
<text x="170" y="21" class="key">WHEN I WROTE THE FIX</text>
<text x="40" y="70" class="">Decide</text>
<text x="170" y="60" class="decision heavy">Routine edits</text>
<text x="170" y="81" class="decision">Room to think</text>
<text x="301" y="70" class="">Decide</text>
<text x="170" y="134" class="key">WHEN I FILL EVERY GAP</text>
<text x="51" y="172" class="cost">Decide</text>
<text x="51" y="194" class="cost heavy">Fix A</text>
<text x="170" y="172" class="cost">Decide</text>
<text x="170" y="194" class="cost heavy">Fix B</text>
<text x="290" y="172" class="cost">Decide</text>
<text x="290" y="194" class="cost heavy">Fix C</text>
</svg>
<figcaption><strong>What I lost was the gap.</strong> The boxes show the sequence, not elapsed time.</figcaption>
</figure>
<p>There’s a difference between saving time and getting a break. If I let an agent handle the edits and go get coffee, I get both. If I open another thread and start debugging, I’ve saved the time and spent it immediately.</p>
<p><strong>I’m the one spending those minutes.</strong> The agent just makes them available.</p>
<h2 id="queue">The work runs in parallel. The decisions queue up.</h2>
<p>Imagine I have three coding agents working on different tasks. One is fixing a search index. Another is investigating a flaky test. A third is checking whether a release can be rolled back.</p>
<p>For a while, I’m the one waiting. Then the replies start coming in.</p>
<figure>
<svg viewBox="0 0 340 266" role="img" aria-labelledby="queue-title queue-desc">
<title id="queue-title">Three coding tasks, one engineer.</title>
<desc id="queue-desc">A cleanup, a test and a release each require a different judgment.</desc>
<defs><marker id="queue-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10Z" fill="var(--rule)"/></marker></defs>
<path d="M53 77V92Q53 100 61 100H145L157 115" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#queue-arrow)"/>
<path d="M170 77V115" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#queue-arrow)"/>
<path d="M287 77V92Q287 100 279 100H195L183 115" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#queue-arrow)"/>
<rect x="1" y="3" width="104" height="74" rx="9" fill="var(--paper)"/>
<rect x="118" y="3" width="104" height="74" rx="9" fill="var(--paper)"/>
<rect x="235" y="3" width="104" height="74" rx="9" fill="var(--paper)"/>
<text class="key" x="53" y="25">INDEX</text>
<text x="53" y="47">Skip this</text>
<text x="53" y="66">delete?</text>
<text class="key" x="170" y="25">TEST</text>
<text x="170" y="47">Retry the</text>
<text x="170" y="66">test?</text>
<text class="key" x="287" y="25">RELEASE</text>
<text x="287" y="47">Roll it</text>
<text x="287" y="66">back?</text>
<g class="cost"><rect x="1" y="119" width="338" height="144" rx="10" fill="var(--risk-bg)"/>
<text class="heavy" x="170" y="146">What I need to know</text>
<text x="170" y="178">1. Is any indexed text left?</text>
<text x="170" y="209">2. Did the first run write data?</text>
<text x="170" y="240">3. Can old code read new data?</text>
</g>
</svg>
<figcaption><strong>Three agents can work at once.</strong> Their questions still have to go through me, one at a time.</figcaption>
</figure><p>Each agent can go a long way on its own. The questions that reach me tend to be the ones where the answer depends on a judgment call. How much risk will I accept? Can we change the behavior that other code relies on?</p>
<p class="pull">The faster the agents get to those questions, the longer the line can get on my side of the screen.</p>
<p>That’s the bottleneck. If decisions arrive faster than I can make them, starting a fourth agent may give me a fourth thing to review. It won’t get the first three decisions made any sooner.</p>
<p>Even on a single project, a string of hard calls wears me down. That’s what I mean by <strong>decision fatigue</strong>. Working across projects adds another cost.</p>
<h2 id="switching">A quick reply can cost me my train of thought</h2>
<p>Take <a href="https://github.com/openclaw/openclaw/pull/231788">a search bug I worked on in OpenClaw</a>. Eight searches of unchanged data advanced the index revision 48 times. Cleanup kept trying to delete things that were already gone.</p>
<p>The obvious fix was to stop as soon as the source record was missing. The catch was that the index stored the searchable text separately. To know whether it was safe to stop, I had to keep two cases straight:</p>
<ul>
<li><strong>No record, no text.</strong> There’s nothing to delete.</li>
<li><strong>No record, text remains.</strong> Skipping cleanup leaves stale text in the index.</li>
</ul>
<p>Now imagine the test thread interrupts me right there. The index bug is real. This interruption is an example.</p>
<figure>
<svg viewBox="0 0 340 226" role="img" aria-labelledby="switch-title switch-desc">
<title id="switch-title">A quick answer can interrupt a much longer thought.</title>
<desc id="switch-desc">I stop tracing an index bug, switch to a failing test, then return to the index and recover the question I was following.</desc>
<defs><marker id="switch-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10Z" fill="var(--rule)"/></marker></defs>
<path d="M170 56L170 82" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#switch-arrow)"/>
<path d="M170 140L170 166" stroke="var(--rule)" stroke-width="2" fill="none" marker-end="url(#switch-arrow)"/>
<rect x="2" y="1" width="336" height="55" rx="9" fill="var(--paper)"/>
<rect x="2" y="84" width="336" height="56" rx="9" fill="var(--risk-bg)"/>
<rect x="2" y="168" width="336" height="56" rx="9" fill="var(--paper)"/>
<text x="170" y="22" class="key">INDEX BUG</text>
<text x="170" y="44" class="">Can text survive a delete?</text>
<text x="170" y="105" class="cost key">ANOTHER THREAD</text>
<text x="170" y="128" class="cost">Is it safe to retry this test?</text>
<text x="170" y="189" class="key">BACK TO THE INDEX</text>
<text x="170" y="211" class="">Which delete was I tracing?</text>
</svg>
<figcaption><strong>The interruption ends when I reply.</strong> The cost continues until I can pick up the thought I left behind.</figcaption>
</figure>
<p>When I switch back, the code is exactly where I left it. My attention isn’t. Was I checking whether the text could survive, or whether the cleanup ran twice? Which case had I already ruled out?</p>
<p>That’s the <strong>cost of context switching</strong>. I can pay it even when the question in the other thread is easy. And I can feel worn out by decisions without changing threads at all.</p>
<p>When several agents are active, I often get both at once. I make a choice, change threads and try to remember enough to make the next one.</p>
<h2>What I’d change about my workday</h2>
<p>My first instinct was to want better summaries. They help. A note saying “the source is gone, but two pieces of text remain” gets me back into that bug faster. It doesn’t give me a quiet minute between decisions.</p>
<p>Here’s what I want to try instead of answering every thread as soon as it lights up:</p>
<ul class="results">
<li><strong>Before I start</strong> <span>If three jobs finish together, will I have room to review them? If not, let one wait.</span></li>
<li><strong>While I work</strong> <span>Let routine questions collect. Interrupt me if waiting could make a failure worse.</span></li>
<li><strong>When I return</strong> <span>Start with the last thing I ruled out and the one choice that’s still open.</span></li>
</ul>
<p>That means I may leave an agent idle while I finish a thought. I’m curious whether that trade buys me more finished work by the end of the day. I haven’t measured it yet.</p>
<p>There’s a simpler experiment I can run the next time an agent takes over a tedious edit.</p>
<blockquote class="ask">Leave the next thread closed for a few minutes. See what it feels like to actually take the break.</blockquote>
</div>

<h2>Related posts</h2>
<ul>
<li><a href="/jingxiao-cai-blog/same-text-wrong-output-item.html">Same Text, Wrong Output Item</a></li>
<li><a href="/jingxiao-cai-blog/who-returns-the-connection-when-await-is-cancelled.html">Who Returns the Connection When a Waiter Is Cancelled?</a></li>
</ul>

<div class="author-box">
  <h3>About the Author</h3>
  <p>Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents and automation reliability.</p>
</div>

<footer>
  <h2>Comments</h2>
  <p>Which part of your workday used to give you a breather?</p>
  <p><a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a></p>
</footer>
<div class="utterances-wrapper" data-pagefind-ignore>
  <script src="https://utteranc.es/client.js" repo="anyech/jingxiao-cai-blog" issue-term="pathname" theme="github-light" crossorigin="anonymous" async></script>
</div>
