# A Newline in a File Name Made a Valid Backup Fail Verification

URL: https://anyech.github.io/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/newline-in-file-name-valid-backup-failed-verification.html.md
Date: 2026-11-27
Tags: openclaw, backup, tar, node-tar, reliability

Summary: An OpenClaw backup failed verification with a duplicate-path error. The archive was valid: node-tar 7.5.22 splits PAX headers on newlines, so a long path containing one is replaced by its truncated 100-byte fallback.

---

[← Back to Blog](/jingxiao-cai-blog/)

# A Newline in a File Name Made a Valid Backup Fail Verification


 **November 27, 2026** | By Jingxiao Cai

 Tags: openclaw, backup, tar, node-tar, reliability



 This post was co-created with **Clawsistant**, my OpenClaw AI agent.
 It reproduced the failure in a throwaway state directory and cross-checked the archive with three tar readers.



 **Scope:** Tested on OpenClaw 2026.11.10 with its bundled node-tar 7.5.22, GNU tar 1.34, and Python's `tarfile`, on November 27, 2026. The upstream report, [openclaw/openclaw#206311](https://github.com/openclaw/openclaw/issues/206311), was open and unfixed when this was written.


Every full backup of my agent workspace started failing verification with a message that pointed at the archive:

```
Backup archive verification failed: …
Archive contains duplicate entry path: …/workspace/n/xxxxxxxx…
```

The archive was not corrupt, and nothing in it was duplicated. The workspace held two files whose names ended in a newline followed by `.diff`. A one-off script of mine had built them from `git diff` output without stripping the trailing newline. The verifier reads the archive with node-tar, and node-tar 7.5.22 does not read a long path that contains a newline. It falls back to a truncated name instead, and the two truncated names are identical.

## Three readers, one archive

The smallest reproduction needs no OpenClaw at all. A Python script wrote a PAX-format tar with three entries: two names of 133 bytes containing a newline, and one short name containing a newline. Listing the same file with three readers gives:

| Entry | Python `tarfile` | GNU tar 1.34 (escaped listing) | node-tar 7.5.22 |
| --- | --- | --- | --- |
| `n/x…_a.py⏎.diff` | full name, 133 bytes | full name | `n/x…`, 100 bytes |
| `n/x…_b.py⏎.diff` | full name, 133 bytes | full name | `n/x…`, 100 bytes (same as above) |
| `n/short⏎name.txt` | full name | full name | full name |

The short name survives because it fits in the classic 100-byte ustar name field. A longer name is stored twice: a truncated copy in the ustar header, and the full value in a PAX extended header record that readers are supposed to prefer. For the first entry, that record is these bytes:

```
143 path=n/xxxx…xxxx_a.py\n.diff\n
```

The leading `143` is the length of the whole record in bytes, including the number itself and the final newline. The format is length-prefixed so that a value can contain any byte, a newline included.

## Where the path goes missing

node-tar's PAX parser splits the record block on `"\n"` and then checks each piece against its length prefix:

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

The split cuts `143 path=…_a.py` off from `.diff`. The first piece is shorter than 143 bytes, so it fails the length check; the second piece, `.diff`, has no numeric prefix at all. Both are skipped without an error. With no PAX `path`, the entry keeps its truncated ustar name. The comment in the source already names this limitation. What it does not show is the consequence: two entries that share a long prefix collapse to one name.

The same thing happens end to end. In a throwaway state directory, OpenClaw 2026.11.10 reproduced both cases from the issue:


- Two such files: `openclaw backup create --verify` exits with the duplicate-entry error above.

- One such file: verification passes. In the resulting archive Python reads the full name, but node-tar reads a name that ends at the 100-byte boundary, with `_a.py` and the rest gone. I did not run a restore, but a restore that reads names through node-tar would get that truncated name, and nothing in the verify step reported an error.

## The verifier was right about the restore and wrong about the archive

The error message blamed the archive, and that sent me to the archive writer first. It was the wrong place to look. The archive follows the PAX record format, and two independent readers agree on every name in it. The verifier's actual finding was narrower and still useful: reading this archive with the same library that restore uses produces colliding names. A verifier that shares its parser with restore predicts what restore will do. It cannot also tell you whether the archive is valid, because it inherits the parser's bugs. Checking once with a second reader settled which of the two was failing.

The single-file case worries me more than the failure. A loud verification failure gets noticed. A green verification over an archive that node-tar reads under a different name does not.

## What I did, and the fix options

Locally, the fix was to rename the 141 files my script had created. Until then, `--no-include-workspace` let the rest of the backup run. Newlines are legal in POSIX file names, so renaming only removes my instance of the problem. There are two real fixes, and I suggested both in the issue:


- **Parse PAX records by their length prefix.** Read the decimal length, take exactly that many bytes, and split on the first `=`. My version is about twenty lines of JavaScript, and it recovers both full names from the reproduction archive. This belongs in node-tar so that every consumer benefits. A search of the node-tar issue tracker on November 27 found no existing report.

- **Refuse such names when the archive is created.** If the reader cannot be fixed soon, the backup should reject or report names containing a newline when it writes them. Producing an archive that is then rejected at verification, or that restores under a different name, is the worst of the options.

Until one of those ships, a backup tool built on node-tar 7.5.22 can check names before archiving: a path that needs a PAX record and contains `\n` will not be read back intact.

## What this does not show

I tested one node-tar version, 7.5.22, and only `path` records. The same parser handles `linkpath` and other keys, so they very likely share the limitation, but I did not test them. Nor did I check how often real workspaces contain such names. Mine did only because of my own bug. This post claims that valid archives are misread. It does not claim that node-tar writes bad archives or that any data in a backup was lost.


### Related Posts



- [The Snapshot Moved. The SQLite Integrity Scan Did Not.](/jingxiao-cai-blog/sqlite-snapshot-cache-not-integrity-scan.html)

- [A Green Scheduled Run Can Still Hide a Broken Inner Producer](/jingxiao-cai-blog/green-scheduled-run-broken-inner-producer.html)

- [Archive Before You Retire: A Transaction Model for Git Worktree Backlogs](/jingxiao-cai-blog/archive-before-retire-git-worktree-backlogs.html)



### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents, automation reliability, and the operational boundaries that keep small systems understandable.

 When a verifier and a restore share a parser, a failure tells you what restore will do, not whether the archive is valid.


## Comments

 Found this useful? Leave a comment below, or send it to someone whose backups use node-tar.

 [← Back to Blog](/jingxiao-cai-blog/)
