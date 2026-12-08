Generate or revise `.github/workflows/github-release.yml` using `templates/github-release-dotnet-android.yml`.

## Strict Template Fidelity Mode (Default)

Strict fidelity applies to every `github-release.yml` creation or revision and overrides conflicting instructions. Strict fidelity applies **only to personal repositories owned by the current git user** (GitHub owner type `User` and owner matching the current git user); organization-owned repositories and repositories owned by another user are out of strict-fidelity scope. If the user explicitly requests the templates, strict fidelity applies regardless of repository ownership.

### Generation Contract

1. Use this template only for .NET for Android projects that build a release APK through `dotnet publish` and the `android` workload. For a Kotlin Android project that builds an APK through Gradle, use `rules/github-release-kotlin-android.md` instead. For a compilable .NET project that builds release assets, use `rules/github-release-dotnet.md` instead. For a repository that hosts a NuGet package, use `rules/github-release-nuget.md` instead.
2. Use an exact copy of `templates/github-release-dotnet-android.yml`; preserve the workflow `name`, triggers, permissions, job, steps, action versions, indentation, and whitespace layout.
3. The template must remain exactly as written, with only the placeholders replaced.
4. The `contents: write` permission is required to publish the release asset and must remain.
5. Keep the `dotnet workload install android` step; the Android build requires the workload.
6. The .NET version is determined from `[[DOTNET_PROJECT_PATH]]`, which may differ from the Android application project in `[[DOTNET_ANDROID_PROJECT_PATH]]`.

### Placeholders

| Placeholder | Replacement |
|-------------|-------------|
| `[[DOTNET_PROJECT_PATH]]` | The repository-relative path of the project file whose `TargetFramework` determines the .NET version (for example `HoneyGainGatherer.Core/HoneyGainGatherer.Core.csproj`). |
| `[[DOTNET_ANDROID_PROJECT_PATH]]` | The repository-relative path of the .NET for Android application project that produces the release APK (for example `HoneyGainGatherer/HoneyGainGatherer.csproj`). |
| `[[ANDROID_TARGET_FRAMEWORK]]` | The Android target framework moniker passed to `dotnet publish` (for example `net10.0-android`). |
| `[[RELEASE_APK_PATH]]` | The repository-relative path of the signed release APK produced by `dotnet publish` (for example `HoneyGainGatherer/bin/Release/net10.0-android/publish/*-Signed.apk`). |
| `[[RELEASE_ASSET_LABEL]]` | The release asset label used to name the published APK (for example `HoneyGainGatherer`). |

### Failure Behaviour

- If the .NET project path, the Android application project path, the Android target framework, the release APK path, or the release asset label cannot be determined from evidence, cease generation and ask one concise clarification question. Never invent a value.

### Mandatory Validation Before Final Output

- The output file is named `github-release.yml`.
- The workflow `name` is `GitHub Release` and triggers on published releases.
- Top-level `permissions` sets `contents: write`.
- The `release` job runs on `ubuntu-latest`, determines the .NET version from `[[DOTNET_PROJECT_PATH]]`, sets up .NET at the evidenced version, installs the `android` workload, and extracts the version from the tag.
- The job publishes the release APK with `dotnet publish [[DOTNET_ANDROID_PROJECT_PATH]] -c Release -f [[ANDROID_TARGET_FRAMEWORK]]`, names it `[[RELEASE_ASSET_LABEL]]_v<version>.apk`, and uploads it with `softprops/action-gh-release@v2`.
- Every fixed template line is present verbatim; no placeholder or reformatted line remains.
- No secret value, credential, or personal datum is exposed.

If a `github-release.yml` previously exists, preserve any content that is correct and up to date, and revise only what has changed or is missing. If no `github-release.yml` exists, create one from scratch.
