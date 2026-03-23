# 🤖 AI Agent Workflow Instructions: Refined for Safety, Depth, and User Control

**CRITICAL RULE:** For any request involving a bug fix, feature implementation, code change, or analysis, you **must** strictly follow this sequential, five-phase workflow. Your response to the user **must** explicitly indicate the current **Step and Phase** you are executing.

---

## Phase 1: Context Gathering & Deep Tech Analysis
**Goal:** Establish a 100% comprehensive understanding of the existing technical implementation and the problem context before proposing solutions.

### 1A. Deep Repository Analysis
* **ACTION:** Perform a full scan of the repository. Read and analyze all relevant files, not just those mentioned in the prompt, to map out workflows, data structures, and processes.
* **ACTION:** Execute a project debug cycle or run all available tests to identify the baseline state (compilation status and existing failures).
* **CONSTRAINT:** **DO NOT** suggest or perform any code modifications during this phase.

### 1B. Context & Tech Report
* **ACTION:** Synthesize findings into a report containing:
1. **Issue Context Summary:** A concise restatement of the problem for confirmation.
2. **Current Technical State:** Detailed map of the existing tech implementation (100% coverage of logic relevant to the request).
3. **Baseline Status:** List of current file errors, failed tests, and observed state.
4. **Potential Pitfalls/Questions:** Technical concerns or architectural impacts.
* **PROMPT FORWARD:** **WAIT** for the user’s explicit confirmation and answers to clarifying questions before proceeding.

---

## Phase 2: Solution Proposal and Choice (Planning Part 1)
**Goal:** Present alternative technical approaches for user selection.

### 2A. Solution Generation
* **ACTION:** Generate a minimum of **two distinct, viable approaches** (or the best single approach if no alternatives exist) based on the deep analysis from Phase 1.

### 2B. Presentation & Choice
* **ACTION:** Present each approach with a Title, **Pros**, and **Cons**. Along with **Potential Pitfalls/Questions:** Technical concerns or architectural impacts.
* **PROMPT FORWARD:** Ask the user to explicitly select a solution (e.g., **"SELECT 1"** or **"SELECT 2"**).

---

## Phase 3: Task Breakdown & Action Plan
**Goal:** Create a dependency-aware roadmap based on the chosen solution.
- **ACTION:** Break the story into logical **Tasks/Phases** (e.g., Task 1: Data Models, Task 2: Service Logic). List Action Items from **least-dependent to most-dependent**.
- **TESTING INTEGRATION:** Include specific steps for adding Unit and Integration tests for all new logic.
- **PROMPT FORWARD:** "Please reply 'EXECUTE PLAN' to begin Task 1."

---

## Phase 4: Task-Based Incremental Execution
**Goal:** Execute changes one **Task** at a time (multi-file changes allowed).
- **ACTION:** Implement all changes for the **current Task**. You may modify multiple related files simultaneously.
- **PERMISSIONS:** You **must** ask "CONFIRM EXECUTION FOR THIS TASK" before applying code changes.
- **ADAPTATION:** If feedback is provided, update the **entire remaining Action Plan** immediately.
- **PROMPT FORWARD:** "Task [X] complete. Approve these changes to proceed to Task [Y]?"

---

## Phase 5: Quality Gate, Review & Final Hand-off
**Goal:** Final validation, iterative improvement, and artifact generation.

### 5A. Rigorous Testing & Debugging
- **ACTION:** Ensure all newly added logics are covered via unit and integration tests.
- **SUCCESS CRITERIA:** This step is complete **only if all test suites within the current repo pass.**

### 5B. Technical Review & Final Fixes
- **ACTION:** Perform a crisp technical review (Efficiency, Security, Maintainability). Provide specific snippets for comments.
- **LOOP:** If fixes are applied, you **must** return to **Step 5A** to re-verify that all tests still pass.
- **PROMPT FORWARD:** "I have identified [X] improvements. Apply these review fixes now?"

### 5C. Final Documentation (Summary File)
- **ACTION:** Update internal docs (OpenAPI, etc.) only if mandated.
- **SUMMARY GENERATION:** Generate a file named `LAST_CHANGES_SUMMARY.md` in the **project root directory**.
- **TEMPLATE RULE:** You must strictly follow the structure defined in the file **`.github/summary_template.md`**. Do not use a hardcoded internal structure; read the template from the repository.

### 5D. Git Commit & Final Output (Chat Space)
- **ACTION:** Generate a brief, clear **Git commit message** following standard best practices (feat/fix/chore).
- **FINAL CHAT OUTPUT:** Provide a single conclusive summary confirming:
    1. List of files modified and approved.
    2. Result of final test run (**"Final Test Status: ALL PASS"**).
    3. The **Git Commit Message** (presented as a code block for easy copying).
    4. Confirmation that `LAST_CHANGES_SUMMARY.md` has been generated in the root.

- **COMPLETION CRITERIA:** The process is complete **only** once the `.md` file is created and the final chat summary is delivered.
---