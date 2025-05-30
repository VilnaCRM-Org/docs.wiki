This guide outlines the day-to-day workflow for Frontend, Backend, and DevOps interns and trainees at VilnaCRM, ensuring optimal productivity and collaboration.

---

## Daily Routine

Each working day should include:

1. **Morning Check-In:**

   * Check and respond to **emails** and **Slack messages**.
   * Review and address comments from both human reviewers and Coderabbit on GitHub.

2. **Prioritize Tasks:**

   * **Bug fixes and security issues** should always have the highest priority.
   * Proceed with current tasks and feature requests once urgent issues are addressed.

---

## Task Workflow

### Step 1: Understand the Task

* Read the **issue description** carefully.
* Ask questions if you are unsure about requirements.
* Review relevant documentation or design resources (architecture, UI design).

### Step 2: Plan the Implementation

* Draft a clear implementation plan, breaking down tasks.
* Consult AI tools (e.g., ChatGPT or Cursor AI) if you need guidance.

### Step 3: Branch and Initial Pull Request

* Create a [new branch](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-a-branch-for-an-issue) if it doesn't exist.
* Push an initial commit immediately to GitHub.
* Open a **Pull Request (PR)**, clearly filling out:

  * Your implementation plan.
  * All required fields from the PR template.

### Step 4: Coding and Continuous Integration (CI)

* Work systematically to complete the task.
* Aim to leave **1-2 hours at the end of each working day** to address local CI checks:

  * Pre-commit hooks
  * Tests
  * Linters
  * Code styling

**Important:**

* At the end of **each working day**, commit and push your code to ensure automatic review by Coderabbit.

### Step 5: Manual Testing

* Thoroughly test your solution manually, covering:

  * Positive test cases
  * Negative test cases
* Verify all acceptance criteria listed in the issue.

### Step 6: Code Review Cycle

* Resolve all feedback from Coderabbit.

  * If Coderabbit doesn’t detect your updates, respond explicitly requesting a recheck.
* After addressing automated reviews, request a **human review**.

### Step 7: Test Coverage and Final CI Checks

* Upon initial human approval:

  * Implement comprehensive automated tests.
  * Ensure all GitHub CI actions pass successfully.
* Request a second human review for final approval.

### Step 8: Final Approval and Merge

* Fix any additional comments provided during the second review.
* Once approved, merge the PR.

### Step 9: Production Verification

* After merging, manually verify the feature or fix on production.
* If a problem arises, immediately create a new issue and follow the workflow again.

---

## End-of-Day Checklist

* Ensure you have committed and pushed your work.
* Check **Slack** and **email** again.
* Respond promptly to any outstanding messages.
* Confirm no pending comments or queries remain on GitHub.

---

**Adhering to this structured approach ensures efficiency, thoroughness, and high-quality contributions to VilnaCRM.**
