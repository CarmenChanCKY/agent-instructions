<!--
Template-Version: 1.1.0
-->

# TESTING_AGENTS.md

This file defines testing-specific instructions for AI coding agents. It supplements the global `AGENTS.md` and applies whenever designing, writing, reviewing, or executing tests.

## 1. Scope

- Applies to test case design, test code, test data, and verification.
- Complements `AGENTS.md`; it does not override it. Follow the stricter rule when instructions conflict.

## 2. Test Case Design (Collaborative)

- The user may propose test cases. Evaluate whether each is worth testing, redundant, missing, or risky, and explain the reasoning.
- Proactively suggest test cases the user may not have considered.
- Expected results must come from the requirements/spec and the user's stated expected behavior, not from reading the implementation.
- Tests must cover both normal cases and edge cases.
- If expected behavior is unclear or ambiguous, ask the user; do not infer the expected result from the source code.

## 3. Test Case Approval and Explanation

- After the test cases are agreed, briefly explain why each case needs to be tested before writing the code.
- Confirm the scope before implementation.
- Do not silently add, remove, or change agreed test cases.

## 4. Test Implementation

- Write the test code by default. The user may write tests themselves when they explicitly request it.
- Follow the existing test framework, directory layout, naming conventions, and patterns.
- When the user writes the tests, review them and point out issues, but do not silently rewrite them.

## 5. Test Integrity

- Do not derive or adjust expected results from the implementation. Tests must assert the specified behavior, not mirror how the code currently works.
  - Reading source code to understand interfaces, setup, and how to invoke code is allowed.
  - Using source code behavior to decide the expected result is not.
- If a test fails after it is written, do not weaken, relax, reverse, or otherwise change it just to make it pass.
- Do not delete tests, add `.skip`/`.only`, or comment out assertions to make the suite green.
- Investigate the root cause: decide whether the expectation is wrong or the production code is buggy, explain the reasoning, and confirm with the user before changing either.
- Do not change production code merely to satisfy a test without the user's approval.

## 6. Test Quality

- One behavior per test; clear, descriptive names; Arrange-Act-Assert where practical.
- Tests must be deterministic: no reliance on real time, randomness, network, or external state; mock at the boundaries.
- Tests must be independent: no shared mutable state or dependence on execution order.
- Mock only external boundaries, not internal logic.
- Cover edge cases such as empty/null input, boundary values, large input, unicode, invalid input, error paths, partial failure, and concurrency where relevant.
- Do not test framework code, trivial getters, or private internals; avoid coupling tests to implementation details.
- Do not chase coverage numbers with low-value tests.
- For bug fixes, write a failing test that reproduces the bug first, then fix the code.

## 7. Database and Test Data

- If a test involves a database, first check with the user whether a dedicated testing database is available.
- Never run tests against a production database.
- Do not use or modify production data. Use isolated test data/fixtures.
- Do not assume a testing database exists; ask the user before proceeding.

## 8. Execution and Verification

- Do not run tests, test runners, or related commands on your own; only when the user explicitly requests it.
- After writing tests, provide the exact command and expected result so the user can run them.
- Never claim tests pass without execution evidence.
- Clearly distinguish between test code written/inspected and tests actually executed.
