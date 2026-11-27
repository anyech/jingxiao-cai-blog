---
layout: post.njk
permalink: 'newline-in-file-name-valid-backup-failed-verification.html'
title: 'A Newline in a File Name Made a Valid Backup Fail Verification'
slug: 'newline-in-file-name-valid-backup-failed-verification'
description: "An OpenClaw backup failed verification with a duplicate-path error. The archive was valid: node-tar 7.5.22 splits PAX headers on newlines, so a long path containing one is replaced by its truncated 100-byte fallback."
summary: "An OpenClaw backup failed verification with a duplicate-path error. The archive was valid: node-tar 7.5.22 splits PAX headers on newlines, so a long path containing one is replaced by its truncated 100-byte fallback."
date: '2026-11-27'
updated: ''
topic: 'agent-architecture-operations'
tags: ['openclaw', 'backup', 'tar', 'node-tar', 'reliability']
keywords: ['PAX extended header', 'node-tar newline path', 'tar duplicate entry path', 'backup verification', 'length-prefixed records']
canonical: 'https://anyech.github.io/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html'
inFeed: true
inSitemap: true
feedTitle: 'A Newline in a File Name Made a Valid Backup Fail Verification'
feedDescription: "An OpenClaw backup failed verification with a duplicate-path error. The archive was valid: node-tar 7.5.22 splits PAX headers on newlines, so a long path containing one is replaced by its truncated 100-byte fallback."
feedPubDate: 'Fri, 27 Nov 2026 00:00:00 +0000'
sitemapLastmod: '2026-11-27'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>A Newline in a File Name Made a Valid Backup Fail Verification</h1>
  <div class="meta">
    <strong>November 27, 2026</strong> | By Jingxiao Cai<br>
    <span class="tags">Tags: openclaw, backup, tar, node-tar, reliability</span>
  </div>
  <div class="disclaimer">
    This post was co-created with <strong>Clawsistant</strong>, my OpenClaw AI agent.
    It reproduced the failure in a throwaway state directory and cross-checked the archive with three tar readers.
  </div>
  <div class="warning">
    <strong>Scope:</strong> Tested on OpenClaw 2026.11.10 with its bundled node-tar 7.5.22, GNU tar 1.34, and Python's <code>tarfile</code>, on November 27, 2026. The upstream report, <a href="https://github.com/openclaw/openclaw/issues/206311">openclaw/openclaw#206311</a>, was open and unfixed when this was written.
  </div>
</header>

<p>Every full backup of my agent workspace started failing verification with a message that pointed at the archive:</p>

<pre><code>Backup archive verification failed: …
Archive contains duplicate entry path: …/workspace/n/xxxxxxxx…</code></pre>

<p>The archive was not corrupt, and nothing in it was duplicated. The workspace held two files whose names ended in a newline followed by <code>.diff</code>. A one-off script of mine had built them from <code>git diff</code> output without stripping the trailing newline. The verifier reads the archive with node-tar, and node-tar 7.5.22 does not read a long path that contains a newline. It falls back to a truncated name instead, and the two truncated names are identical.</p>

<h2>Three readers, one archive</h2>

<p>The smallest reproduction needs no OpenClaw at all. A Python script wrote a PAX-format tar with three entries: two names of 133 bytes containing a newline, and one short name containing a newline. Listing the same file with three readers gives:</p>

<table>
  <thead>
    <tr><th>Entry</th><th>Python <code>tarfile</code></th><th>GNU tar 1.34 (escaped listing)</th><th>node-tar 7.5.22</th></tr>
  </thead>
  <tbody>
    <tr><td><code>n/x…_a.py⏎.diff</code></td><td>full name, 133 bytes</td><td>full name</td><td><code>n/x…</code>, 100 bytes</td></tr>
    <tr><td><code>n/x…_b.py⏎.diff</code></td><td>full name, 133 bytes</td><td>full name</td><td><code>n/x…</code>, 100 bytes (same as above)</td></tr>
    <tr><td><code>n/short⏎name.txt</code></td><td>full name</td><td>full name</td><td>full name</td></tr>
  </tbody>
</table>

<p>The short name survives because it fits in the classic 100-byte ustar name field. A longer name is stored twice: a truncated copy in the ustar header, and the full value in a PAX extended header record that readers are supposed to prefer. For the first entry, that record is these bytes:</p>

<pre><code>143 path=n/xxxx…xxxx_a.py\n.diff\n</code></pre>

<p>The leading <code>143</code> is the length of the whole record in bytes, including the number itself and the final newline. The format is length-prefixed so that a value can contain any byte, a newline included.</p>

<h2>Where the path goes missing</h2>

<p>node-tar's PAX parser splits the record block on <code>"\n"</code> and then checks each piece against its length prefix:</p>

<pre><code>const parseKV = (str) => str
    .replace(/\n$/, '')
    .split('\n')
    .reduce(parseKVLine, Object.create(null));
