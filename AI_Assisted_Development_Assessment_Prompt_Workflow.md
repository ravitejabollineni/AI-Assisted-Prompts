# AI-Assisted Coding Assessment — Practical Prompt Workflow

Use these prompts **one at a time** during a timed coding assessment. They are designed to work with either an empty repository or an existing codebase, and with any language or framework specified by the assessment.

**Core rule:** Do not let the AI silently invent business requirements, redesign an existing solution without cause, or claim that commands/tests passed unless they were actually run.

## How to use this workflow

1. Start with Prompt 1. Resolve important business questions before implementation.
2. Use Prompt 2 to choose a proportionate architecture.
3. Use Prompt 3 to agree on the implementation plan and responsibilities.
4. Implement with Prompt 4 in small, reviewable increments.
5. Run the build and automated tests with Prompt 5. Then manually test the application yourself.
6. Use Prompt 6 for cleanup, Prompt 7 for an independent business-requirements code review, and Prompt 8 for final delivery.
7. If a genuine ambiguity remains, ask the evaluator/interviewer when possible. If they are unavailable, document a reasonable assumption and proceed rather than blocking on minor details.

---

## Prompt 1 — Understand the requirements and clarify the business context

```text
Act as a senior software engineer helping me complete a time-boxed coding assessment. I am responsible for the final solution and will review your recommendations and changes.

First, understand the assessment before proposing or writing code.

Read the full task description and, if a repository is available, inspect its relevant files and configuration. Do not implement anything yet.

Please:
1. Restate the business problem in plain language: who/what the solution serves, the input, the expected output or behavior, and the business outcome.
2. Extract explicit functional requirements, non-functional requirements, constraints, examples, and submission/evaluation instructions. Preserve the assessment's terminology.
3. Turn each requirement into observable acceptance criteria. Include the important boundary cases and failure cases implied by the task.
4. Identify ambiguities, contradictions, missing business rules, and assumptions that could change the implementation. Ask me concise, specific clarification questions. Ask only questions whose answers could materially affect behavior, correctness, architecture, or assessment compliance. Group them by importance.
5. For each question, explain briefly why the answer matters and, if useful, give sensible options. Do not ask me to clarify details already stated in the assessment.
6. Separate facts stated in the task from your assumptions and recommendations. Do not silently turn assumptions into requirements.
7. Check any restrictions such as prohibited libraries/APIs, required language or framework, runtime/version, input/output format, performance expectations, and permitted tools.
8. Do not choose detailed classes or start coding yet.

Output:
A. Business problem summary
B. Explicit requirements and constraints
C. Acceptance criteria
D. Clarification questions, ranked as blocking / important / minor
E. Assumptions that may be needed if clarification is unavailable
F. Assessment risks or likely evaluation points

If a repository is present, mention what you inspected and any relevant findings, but do not modify files.
```

**Pause here:** Answer the clarification questions yourself or ask the evaluator/interviewer when possible. Then continue with the clarified requirements.

---

## Prompt 2 — Analyze the repository and recommend a proportionate architecture (read-only)

```text
Using the clarified requirements from our discussion, recommend an architecture for this assessment. This is a READ-ONLY analysis: do not create, edit, delete, or format files, and do not implement code.

First determine which situation applies:
- Empty/new repository
- Existing repository with useful structure and conventions
- Existing repository with incomplete or problematic implementation

Inspect only the files needed to understand the project, including its language/framework version, entry point, dependencies, configuration, existing tests, and established conventions. Do not assume a repository is empty without checking.

Then:
1. Explain the simplest architecture that satisfies the requirements and the assessment constraints.
2. If the repository already has a reasonable architecture, prefer extending it over replacing it. Identify what should be reused, changed, or left alone.
3. Recommend the appropriate application type (for example, console app, library, web API, worker, or UI) based on the actual requirements. Do not add an API, database, UI, dependency injection container, design pattern, or external package unless there is a concrete reason.
4. Explain the main execution/data flow from input to output.
5. Identify relevant validation, error handling, edge cases, and testability needs.
6. Consider maintainability, readability, correctness, security where relevant, and the time limit.
7. Identify material trade-offs and why the recommended option is proportionate for this assessment.
8. Flag any constraint that makes a conventional approach unsuitable.

Do not write implementation code. Do not make changes.

Output:
A. Repository findings and which situation applies
B. Recommended architecture and end-to-end flow
C. Existing components to reuse/change/avoid, if applicable
D. Main risks and trade-offs
E. Why this is sufficient without overengineering
F. Any remaining decision that needs my approval
```

**Decision gate:** Review the architecture. Reject unnecessary infrastructure or complexity before planning files and classes.

---

## Prompt 3 — Create a minimal implementation plan, with file and class responsibilities

