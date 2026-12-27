# R3 Code builds

The built files of [R3 Code](https://r3code.it), an unofficial fork based on the T3 Code source code. This repository holds releases only. It has no source code and takes no issues.

- **Download:** <https://r3code.it/download>. On Linux we recommend the AppImage, because it updates itself. So does the Windows app.
- **Guides:** <https://r3code.it/docs>
- **The `r3` command on Linux (x86-64):** `curl -fsSL https://r3code.it/install.sh | sh`
- **The `r3` command on Windows (x86-64), in PowerShell:** `irm https://r3code.it/install.ps1 | iex`

R3 Code is in testing. Builds exist for Linux and Windows on x86-64. The Windows app is not signed yet, so Edge and Windows warn about it: [what to click](https://r3code.it/docs/install#windows).

Each release holds the desktop app as an AppImage, a `.deb`, an `.rpm` and a Windows installer, the `r3` command as an archive for each system, and `SHA256SUMS` for all of them. The install commands and the app's own updater read them from here.

R3 Code is not affiliated with, endorsed by, or maintained by T3 Tools, Inc. The builds are handed out under the MIT license in [LICENSE](./LICENSE).
