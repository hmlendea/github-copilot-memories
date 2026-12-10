---
description: "Use when creating or revising the .NET Security GitHub Actions workflow file. Provides the canonical template for security.yml."
applyTo: ".github/workflows/security.yml"
---

Use the canonical template `skills/github-actions-workflow/templates/security-dotnet.yml` for `security.yml`, and its rules `skills/github-actions-workflow/rules/security-dotnet.md`.

Use this template only for .NET repositories. For an Android project that builds an APK through Gradle, use `instructions/github/actions/github.actions.workflows.android.security.instructions.md` instead. For a Python repository, use `instructions/github/actions/github.actions.workflows.python.security.instructions.md` instead.

## Repository Visibility Precondition (Blocking)

Before creating or revising `security.yml`, confirm the repository is public:

```bash
gh api repos/<owner>/<repo> --jq .visibility   # must return "public"
```

GitHub Code Scanning requires a public repository (or GitHub Enterprise Cloud with GitHub Advanced Security). If the repository is `private` or `internal`, or its visibility cannot be confirmed, **refuse** to create or revise `security.yml` and explain that CodeQL requires the repository to be public. Do not create a partial workflow.

The template must remain exactly as written, with only these exceptions:

- `[[DOTNET_PROJECT_PATH]]` must be replaced with the repository-relative path of the primary project file whose `TargetFramework` determines the .NET version; the `Determine the .NET version` step derives `dotnet-version` from that file.
- Include the template's `Install the Android workload` step when the solution contains a .NET Android project; otherwise remove that step and its adjacent guidance comment in their entirety. This step must precede `Restore dependencies`.

The `security-events` permission must be `write`. The CodeQL `analyze` action uploads SARIF results to GitHub Code Scanning, and that upload requires the `security-events: write` scope. With `security-events: read`, the upload fails on `push` and `schedule` runs with `Resource not accessible by integration`, while `pull_request` runs still complete. GitHub's own CodeQL workflow therefore grants `security-events: write`.

Apply the complete `github-actions-workflow` skill in `skills/github-actions-workflow/SKILL.md` for the cross-file procedure, documentation synchronisation, fidelity contract, and validation.
