# PRamatic Releases

Download PRamatic for macOS, Windows, and Linux from the [latest release](https://github.com/techpool/pramatic-releases/releases/latest) or [pramatic.app](https://pramatic.app).

| Platform | Installer | Requirements |
| --- | --- | --- |
| macOS | [Universal DMG](https://github.com/techpool/pramatic-releases/releases/latest/download/PRamatic.dmg) | macOS 13+, Apple silicon or Intel |
| Windows | [x64 installer](https://github.com/techpool/pramatic-releases/releases/latest/download/PRamatic-windows-x64-setup.exe) | Windows 10 1809+, WebView2 installed automatically if needed |
| Linux | [x64 AppImage](https://github.com/techpool/pramatic-releases/releases/latest/download/PRamatic-linux-x64.AppImage) or [Debian package](https://github.com/techpool/pramatic-releases/releases/latest/download/PRamatic-linux-x64.deb) | Ubuntu 22.04 or a compatible desktop; Secret Service for saved API keys |

The Mac build is Developer ID signed and notarized. The Windows installer is not Authenticode signed and may show an unknown-publisher or SmartScreen prompt. Updates for Mac, Windows, and Linux AppImage are cryptographically signed. Debian installations update by installing the new `.deb`.

Codex is bundled, and PRamatic selects the newest usable installed or bundled version unless a custom path is configured. Git, GitHub CLI, and Claude remain separate installations. Windows uses native CLIs; WSL installations are separate. Windows/Linux ARM64 packages are not included.

Each release includes SHA-256 checksums, update signatures, and third-party notices.
