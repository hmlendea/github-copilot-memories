---
description: "Use when creating or revising the GitHub Release workflow for a .NET for Android project. Provides the canonical template for github-release.yml."
applyTo: ".github/workflows/github-release.yml"
---

Use the canonical template `skills/github-actions-workflow/templates/github-release-dotnet-android.yml` for `.github/workflows/github-release.yml`, and its rules `skills/github-actions-workflow/rules/github-release-dotnet-android.md`.

Use this template only for .NET for Android projects that build a release APK through `dotnet publish` and the `android` workload. For a Kotlin Android project that builds an APK through Gradle, use `instructions/github/actions/github.actions.workflows.kotlin.android.github-release.instructions.md` instead. For a compilable .NET project that builds release assets, use `instructions/github/actions/github.actions.workflows.dotnet.github-release.instructions.md` instead. For a repository that hosts a NuGet package, use `instructions/github/actions/github.actions.workflows.nuget.github-release.instructions.md` instead.

The template must remain exactly as written, with only the placeholders replaced:

- `[[DOTNET_PROJECT_PATH]]` must be replaced with the repository-relative path of the project file whose `TargetFramework` determines the .NET version (for example `HoneyGainGatherer.Core/HoneyGainGatherer.Core.csproj`).
- `[[DOTNET_ANDROID_PROJECT_PATH]]` must be replaced with the repository-relative path of the .NET for Android application project that produces the release APK (for example `HoneyGainGatherer/HoneyGainGatherer.csproj`).
- `[[ANDROID_TARGET_FRAMEWORK]]` must be replaced with the Android target framework moniker passed to `dotnet publish` (for example `net10.0-android`).
- `[[RELEASE_APK_PATH]]` must be replaced with the repository-relative path of the signed release APK produced by `dotnet publish` (for example `HoneyGainGatherer/bin/Release/net10.0-android/publish/*-Signed.apk`).
- `[[RELEASE_ASSET_LABEL]]` must be replaced with the release asset label used to name the published APK (for example `HoneyGainGatherer`).

Apply the complete `github-actions-workflow` skill in `skills/github-actions-workflow/SKILL.md` for the cross-file procedure, documentation synchronisation, fidelity contract, and validation.
