---
layout: post.njk
permalink: 'newline-in-file-name-valid-backup-failed-verification.html'
title: 'A Newline in a File Name Made a Valid Backup Fail Verification'
slug: 'newline-in-file-name-valid-backup-failed-verification'
description: "An OpenClaw backup failed verification with a duplicate-path error. The archive was valid: node-tar 7.5.22 splits PAX headers on newlines, so a long path containing one is replaced by its truncated 100-byte fallback."
summary: "An OpenClaw backup failed verification with a duplicate-path error. The archive was valid: node-tar 7.5.22 splits PAX headers on newlines, so a long path containing one is replaced by its truncated 100-byte fallback."
date: '2026-11-27'
updated: '2026-12-29'
topic: 'agent-architecture-operations'
tags: ['openclaw', 'backup', 'tar', 'node-tar', 'reliability']
keywords: ['PAX extended header', 'node-tar newline path', 'tar duplicate entry path', 'backup verification', 'length-prefixed records']
canonical: &articleUrl 'https://anyech.github.io/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html'
citationUrl: *articleUrl
inFeed: true
inSitemap: true
feedTitle: 'A Newline in a File Name Made a Valid Backup Fail Verification'
feedDescription: "An OpenClaw backup failed verification with a duplicate-path error. The archive was valid: node-tar 7.5.22 splits PAX headers on newlines, so a long path containing one is replaced by its truncated 100-byte fallback."
feedPubDate: 'Fri, 27 Nov 2026 00:00:00 +0000'
sitemapLastmod: '2026-12-29'
---
<header>
  <a href="/jingxiao-cai-blog/" class="back-link">← Back to Blog</a>
  <h1>A Newline in a File Name Made a Valid Backup Fail Verification</h1>
  <div class="meta">
    <strong>November 27, 2026</strong> | By Jingxiao Cai | Updated December 29, 2026<br>
    <span class="tags">Tags: openclaw, backup, tar, node-tar, reliability</span>
  </div>
  <div class="disclaimer">Co-written with <strong>Clawsistant</strong>, my OpenClaw AI assistant.</div>
</header>

<p>Every full backup of my agent workspace started failing verification with a message that pointed at the archive:</p>

<pre><code>Backup archive verification failed: …
Archive contains duplicate entry path: …/workspace/n/xxxxxxxx…</code></pre>

<p>In a reproduction, the archive was intact and nothing in it was duplicated. The program reading it, the Node.js library node-tar at version 7.5.22, shortened some file names until different files looked the same.</p>

<p><strong>Verification is not a restore test.</strong> I tested how the archive reader decoded file names. I did not restore the backup. A single truncated name can escape a duplicate-name check.</p>
<p>The <a href="https://github.com/openclaw/openclaw/issues/206311">upstream report, openclaw/openclaw#206311</a>, was <a href="https://github.com/openclaw/openclaw/issues/206311#issuecomment-8028790834">closed on December 24, 2026</a> as resolved on main and in the stable release current at the time. Older long-term-support releases may still be affected. The automated review on the issue credits <a href="https://github.com/openclaw/openclaw/pull/211800">pull request #211800</a>, a move to node-tar 8, with the fix on main and regular stable, and reported that the extended-stable release v2026.11.34 still had the defect. The tests in this post ran before that and don't cover the fix.</p>

<p><strong>Have this error now?</strong> See <a href="#what-to-do">what to do</a>. To see how a valid archive gets misread, start with <a href="#three-readers">the same archive in three readers</a>.</p>

<h2 id="trigger">What triggered it</h2>

<p>A one-off script of mine had left 141 files in the workspace with names ending in a newline followed by <code>.diff</code>. It built the names from <code>git diff</code> output without stripping the trailing newline.</p>

<p>The verifier reads the archive with node-tar, and node-tar 7.5.22 does not read a long path that contains a newline. It falls back to a truncated name instead. Long paths that differ only after the cut-off then end up identical.</p>

