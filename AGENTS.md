# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` covers the features and how to use the app;
this file covers how the code is put together.

## What this is

A small Avalonia 11 desktop app on .NET 10 that scans a web page for image links (`<a href>` and `<img src>`) and
downloads them into a chosen folder. MVVM with CommunityToolkit.Mvvm; HTML parsing with HtmlAgilityPack.

## Commands

```bash
dotnet build URLFetcher.sln -warnaserror     # needs the .NET 10 SDK; there is no global.json
dotnet test URLFetcher.sln                   # URLFetcher.Tests (xunit): the Linux desktop entry
dotnet run --project URLFetcher              # opens the window
dotnet run --project URLFetcher -- --version # prints "URLFetcher <version>" and exits
```

The program also takes `install-desktop` / `uninstall-desktop` (Linux: adds or removes the app-launcher entry and
icon under `$XDG_DATA_HOME`, else `~/.local/share`). The version is `<Version>` in `URLFetcher/URLFetcher.csproj`.

CI is `.github/workflows/build.yml`: build (warnings as errors) and test, then a self-contained single-file
publish for Windows, Linux and macOS (macOS on a `macos-15` runner); pushes to `main` refresh the rolling `latest`
pre-release and a `v*` tag makes a release whose notes start with `packaging/release-install.md`.

## Layout

- `URLFetcher/Services/IDownloadService.cs`: the service contract and the `DownloadProgress` and `DownloadResult`
  records.
- `URLFetcher/Services/DownloadService.cs`: the work.
  - `ExtractLinksAsync` fetches the page, resolves each link against the page URL, and keeps those whose extension is
    in `ImageExtensions`.
  - `DownloadFilesAsync` streams results one file at a time, reporting progress and renaming duplicates with numeric
    suffixes.
- `URLFetcher/ViewModels/MainWindowViewModel.cs`: the URL, folder, progress and status properties, the browse,
  download and cancel commands, plus `DownloadedFileViewModel` and `BoolToColorConverter`.
- `URLFetcher/Views/MainWindow.axaml(.cs)`: the window. The code-behind answers `FolderSelectionRequested` with
  Avalonia's `StorageProvider` folder picker.
- `URLFetcher/Desktop/DesktopEntry.cs`: the Linux `.desktop` file `install-desktop` writes (tested in
  `URLFetcher.Tests`).
- `Program.cs`: `--version`, the desktop-entry commands, then the standard Avalonia start-up.
- `ViewLocator.cs`, `App.axaml(.cs)`: the standard Avalonia template.
- `packaging/`: the macOS bundle's `Info.plist` and the install notes at the top of each tagged release.

## Rules that keep it working

- **The view model doesn't touch the UI.** It asks for a folder through the `FolderSelectionRequested` event and
  takes an `IDownloadService` in its constructor, so it can be driven without a window.
- **Cancellation flows through.** Both service methods take a `CancellationToken`; keep passing it to every network
  and file call so Cancel stops promptly.
- **Supported formats live in one place.** Add an image type to `ImageExtensions` in `DownloadService`, and to the
  README's list.
- **The icon** is drawn in `URLFetcher/Assets/AppIcon.svg` (and `AppIcon-small.svg`, on a pixel grid for 16 to
  24 px). `Assets/make-icons.sh` renders them into `AppIcon.ico` (the .exe's `ApplicationIcon`, and every window's
  `Icon`), `AppIcon.png` (embedded for `install-desktop`) and `AppIcon.icns`; commit what it writes. A new window
  needs `Icon="/Assets/AppIcon.ico"`. On macOS the build puts the program in `URLFetcher.app` with `AppIcon.icns`
  and `packaging/macos/Info.plist`, then `codesign --force --sign -` seals the whole bundle ad hoc and
  `codesign --verify --deep --strict` checks it; the arm64 build must start there (`--version`). There's no
  developer ID, so users click **Open Anyway** in System Settings › Privacy & Security the first time; that needs
  the sealed signature, so don't drop the codesign step. `DesktopEntry.WindowClass` must stay the assembly name
  (Avalonia's WM_CLASS), or docks won't match the window to its entry.
- **One self-extracting file.** Publish with `PublishSingleFile`, self-contained, and both
  `IncludeNativeLibrariesForSelfExtract` and `IncludeAllContentForSelfExtract` (keep the second, though the SDK
  warns about it): each download is one program with Avalonia's native libraries inside.
- **`--version` doesn't open a window.** CI runs it to check the packed program starts; on Windows it borrows the
  starting console with `AttachConsole(-1)`, since this is a WinExe.