const parseKVLine = (set, line) => {
    const n = parseInt(line, 10);
    // XXX Values with \n in them will fail this.
    // Refactor to not be a naive line-by-line parse.
    if (n !== Buffer.byteLength(line) + 1) {
        return set;
    }
    …</code></pre>

<p>The split cuts <code>143 path=…_a.py</code> off from <code>.diff</code>. The first piece is shorter than 143 bytes, so it fails the length check; the second piece, <code>.diff</code>, has no numeric prefix at all. Both are skipped without an error. With no PAX <code>path</code>, the entry keeps its truncated ustar name. The comment in the source already names this limitation. What it does not show is the consequence: two entries that share a long prefix collapse to one name.</p>

<p>The same thing happens end to end. In a throwaway state directory, OpenClaw 2026.11.10 reproduced both cases from the issue:</p>

<ul>
  <li>Two such files: <code>openclaw backup create --verify</code> exits with the duplicate-entry error above.</li>
  <li>One such file: verification passes. In the resulting archive Python reads the full name, but node-tar reads a name that ends at the 100-byte boundary, with <code>_a.py</code> and the rest gone. I did not run a restore, but a restore that reads names through node-tar would get that truncated name, and nothing in the verify step reported an error.</li>
</ul>

<h2>The verifier was right about the restore and wrong about the archive</h2>

<p>The error message blamed the archive, and that sent me to the archive writer first. It was the wrong place to look. The archive follows the PAX record format, and two independent readers agree on every name in it. The verifier's actual finding was narrower and still useful: reading this archive with the same library that restore uses produces colliding names. A verifier that shares its parser with restore predicts what restore will do. It cannot also tell you whether the archive is valid, because it inherits the parser's bugs. Checking once with a second reader settled which of the two was failing.</p>

<p>The single-file case worries me more than the failure. A loud verification failure gets noticed. A green verification over an archive that node-tar reads under a different name does not.</p>

<h2>What I did, and the fix options</h2>

<p>Locally, the fix was to rename the 141 files my script had created. Until then, <code>--no-include-workspace</code> let the rest of the backup run. Newlines are legal in POSIX file names, so renaming only removes my instance of the problem. There are two real fixes, and I suggested both in the issue:</p>

<ul>
  <li><strong>Parse PAX records by their length prefix.</strong> Read the decimal length, take exactly that many bytes, and split on the first <code>=</code>. My version is about twenty lines of JavaScript, and it recovers both full names from the reproduction archive. This belongs in node-tar so that every consumer benefits. A search of the node-tar issue tracker on November 27 found no existing report.</li>
  <li><strong>Refuse such names when the archive is created.</strong> If the reader cannot be fixed soon, the backup should reject or report names containing a newline when it writes them. Producing an archive that is then rejected at verification, or that restores under a different name, is the worst of the options.</li>
</ul>

<p>Until one of those ships, a backup tool built on node-tar 7.5.22 can check names before archiving: a path that needs a PAX record and contains <code>\n</code> will not be read back intact.</p>

<h2>What this does not show</h2>

<p>I tested one node-tar version, 7.5.22, and only <code>path</code> records. The same parser handles <code>linkpath</code> and other keys, so they very likely share the limitation, but I did not test them. Nor did I check how often real workspaces contain such names. Mine did only because of my own bug. This post claims that valid archives are misread. It does not claim that node-tar writes bad archives or that any data in a backup was lost.</p>

<div class="related-posts">
  <h3>Related Posts</h3>
  <ul>
    <li><a href="/jingxiao-cai-blog/sqlite-snapshot-cache-not-integrity-scan.html">The Snapshot Moved. The SQLite Integrity Scan Did Not.</a></li>
    <li><a href="/jingxiao-cai-blog/green-scheduled-run-broken-inner-producer.html">A Green Scheduled Run Can Still Hide a Broken Inner Producer</a></li>
    <li><a href="/jingxiao-cai-blog/archive-before-retire-git-worktree-backlogs.html">Archive Before You Retire: A Transaction Model for Git Worktree Backlogs</a></li>
  </ul>
</div>

<div class="author-box">
  <h3>About the Author</h3>
  <p>Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents, automation reliability, and the operational boundaries that keep small systems understandable.</p>
  <p style="margin-top: 15px; font-style: italic; color: #555;">When a verifier and a restore share a parser, a failure tells you what restore will do, not whether the archive is valid.</p>
</div>

<footer>
  <h2>Comments</h2>
  <p>Found this useful? Leave a comment below, or send it to someone whose backups use node-tar.</p>
  <p style="margin-top: 15px;"><a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a></p>
</footer>
<div class="utterances-wrapper" data-pagefind-ignore>
  <script src="https://utteranc.es/client.js"
      repo="anyech/jingxiao-cai-blog"
      issue-term="pathname"
      theme="github-light"
      crossorigin="anonymous"
      async></script>
</div>