<h2 id="three-readers">One archive, three readers</h2>

<figure style="max-width:34rem;margin:1.6rem auto"><svg viewBox="0 0 350 208" style="display:block;width:100%;font:16px sans-serif;color:var(--text)" role="img" aria-labelledby="decision-7 decision-7-desc">
<title id="decision-7">What did the reader decode?</title>
<desc id="decision-7-desc">What did the reader decode? Truncated name: Two paths may look identical. Complete name: Compare the full paths.</desc>
<defs><marker id="decision-7-tip" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10Z" fill="#8392a9"/></marker></defs>
<path d="M175 33V45H85V65" fill="none" stroke="#8392a9" stroke-width="2" marker-end="url(#decision-7-tip)"/>
<path d="M175 33V45H265V65" fill="none" stroke="#8392a9" stroke-width="2" marker-end="url(#decision-7-tip)"/>
<text x="175" y="23" text-anchor="middle" fill="currentColor" font-weight="700">What did the reader decode?</text>
<rect x="2" y="69" width="166" height="132" rx="10" fill="#ce8431" fill-opacity=".09" stroke="#ce8431"/>
<text x="85" y="96" text-anchor="middle" fill="currentColor" font-weight="700">Truncated name</text>
<text x="85" y="145" text-anchor="middle" fill="currentColor">Two paths may</text>
<text x="85" y="165" text-anchor="middle" fill="currentColor">look identical</text>
<rect x="182" y="69" width="166" height="132" rx="10" fill="#229783" fill-opacity=".09" stroke="#229783"/>
<text x="265" y="96" text-anchor="middle" fill="currentColor" font-weight="700">Complete name</text>
<text x="265" y="145" text-anchor="middle" fill="currentColor">Compare the full</text>
<text x="265" y="165" text-anchor="middle" fill="currentColor">paths</text>
</svg>
<figcaption>A collision in the decoded names does not prove the archive contains duplicate files.</figcaption>
</figure>


<p>The smallest reproduction needs no OpenClaw at all. A Python script wrote a tar in the PAX format (the POSIX extension that can carry long file names) with three entries: two names of 133 bytes containing a newline, and one short name containing a newline. In the table, ⏎ marks the newline.</p>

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

<p>The short name survives because it fits in the classic 100-byte name field of the older ustar header. Each long name here is stored twice: a truncated copy in that field, and the full value in a PAX extended header record that readers are supposed to prefer. For the first entry, that record is these bytes:</p>

<pre><code>143 path=n/xxxx…xxxx_a.py\n.diff\n</code></pre>

<p>The leading <code>143</code> is the length of the whole record in bytes, including the number itself and the final newline. The format is length-prefixed so that a value can contain any byte, a newline included.</p>

<h2 id="parser">Where the path goes missing</h2>

<p>node-tar 7.5.22 splits the record block on <code>"\n"</code> first, and only then checks each piece against its length prefix:</p>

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

<p>The split cuts <code>143 path=…_a.py</code> off from <code>.diff</code>. The first piece is shorter than 143 bytes, so it fails the length check. The second piece has no numeric prefix at all. Both are skipped without an error. With no PAX <code>path</code>, the entry keeps its truncated ustar name.</p>

<p>The comment in the source already names the limitation. What it does not show is the consequence: two entries that share a long prefix collapse to one name.</p>

<h2 id="silent-case">One bad name passes verification</h2>

<p>The same thing happens end to end. In a throwaway state directory, OpenClaw 2026.11.10 reproduced both cases from the issue:</p>

<ul>
  <li><strong>Two such files, identical up to the cut-off:</strong> <code>openclaw backup create --verify</code> exits with the duplicate-entry error above.</li>
  <li><strong>One such file:</strong> verification passes. In the resulting archive, Python reads the full name, but node-tar reads a name that ends at the 100-byte boundary, with <code>_a.py</code> and the rest gone.</li>
