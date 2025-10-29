# Task 04: Dependency Graph Analysis

## Objective
Map all relationships between services, apps, and packages - both internal and external dependencies.

## Prerequisites
- [ ] Read `shared_instructions.md`
- [ ] Task 03 complete (service inventory with dependencies)

## Scope
Visualize and document how packages depend on each other and communicate.

## Time Estimate
20 minutes

---

## Instructions

### Step 1: Extract Dependencies from Task 03
Review Task 03 output and collect all internal dependencies mentioned.

### Step 2: Create Service Communication Map
```markdown
Create a Mermaid diagram showing:
- Apps → Services they call
- Services → Other services they call
- Apps/Services → Packages they use
- Services → External services (DBs, caches, APIs)
```

### Step 3: Build Dependency Matrix Table
List all service-to-service and app-to-service calls in a table.

### Step 4: Document Communication Protocols
- REST API calls
- gRPC calls
- GraphQL
- Message queues/Event bus
- Shared databases (anti-pattern but document if present)

---

## Output Format

File: `task_04_dependency_graph_OUTPUT.md`

```markdown
# MONOREPO CONTEXT - Task 04 Output

## Service Communication Map

[Mermaid diagram here - see original prompt for example]

## Dependency Matrix

| From | To | Type | Protocol | Purpose |
|------|-----|------|----------|---------|
| [source] | [target] | Service Call/Event/Package | REST/Queue/NPM | [purpose] |

## Package Dependencies Graph

[Tree structure showing package→package dependencies]

## Service-to-Service Communication

### Synchronous (REST/gRPC/GraphQL)
[Table of direct service calls]

### Asynchronous (Events/Messages)
[Table of event publishers and subscribers]

## Shared Configuration
[Table of shared environment variables/configs]
```

## Quality Checklist
- [ ] All dependencies from Task 03 are included
- [ ] Communication protocols are specified
- [ ] Both sync and async patterns documented
- [ ] Shared configs identified
