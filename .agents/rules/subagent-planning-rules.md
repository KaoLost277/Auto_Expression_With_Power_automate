# Sub-agent Planning & Task Delegation Rules

Guidelines for task decomposition, sub-agent delegation, orchestration limits, and verification to maintain high efficiency and prevent context overload.

---

## 1. Core Principles of Delegation

- **Atomic Responsibility**: Each sub-agent must have a single, unambiguous objective.
- **Context Isolation**: Avoid passing massive, unbounded context. Only provide the minimal files, definitions, and requirements necessary for the specific sub-task.
- **Main Agent as Orchestrator**: The Main Agent remains responsible for the overarching architecture, quality control, git state, and final user communication.

---

## 2. Task Sizing & Granularity Limits

- **Scope Cap (1-2 Files)**: A single sub-agent should modify or focus on no more than 1–2 related files per run.
- **Single Functional Unit**: Break work down into atomic increments:
  - Good: "Implement multi-select checkbox UI in tree node rendering" or "Add array-path resolution helper function with unit tests".
  - Bad: "Implement the entire multi-copy feature from UI down to state management and export".
- **Execution Time & Turn Bound**: Tasks should be sized to comfortably conclude within a short turn cycle (avoiding 10+ turn open-ended exploration by sub-agents).

---

## 3. Concurrency & Orchestration

- **Concurrency Limit**: Run maximum **2–3 sub-agents in parallel** only when sub-tasks are strictly orthogonal (e.g. independent component styling vs independent utility function).
- **Sequential by Default for Dependent Work**: If Task B depends on the output of Task A, execute sequentially.
- **Mandatory Review Checkpoint**: The Main Agent MUST inspect the sub-agent output, diff, or test results before dispatching subsequent sub-agents.
- **Fail Fast**: If a sub-agent fails or produces invalid edits, the Main Agent halts dependent delegations, diagnoses the root cause, and either re-prompts with tighter constraints or addresses the issue directly.

---

## 4. Sub-agent Prompt Standard (The 4 Pillars)

Every sub-agent invocation prompt MUST strictly contain these 4 sections:

```markdown
### 1. Objective
[Single concise sentence describing the exact goal]

### 2. Target Scope & Allowed Files
- Files allowed to read/modify: `path/to/file`
- Prohibited paths: [e.g., Do not modify `other/file`]

### 3. Invariants & Constraints
- Specific design rules (e.g. No emojis, flat buttons, preserve existing DOM IDs)
- Error handling & edge case expectations

### 4. Success Criteria & Output Format
- Clear checklist of what constitutes a complete task
- Exact summary format expected in final response
```

---

## 5. Main Agent Verification & Quality Checklist

After each sub-agent completes:
1. **Diff Inspection**: Verify only the designated lines/files were touched without accidental deletions or formatting regressions.
2. **Constraint Verification**: Confirm adherence to project rules (e.g., [project-rules.md](file:///f:/Auto_Expression_With_Power_automate/.agents/rules/project-rules.md)).
3. **Syntax & Runtime Validation**: Ensure code compiles, runs, or passes linting without errors.
4. **Integration Sanity Check**: Confirm that changes integrate cleanly into the overall feature plan before proceeding.
