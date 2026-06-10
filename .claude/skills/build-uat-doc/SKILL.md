---
name: build-uat-doc
description: Build the client-facing UAT document for a PBI from its Tag=UAT acceptance cases, then self-review and revise it (generate → review → revise). Use when the user asks for a UAT document, client acceptance doc, or sign-off document for a PBI. Precondition — the PBI's cases are already injected into Azure DevOps with UAT tags; if not, route to analyze-pbi then inject-test-cases first.
---

# Build UAT Document — Client Deliverable

Build the **client-facing UAT document** from the `Tag = UAT` cases of a PBI, then
self-review and revise it. This is a separate deliverable from the full test set.

**Argument:** the PBI ID → `$ARGUMENTS`
(If not provided, ask before starting.)

> Precondition: the PBI's test cases are already injected into Azure DevOps (via
> `inject-test-cases`) with `UAT` tags applied. The UAT doc is the filtered
> `Tag = UAT` subset — see `@.claude/context/test-case-template.md` → *Azure DevOps Notes*.

## Procedure

1. **Generate** — call `mcp__azure-devops__generate_uat_document` for `$ARGUMENTS`.
   It pulls the `Tag = UAT` acceptance cases into the client document format.
2. **Review** — call `mcp__azure-devops__review_uat_document` on the generated draft.
   Read the findings: missing acceptance scenarios, vague steps, client-readability
   issues, untested critical flows.
3. **Revise** — if the review surfaces gaps, call
   `mcp__azure-devops__create_revised_uat_document` to produce the corrected version.
4. **Report back** — the document location/ID, how many UAT cases it covers, and any
   open gaps the review flagged that need a human decision.

## Note

If the review shows real coverage holes (not just wording), the fix may belong
upstream — flag it and consider returning to `analyze-pbi` to add the missing
acceptance cases before finalizing the client doc.
