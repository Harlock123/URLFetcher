# URL Fetcher

A cross-platform desktop application built with .NET 10 and Avalonia UI that downloads images from web pages.

## Features

- Enter any URL to scan for images
- Extracts images from both `<a href>` links and `<img src>` tags
- Supports common image formats: JPG, JPEG, PNG, BMP, GIF, WEBP, TIFF, ICO
- Select a local folder to save downloaded images
- Automatically renames duplicate files with numeric suffixes (image_1.png, image_2.png, etc.)
- Progress bar and status updates during download
- Cancel downloads in progress
- Cross-platform: runs on Windows, macOS, and Linux, with its own icon on each

## Install

Download from the [latest release](https://github.com/Harlock123/URLFetcher/releases/latest): one download per system, with everything inside (no .NET to install).

- **Windows** (`win-x64`, `win-arm64`, `win-x86`): unzip and run `URLFetcher.exe`.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar and open `URLFetcher.app` (drag it to Applications if you like). It isn't signed with an Apple developer ID, so the first time macOS won't open it ("Apple could not verify URLFetcher is free of malware"): choose **Done**, then open **System Settings › Privacy & Security**, scroll down to the note about URLFetcher and click **Open Anyway** (and **Open Anyway** again, with your password). After that it opens like any other app. If macOS says instead that it "is damaged and can't be opened", it isn't: in Terminal, in the folder the app is in, clear the download mark once, then open it:
  ```bash
  xattr -dr com.apple.quarantine URLFetcher.app
  ```
- **Linux** (`linux-x64`, `linux-arm64`, `linux-arm`): untar and run `./URLFetcher`. To put it in the app launcher with its icon, run `./URLFetcher install-desktop` once (`./URLFetcher uninstall-desktop` takes it out).

Run `URLFetcher --version` (or `-v`) to see which version you have.

## Building from source

Needs the .NET 10 SDK.

```bash
dotnet build
dotnet test
```

## Running

```bash
dotnet run --project URLFetcher/
```

## Usage

1. Enter a URL in the text box
2. Click "Browse..." to select a download folder
3. Click "Download All Links" to start downloading images
4. View progress and downloaded files in the list below

## Dependencies

- [Avalonia](https://avaloniaui.net/) - Cross-platform UI framework
- [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) - MVVM helpers
- [HtmlAgilityPack](https://html-agility-pack.net/) - HTML parsing

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

Lonnie Watson
