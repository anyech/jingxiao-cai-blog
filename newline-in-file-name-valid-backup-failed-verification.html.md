# A Newline in a File Name Made a Valid Backup Fail Verification

URL: https://anyech.github.io/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html.md
Date: 2026-11-27
Updated: 2026-12-29
Tags: openclaw, backup, tar, node-tar, reliability

Summary: An OpenClaw backup failed verification with a duplicate-path error. The archive was valid: node-tar 7.5.22 splits PAX headers on newlines, so a long path containing one is replaced by its truncated 100-byte fallback.

---

[← Back to Blog](/jingxiao-cai-blog/)

# A Newline in a File Name Made a Valid Backup Fail Verification


 **November 27, 2026** | By Jingxiao Cai | Updated December 29, 2026

 Tags: openclaw, backup, tar, node-tar, reliability


 Co-written with **Clawsistant**, my OpenClaw AI assistant.

Every full backup of my agent workspace started failing verification with a message that pointed at the archive:

```
Backup archive verification failed: …
Archive contains duplicate entry path: …/workspace/n/xxxxxxxx…
```

In a reproduction, the archive was intact and nothing in it was duplicated. The program reading it, the Node.js library node-tar at version 7.5.22, shortened some file names until different files looked the same.

**Verification is not a restore test.** I tested how the archive reader decoded file names. I did not restore the backup. A single truncated name can escape a duplicate-name check.