</ul>

<p>I did not run a restore. A restore using the same parser could get the truncated name, and nothing in the verify step reported an error. That case worries me more than the failure. A loud verification failure gets noticed. A green verification over an archive that node-tar reads under a different name does not.</p>

<h2 id="reader-or-archive">The error described the reader, not the archive</h2>

<p>The message blamed the archive, and that sent me to the archive writer first. It was the wrong place to look for the cause of that error. The archive follows the PAX record format, and two independent readers agree on every name in it.</p>

<p>The verifier's actual finding was narrower and still useful: the tested parser produced colliding names. A restore using the same parser could encounter the same problem. <strong>A verifier that shares its parser with restore can warn you about how restore will read an archive. It cannot, on its own, also tell you whether the archive is valid,</strong> because it inherits the parser's bugs. Checking with a second reader settled which of the two was failing.</p>

<h2 id="what-to-do">What to do</h2>

<p><strong>Test a candidate version before relying on it.</strong> Keep the original archive. Use the candidate version to back up a disposable fixture containing both long names. Restore that archive into a separate empty directory with the same restore tool you would use in a real recovery. A restore with GNU tar or Python reads these names correctly, so it tells you nothing about how OpenClaw’s reader behaves. Compare the exact names, file count and contents with the original fixture. A successful verify command is not a restore test. The issue was closed as resolved, but this post doesn't establish which release first includes the fix. After upgrading, verify a new backup and test a restore in an isolated directory.</p>

<p><strong>If you are on a release without the fix,</strong> look for the names that trigger it. With node-tar 7.5.22, a path that needs a PAX record and contains <code>\n</code> will not be read back intact. A backup tool can check for this before archiving. To find candidates by hand in bash, <code>find /path/to/workspace -name $'*\n*'</code> lists files and directories whose own name contains a newline.</p>

<p><strong>Rename if you can.</strong> My local fix was to rename the 141 files my script had created. Newlines are legal in POSIX file names, so renaming only removes my instance of the problem.</p>

<p><strong>If you need a backup before renaming,</strong> <code>--no-include-workspace</code> let the rest of my backup run, but it <strong>leaves the workspace out</strong>. Back up the workspace separately, with a tool that keeps the full names, and test a restore of it in an isolated directory before relying on it. A passing verify step is not enough.</p>

<h2 id="fix-options">The two fixes I suggested</h2>

<p>I put both in the issue:</p>

<ul>
  <li><strong>Parse PAX records by their length prefix.</strong> Count the stated number of bytes from the start of the length field, including the digits, space and final newline. Remove that framing, then split the payload at the first <code>=</code>. My version is about twenty lines of JavaScript, and it recovers both full names from the reproduction archive. This belongs in node-tar so that every consumer benefits. A search of the node-tar issue tracker on November 27 found no existing report.</li>
  <li><strong>Refuse such names when the archive is created.</strong> If the reader cannot be fixed soon, the backup should reject or report names containing a newline when it writes them. Producing an archive that is then rejected at verification, or that restores under a different name, is the worst of the options.</li>
</ul>

<h2 id="limits">What was tested and what was not</h2>

<p>The tests ran on November 27, 2026, on OpenClaw 2026.11.10 with its bundled node-tar 7.5.22, GNU tar 1.34 and Python's <code>tarfile</code>.</p>

<p>I tested one node-tar version and only <code>path</code> records. The same parser handles <code>linkpath</code> and other keys, so they very likely share the limitation, but I did not test them. Nor did I check how often real workspaces contain such names. Mine did only because of my own bug.</p>

<p>This post claims that valid archives are misread. It does not claim that node-tar writes bad archives or that any data in a backup was lost.</p>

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
  <p style="margin-top: 15px; font-style: italic; color: #555;">When a verifier and a restore share a parser, a failure points to how that parser may read the archive during restore, not to whether the archive is valid.</p>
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
