<p align="center">
  <a href="https://codcel.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/codcel-io/codcel-calculation-engine/refs/tags/release-0.1.9/assets/codcel-logo-lockup-dark.svg">
      <img src="https://raw.githubusercontent.com/codcel-io/codcel-calculation-engine/refs/tags/release-0.1.9/assets/codcel-logo-lockup.svg" alt="Codcel" width="300">
    </picture>
  </a>
</p>

<h3 align="center">Run your calculation engine in production. Not in a spreadsheet.</h3>

<p align="center">
  Codcel turns mission-critical Excel models, and the VBA functions inside them,<br>
  into tested, production-grade Rust, Java, Python, C#, Go and more.<br>
  Your experts keep Excel. Your engineers get real code they own.
</p>

<p align="center">
  <a href="https://github.com/codcel-io/codcel-app/releases/latest"><b>Download Codcel Desktop</b></a> ·
  <a href="https://codcel.io/en/quickstart">Quick start</a> ·
  <a href="https://docs.codcel.io/">Docs</a> ·
  <a href="https://codcel.io/en/pricing">Pricing</a> ·
  <a href="https://codcel.io">codcel.io</a>
</p>

<p align="center">
  <a href="https://codcel.io">
    <img src="https://codcel.io/images/codcel_business_hero.webp" alt="An Excel pricing model on a laptop becomes a running Rust pricing service with passing tests" width="820">
  </a>
</p>