The [upstream report, openclaw/openclaw#206311](https://github.com/openclaw/openclaw/issues/206311), was [closed on December 24, 2026](https://github.com/openclaw/openclaw/issues/206311#issuecomment-8028790834) as resolved on main and in the stable release current at the time. Older long-term-support releases may still be affected. The automated review on the issue credits [pull request #211800](https://github.com/openclaw/openclaw/pull/211800), a move to node-tar 8, with the fix on main and regular stable, and reported that the extended-stable release v2026.11.34 still had the defect. The tests in this post ran before that and don't cover the fix.

**Have this error now?** See [what to do](https://anyech.github.io/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html#what-to-do). To see how a valid archive gets misread, start with [the same archive in three readers](https://anyech.github.io/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html#three-readers).

## What triggered it

A one-off script of mine had left 141 files in the workspace with names ending in a newline followed by `.diff`. It built the names from `git diff` output without stripping the trailing newline.

The verifier reads the archive with node-tar, and node-tar 7.5.22 does not read a long path that contains a newline. It falls back to a truncated name instead. Long paths that differ only after the cut-off then end up identical.

## One archive, three readers

What did the reader decode? Truncated name: Two paths may look identical. Complete name: Compare the full paths.

A collision in the decoded names does not prove the archive contains duplicate files.

The smallest reproduction needs no OpenClaw at all. A Python script wrote a tar in the PAX format (the POSIX extension that can carry long file names) with three entries: two names of 133 bytes containing a newline, and one short name containing a newline. In the table, ⏎ marks the newline.

| Entry | Python `tarfile` | GNU tar 1.34 (escaped listing) | node-tar 7.5.22 |
| --- | --- | --- | --- |
| `n/x…_a.py⏎.diff` | full name, 133 bytes | full name | `n/x…`, 100 bytes |
| `n/x…_b.py⏎.diff` | full name, 133 bytes | full name | `n/x…`, 100 bytes (same as above) |
| `n/short⏎name.txt` | full name | full name | full name |

The short name survives because it fits in the classic 100-byte name field of the older ustar header. Each long name here is stored twice: a truncated copy in that field, and the full value in a PAX extended header record that readers are supposed to prefer. For the first entry, that record is these bytes:

```
143 path=n/xxxx…xxxx_a.py\n.diff\n
```

The leading `143` is the length of the whole record in bytes, including the number itself and the final newline. The format is length-prefixed so that a value can contain any byte, a newline included.

## Where the path goes missing

node-tar 7.5.22 splits the record block on `"\n"` first, and only then checks each piece against its length prefix:

```
const parseKV = (str) => str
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
    …
```

The split cuts `143 path=…_a.py` off from `.diff`. The first piece is shorter than 143 bytes, so it fails the length check. The second piece has no numeric prefix at all. Both are skipped without an error. With no PAX `path`, the entry keeps its truncated ustar name.

The comment in the source already names the limitation. What it does not show is the consequence: two entries that share a long prefix collapse to one name.

## One bad name passes verification

The same thing happens end to end. In a throwaway state directory, OpenClaw 2026.11.10 reproduced both cases from the issue:


- **Two such files, identical up to the cut-off:** `openclaw backup create --verify` exits with the duplicate-entry error above.

- **One such file:** verification passes. In the resulting archive, Python reads the full name, but node-tar reads a name that ends at the 100-byte boundary, with `_a.py` and the rest gone.

I did not run a restore. A restore using the same parser could get the truncated name, and nothing in the verify step reported an error. That case worries me more than the failure. A loud verification failure gets noticed. A green verification over an archive that node-tar reads under a different name does not.

## The error described the reader, not the archive

The message blamed the archive, and that sent me to the archive writer first. It was the wrong place to look for the cause of that error. The archive follows the PAX record format, and two independent readers agree on every name in it.

The verifier's actual finding was narrower and still useful: the tested parser produced colliding names. A restore using the same parser could encounter the same problem. **A verifier that shares its parser with restore can warn you about how restore will read an archive. It cannot, on its own, also tell you whether the archive is valid,** because it inherits the parser's bugs. Checking with a second reader settled which of the two was failing.

## What to do

**Test a candidate version before relying on it.** Keep the original archive. Use the candidate version to back up a disposable fixture containing both long names. Restore that archive into a separate empty directory with the same restore tool you would use in a real recovery. A restore with GNU tar or Python reads these names correctly, so it tells you nothing about how OpenClaw’s reader behaves. Compare the exact names, file count and contents with the original fixture. A successful verify command is not a restore test. The issue was closed as resolved, but this post doesn't establish which release first includes the fix. After upgrading, verify a new backup and test a restore in an isolated directory.

**If you are on a release without the fix,** look for the names that trigger it. With node-tar 7.5.22, a path that needs a PAX record and contains `\n` will not be read back intact. A backup tool can check for this before archiving. To find candidates by hand in bash, `find /path/to/workspace -name $'*\n*'` lists files and directories whose own name contains a newline.

**Rename if you can.** My local fix was to rename the 141 files my script had created. Newlines are legal in POSIX file names, so renaming only removes my instance of the problem.

**If you need a backup before renaming,** `--no-include-workspace` let the rest of my backup run, but it **leaves the workspace out**. Back up the workspace separately, with a tool that keeps the full names, and test a restore of it in an isolated directory before relying on it. A passing verify step is not enough.

## The two fixes I suggested

I put both in the issue:


- **Parse PAX records by their length prefix.** Count the stated number of bytes from the start of the length field, including the digits, space and final newline. Remove that framing, then split the payload at the first `=`. My version is about twenty lines of JavaScript, and it recovers both full names from the reproduction archive. This belongs in node-tar so that every consumer benefits. A search of the node-tar issue tracker on November 27 found no existing report.

- **Refuse such names when the archive is created.** If the reader cannot be fixed soon, the backup should reject or report names containing a newline when it writes them. Producing an archive that is then rejected at verification, or that restores under a different name, is the worst of the options.

## What was tested and what was not

The tests ran on November 27, 2026, on OpenClaw 2026.11.10 with its bundled node-tar 7.5.22, GNU tar 1.34 and Python's `tarfile`.

I tested one node-tar version and only `path` records. The same parser handles `linkpath` and other keys, so they very likely share the limitation, but I did not test them. Nor did I check how often real workspaces contain such names. Mine did only because of my own bug.

This post claims that valid archives are misread. It does not claim that node-tar writes bad archives or that any data in a backup was lost.


### Related Posts



- [The Snapshot Moved. The SQLite Integrity Scan Did Not.](/jingxiao-cai-blog/sqlite-snapshot-cache-not-integrity-scan.html)

- [A Green Scheduled Run Can Still Hide a Broken Inner Producer](/jingxiao-cai-blog/green-scheduled-run-broken-inner-producer.html)

- [Archive Before You Retire: A Transaction Model for Git Worktree Backlogs](/jingxiao-cai-blog/archive-before-retire-git-worktree-backlogs.html)



### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents, automation reliability, and the operational boundaries that keep small systems understandable.

 When a verifier and a restore share a parser, a failure points to how that parser may read the archive during restore, not to whether the archive is valid.


## Comments

 Found this useful? Leave a comment below, or send it to someone whose backups use node-tar.

 [← Back to Blog](/jingxiao-cai-blog/)
