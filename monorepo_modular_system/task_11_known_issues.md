# Task 11: Known Issues & Gaps

## Objective
Document technical debt, limitations, and questions for runtime verification.

## Prerequisites
- [ ] Read `shared_instructions.md`
- [ ] Task 10 complete (full picture of system)

## Time Estimate
10 minutes

---

## Instructions

1. Identify monorepo-specific issues (build time, etc.)
2. Note cross-service concerns (service discovery, etc.)
3. Document data consistency issues
4. List deployment challenges
5. Create questions for runtime verification (Prompt 2)

## Output Format

File: `task_11_known_issues_OUTPUT.md`

```markdown
# MONOREPO CONTEXT - Task 11 Output

## Monorepo-Specific Issues
[Build time, dependency conflicts, circular deps]

## Cross-Service Concerns
[Service discovery, tracing gaps, etc.]

## Data Consistency
[Known data sync issues]

## Deployment Challenges
[Coordination issues, rollback complexity]

## Questions for Runtime Verification
- [ ] [Question about actual behavior]
- [ ] [Question about performance]
- [ ] [Question about data flow]
```

## Quality Checklist
- [ ] Real issues documented (not hypothetical)
- [ ] Impact of each issue noted
- [ ] Potential solutions suggested
- [ ] Runtime verification questions listed