# Codcel Desktop: Downloads

  This repository hosts the **official binary releases** of Codcel Desktop for macOS, Windows, and Linux. Free for personal use.

  ---

  ## 🚀 Latest Downloads

  ### Windows
  - 👉 [Download x64](https://github.com/codcel-io/codcel-app/releases/tag/release-0.2.1)

  ### Linux
  - 👉 [Download x64 (AppImage, .deb or .rpm)](https://github.com/codcel-io/codcel-app/releases/tag/release-0.2.1)

  ### macOS
  - 👉 [Download for Apple Silicon (M1/M2/M3/M4..)](https://github.com/codcel-io/codcel-app/releases/tag/release-0.2.1)
  - 👉 [Download for Intel](https://github.com/codcel-io/codcel-app/releases/tag/release-0.2.1)

  📝 See [RELEASES.md](./RELEASES.md) for what's new in each version.

  ---

  ## 🚀 Quick Start

  1. Download Codcel Desktop
  2. Open the application
  3. Load your Excel file
  4. Click “Generate”

  Your code is ready in seconds.

  ---

  ## 📦 About This Repository

  This repository contains **only the official Codcel Desktop binaries**.

  For source code and other components, see:
  👉 https://github.com/codcel-io

  ---

  ## About Codcel

  Codcel instantly transforms complex Excel spreadsheets into clean, maintainable source code and fully functional application scaffolds.

  It is designed for developers, analysts, financial modelers, and organisations that rely on Excel for business-critical logic and want to
  migrate that logic into real software systems.

  Codcel generates:

  - Calculation libraries
  - REST APIs
  - MCP servers
  - UI scaffolds
  - Documentation
  - Infrastructure templates

  —all from your Excel workbook.

  ---

  # Installation Instructions

  ## Windows (x64)

  Windows SmartScreen may show a warning if the application is not signed.

  ### Windows Installation Steps

  1. Download the `.exe` installer.
  2. Double-click to run it.
  3. If Windows shows a SmartScreen warning:
     - Click **More info**
     - Then click **Run anyway**

  Codcel Desktop will install and can be launched from the Start Menu.

  ---

  ## Linux (x86_64)

  
  Codcel Desktop is available as a `.deb` package (Ubuntu, Debian, Linux Mint), an `.rpm` package (Fedora, RHEL,
  openSUSE) and an `.AppImage` (most other distributions). It needs a recent distribution, such as Ubuntu 22.04 or
  later, Debian 12 or later, or Fedora 37 or later, because it uses WebKitGTK 4.1 and OpenSSL 3.

  ### Ubuntu / Debian (.deb)

  1. Download `codcel_0.2.1_amd64.deb`.
  2. Install it. Run these in a terminal from the folder that contains the file:

     ```bash
     sudo apt update
     sudo apt install ./codcel_0.2.1_amd64.deb
     ```

     `apt` also installs the libraries Codcel needs (such as WebKitGTK) if they're missing. Keep the `./` in front
     of the file name: without it, `apt` searches its online repositories for a package called
     `codcel_0.2.1_amd64.deb` and fails.

     Don't use `sudo dpkg -i`: it installs the package without its libraries. If you already did, run
     `sudo apt install -f` to add them.

  3. Start **Codcel** from your applications menu, or run `codcel` in a terminal.

  To uninstall: `sudo apt remove codcel`

  ### Fedora / RHEL / openSUSE (.rpm)

  1. Download `codcel-0.2.1-1.x86_64.rpm`.
  2. Install it from the folder that contains the file. Your package manager also installs the libraries Codcel
     needs (such as WebKitGTK) if they're missing:

     ```bash
     sudo dnf install ./codcel-0.2.1-1.x86_64.rpm      # Fedora, RHEL, Rocky, AlmaLinux
     sudo zypper install ./codcel-0.2.1-1.x86_64.rpm   # openSUSE
     ```

     On RHEL, Rocky and AlmaLinux, enable [EPEL](https://docs.fedoraproject.org/en-US/epel/) first: it provides
     `libxdo`.

  3. Start **Codcel** from your applications menu, or run `codcel` in a terminal.

  To uninstall: `sudo dnf remove codcel` (or `sudo zypper remove codcel` on openSUSE)

  ### Other distributions (.AppImage)

  1. Download `codcel_0.2.1_x86_64.AppImage`.
  2. Make it executable and run it:

     ```bash
     chmod +x codcel_0.2.1_x86_64.AppImage
     ./codcel_0.2.1_x86_64.AppImage
     ```

  AppImages need FUSE 2, which newer distributions no longer install by default. If the AppImage fails with an error
  mentioning `libfuse.so.2`, install it: `sudo apt install libfuse2t64` on Ubuntu 24.04 and later, or
  `sudo apt install libfuse2` on Ubuntu 22.04.

  ### Troubleshooting

  If Codcel doesn't start, run `codcel` (or the AppImage) from a terminal to see the error. A message such as
  `error while loading shared libraries: libwebkit2gtk-4.1.so.0` or `libxdo.so.3` means a library is missing. The
  `.deb` and `.rpm` packages install these for you when installed with `apt`, `dnf` or `zypper` as shown above; for the
  AppImage, install WebKitGTK 4.1 and libxdo with your distribution's package manager.

  ---

  ## macOS

  Codcel Desktop is not yet signed with an Apple Developer ID or notarized by Apple, so macOS blocks it the first time you
  open it. The app itself is fine: you only need to tell macOS once that you trust it.

  ### macOS Installation Steps

  1. Download the appropriate `.dmg` file (Apple Silicon or Intel).
  2. Open the `.dmg` and drag **Codcel.app** to **Applications**.
  3. Open **Codcel** from **Applications**. If macOS blocks it, follow the steps below for the message you see.

  #### “Codcel” is damaged and can’t be opened. You should move it to the Bin.

  This is the usual message on Apple Silicon Macs. The app is **not** damaged: macOS shows this for any downloaded app that
  isn't notarized. There is no “Open Anyway” button for this message, so you need to use Terminal:

  1. Click **Cancel** (not “Move to Bin”).
  2. Open **Terminal** (Applications → Utilities → Terminal).
  3. Paste this command and press Return:

     ```bash
     xattr -dr com.apple.quarantine /Applications/Codcel.app
     ```

  4. Open **Codcel** again. It will now start normally.

  The command removes the “downloaded from the internet” flag that your browser added to the app. It doesn't change any
  security settings on your Mac.

  #### “Codcel” Not Opened / Apple could not verify “Codcel” is free of malware

  1. Click **Done** (not “Move to Bin”).
  2. Open **System Settings → Privacy & Security**.
  3. Scroll down to the **Security** section. Below “Allow applications from” you'll see a message that “Codcel” was
     blocked, with an **Open Anyway** button. (It only appears for about an hour after you tried to open the app. If you
     don't see it, open the app again first.)
  4. Click **Open Anyway** and enter your Mac password if asked.
  5. Click **Open Anyway** in the dialog that follows.

  Alternatively, the Terminal command in the previous section works for this message too.

  After either fix, macOS remembers your choice and you can launch Codcel normally. You'll need to repeat it after
  installing a new version.

  ### Keychain Access Prompt on Updates

  Codcel Desktop securely stores your login credentials in the macOS Keychain — the same built-in system that Safari, Mail, and other macOS apps
  use to keep your passwords safe. The keychain entry is named **"Codcel"**.

  When you install a new version of Codcel Desktop, macOS may ask you to re-authorize the app to access your saved login credentials. This is
  standard macOS security behavior — it happens because each new build has a slightly different code signature, so macOS confirms that you're
  happy for the updated app to read your stored credentials.

  You'll see a prompt like this:

  ![Keychain access prompt](docs/images/mac-os-1.png)

  Simply enter your Mac login password and click **Always Allow**. You may see the prompt a second time — just repeat the same steps:

  ![Keychain access prompt (second)](docs/images/mac-os-2.png)

  After that, Codcel Desktop will work normally without any further prompts until the next update.

  > **Note:** Once Codcel Desktop is signed with an Apple Developer certificate, this keychain prompt will no longer appear on updates. Until

  ---
  
  ## Policies & Terms
  
  Before using Codcel Desktop or any generated code, please review our:
  
  - Terms of Service  
  - Privacy Policy  
  - Cookie Policy  
  
  These are available at 👉 https://codcel.io
