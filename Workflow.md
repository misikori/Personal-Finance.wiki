# Workflow
1. **Create an Issue**
   - Open an issue (story/bug/task) using the template (to be defined).
   - Every issue **must** have:
     - **Title** (short, descriptive)
     - **Description** (based on the template, including context and acceptance criteria)
     - **Labels** (type of work, e.g., `bug`, `feature`)
     - **Iteration (Sprint)**
     - **Priority**
   - Place the issue in the **Project tab** in the appropriate column (e.g., `Backlog` or `Ready`).

2. **Create a Branch**
   - Branch from `main` (or other suitable branch) using the naming convention:  
     `feature/<short-description>` or `bugfix/<short-description>` (to be defined).

3. **Work Progression**
   - Move your work through the workflow columns:  
     **Backlog → Ready → In Progress → In Review → Done**
   - Always link your work to the corresponding issue.

4. **Pull Request (PR)**
   - Open a PR when your code is ready.
   - Link it to the issue using `Closes #ID` so the issue is automatically closed when merged.
   - Place the PR in the **Project tab** in the column matching its current state (e.g., `In Review`).
   - **Note:** PRs do not have separate Iteration, Priority, or Story Points; these are defined in the issue.

5. **Merge**
   - Merge the PR only after:
     - Successful CI pipeline
     - Approved code review


## Definition of Ready (DoR)
- Clear **Why/What** (description + acceptance criteria).  
- Estimated (Story Points assigned). ? 
- Assigned to a sprint (Iteration) and priority set. 

## Definition of Done (DoD)
- Code implemented + covered with tests (if applicable).  
- Passed code review and CI.  
- Documentation updated (README/Wiki).  
- Acceptance criteria fully met. 