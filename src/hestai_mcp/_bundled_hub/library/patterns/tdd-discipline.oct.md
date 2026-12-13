===TDD_DISCIPLINE===
META:
  TYPE::PATTERN
  VERSION::"1.3"
  PURPOSE::"Red-Green-Refactor discipline enforcement for implementation"
  CANONICAL::".hestai-sys/library/patterns/tdd-discipline.oct.md"
  SOURCE::"src/hestai_mcp/_bundled_hub/library/patterns/tdd-discipline.oct.md"
§1::CORE_PROTOCOL
CYCLE:
  RED::"Write test describing behavior -> MUST FAIL -> Verify fails for right reason"
  // REFS::[issue-383, ADR-0353_anchor_compiles_patterns_into_permit]
  RED_TEST_REVIEW:
    WHEN::"every code PR, after the IL commits failing tests only and before GREEN"
    WHY::"A reviewer outside the implementing family reads the RED for right tests, missing tests, and vacuous or wrong assertions before GREEN cements them"
    PROCESS::"the test reviewer's first say per the /review runbook (~/.claude/commands/review.md section 3): a non-Claude reviewer via mcp__pal__clink in a review clone; the runbook is read, not restated here"
    RECORD::"red_sha, red_fails and the test_review outcome are written in the checkpoint .hestai/state/work/<branch-slug>.md"
    OUTCOME::"every finding at RED is a NOTE to the IL; the review never returns a blocking verdict and nothing blocks at RED"
  GREEN::"Write minimal code to pass test -> MUST PASS -> Resist feature creep"
  REFACTOR::"Identify complexity -> Refactor small steps -> Run tests -> Revert if fail"
§2::GIT_WORKFLOW
PATTERN::[
  "test: Add failing test for X (RED)",
  "feat: Implement X (GREEN)",
  "refactor: Simplify X (REFACTOR)"
]
VALIDATION::"Reviewer verifies commit order: implementation preceded by test"
§3::ANTI_PATTERNS
AVOID::[
  TEST_AFTER::"Writing tests after code fits tests to implementation, not requirements",
  SINGLE_COMMIT::"Squashing Red/Green states hides the discipline",
  MOCKING_EVERYTHING::"Tests pass but integration fails - balance unit/integration",
  TESTING_INTERNALS::"Tests break on safe refactoring - test public API only"
]
§5::ANCHOR_KERNEL
TARGET::red_green_refactor_discipline_with_recorded_RED_test_review
NEVER::[
  write_tests_after_code,
  squash_red_and_green_into_single_commit,
  mock_everything,
  test_internals_instead_of_public_API,
  treat_the_RED_test_review_as_a_blocking_verdict,
  skip_recording_red_sha_and_test_review_in_the_checkpoint
]
MUST::[
  verify_RED_fails_for_the_right_reason,
  commit_failing_tests_alone_before_GREEN,
  obtain_the_test_reviewer_first_say_from_a_non_Claude_reviewer_per_the_review_runbook,
  record_red_sha_red_fails_and_test_review_in_the_checkpoint,
  write_minimal_code_to_pass_and_resist_feature_creep,
  refactor_in_small_steps_and_revert_if_tests_fail,
  commit_test_before_implementation
]
GATE::"Did the test fail for the right reason before implementation, was the RED test review recorded, and does commit order show test preceding implementation?"
===END===
