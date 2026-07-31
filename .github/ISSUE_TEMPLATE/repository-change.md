---
name: Repository change
about: Plan a capability or change before implementation begins
title: "[Draft] "
labels: ""
assignees: ""
---

**State:** Human discussion  
**Prepared by:** Planning AI  
**No coding begins until this ticket is approved.**

## 1. What are we trying to achieve?

<AI describes the desired outcome in simple words.>

Why it matters:

<AI explains the evidence, problem, or opportunity.>

Not included:

<AI lists important limits.>

## 2. What exists today?

<AI investigates the relevant repositories and explains the current flow.>

| Repository | Current responsibility | Evidence |
|---|---|---|
| <repository> | <what it owns> | <permanent code links> |

Important problems or contradictions:

- <finding>
- <finding>

## 3. Proposed design

<AI explains the smallest proposed design in simple words.>

System flow:

`<caller> → <provider> → <consumer> → <integration>`

Repository order:

| Order | Repository | Change or responsibility |
|---:|---|---|
| 1 | <provider> | <what happens first> |
| 2 | <consumer> | <what happens after the provider is released> |

Supported interface:

```python
# Small example of what crosses the repository boundary
```

Errors and rollback:

- <expected failures>
- <how the change can be undone>

This planning ticket may cover several repositories. Separate repository implementation tickets are created only after
this design is approved.

## 4. How will we prove it works?

- [ ] <required behaviour>
- [ ] <existing behaviour that must still work>
- [ ] <contract or compatibility test>
- [ ] <full-system test, when needed>
- [ ] <evaluation evidence, when behaviour or reward meaning changes>

## 5. Questions for humans

1. <specific decision>
2. <specific decision>
3. <specific decision>

Humans answer in the discussion. The AI updates this ticket until the answers are reflected correctly.

## 6. Agreed decisions

<AI records each human decision and its consequences.>

## 7. Approval

Humans confirm:

- [ ] The outcome and limits are correct.
- [ ] Repository responsibilities are correct.
- [ ] The interface and implementation order are correct.
- [ ] The required evidence is sufficient.
- [ ] No unresolved decision remains.

**Approved:** No  
**Approved by:**  
**Approval date:**

Approval allows the AI to draft the ordered repository implementation tickets. It does not allow coding, merging, or
releasing by itself.

> **Implementation stop rule:** If implementation reveals that the approved design is wrong or incomplete, stop coding
> and return to this ticket. Do not invent a new cross-repository design.
