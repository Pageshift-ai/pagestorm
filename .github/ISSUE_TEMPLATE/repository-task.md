---
name: Repository task
about: A narrow, human-approved task linked to an approved system plan
title: "[Draft] "
labels: ""
assignees: ""
---

AI drafts this ticket. Humans check and approve it before coding starts.
Remove sections that do not apply instead of filling them with ceremony.

## Main system ticket and approved plan

System ticket: <link>

Approved plan: <link to the human approval comment>

## What must change?

<Describe only what this repository must do.>

## Dependency

<!-- Remove this section when this is the first or only repository task. Do not guess a version. -->

Blocked by: <link to the earlier repository task>

Expected input: <what the earlier work must provide>

Release automation posts the exact version, artifact digest, and build manifest in a comment when they exist.
Do not change this approved ticket to add them.

## What will this work provide?

<State what later repositories can rely on. Remove this section when nothing follows.>

## Must not change

- <important boundary>

## Interface to use

<Include only the small function, type, schema, command, or endpoint needed for this task.>

## Done when

- [ ] <required behaviour>
- [ ] <existing behaviour that must still work>
- [ ] <tests using the exact reviewed dependency, when applicable>

## Questions for humans

<List unresolved local questions, or write "None found.">

## Human decision

The coding agent may write only to the repository containing this ticket.
Coding may begin only after an authorized human comments:

> Approved and ready to code.

If implementation requires changing the approved system boundary or interface, stop coding and return to the main
system ticket.
