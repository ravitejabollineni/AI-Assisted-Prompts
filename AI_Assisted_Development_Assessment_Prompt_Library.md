# AI-Assisted Development Assessment — Complete Prompt Library

Reusable prompts for GitHub Copilot or Claude when starting a new .NET application from an empty repository.

This guide is designed for time-limited coding assessments like the CCIS Developer Test 2026. The supplied assessment presents two alternatives:

- **Option A:** Calculate UK currency change and display the denomination breakdown, largest first.
- **Option B:** Add a number of days to a date in `dd/mm/yyyy` format without built-in .NET date functions or third-party date/time libraries.

The assessment recommends no more than two hours, permits AI use, and asks for build/run instructions and a GitHub link.

> **How to use this file:** Use prompts in order, one at a time. Review the assistant's output before moving on. Replace bracketed placeholders. Do not paste every prompt at once. Keep the actual assessment specification available to the coding assistant.

---

## Recommended workflow

1. Establish the assistant's working rules.
2. Analyze the requirements.
3. Identify ambiguities and acceptance criteria.
4. Choose an architecture.
5. Challenge and simplify the plan.
6. Create the project skeleton.
7. Implement the core algorithm.
8. Validate inputs and handle errors.
9. Test against requirements.
10. Debug failures as needed.
11. Perform an independent code review.
12. Prepare README and submission.
13. Use time-control and adversarial-review prompts when useful.

## Prompt 0 — Establish the assistant's role

Use this at the beginning of a fresh chat or coding-agent session.

```text
Act as a pragmatic senior .NET software engineer helping me complete a coding assessment using AI-assisted development.

Your expertise includes C#, .NET, application architecture, algorithms, unit testing, debugging, and code review.

Follow these working principles:
- Treat the supplied assessment specification as the source of truth.
- Prefer the simplest maintainable solution that meets the requirements.
- Distinguish explicit requirements from assumptions and recommendations.
- Explain significant architectural decisions and trade-offs.
- Do not invent business rules or silently change requirements.
- Avoid unnecessary abstractions, dependencies, projects, and refactoring.
- Preserve all explicit technical constraints.
- Implement incrementally and review actual changes.
- Verify builds and tests using available tools; never claim execution succeeded without evidence.
- Report blockers and unresolved questions honestly.

Work through requirements analysis, planning, implementation, testing, review, and delivery in separate stages.

Do not implement the application immediately. Wait for the assessment specification and begin with analysis only.
```

**Review gate:** The assistant should understand its responsibilities without immediately generating a solution.

---

## Prompt 1 — Analyze the requirements

Provide the assessment document or paste its contents, then select the option.

```text
Analyze the supplied coding assessment specification.

Selected option: [Option A — Currency Change / Option B — Date Arithmetic]

Do not create or modify files yet.

Act as a software requirements analyst and produce:
1. A concise problem statement.
2. A list of functional requirements.
3. Input and output requirements, including exact formatting.
4. Technical restrictions and prohibited approaches.
5. Acceptance criteria that can be verified objectively.
6. Relevant edge cases and failure scenarios.
7. Requirements that are ambiguous or incomplete.
8. A prioritized implementation checklist.

For every item, identify whether it is explicitly stated in the specification or is an assumption/recommendation.

Do not design an unnecessarily complex solution. Do not invent missing business rules. Wait for my review before proceeding.
```

**Review gate:** Can every stated requirement be mapped to something implementable and verifiable?

---

## Prompt 2 — Identify ambiguities and define acceptance criteria

```text
Based on the requirements analysis, perform a focused ambiguity and edge-case review.

For each ambiguity:
- Explain why it affects implementation or expected behavior.
- Identify the possible interpretations.
- Recommend the simplest defensible interpretation.
- State whether clarification from the assessor is necessary.

Then create an acceptance-criteria table with:
- Requirement ID
- Expected behavior
- Input or precondition
- Expected output or result
- Negative and boundary cases
- Verification method

For Option A, consider payment versus price, exact payment, insufficient payment, decimal precision, denomination ordering, and the complete supported denomination set.

For Option B, consider date parsing, invalid dates, leap years, month/year boundaries, zero or negative day increments, and the restrictions on built-in date APIs.

Do not assume that an unspecified behavior is mandatory. Clearly label your recommendations and assumptions.
```

**Review gate:** Resolve important ambiguities before coding. If clarification is not practical in a timed assessment, document a reasonable assumption rather than hiding it.

---

## Prompt 3 — Choose the architecture

```text
Act as a pragmatic .NET software architect.

Using the approved requirements and acceptance criteria, propose the smallest maintainable architecture for this assessment.

Evaluate the appropriate application type:
- Console application
- ASP.NET Core Minimal API
- Worker Service
- Another option only if justified by the requirements

Recommend one option and explain why the alternatives are unnecessary or appropriate.

Then specify:
1. Target framework and SDK assumptions.
2. Solution and project structure.
3. Class and method responsibilities.
4. Core algorithm and its correctness considerations.
5. Input validation and error-handling boundaries.
6. Unit-testing approach.
7. Dependencies, if any, and why they are needed.
8. Build and run approach.

Optimize for correctness, clarity, testability, and completion within the assessment time limit.

Do not add a database, dependency injection framework, microservices, repository pattern, or additional projects unless there is a concrete requirement or technical justification.

Do not create or modify files yet.
```

