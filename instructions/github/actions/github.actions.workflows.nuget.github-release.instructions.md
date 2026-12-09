---
description: "Use when creating or revising the GitHub Release workflow for a repository that hosts a NuGet package. Provides the canonical template for github-release.yml."
applyTo: ".github/workflows/github-release.yml"
---

Use the canonical template `skills/github-actions-workflow/templates/github-release-nuget.yml` for github-release.yml, and its rules `skills/github-actions-workflow/rules/github-release-nuget.md`.

Use this template only for repositories that host a NuGet package. For a compilable .NET project that builds release assets, use `instructions/github/actions/github.actions.workflows.dotnet.github-release.instructions.md` instead. For a Kotlin Android project that builds an APK release artefact through Gradle, use `instructions/github/actions/github.actions.workflows.kotlin.android.github-release.instructions.md` instead. For a .NET for Android project that builds a release APK through `dotnet publish`, use `instructions/github/actions/github.actions.workflows.dotnet.android.github-release.instructions.md` instead.

The `[[DOTNET_PROJECT_PATH]]` placeholder must be replaced with the repository-relative path of the primary project file whose `TargetFramework` determines the .NET version; the `Determine the .NET version` step derives `dotnet-version` from that file.

The `[[NUGET_PACKAGE_NAME]]` placeholder must be replaced with the NuGet package ID.

Apply the complete `github-actions-workflow` skill in `skills/github-actions-workflow/SKILL.md` for the cross-file procedure, documentation synchronisation, fidelity contract, and validation.
