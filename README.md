# Sivate Releases

    Official compiled releases and in-app updates for **Sivate** — a private, direct, end-to-end encrypted desktop messenger for sharing messages, links, and files across Windows and macOS.

    ## Downloads
    Grab the latest build from **[Releases](../../releases/latest)**:
    - **Windows:** `Sivate.exe`
    - **macOS (Apple Silicon M1–M4):** `Sivate-mac-AppleSilicon.zip`
    - **macOS (Intel):** `Sivate-mac-Intel.zip`

    ## First-Time Launch (Unsigned Private App)
    - **Windows:** Click **More info → Run anyway** if SmartScreen prompts.
    - **macOS:** Unzip `Sivate.app`, then run once in Terminal:
      ```bash
      xattr -cr ~/Downloads/Sivate.app && codesign --force --deep -s - ~/Downloads/Sivate.app

  Future updates install and sign automatically via Check for updates inside Sivate.
