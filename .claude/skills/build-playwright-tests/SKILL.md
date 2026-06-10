---
name: build-playwright-tests
description: Generate Playwright automation (YAML) for a PBI from its Tag=Regression test cases, then sanity-check the output and flag cases that don't translate cleanly. Use when the user asks to automate a PBI's tests, generate Playwright scripts, or build the regression automation suite. Precondition — the PBI's cases are already injected into Azure DevOps with Regression tags; if not, route to analyze-pbi then inject-test-cases first.
---

# Build Playwright Tests — Automation Output

Turn the **`Tag = Regression`** cases of a PBI into a Playwright automation file.
This is generation of automation artifacts from already-approved, injected cases.

**Argument:** the PBI ID → `$ARGUMENTS`
(If not provided, ask before starting.)

> Precondition: the PBI's cases are injected into Azure DevOps with `Regression` tags.
> The automation suite is the `Tag = Regression` subset — see
> `@.claude/context/test-case-template.md` → *Azure DevOps Notes*.

## Procedure

1. **Pull the regression cases** — call
   `mcp__azure-devops__get_test_cases_from_suite` for `$ARGUMENTS` and filter to the
   `Tag = Regression` automation candidates.
2. **Generate Playwright** — call `mcp__azure-devops__generate_playwright_yaml` to
   produce the automation file from those cases.
3. **Sanity-check the output** — confirm each generated test maps to a real regression
   case, selectors/steps are concrete (not placeholders), and the happy-path + critical
   negatives are present. Flag any case that didn't translate cleanly.
4. **Report back** — the generated file location, how many cases were automated, and
   any cases that need manual attention before they can run.

## Note

A case that won't translate to automation cleanly is usually a smell in the original
test case (vague steps / non-deterministic expected result). Flag it back to
`analyze-pbi` rather than forcing a brittle script.