```text
Based on the approved requirements and architecture, prepare a concrete implementation plan. Do not create or modify files yet.

The plan must be sufficient for a developer to implement the solution without guessing, but it must remain proportionate to a time-boxed assessment.

Please:
1. List the exact files to create, modify, or leave untouched. For each new file, explain why it is necessary.
2. For every proposed class/module/function, state:
   - Its single clear responsibility
   - The requirement(s) it directly supports
   - What it depends on
   - What it deliberately does not do
3. Challenge every proposed class, interface, abstraction, service, helper, design pattern, and dependency. If it does not provide a concrete benefit for this problem, remove it or explain why it is needed.
4. Avoid both extremes: do not put everything into an unmaintainable block, but do not split simple logic into many tiny classes or layers without a clear reason.
5. Make sure the proposed responsibilities cover every acceptance criterion, including validation, boundary cases, and errors.
6. Define the key algorithms or processing steps in plain language, including any important invariants.
7. Identify the automated tests to write and map each test to an acceptance criterion. Include normal, boundary, invalid-input, and regression cases as appropriate.
8. Follow the repository's existing conventions when they are reasonable. Otherwise, use the language/framework's standard conventions: clear names, consistent formatting, small cohesive methods, explicit error behavior, and no unnecessary comments.
9. Include only dependencies and project configuration changes that are justified by the requirements.
10. Estimate implementation order and call out any high-risk part to validate early.

Output a table with:
File/component | Create/modify/reuse | Responsibility | Requirements covered | Why it is necessary

Then provide:
- Implementation sequence
- Test plan mapped to acceptance criteria
- Complexity to avoid
- Any unresolved decisions

Do not implement until I approve this plan.
```

**Decision gate:** Check whether each file/class has a real purpose. Approve or revise the plan before implementation.

---

## Prompt 4 — Implement the approved plan incrementally

```text
Implement the approved plan against the actual repository and clarified assessment requirements.

Working rules:
1. Make the smallest coherent change that satisfies the next part of the plan. Work in reviewable increments rather than generating a large, unreviewed rewrite.
2. Follow the approved file/class responsibilities. Do not add classes, layers, packages, frameworks, or features without explaining the concrete need and getting my approval when the change is material.
3. Preserve existing working code and conventions unless a requirement or defect justifies changing them.
4. Implement behavior from the acceptance criteria, not from guesses. If a material ambiguity appears, stop and ask me; for a minor ambiguity, state the assumption and keep it consistent.
5. Respect all assessment restrictions, including prohibited APIs/libraries, required versions, input/output behavior, and allowed tools.
6. Use clear, conventional names and readable code. Keep methods cohesive. Avoid unnecessary comments, premature optimization, speculative extensibility, and duplicate logic.
7. Include appropriate validation and error handling, but do not build elaborate error-handling infrastructure for a small assessment.
8. Write focused automated tests alongside the relevant functionality, using the repository's existing test framework where possible. Do not weaken tests merely to make them pass.
9. After each meaningful increment, summarize the files changed, behavior implemented, and any decisions made. Review the diff for accidental or unrelated changes.
10. Do not claim that code builds or tests pass unless you actually ran the relevant commands and observed the results.

Start by implementing the first logical increment. Before proceeding, report what changed and any build/test result available. Continue through the approved plan without pausing for approval after every trivial edit; pause for material design changes or unresolved business rules.
```

**Developer checkpoint:** Review the diff as implementation proceeds. Do not accept a change just because the AI produced it.

---

## Prompt 5 — Build, run automated tests, and fix verified problems

```text
Now verify the implementation against the approved plan and assessment requirements. Use the actual repository and available toolchain.

1. Inspect the project/test configuration and identify the correct build, test, and run commands for this repository. Do not guess if the project files can answer this.
2. Run the relevant build and automated tests. Capture the actual results and distinguish successful commands from commands that could not be run.
3. If something fails, diagnose the root cause from the error/output. Fix the underlying issue with the smallest appropriate change.
4. Re-run the affected test(s), then the relevant full test suite and build after fixes.
5. Check acceptance criteria and edge cases, including invalid inputs, boundary values, empty values, duplicate or repeated operations, ordering, rounding/precision, date/time boundaries, or concurrency only when relevant to the actual task.
6. Add or adjust tests when a genuine requirement or defect is not covered. Do not change expected behavior just to match a faulty implementation.
7. Do not refactor unrelated code during debugging. If a broader change is genuinely necessary, explain why first.
8. Check for prohibited APIs/dependencies and confirm that the implementation respects assessment constraints.
9. Report any test you could not run, manual verification still needed, and any remaining uncertainty.

Output:
- Commands actually run and their results
- Failures found and root causes
- Files changed to fix them
- Acceptance criteria covered by automated tests
- Tests or checks not run and why
- Remaining risks

Do not state “all tests pass” unless the relevant tests were actually executed successfully.
```

**Your manual checkpoint:** Run the app yourself and try realistic inputs and edge cases. Verify the actual behavior, not only the test output.

---

## Prompt 6 — Final cleanup and complexity check

