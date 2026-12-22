# DevBoxMobile Privacy Policy

Last updated: December 22, 2026

DevBoxMobile does not collect, sell, or transmit personal information to the
developer. Server profiles, request history, preferences, and task history are
stored on the device. On iOS, credentials and private keys are stored in Apple
Keychain. On Android, saved passwords and SSH private keys are encrypted locally
with AES-GCM using a key held in Android Keystore. Saved command bookmarks and
database profiles and queries are also encrypted on Android. Saving database
passwords is optional. The app does not include advertising or
developer-operated analytics services.

The app connects only to servers, service providers, and identity providers
that the user explicitly configures. Those services process data under their
own policies. Apple may process diagnostics, purchases, and TestFlight feedback
according to the user's Apple settings and Apple's privacy policy.
Google Play, Android and device vendors may process installation, diagnostics
and testing information under their own policies and the user's settings.

Local discovery looks for services on the user's network. The Android app does
not automatically save discovered servers. An optional Android foreground
notification allows users to manage and disconnect active connections; it does
not guarantee survival after process termination.

## Files and backups

### Coding-agent conversations (iOS and macOS)

When you send a coding task, DevBox transports the message over SSH to Codex or
Claude Code on your selected server. The agent may send messages, project
context, and tool results to its provider according to that CLI's configuration
and the provider's policies. DevBox does not receive or copy the CLI's provider
login credentials. SSH credentials continue to use the app's existing Keychain
handling.

Conversation transcripts, tool output, diffs, and remote session identifiers are
cached in the app's local Application Support directory, with owner-only file
permissions and iOS file protection. This directory is excluded from automatic
system backups. Remote CLI transcripts remain on the server under the CLI's
own retention settings. No conversation data is sent to the developer.

### Shell AI assistant (iOS and macOS)

When you use the optional Shell AI Assistant with an LLM API provider, your
prompt and (if enabled) recent terminal screen output are sent directly from
your device to the LLM provider or custom API endpoint you configured in
Settings. API keys are stored in Apple Keychain and are sent only to your
selected endpoint. When you choose a coding agent CLI already installed on your
SSH server (Codex, Claude Code, Antigravity, Pi Agent, Hermes Agent, or
OpenClaw), DevBox invokes that CLI over SSH in proposal-only mode using the
server's existing CLI configuration; prompts and terminal output are processed
by that CLI and its provider under their own policies. No prompts, terminal
output, or API keys are sent to the developer.

### Remote Desktop — RDP and VNC (iOS and macOS)

When you use optional Remote Desktop connections (RDP or VNC), your device
connects directly to the host you configure—either over a direct network
connection or through a loopback-only SSH tunnel relayed over your selected SSH
server. Profile metadata is stored locally on your device, and passwords are
stored in Apple Keychain. For RDP connections, server TLS/X.509 certificate
pins are stored locally per logical target. When clipboard sharing is enabled,
clipboard text is exchanged only between your device and the active remote
desktop session. No screen frames, input events, credentials, clipboard data, or
remote desktop traffic are sent to the developer.

### File transfers and server backups

Uploads, downloads, CSV exports and manual encrypted backups are stored in
locations chosen by the user. A selected cloud document provider may process
files according to its own policies. The developer cannot recover a manual
backup password. Exported files remain outside the app until the user deletes
them.

On iOS, optional iCloud backup uploads an AES-GCM encrypted archive to the user's
private iCloud database. Its key syncs through iCloud Keychain. Apple processes
this data under its own policies; the developer does not receive the backup.
On Android, automatic system backup is disabled. Automatic Google Drive backup
and cloud synchronization are not included in the current Android version.

## Deletion and support

Deleting the app removes its local app data. Keychain items may persist across
reinstallation and can be removed from DevBoxMobile's Credentials screen before
deleting the app.
Uninstalling the Android app removes its private local data. Uninstalling either
app does not remove exported files, cloud backups, remote files or remote tmux
sessions; users must remove those in their respective locations.

Privacy questions can be submitted through
[GitHub Issues](https://github.com/gavinz0228/mobile-dev-box-support/issues).
Issues are public. Do not include personal information, passwords, keys, tokens,
or private server details. For sensitive concerns, follow the support
repository's [security guidance](https://github.com/gavinz0228/mobile-dev-box-support/blob/main/SECURITY.md).
