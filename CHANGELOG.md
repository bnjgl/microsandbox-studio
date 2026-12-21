# Changelog

## 0.3.0

- Update to [Microsandbox 0.8.5](https://github.com/superradcompany/microsandbox/releases/tag/v0.8.5).
- Secrets are kept in your system's keychain. Their values can no longer be shown; enter a new value to change one.
- When you restore a snapshot, enter the values of its secrets again.
- Sandboxes from earlier versions keep working. To move their secrets to the keychain, run `msb secret migrate`.
- A sandbox that still has snapshots from an earlier version cannot take new ones. Remove the old snapshots first with `msb snapshot remove <sandbox>`.

## 0.2.0

- Take snapshots of a sandbox on its card, and delete them again.
- Restore a snapshot into a new sandbox. You can choose a new network and new folders for it.
- Deleting a sandbox also deletes its snapshots.
- Upload files from your computer into a running sandbox.

## 0.1.1

- Update to [Microsandbox 0.7.16](https://github.com/superradcompany/microsandbox/releases/tag/v0.7.16).
- Requires macOS 14 or later, like Microsandbox 0.7.16.

## 0.1.0

- First release.
