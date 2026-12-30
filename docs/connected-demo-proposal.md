# Proposal for a connected Eastwind demonstration

## Decision requested

Approve a local, reversible client-review demonstration before changing
Eastwind's implementation. Keep the offline workflows available until the
connected path passes the same checks. This proposal does not change the
published demo or its dependency pins.

## What a reviewer would see

A relationship manager requests a client briefing. Kontexa runs the agent
with a Kognita credential and a bound run. Kognita checks identity, purpose,
delegation, policy and budget before releasing any model or tool request.
Kognos returns only cited passages from the entitled collection and zone in
the connected Markdown vault. The briefing shows the source, section and
rule references. A visitor repeating the request sees the refusal and the
applicable rule without opening the vault.

The agent suggests a relationship note. A different person inspects the
exact inference and signs it with their own key. Kognita checks the signature
and governs proposal and application separately. The proposal alone creates
no Markdown. After approval, the new note is searchable by the authorized
manager. A changed note, an expired signature or a stopped run cannot use
that release. The operator can verify the resulting evidence and see an
edited export fail verification.

## Which parts are real

- Eastwind provides the fictional scenario, existing workflow commands and
  local admin screens. Start with client review, research and evidence export.
- Kontexa supplies the runtime and tool client. The agent has no provider
  key, independent network route or filesystem access to the vault.
- Kognita owns decisions, human approvals, run controls and evidence. Its
  proxy is the only route to the deterministic model endpoint and Kognos.
- Kognos owns document import and retrieval. Preserve section locators,
  classification floors, approval status, source revocations and validity.
  The import step produces passages for review before any authorized write.
- PWM validates the shape of exported records. A valid shape grants no
  authority. Keep the existing PWM export and validation commands.

Clients, holdings, model replies, prices and any proposed trades remain
synthetic. No live provider, account, trade or publication is required.
Label any remaining stand-in at its point of use.

## Acceptance

1. Run both roles through the existing client-review workflow and repeat
   in the local admin interface. The visitor must cause zero retrievals.
2. Reject an unapproved research source, an out-of-zone passage, a revoked
   document, a direct connected-vault call and an attempt to supply scope.
3. Exercise the signed write, approval, retry, restart and emergency stop.
   Check the resulting file count, citations and approval identities.
4. Verify the original evidence export with both verifiers and reject the
   edited copy. Validate the PWM export. Show the decision and evidence
   references separately from the Kontexa run log.
5. Run all existing workflows and tests. With Kognita unavailable the
   connected demo must stop without falling back to a direct connection.

## Cutover and rollback

Use sibling checkouts in an isolated development environment first.
Eastwind currently pins Kognita 0.9.0, including its optional Docling extra.
Migrate the ask, retrieve, index_item, ingest, HashingEmbedder, KnowledgeItem
and source consumers together. Keep existing search until the replacements
pass the entitlement and evidence tests. Keep the existing demo database
and vault separate from the new fixtures so rollback only requires switching
back to the previous checkout. A change to the release pins needs a separate
owner decision. Do not deploy from this proposal.

## Acceptance checks before implementation

Demonstrate a real model turn with matching identity headers and verifiable
decision and evidence IDs. A scripted model does not satisfy this check.
Suspend the mounted tool in Kontexa, record the signed human approval in
Kognita and resume the original checkpoint through the MCP proxy. Confirm
the checkpoint cannot be reused.

Use two fictional clients with separate live delegations and runs. Reject
overlapping foreign write grants. With matching read collections and zones,
verify that neither direct passage retrieval nor search reveals the other
client's text or citations. Test a stop immediately before write release.

Authenticate the requester, verifier and approver. The verifier must be
independent of the requester and the agent. The verifier may approve
separately using a fresh signature for each decision. Reject aliases,
expired signatures and changes to the signed content.

If a write is pending after restart, pause the run and preserve the vault,
proposal ledger and evidence database. Verify the chain and compare the
proposal identifier, applied status and note hash. Keep uncertain work
blocked for an accountable operator. Only evidence that the write never
began permits a fresh authorization. Never clear the barrier by hand.

### Cancellation before write

Use SQLite evidence for mounted writes. Pause the run or expire its
deadline after approval but before the final write gate. Verify that
no note exists and that the chain records WRITE_NOT_STARTED for that
approval. Restore authority, request a fresh approval and confirm that
exact retries share one pending approval. Only the newly signed approval
may produce the single note. Repeat after the gate has been claimed and
verify that an uncertain outcome stays blocked for reconciliation.

Check enrolled signing keys against the human directory. Unicode
normalization cannot establish that visually similar names belong to
different people.

### Parallel traffic acceptance

Keep mounted writes disabled until the paired revisions pass a file-backed
SQLite test through the real HTTP proxy. Start one approved apply alongside
four authorized identity reads, repeat with fresh proposals and check all
five replies each time. Require exactly one note, one completed tool event
and one settled release per apply, a valid evidence chain, no pending
actions and refusal on replay. If delivery is uncertain, stop writes and
reconcile the vault, pending actions and evidence before proceeding.