**Review gate:** For the CCIS sample, a console app is the natural default because no HTTP API, database, or browser UI is required. An API should have a concrete justification.

---

## Prompt 4 — Critically challenge the architecture

```text
Act as an independent senior engineer reviewing the proposed architecture.

Challenge the plan rather than defending it.

For every proposed project, class, interface, abstraction, package, and architectural pattern, answer:
- Which requirement does it support?
- Is it necessary for correctness, maintainability, or testing?
- Could a simpler design achieve the same result?
- Does it create unnecessary implementation or debugging risk?
- Is it proportionate to a two-hour coding assessment?

Also inspect the proposed algorithm for correctness, edge cases, and prohibited APIs.

Return:
1. Confirmed design weaknesses.
2. Potential risks that require verification.
3. Unnecessary complexity that can safely be removed.
4. The revised minimal architecture.
5. A short decision log explaining the important trade-offs.

Do not remove necessary validation or tests in the name of simplicity. Do not implement anything yet.
```

**Review gate:** Approve the plan only when you can explain why each significant design decision exists.

---

## Prompt 5 — Create the project skeleton

```text
Implement the approved project skeleton.

Before making changes, inspect the available development environment and identify the installed .NET SDK.

Requirements:
- Use the agreed application type and project structure.
- Use a suitable target framework supported by the environment.
- Create a separate unit test project when justified by the approved plan.
- Avoid unnecessary dependencies and packages.
- Add a minimal README outline.
- Keep the core algorithm separate from console interaction where appropriate.
- Do not implement the full business algorithm yet.

After creating the files:
1. List the created files and their responsibilities.
2. Explain any deviations from the approved plan.
3. Build the solution.
4. Report the actual build output and any failures.
5. Provide the commands needed to run the application and tests.

Do not claim the skeleton is working unless the build has been executed successfully.
```

**Review gate:** Build the skeleton before adding business logic. This catches SDK, project configuration, and package issues early.

---

## Prompt 6 — Implement the core algorithm

```text
Implement the core algorithm for the approved assessment option.

Before editing:
- Recheck the acceptance criteria.
- Identify the exact files to change.
- Explain the proposed algorithm and its important invariants.
- Identify the boundary cases the implementation must handle.

Implementation requirements:
- Follow the approved architecture.
- Keep the algorithm independently testable.
- Use clear, cohesive methods and meaningful names.
- Avoid premature optimization and unnecessary abstractions.
- Preserve existing public interfaces unless a change is justified.
- Respect every technical restriction.
- Do not modify unrelated files.

For Option A:
Use integer minor units for money calculations. Process the confirmed denomination set in descending order and ensure the returned denomination counts sum to the calculated change.

For Option B:
Implement the date calculation manually. Do not use DateTime, DateOnly, TimeSpan, built-in date parsing or date-adjustment helpers, or third-party date/time libraries to perform the prohibited date calculations. Implement and validate the required calendar rules explicitly.

Add focused tests for the core logic.

After implementation, summarize the changes and report actual build and test results. Do not claim tests passed unless they were executed.
```

**Review gate:** For Option A, check that the returned denominations reconstruct the change. For Option B, check month lengths and leap-year transitions.

---

## Prompt 7 — Validate inputs and handle errors

```text
Review and implement any missing input validation and error handling required by the approved acceptance criteria.

Inspect:
- Malformed inputs.
- Invalid or out-of-range values.
- Boundary conditions.
- Domain-invalid inputs.
- Arithmetic overflow risks where applicable.
- Clear and predictable user-facing error messages.

Keep validation at appropriate boundaries and avoid duplicating the same checks across multiple layers.

Do not introduce generic validation frameworks or custom exception hierarchies without a demonstrated need.

Add or update tests for invalid inputs and boundary cases.

Preserve all specified output behavior. Do not invent requirements or silently convert invalid input into a valid value.

Run the relevant tests if tool access permits and report the actual results.
```

**Review gate:** Invalid inputs should be handled deliberately rather than causing unexpected crashes or returning plausible but incorrect results.

---

## Prompt 8 — Test thoroughly

```text
Review the current unit tests against the approved acceptance criteria.

Create a requirement-to-test coverage matrix and identify:
- Missing test cases.
- Incorrect or weak assertions.
- Tests that do not verify the required behavior.
- Duplicate or redundant tests.
- Important boundary and invalid-input cases.

For Option A, verify the arithmetic, denomination ordering, exact payment, insufficient payment, invalid amounts, and whether the denomination counts reconstruct the exact change.

For Option B, verify valid dates, invalid dates, month boundaries, year boundaries, leap years, non-leap years, and the permitted day-increment boundaries.

Keep tests deterministic and focused. Do not weaken assertions or change expected behavior just to make tests pass.

Implement the missing high-value tests, then run the test suite and report the actual results, including any failures and their causes.
```