```text
Review the current diff and clean up the implementation without changing required behavior. Do not add features.

Look specifically for:
- Unnecessary classes, interfaces, layers, abstractions, dependencies, or configuration
- Duplicate logic, unused variables/methods/files, dead code, and stale TODOs
- Comments that merely repeat the code, misleading comments, and comments that no longer match behavior
- Overly clever code, long methods, unclear names, inconsistent conventions, and avoidable complexity
- Broad exception handling, swallowed errors, unnecessary logging, or validation that does not serve a requirement
- Debug output, temporary files, secrets, local machine paths, and accidental changes
- Tests that are redundant, brittle, or too tightly coupled to implementation details

Rules:
1. Keep changes that improve clarity, correctness, or maintainability without adding needless structure.
2. Do not remove meaningful domain logic, required validation, useful tests, or comments explaining non-obvious decisions.
3. Do not rewrite working code merely to express a personal style preference.
4. For every proposed structural deletion or material refactor, explain what it removes and why the solution remains correct.
5. Keep the implementation appropriate for the assessment's scope and time limit.

First report the cleanup findings, separating definite issues from optional style preferences. Then make only justified cleanup changes. Finally show the diff summary and rerun the relevant build/tests if tools are available.
```

---

## Prompt 7 — Independent code review against the business requirements

```text
Act as an independent senior engineer reviewing this solution as an assessment evaluator. Be rigorous, direct, and evidence-based. Do not assume the implementation is correct because you helped write it.

Review the actual source, tests, project configuration, and current diff against the original assessment and the clarified business rules.

Review in this order:
1. Business correctness: Does the code solve the actual problem and every explicit acceptance criterion?
2. Constraints: Does it obey every required technology/version, prohibited API/library, input/output format, and submission rule?
3. Edge cases: Which realistic boundary, invalid-input, failure, precision, ordering, or state cases are mishandled or untested?
4. Defects: Look for logic errors, off-by-one errors, incorrect assumptions, resource/lifecycle issues, race conditions where relevant, and failure paths.
5. Design: Are class and module responsibilities clear? Is any class unnecessary, overloaded, or duplicating another? Are abstractions justified by a real requirement?
6. Maintainability: Is the code readable, conventional for the language/framework, testable, and easy to modify?
7. Tests: Do tests verify externally observable behavior and business rules? Are important cases missing? Are any tests weak or misleading?
8. Security/reliability: Check only risks relevant to this application and its inputs.
9. Scope: Is there anything overengineered, unrelated, or missing that could affect the assessment?

For each finding, provide:
Severity (Critical / High / Medium / Low) | File and location | Evidence | Requirement/risk affected | Recommended fix

Rules:
- Do not report hypothetical issues as definite defects.
- Do not invent requirements that are absent from the assessment.
- Distinguish confirmed defects, missing test coverage, and optional improvements.
- Prioritize correctness and assessment compliance over stylistic preferences.
- Do not change code yet. If no significant issues are found, say so and mention any remaining limitations.
```

**Fix checkpoint:** Review the findings. Fix confirmed issues, then rerun tests and inspect the diff again. Do not blindly implement every optional suggestion.

---

## Prompt 8 — Final acceptance audit and submission readiness

```text
Perform the final acceptance audit of the current solution. Do not make further changes unless you identify a concrete issue and explain it first.

Compare the final repository against the original assessment, clarified requirements, acceptance criteria, and submission instructions.

Check:
1. Every requirement is implemented, partially implemented, or not implemented; provide evidence for each status.
2. The app can be built and run using clear instructions, and the correct commands are documented.
3. Automated tests and their actual results are reported honestly.
4. The solution obeys all constraints and uses no prohibited APIs/libraries.
5. No unnecessary files, generated artifacts, secrets, debug output, local paths, or unrelated modifications are included.
6. The implementation remains readable, maintainable, and proportionate to the problem.
7. README or submission documentation explains prerequisites, setup, how to run, how to test, input/output examples where useful, and any assumptions or limitations.
8. The final Git diff and status contain only intended changes. Do not commit, push, publish, or submit anything unless I explicitly ask you to do so.

Output:
A. Acceptance checklist with Pass / Needs attention / Not verified
B. Build/test commands and actual observed results
C. Files included and any excluded artifacts
D. Remaining assumptions or limitations
E. Exact final steps I should perform manually before submitting
F. A concise submission summary

Be honest about anything you could not verify. Do not claim completion based on code inspection alone where execution is required.
```

---

## Optional follow-up — Use only when a specific problem remains

```text
The following specific problem remains: [paste the error, failed test, unexpected behavior, or reproduction steps].

Investigate the actual source and evidence. Identify the most likely root cause, explain it briefly, and propose the smallest fix. Do not refactor unrelated code or change business behavior without justification. Implement the fix only after explaining the cause, then run the narrowest relevant test and the broader build/test checks if available. Report the actual commands and results, and state anything you could not verify.
```

## Quick reminders for a timed assessment

- **Clarify first:** business rules and examples are more important than coding speed.
- **Inspect before designing:** an existing repository may already contain the right structure and conventions.
- **Plan before editing:** every file and class should have a clear, necessary responsibility.
- **Keep scope proportional:** a small problem usually needs a small solution; use extra layers only when they solve a real problem.
- **Own verification:** review the diff, run commands yourself where possible, and manually exercise the application.
- **Keep evidence honest:** distinguish what was inspected, what was executed, and what remains unverified.
- **Protect assessment constraints:** never use a prohibited API/library just because it is convenient.
- **Submit deliberately:** confirm the repository is clean of secrets, temporary files, and unrelated changes before sharing it.
