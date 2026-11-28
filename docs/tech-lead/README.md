# Technical Leadership & Engineering Management

## 1. How do you assign and manage tasks?

I break project goals into clear deliverables, estimate effort with the developers, and assign work based on skills, ownership, dependencies, and capacity. I make acceptance criteria and expected outcomes clear before development starts.

## 2. How do you track developer progress?

I track task status, milestones, blockers, PR activity, testing, and delivery risks through the project board and regular check-ins. I focus on outcomes and remove blockers rather than micromanage.

## 3. What do you check during code review?

Correctness, readability, maintainability, edge cases, error handling, security, performance, tests, API/database impact, and consistency with architecture and coding standards.

## 4. Would you approve working code with poor code quality?

Not automatically. If the quality issue creates maintainability, security, correctness, or operational risk, I request changes. For a minor non-blocking issue, I may approve with a clearly tracked follow-up. The decision should be based on risk, not personal preference.

## 5. How do you manage Git branches and merge strategies?

Use a clear shared workflow with a protected main branch, feature branches, pull requests, reviews, and CI checks. Keep branches focused and short-lived. Merge only after required checks and reviews pass.

## 6. Git merge vs Git rebase

- **Merge** combines branch histories and generally creates a merge commit, preserving the branch topology.
- **Rebase** replays commits onto a new base, creating new commit hashes and a linear history.

Avoid rebasing shared published history unless the team explicitly coordinates it.

## 7. What happens when a merge conflict occurs?

Git cannot automatically reconcile overlapping changes. I inspect the conflicted files, understand both intentions, edit the final combined implementation, run tests, review the diff, and complete the merge or rebase.

## 8. How do you manage deployments?

I use a repeatable deployment process: review and merge changes, run CI checks and tests, build an artifact, deploy to the appropriate environment, run smoke/health checks, monitor logs and metrics, and keep a rollback path.

## 9. Describe your deployment process in recent projects

For the Test Case Management project, the application used a React frontend deployed on Vercel and a Node.js/Express backend deployed on Render, with PostgreSQL and Redis. The workflow included build and test validation, deployment, and checking health endpoints. Describe only the exact CI/CD automation that was configured for the specific branch/repository.

## 10. What would you do if a production deployment fails?

Stop further rollout, inspect deployment and application logs, identify the failing change, and assess customer impact. Roll back to the last known good version when necessary, verify health, communicate status, then reproduce and fix the issue with tests before redeploying.

## 11. What if a server port is already occupied?

Identify the process using the port, then stop or reconfigure it only after confirming it is safe.

Linux/macOS:
```bash
lsof -i :3000
kill <PID>
```

Windows:
```powershell
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

For Node.js, use an environment-configured port and fail clearly if binding fails:

```js
const port = Number(process.env.PORT) || 3000;

const server = app.listen(port, () => {
  console.log(`Server listening on port ${port}`);
});

server.on("error", (error) => {
  if (error.code === "EADDRINUSE") {
    console.error(`Port ${port} is already in use`);
    process.exit(1);
  }
  console.error("Server failed to start", error);
  process.exit(1);
});
```

## 12. How do you handle a delay or a stakeholder who does not understand technical details?

Communicate early in plain business language. Explain the impact, what is being done, the mitigation plan, and a realistic next update. For example: “The external service is slower than expected, so some requests are taking longer. We are adding a fallback and will share the next status at the agreed time.”

## 13. How do you lead a cross-functional team?

In the Tendable project, I worked as Project Lead with a cross-functional team of nine across frontend, mobile, backend, and QA. My responsibilities included resolving technical queries, reviewing PRs and work, tracking progress, coordinating releases and deployments, and acting as a bridge between the client, delivery team, and company.
