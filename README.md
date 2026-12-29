> **[Nightfall Cortex has moved to its new home →](https://github.com/clivendon/Nightfall-Cortex)**
> This repository stays online for existing downloads and Android update checks.

<p align="center"><img src="community/brand/lockup.svg" width="424" alt="Nightfall Relay"></p>

<p align="center"><strong>Start a task on your PC. Check on it from your phone.</strong><br>Talk or type, use a local model or a cloud provider, and pick up the same conversation on Android.</p>

## Start here

**Install Nightfall Relay on your computer first.** Choose your download below. You can skip the green Code button and the source files above.

<p align="center">
<a href="https://github.com/clivendon/Nightfall-Relay/releases/download/nightfall-v1.1.27/Nightfall-Relay-Windows-x64.zip"><img src="community/brand/download-windows.svg" alt="Download for Windows" width="255"></a>
<a href="https://github.com/clivendon/Nightfall-Relay/releases/download/nightfall-v1.1.27/Nightfall-Relay-Linux-x64.tar.gz"><img src="community/brand/download-linux.svg" alt="Download for Linux" width="255"></a>
<a href="https://github.com/clivendon/Nightfall-Relay/releases/download/sable-android-v0.2.21/Nightfall-Relay.apk"><img src="community/brand/download-android.svg" alt="Get the experimental Android app" width="255"></a>
</p>

**Experimental downloads** · Desktop 1.1.27 for x64 PCs · Android 0.2.21 for Android 8 and up

The desktop installers are unsigned. Native Windows testing is pending. The Android app is signed and needs a paired computer. [Desktop checksums](https://github.com/clivendon/Nightfall-Relay/releases/tag/nightfall-v1.1.27) · [Android checksums](https://github.com/clivendon/Nightfall-Relay/releases/tag/sable-android-v0.2.21)

### Windows 10 or 11

1. Open **Downloads**. Right-click **Nightfall-Relay-Windows-x64.zip** and choose **Extract All → Extract**.
2. Open the new folder. Double-click **Install.cmd**. Windows may show the file as **Install**. Press **Y** then **Enter** for a desktop shortcut, or just **Enter** to skip it.
3. When setup says **Installed**, open the Start menu and choose **Nightfall Relay**. The separate **Nightfall Relay Connect** shortcut is for pairing and account setup.

[Windows help](community/install/windows/README.md) · [Send your first message](#send-your-first-message)

### Linux

1. Extract **Nightfall-Relay-Linux-x64.tar.gz**. Open the folder containing **install.sh**.
2. Right-click an empty space in that folder, choose **Open Terminal Here** and run `bash install.sh`.
3. Open **Nightfall Relay** from the application menu. You can also run `~/.local/bin/larpcode-community`.

[Linux help](community/install/linux/README.md) · Requires 64-bit x86 Linux with glibc, Bash and Python 3.8 or later.

## Send your first message

You can type immediately after choosing a model. The microphone, phone setup and developer tools are optional.

1. Use the **arrow keys** to highlight **Choose a free cloud model** and press **Enter**. Pick a model labeled **OpenCode · free** if available. Already at a chat prompt? Type `/cloud` and press **Enter**.
2. Type **Give me three ideas for a ten-minute dinner** and press **Enter**. Once you see a reply, setup is complete. You can stop here.
3. To reopen a chat, type `/sessions`. To revisit setup, type `/setup`.

Nightfall Relay requires no subscription. Cloud providers set their own prices, limits and sign-in requirements. If the list is empty or you hit a free usage limit (error 429), wait for the limit to reset or follow the local setup below. Once the turn ends, use `/local` in the same chat and ask Nightfall to continue from the last completed step.

## Run a model on your PC

This step is optional. Install and start [Ollama](https://ollama.com/download). In Nightfall, choose **Set up local models** or type `/local` in chat. Select **Download a local model** and choose **Qwen 3 · 4B** for a first download of about 2.5 GB. After the download, select the model and try a message.

[Choose a model](community/MODELS.md) · [Set up two GPUs](community/MODELS.md#set-up-two-devices)

To switch models, wait for the current task to finish and resolve any pending requests. Type `/local` or `/cloud` in the same chat.

> **Check the destination before sending.** A cloud provider can receive earlier messages, attachments and tool results. Keep private work in a separate local chat. Tools and integrations can still use the internet.

## Add your Android phone

1. [Download the Android app](https://github.com/clivendon/Nightfall-Relay/releases/download/sable-android-v0.2.21/Nightfall-Relay.apk). If you already have an earlier version, tap **Update**. Keep it installed to preserve pairing. Older versions need this one manual download after the rename.
2. Open **Nightfall Relay Connect** on your PC. Choose **1** and review the remote access prompt.
3. On Android, tap **Scan pairing QR**, scan the code on your PC and confirm the computer name. Open **Chats**.

Keep your PC awake and your pairing code private. A paired phone can run tasks with your account’s permissions. [Pairing help](community/android/README.md) · [Revoke access](community/PHONE.md#disconnect-or-revoke-access)

## What to try next

| I want to… | Start here |
| --- | --- |
| Dictate a message | Press **F9**. [Voice controls](community/voice/docs/controls.md) |
| Have two models review a task | Type `/swarm`. [How Swarm works](community/GUIDE.md#get-a-second-opinion-with-nightfall-swarm) |
| Check or stop the background server | [Find the tray icon](community/GUIDE.md#control-nightfall-beside-the-clock) |
| Connect email or calendars | [Set up read-only Google access](community/integrations/README.md) |

## Updating your PC

Before updating, finish active tasks, close the chat window, stop the server and quit the tray if you use it. Earlier Echo and Community installations keep their chats and settings. Some commands and folders still use `larpcode-community` so upgrades find the same profile. A separate upstream installation keeps its own data. See the [Linux rollback guide](community/install/linux/README.md) or [Windows installer guide](community/install/windows/README.md).

This repository excludes personal profiles, recordings, credentials and model weights. Voice setup downloads additional assets with [separate licenses](community/voice/docs/audio-assets.md), including models limited to noncommercial use. Review [voice privacy](community/voice/SECURITY.md) before enabling hands-free actions.

## Development

Nightfall Relay is an independent fork of [Tazmyan/LarpCode v1.1.1](https://github.com/Tazmyan/LarpCode/tree/v1.1.1), built on OpenCode. Follow the [build guide](community/BUILD.md) to compile and package the fork. See the [license](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).
