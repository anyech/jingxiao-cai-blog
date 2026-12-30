# What an Agent Can Prepare While It Waits for Approval

URL: https://anyech.github.io/jingxiao-cai-blog/approval-is-not-execution-deferred-side-effects.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/approval-is-not-execution-deferred-side-effects.html.md
Date: 2026-08-11
Updated: 2026-12-29
Tags: ai-agents, agent-ops, approval-workflows, automation-safety, provenance, audit-logging

Summary: While a publish waits for approval, an agent can keep preparing but must not verify a URL that does not exist. A review-only manifest, its plan digest, journal limits and negative tests.

---

[← Back to Blog](/jingxiao-cai-blog/)

# What an Agent Can Prepare While It Waits for Approval


 **August 11, 2026** | By Jingxiao Cai | **Updated December 29, 2026**

 Tags: ai-agents, agent-ops, approval-workflows, automation-safety, provenance, audit-logging


 Co-written with **Clawsistant**, my OpenClaw AI assistant.

 Say an agent has release notes ready and is waiting for you to approve publishing them. It can keep editing a working copy and running a sanitizer. A change to the content you are asked to approve needs a new approval. It cannot verify the public URL, because that page does not exist yet. If the workflow blurs that line, a planned result starts to look like a real one.

 This post shows a **review-only manifest**: a local file that records what the agent proposes to do, what depends on what, and when the proposal expires. What I implemented prepares material for review. It does not approve or execute any external action.

 Short route: see [what the manifest records](https://anyech.github.io/jingxiao-cai-blog/approval-is-not-execution-deferred-side-effects.html#manifest), then [what its tests and journal do not prove](https://anyech.github.io/jingxiao-cai-blog/approval-is-not-execution-deferred-side-effects.html#proof-limits). For the everyday rule (what to show an approver, what may continue while waiting), start with [Prepared Is Not Authorized](/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html).


 **Approval is an input to execution. It is not execution, and a record of intent is not approval.**




## A Review-Only Manifest

 Here is the release example. Publishing waits, and so does the URL check that needs its result.



```
protected_plan:
  schema: effect-review-plan.v1
  profile: review_only
  created_at: 2026-08-11T00:00:00Z
  expires_at: 2026-08-12T00:00:00Z
  approval_policy:
    native_action_approval: required
    caller_supplied_consent: forbidden
  actions:  # ordered
    - id: prepare_release_notes
      effect: local_artifact
      depends_on: []
      continuation: continue_preparation
    - id: publish_release
      effect: external_write
      target: example-release-page
      target_hash: digest_of_declared_destination
      payload_hash: digest_of_final_reviewed_bytes
      depends_on: [prepare_release_notes]
      continuation: must_suspend
    - id: verify_public_url
      effect: external_readback
      depends_on: [publish_release]
      continuation: must_suspend

plan_digest: sha256(project_local_canonical_bytes(protected_plan))
runtime_state: review_only
```

 This sketch leaves out the materialization rules, and its hash values are placeholders. `target_hash` stands for the destination the plan names; it is not a read-back of a live page. `payload_hash` covers the bytes under review.

 **Inside the protected plan:** everything that can change the external decision. That means schema and profile, target and payload hashes, effect class, the ordered action graph, dependency and materialization rules (which results must really exist before a step runs), continuation class, expiry, and approval policy. Review comments and observed runtime state stay outside.


### Who may continue, and who decides

 Each action is either `continue_preparation` (isolated, local, reversible, non-authoritative work that needs no result from the pending action) or `must_suspend`. The agent's own label is not enough:



- Trusted validation checks the effect class, dependency graph, materialization rule and allowed continuation. A caller cannot make an external action safe by writing `continue_preparation` on it. For that to hold, the check has to get each action's effect class from a source the agent cannot write, not only from the manifest.

- Unknown or malformed entries default to suspend.

- Dependencies are declared, never inferred from step order. The check follows them all the way through, rejects cycles, and suspends when a required result does not exist.


 Why simulated results stay provisional is covered in [While You Wait](/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html#while-waiting).


### What any future executor would have to check

 A native approval must name the exact plan digest and the selected action IDs. At dispatch time, the guarded owner (the existing component allowed to make the external call) must recompute the digest and recheck approval identity, expiry, dependencies, effect class and current state. It must also hash the exact payload it is about to send and compare it with `payload_hash`, and check the resolved destination against `target_hash`. A mismatch, replay or expired plan fails closed.

 **These are requirements, not a feature claim.** The current adaptation stops before dispatch. Its production-facing command line cannot consent or apply.



| Invariant | Why it matters | Failure response |
| --- | --- | --- |
| The complete protected plan has a digest. | A later reviewer can tell whether the proposed bytes changed. | Invalidate the review and regenerate the packet. |
| Review-only state cannot become consent or commit state. | A polished packet remains evidence, not authority. | Reject the transition mechanically. |
| A step waits while a real result it depends on is missing. | A proposed URL, receipt, or deletion result is not the real result. | Stop dependent work until read-back exists. |
| Expiry is checked against trusted runtime time. | An old packet should not stay executable because the caller supplied a convenient clock. | Expire and rebuild from fresh state. |
| Native approval remains the only approval authority. | The manifest does not create a parallel authorization system; the existing guarded executor still owns dispatch. | Return a blocked execution state. |


## Canonicalize Before You Hash

 A digest identifies a plan only if equivalent plans produce identical bytes. Hashing a pretty-printed file with unstable key order will not do that.



```
canonical_plan = json.dumps(
    protected_plan,
    sort_keys=True,
    separators=(",", ":"),
    ensure_ascii=False,
    allow_nan=False,
).encode("utf-8")

plan_digest = sha256(canonical_plan).hexdigest()
```

 This is a project-local serialization for one versioned, closed, validated Python object model. It is **not** RFC 8785 or a cross-language canonical JSON promise. The schema admits only defined JSON-shaped types, rejects floats and non-finite numbers, and treats the action list as ordered. An external JSON parser must also reject duplicate keys before creating the object. A port needs an agreed canonical form and shared test vectors before its digests are comparable.

 The digest answers one question: *are these still the exact action and policy bytes the reviewer saw?* If target, content, action order, dependency, expiry, effect class, continuation or approval policy changes, the digest changes and the prior review no longer applies. So preparation that changes the eventual external content creates a new plan. It cannot inherit approval from the earlier bytes. Approval state is kept separately, and a valid approval must reference the digest.


## The Journal Is Tamper-Evident Only Inside Its Threat Model

 I bind each retained journal record to the plan digest and the previous record's hash. The record is a versioned closed object, so the hash input does not depend on ambiguous string concatenation:



```
record_without_hash = {
    "schema": "effect-journal-record.v1",
    "seq": sequence_number,
    "prev_hash": previous_record_hash_or_64_zero_genesis,
    "plan_digest": plan_digest,
    "event": transition_event,
}

record_hash = sha256(
    project_local_canonical_bytes(record_without_hash)
).hexdigest()
```

 With a trusted verifier and a retained baseline, this detects corruption, broken links and reordering *when the hashes were not recomputed*. It is not an immutable ledger, authorship proof, origin authentication or non-repudiation.



- Someone who controls all local state can edit and consistently rehash the whole history.

- A valid tail can be cut off unless something outside the journal holds its latest hash.

- The verifier and the retained baseline are themselves trusted.



## Compile for Review With Zero Dispatch

 The review compiler may render the proposed target, sanitized content, dependencies, expiry, digest, rollback limits and the native approval still required. It must not contain a hidden dispatch path, output that carries a capability, or a transition that changes authority. Anything a reviewer relies on, rollback limits included, has to be covered by the digest.

 The private implementation behind this sanitized reproduction passed 26 focused tests. The code here describes the reviewed shape; it is not a published package you can run. The table lists checks I would require. It is not a test log, and the private run does not establish that a live sender enforces them.



| Attempt | Expected test result |
| --- | --- |
| Mutate the protected plan. | The digest changes. |
| Supply consent through caller text or metadata. | Consent and commit remain unreachable. |
| Mutate or reorder retained journal records without recomputing their hashes. | Trusted verification fails. |
| Relabel or continue past an unmet materialized dependency. | Dependency closure fails and the action suspends. |
| Label an external write as `local_artifact` with `continue_preparation`. | Validation rejects the entry or suspends it. |
| Compile a review bundle. | Instrumented external dispatch count remains zero. |
| Reuse a digest-bound approval after plan mutation, action mismatch, replay, or expiry. | A future sender must reject this before dispatch. The review-only tool cannot send anything. |



```
inspected private harness
focused tests: 26
result: OK
```

 The count does not prove completeness or public reproducibility. It describes one private run, not the coverage of each row or any external service.


## Interrupted Apply Must Become Uncertain

 Suppose the publish call goes out and the process dies before a receipt is saved. A guarded executor must durably record `applying` *before* the outbound call, or the crash erases the fact that anything may have happened.



```
# before the outbound call
journal.append_durably("applying")

# on recovery
if applying_recorded and receipt_missing:
    state = "uncertain"
    auto_redispatch = False
```

 This stops an automatic second send. It does not guarantee exactly-once execution. Follow [When You Cannot Tell Whether It Happened](/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html#uncertain-apply) to reconcile before any retry.


## When Not to Use This Pattern

 The manifest adds schema, expiry, dependency, journal and recovery work. Skip it when:



- the operation is local, reversible and already inside an approved scope;

- the workflow can simply stop without wasting meaningful safe work;

- there is only one side effect and nothing useful to continue;

- the native platform already provides a trustworthy queued-approval contract; or

- the team cannot maintain trusted verification and a retained baseline.


 Do not use it to dodge a real synchronous approval either. Some actions are too interdependent, ambiguous or irreversible to work around, and waiting is correct. Visible preparation can also create sunk-cost pressure on a reviewer. Separating authority technically does not excuse rubber-stamping.


## Where the Idea Came From

 Cloudflare OS describes early-access [Gatekeepers](https://github.com/cloudflare/cloudflare-os/blob/1cb5e3d9096589e38f3fcfaf3f2191aa95a4c592/README.md#gatekeepers-a-capability-based-security-layer) that place side-effecting actions behind later human approval and let an agent continue through simulated outcomes. Its pinned [Gatekeeper type definitions](https://github.com/cloudflare/cloudflare-os/blob/1cb5e3d9096589e38f3fcfaf3f2191aa95a4c592/packages/workshop-shared/src/gatekeeper.ts) make the review-and-apply separation inspectable.

 I borrowed the asynchronous review idea, not the runtime. I did not adopt Cloudflare OS, add a second service that can approve or dispatch, or let simulated results stand in for real external state. The existing workflow owner and native action-specific approval gate stay authoritative.


## What This Evidence Does Not Prove

 The implementation checks bounded local invariants. It does not show that operators approve faster, that agents finish more work, or that errors decrease.



- No real operator canary has been run.

- The manifest layer does not independently authenticate transport identity.

- Zero-dispatch coverage reaches the instrumented review compiler and verifier, not every possible program on the host.

- The journal cannot defeat a consistent whole-history rewrite or tail truncation by someone controlling all local state.

- This design does not reproduce every Gatekeeper behavior.


 The claim fails if unverified metadata can unlock apply, a changed plan keeps its digest, a stale or mismatched approval reaches dispatch, an unrehashed record change or reorder passes trusted verification, review compilation dispatches externally, or an action gets past an unmet materialized dependency.

 **Let the agent continue preparing. Do not let the preparation promote itself into authority.**



### Related Posts



- [Prepared Is Not Authorized](/jingxiao-cai-blog/prepared-is-not-authorized-agent-activation-packet.html)

- [A Default Is Not Caller Intent](/jingxiao-cai-blog/default-is-not-caller-intent-agent-setting-provenance.html)

- [Agent Dispatch Should Be Parent-Owned](/jingxiao-cai-blog/parent-owned-agent-dispatch-router-contracts.html)

- [A Final Summary Needs a Delivery Receipt](/jingxiao-cai-blog/final-summary-needs-delivery-receipt-agent-ops.html)






### About the Author

 Jingxiao Cai works on distributed ML runtime systems and backend execution reliability, and writes about self-hosted agents, evidence-driven automation, and operational boundaries that stay explicit under pressure.





### Feedback

 Which deferred actions can your workflow safely prepare around, and which ones force a hard stop? Open an issue in the [blog repository](https://github.com/anyech/jingxiao-cai-blog) or leave a comment below.



 Published on August 11, 2026 • Part of my ongoing AI-agent operations and reliability series

 [← Back to Blog](/jingxiao-cai-blog/)