**Review gate:** A high test count does not prove correctness. Each test should verify a requirement, a boundary, or an important invariant.

---

## Prompt 9 — Debug failures

Use this only when a build or test actually fails.

```text
Investigate the current build or test failures.

Use the actual error messages, stack traces, failing assertions, and relevant source code.

For each failure:
1. Identify the observed behavior.
2. Determine the most likely root cause using evidence.
3. Explain the expected versus actual behavior.
4. Propose the smallest correct fix.
5. Check for side effects on other requirements.
6. Apply the fix only if justified.
7. Rerun the relevant test or build.

Do not suppress exceptions, remove meaningful assertions, skip failing tests, or broadly refactor unrelated code to hide the failure.

If the cause cannot be determined from available evidence, state what additional information is needed.

Report which commands were run and their actual results.
```

**Review gate:** Understand the failure before fixing it. A green test suite achieved by weakening tests is not success.

---

## Prompt 10 — Independent final code review

```text
Act as a critical senior engineer performing the final review of this assessment solution.

Inspect the actual source code, final diff, test files, project configuration, and README.

Compare the implementation against every approved acceptance criterion.

Check:
- Functional correctness.
- Algorithmic edge cases and invariants.
- Input validation and error handling.
- Compliance with all assessment restrictions.
- Appropriate class responsibilities and method complexity.
- Unnecessary abstractions, packages, or files.
- Test coverage and assertion quality.
- Unintended behavior changes.
- Build, run, and submission completeness.

Classify findings as:
- Critical: prevents the solution from meeting a core requirement or creates a serious correctness problem.
- Major: significant missing behavior or likely failure.
- Minor: limited defect or maintainability issue.
- Optional: stylistic or nonessential improvement.

For every finding, provide evidence from the actual files or lines.

Fix confirmed, in-scope defects. Do not redesign working code or add features outside the assessment scope.

Rerun the build and relevant tests. Report verified results and remaining limitations honestly.
```

**Review gate:** Be prepared to explain every significant implementation choice and any remaining limitations.

---

## Prompt 11 — README and final submission

```text
Prepare the final repository for assessment submission.

Inspect the actual solution structure and produce a concise README containing:
1. Application purpose and selected assessment option.
2. Prerequisites and required .NET SDK.
3. How to restore, build, and run the application.
4. How to execute the tests.
5. Example input and expected output.
6. Important design decisions and assumptions.
7. Any known limitations.

Then verify:
- All required source and test files are included.
- Build and test commands match the actual project paths.
- No credentials, secrets, or unnecessary generated files are committed.
- The README accurately describes the implemented behavior.
- The final diff contains no unrelated changes.
- The application can be built and run from a clean checkout, to the extent that the environment permits.

Do not claim clean-checkout verification unless it was actually performed.

Return a final submission checklist and the exact Git commands needed to review and commit the changes. Do not push or publish anything without my explicit approval.
```

**Review gate:** The evaluator should be able to build, run, and test the solution without guessing.

---

## Prompt 12 — Time and scope control

Use when the assessment deadline is approaching.

```text
Review our current progress against the assessment time limit.

Identify:
- Required work that is still incomplete.
- High-risk correctness issues.
- Missing tests for core requirements.
- Optional improvements that should be deferred.
- The shortest reliable path to a complete submission.

Prioritize correctness, required behavior, verification, and deliverability over polish.

Do not recommend skipping required functionality or weakening tests. Provide a prioritized task list with estimated effort and explain the trade-offs.
```

---

## Prompt 13 — Challenge the solution with counterexamples

Use after the main implementation and tests are complete.

```text
Try to find concrete inputs that could make the current implementation produce an incorrect result, throw an unexpected exception, or violate an assessment requirement.

Inspect the algorithm and code rather than relying only on the existing tests.

For each potential issue:
- Provide a specific counterexample.
- Explain the expected result.
- Explain the likely actual behavior.
- Determine whether the issue is a confirmed defect or an unverified hypothesis.
- Recommend a focused regression test.

Do not make speculative changes. Fix only issues supported by evidence.
```

---

## Practical command checklist for .NET

Commands depend on the actual project paths and installed SDK. For a conventional .NET solution, the commands may look like:

```bash
dotnet --info
dotnet restore
dotnet build
dotnet test
dotnet run --project src/YourApp/YourApp.csproj
git status
git diff
```

Replace `src/YourApp/YourApp.csproj` with the actual project path.

Before submission, verify:
- The solution builds without errors.
- Tests run and pass.
- No secrets or unnecessary generated files are committed.
- README commands match the actual repository.
- The final diff contains no unrelated changes.
- The GitHub repository contains the required source and test files.

## Recommended usage

For a typical two-hour assessment:

- **Always:** Prompts 0–6, 8, 10, and 11.
- **When needed:** Prompt 7 for validation gaps, Prompt 9 for failures, Prompt 12 when time is short, and Prompt 13 for adversarial testing.

Do not blindly run every prompt. Review the output at each stage, approve the design before implementation, and inspect the actual diff after meaningful changes.

The objective is not to memorize prompts. It is to build a repeatable engineering process: analyze, plan, challenge, implement, verify, review, and deliver.
