# Workshop Publishing Without ModBuddy, the SDK, or SteamCMD

Civilization V predates the modern Workshop pipeline. Its mods are published through the **legacy `ISteamRemoteStorage` publishing API**, which is a client-side Steamworks interface. This file records the verified, reproducible way to create and update a Civ5 Workshop item from a Linux machine with no ModBuddy, no SDK build, and no SteamCMD.

All findings below were verified against the live Steam service with a logged-in client that owns app `8930`.

## Why the common approaches fail

| Attempt | Result | Cause |
|---------|--------|-------|
| SteamCMD `+workshop_build_item <vdf>` | `Upload workshop item <id> failed (no workshop depot found)` | App `8930` declares `workshop_visible = 1` but has **no `workshopdepot`** in its appinfo, while CK3, HOI4, IR, EU5, and Vic3 all do. `workshop_build_item` is depot-based and cannot address a legacy app. Changing the VDF cannot fix this. |
| Modern `ISteamUGC` (`CreateItem`, `StartItemUpdate`, `SubmitItemUpdate`) | `EResult.k_EResultInvalidParam (8)` | Civ5 items are legacy Workshop objects; the modern item-update path rejects app `8930`. |
| Legacy API called with **local filesystem paths** | `EResult.k_EResultFileNotFound (9)` | `UpdatePublishedFileFile`, `UpdatePublishedFilePreviewFile`, and `PublishWorkshopFile` take **Steam Cloud file names**, never local paths. |
| Updating an item created as an empty placeholder from the Steam website | `EResult.k_EResultFileNotFound (9)` on commit | A web-created 0 B item has no legacy published file behind it. Items must be created by `PublishWorkshopFile`. |
| `steam_appid.txt` containing `appid 8930` | `SteamAPI.Init()` returns false | The file must contain the bare id, `8930`, and nothing else. |
| SteamCMD-only credentials supplied to CI | Cannot work | `ISteamRemoteStorage` is a **client** interface: it needs a running, logged-in Steam client owned by the publisher. SteamCMD credentials authenticate SteamCMD, not the client API. |

## The Steam Cloud indirection

This is the detail that makes every naive implementation fail. ModBuddy writes each upload payload into the user's **Steam Cloud** storage first and then publishes by **name**. Replicate that exactly:

```text
FileWrite("package.civ5mod", bytes, length)      -> Steam Cloud
FileWrite("<guid>.jpg",     bytes, length)      -> Steam Cloud
PublishWorkshopFile("package.civ5mod", "<guid>.jpg", 8930, ...)
```

Updates use the same names:

```text
CreatePublishedFileUpdateRequest(itemId)
UpdatePublishedFileTitle / Description / Tags / Visibility
UpdatePublishedFileSetChangeDescription(changeNote)
UpdatePublishedFileFile("package.civ5mod")
UpdatePublishedFilePreviewFile("<guid>.jpg")
CommitPublishedFileUpdate(handle)
```

Order is not cosmetic: ModBuddy sets metadata first, the content file next, the preview last, then commits. The preview is always written as a `.jpg` name regardless of the source format. Both callbacks must be pumped:

- `CallResult<RemoteStoragePublishFileResult_t>` for creation (`k_iCallback` 1309).
- `CallResult<RemoteStorageUpdatePublishedFileResult_t>` for updates (`k_iCallback` 1316).

Both carry `m_eResult`, `m_nPublishedFileId`, and `m_bUserNeedsToAcceptWorkshopLegalAgreement`. A true legal-agreement flag leaves the item hidden until the agreement is accepted on the item page.

## Package requirements

`.civ5mod` is a **7-Zip** archive (not a plain zip) of the mod folder. ModBuddy's own pre-upload validation rejects anything else, and the same rules are worth enforcing before an automated upload:

- Extension is `.civ5mod` (case-insensitive).
- Exactly **one** `.modinfo` inside.
- **No** nested `.civ5mod`, `.zip`, `.rar`, or `.7z` entries.
- The `.modinfo` root `<Mod>` supplies `id` and integer `version`; `/Mod/Properties/Name`, `Description`, and `Authors` are used as the metadata source.
- `/Mod/Properties/ShowInBrowser` must be absent or `1`; `/Mod/Properties/FiraxisScenario` must be absent or `0`.

```bash
7z a -t7z -mx=9 "My Mod (v 1).civ5mod" ./content/*
```

ModBuddy's defaults when the author does not override them: visibility `Public`, tags `["Other"]`.

## Working implementation

