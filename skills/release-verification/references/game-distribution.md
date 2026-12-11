# Game Distribution

## Prepare The Artefact

1. Record the source revision, engine and exporter, build configuration, release identifier, architectures and delivery channels. Inspect the deliverable for required assets and prerequisites and exclude signing material, credentials and unintended diagnostic data.
2. Launch the exact artefact in a clean environment. Verify installed or unpacked layout, entry point, first play, input and audio, saved progress and upgrade from the supported prior version. For browser delivery, verify hosted asset paths, input focus and loading on supported browsers.
3. Confirm storefront requirements, redistributable rights, accessibility disclosures and the intended visibility. Verify the prior known-valid build and which authorised operator can reinstate it. Preserve test evidence separately from storefront publication.

## Verify The Storefront

| Surface | Evidence |
|---|---|
| [Steamworks](https://partner.steamgames.com/doc/sdk/uploading) | Confirm app and depot identifiers, content roots, file mappings, platform launch options, branch and build identifier in the authorised environment. Validate configuration locally first. An uploaded build is not necessarily assigned to a branch; verify the branch delivers the intended content to an eligible clean installation. |
| [itch.io](https://itch.io/docs/butler/) | Confirm project, platform channels, channel visibility, uploaded version and launchable root. Use separate channels for platforms or browser and native packages where appropriate. Verify the intended distribution via an authorised download or browser launch, not only an uploader's receipt. |

Preparation and observation do not authorise uploading, publishing, promoting a branch or modifying store settings. The operator supplies credentials via the supported mechanism. Report pending review, propagation, unavailable access and an unsuccessful smoke check separately.
