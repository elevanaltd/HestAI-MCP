===REVIEW_HANDOFF===
META:
  TYPE::PATTERN_DEFINITION
  VERSION::"2.0.0"
  PURPOSE::"Define the handoff of reviewer findings in the recorded pre-push two-family review: findings are structured, triaged by the HO, and recorded in the PR description"
  CANONICAL::".hestai-sys/library/patterns/review-handoff.oct.md"
  SOURCE::"src/hestai_mcp/_bundled_hub/library/patterns/review-handoff.oct.md"
§1::CORE_PRINCIPLE
ESSENTIAL::"Reviewer findings cross a handoff to the HO and the implementation lead; an implicit handoff loses findings, so each finding stays one structured, triaged, recorded item"
ANTI_PATTERN::"implicit_handoff<reviewer_produces_prose⊕HO_summarises_by_memory→merged_findings⊕lost_proof>"
ENFORCEMENT::"The review process is the /review runbook (~/.claude/commands/review.md) under decision record HO-RECORDED-WORKING-STEP-TWO-FAMILY-REVIEW-20261129; this pattern states the handoff rule only and never restates the runbook"
PROCESS::"review is a recorded working step BEFORE the push: two non-Claude model families via mcp__pal__clink in per-reviewer clones, PROVEN findings block, the record lives in the PR description"
RETIRED::"the PR-comment metadata contract, submit_review verdicts, the review-gate workflow and the CRS to CE tier chain are retired and are not taught here"
§2::DECISION_FRAMEWORK
REVIEWER_PRODUCES:
  FINDINGS::"each finding carries file and line, a stable F-number per reviewer, and evidence"
  BODY::"the reviewer body is kept as a file referenced by hash in the checkpoint, never inline"
  NO_VERDICT::"a reviewer returns findings as evidence; it never posts a GitHub verdict, approval or status"
HO_TRIAGES:
  PROVEN::"a finding with a failing test or a reproduced fault blocks; it returns to the implementation lead and the proving test is the RED for the fix"
  NOTE::"any other finding is recorded with a disposition; a database or security note is never dropped without a test or a written reason"
  ONE_LINE_PER_FINDING::"never merge findings or rewrite them into prose"
RECORD:
  CHECKPOINT::".hestai/state/work/<branch-slug>.md, appended by the HO"
  PR_DESCRIPTION::"the checkpoint record is copied into the PR description"
  MERGE_EVIDENCE::"each required check present and successful at head"
§3::USED_BY
AGENTS::[code-review-specialist,critical-engineer]
CONTEXT::recorded_pre_push_review⊕two_family_findings_handoff
§5::ANCHOR_KERNEL
TARGET::structured_reviewer_findings_handoff_in_the_recorded_pre_push_review
NEVER::[
  call_submit_review_as_a_review_gate,
  post_a_GitHub_verdict_approval_or_status,
  merge_findings_into_prose,
  drop_a_PROVEN_finding,
  restate_the_review_runbook_here
]
MUST::[
  follow_the_review_runbook_and_its_decision_record,
  keep_one_structured_finding_per_item,
  triage_every_finding_with_a_recorded_disposition,
  record_the_review_in_the_PR_description
]
GATE::"Is every reviewer finding a structured item with a recorded disposition, and is the review record in the PR description before merge?"
===END===