A verification-tested program: .NET 10 (target whatever runtime is installed), `Steamworks.NET` standalone (`OSX-Linux-x64/Steamworks.NET.dll` plus `OSX-Linux-x64/libsteam_api.so`), and a running Steam client logged in to an account that owns Civ5.

```csharp
using System.Runtime.InteropServices;
using System.Text.Json;
using System.Text.Json.Serialization;
using Steamworks;

internal static class Program
{
    private const uint Civ5AppId = 8930;

    static Program()
    {
        NativeLibrary.SetDllImportResolver(typeof(SteamAPI).Assembly, (name, asm, path) =>
        {
            if (!name.Equals("steam_api", StringComparison.OrdinalIgnoreCase)) return IntPtr.Zero;
            var candidate = Path.Combine(AppContext.BaseDirectory, "libsteam_api.so");
            return File.Exists(candidate) && NativeLibrary.TryLoad(candidate, out var h) ? h : IntPtr.Zero;
        });
    }

    private static int Main(string[] args)
    {
        var manifest = JsonSerializer.Deserialize<Manifest>(
            File.ReadAllText(Path.GetFullPath(args[0])),
            new JsonSerializerOptions { PropertyNameCaseInsensitive = true })!;
        var changeNote = args[1];
        var package = Path.GetFullPath(manifest.PackageFile);
        var preview = Path.GetFullPath(manifest.PreviewFile);

        if (!SteamAPI.Init())
        {
            Console.Error.WriteLine("SteamAPI.Init() failed: is Steam running and logged in?");
            return 1;
        }

        try
        {
            if (string.IsNullOrWhiteSpace(manifest.PublishedFileId) || manifest.PublishedFileId == "0")
                return Create(package, preview, manifest);

            return Update(package, preview, manifest, changeNote);
        }
        finally
        {
            SteamAPI.Shutdown();
        }
    }

    private static int Create(string package, string preview, Manifest m)
    {
        var packageName = Path.GetFileName(package);
        var previewName = $"{Guid.NewGuid():N}.jpg";
        var packageBytes = File.ReadAllBytes(package);
        var previewBytes = File.ReadAllBytes(preview);
        SteamRemoteStorage.FileWrite(packageName, packageBytes, packageBytes.Length);
        SteamRemoteStorage.FileWrite(previewName, previewBytes, previewBytes.Length);

        var call = SteamRemoteStorage.PublishWorkshopFile(
            packageName, previewName, new AppId_t(Civ5AppId),
            m.Title, m.Description, ERemoteStoragePublishedFileVisibility.k_ERemoteStoragePublishedFileVisibilityPrivate,
            m.Tags, EWorkshopFileType.k_EWorkshopFileTypeCommunity);

        var done = false;
        EResult result = EResult.k_EResultFail;
        PublishedFileId_t id = default;
        CallResult<RemoteStoragePublishFileResult_t>.Create((r, ioFailure) =>
        {
            result = ioFailure ? EResult.k_EResultIOFailure : r.m_eResult;
            id = r.m_nPublishedFileId;
            done = true;
        }).Set(call);

        var deadline = DateTime.UtcNow.AddMinutes(5);
        while (!done && DateTime.UtcNow < deadline)
        {
            SteamAPI.RunCallbacks();
            Thread.Sleep(200);
        }

        SteamRemoteStorage.FileDelete(packageName);
        SteamRemoteStorage.FileDelete(previewName);

        if (result != EResult.k_EResultOK)
        {
            Console.Error.WriteLine($"FAILED - EResult.{result} ({(int)result})");
            return 1;
        }

        Console.WriteLine($"created {id.m_PublishedFileId}");
        return 0;
    }

    private static int Update(string package, string preview, Manifest m, string changeNote)
    {
        var id = new PublishedFileId_t(ulong.Parse(m.PublishedFileId));
        var packageName = Path.GetFileName(package);
        var previewName = $"{Guid.NewGuid():N}.jpg";
        var packageBytes = File.ReadAllBytes(package);
        var previewBytes = File.ReadAllBytes(preview);
        SteamRemoteStorage.FileWrite(packageName, packageBytes, packageBytes.Length);
        SteamRemoteStorage.FileWrite(previewName, previewBytes, previewBytes.Length);

        var handle = SteamRemoteStorage.CreatePublishedFileUpdateRequest(id);
        SteamRemoteStorage.UpdatePublishedFileTitle(handle, m.Title);
        SteamRemoteStorage.UpdatePublishedFileDescription(handle, m.Description ?? "");
        SteamRemoteStorage.UpdatePublishedFileVisibility(handle, ERemoteStoragePublishedFileVisibility.k_ERemoteStoragePublishedFileVisibilityPublic);
        if (m.Tags is { Count: > 0 }) SteamRemoteStorage.UpdatePublishedFileTags(handle, m.Tags);
        SteamRemoteStorage.UpdatePublishedFileSetChangeDescription(handle, changeNote);
        SteamRemoteStorage.UpdatePublishedFileFile(handle, packageName);
        SteamRemoteStorage.UpdatePublishedFilePreviewFile(handle, previewName);

        var call = SteamRemoteStorage.CommitPublishedFileUpdate(handle);
        var done = false;
        EResult result = EResult.k_EResultFail;
        CallResult<RemoteStorageUpdatePublishedFileResult_t>.Create((r, ioFailure) =>
        {
            result = ioFailure ? EResult.k_EResultIOFailure : r.m_eResult;
            done = true;
        }).Set(call);

        var deadline = DateTime.UtcNow.AddMinutes(5);
        while (!done && DateTime.UtcNow < deadline)
        {
            SteamAPI.RunCallbacks();
            Thread.Sleep(200);
        }

        SteamRemoteStorage.FileDelete(packageName);
        SteamRemoteStorage.FileDelete(previewName);

        if (result != EResult.k_EResultOK)
        {
            Console.Error.WriteLine($"FAILED - EResult.{result} ({(int)result})");
            return 1;
        }

        Console.WriteLine($"updated {id.m_PublishedFileId}");
        return 0;
    }

    private sealed class Manifest
    {
        [JsonPropertyName("appid")] public uint AppId { get; set; }
        [JsonPropertyName("publishedfileid")] public string PublishedFileId { get; set; }
        [JsonPropertyName("packagefile")] public string PackageFile { get; set; }
        [JsonPropertyName("previewfile")] public string PreviewFile { get; set; }
        [JsonPropertyName("title")] public string Title { get; set; }
        [JsonPropertyName("description")] public string Description { get; set; }
        [JsonPropertyName("tags")] public List<string> Tags { get; set; }
    }
}
```

