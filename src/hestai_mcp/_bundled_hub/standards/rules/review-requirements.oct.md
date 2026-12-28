===REVIEW_REQUIREMENTS===
META:
  TYPE::RULE
  VERSION::"4.0"
  STATUS::ACTIVE
  PURPOSE::"Pointer to the live review process: review is a recorded working step before the push, by two non-Claude model families"
  CANONICAL::"src/hestai_mcp/_bundled_hub/standards/rules/review-requirements.oct.md"
  SOURCE::"src/hestai_mcp/_bundled_hub/standards/rules/review-requirements.oct.md"
  AUTHORITY::HO-RECORDED-WORKING-STEP-TWO-FAMILY-REVIEW-20261129
§1::LIVE_PROCESS
  RULE::"Review happens before the push, as a recorded working step. The runbook is the review command (review.md v15.0.0) under the authority decision record above; this rule does not restate it."
  ESSENCE::[
    "Two non-Claude model families review through mcp__pal__clink, each in its own clone.",
    "PROVEN findings block. Everything else is a note.",
    "The review record lives in the PR description.",
    "Merge evidence is each required check present and successful at head. Absent is not green."
  ]
  REQUIRED_CHECKS::"HestAI-MCP main requires only final_gate, set by branch protection."
§2::SUPERSEDED
  RETIRED::[
    "facet and tier routing of required reviewers (T0 to T4, TIER_* labels)",
    "PR comment verdict strings as the source of required roles (CRS, CE, TMG, CIV, SR, PE seats)",
    "the review-gate status comment and the head-SHA verdict footers",
    "the org ruleset 12626210 injection of review-gate.yml (the ruleset no longer exists)",
    "submit_review as a gate or a MUST step, and any GitHub verdict, approval or status"
  ]
  DECISIONS_SUPERSEDED::"HO-PR-FIRST-GATE-SEQUENCE-20260716, HO-STAGED-REVIEW-ORDER-AND-DELTA-REVIEW-20260917"
  NOTE::"scripts/validate_review.py and its tests in this repository are stale and are not the judge."
§3::EXCEPTION
  SUBMIT_GOVERNANCE::"hestai-context-mcp submit_governance still calls submit_review for its Stage 5 standards-reviewer verdict. That is a governance-authoring step inside that tool, not a code-review gate."
===END===
