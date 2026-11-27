# nits downloads

nits is a desktop app for reviewing pull requests with AI. It walks you
through each PR in the order the code runs, explains every change, and
runs review agents that draft comments for you to approve. It works with
GitHub, GitLab and Bitbucket, and runs on your own Claude or ChatGPT plan.

This repository only holds the installers. Get the newest version from
[Releases](../../releases/latest).

| Platform | File |
| --- | --- |
| macOS (Apple Silicon and Intel) | `nits-mac.dmg` |
| Windows 10 and 11 (64-bit) | `nits-setup.exe` |
| Linux (64-bit) | `.deb` for Debian and Ubuntu, `.AppImage` for anything else |

On macOS the app isn't notarized yet: the first time, right-click it and
choose Open. On Windows, SmartScreen may warn about an unknown publisher:
choose More info, then Run anyway.

On Linux, install the `.deb` with `sudo apt install ./nits_amd64.deb`, or
make the `.AppImage` executable and run it.