Keep `steam_appid.txt` next to the binary containing only `8930`, and `libsteam_api.so` in the binary directory.

## Deployment reality

- **A Steam client must be running and logged in as the item owner.** `ISteamRemoteStorage` resolves through `steamclient.so`; a headless CI container without a client session cannot publish.
- **GitHub-hosted runners are not viable.** They have no Steam client session and no way to complete Steam Guard interactively. A `workshop_build_item` flag, a protocol switch, or extra credentials cannot substitute for the client.
- **A self-hosted Linux runner with an authenticated Steam client works.** Build the `.civ5mod` and preview, then run the uploader as a normal user in the existing desktop session.
- **Do not silently fall back.** A generic Workshop action should refuse app `8930` rather than attempt `workshop_build_item`, because the failure message is misleading (`no workshop depot found`) and the run is guaranteed to fail.

## Verification

Query the public details endpoint after publishing:

```bash
curl -s -X POST 'https://api.steampowered.com/ISteamRemoteStorage/GetPublishedFileDetails/v1/' \
  -d 'itemcount=1' -d "publishedfileids[0]=$ITEM_ID"
```

| Field | Expected after a successful publish |
|-------|-------------------------------------|
| `result` | `1` |
| `consumer_app_id` | `8930` |
| `creator` | the publishing SteamID |
| `title`, `file_size`, `visibility` | populated; `visibility` `0` is public |

A hidden or unimplemented item returns per-item `result` `9` with no `consumer_app_id`; that is normal for an unlisted item and is not proof of a wrong id. A 0 B web-created item instead fails the legacy commit outright.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `no workshop depot found` | SteamCMD against a legacy app | Use the legacy API; there is nothing to fix in the VDF |
| `InvalidParam (8)` | `ISteamUGC` item update on app `8930` | Use `ISteamRemoteStorage` |
| `FileNotFound (9)` on commit or publish | Local path passed instead of a Steam Cloud name, or the target is a web-created empty item | `FileWrite` first and pass the name; create items through `PublishWorkshopFile` |
| `SteamAPI.Init()` false, no error | `steam_appid.txt` malformed, client not running, or account does not own the app | Bare `8930`; start and log in to Steam |
| Publish returns `OK` but the item stays hidden | Workshop legal agreement not accepted | Open the item page and accept it |
| Item visible in the browser but unupdatable | Created as a website placeholder at 0 B | Create a real item with `PublishWorkshopFile` |
| Upload hangs with no progress | Stale client state | Fully exit Steam, relaunch, retry |