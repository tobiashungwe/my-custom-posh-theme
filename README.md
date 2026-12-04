# my-custom-posh-theme

A custom theme for [oh-my-posh](https://ohmyposh.dev), plus the PowerShell profiles that use it.

- Theme: [`Theme/tobiashungwe.omp.json`](Theme/tobiashungwe.omp.json)

## Profiles

Both profiles install any missing module from PowerShell Gallery on first use, so they work on a fresh machine. They also load Terminal-Icons and the Chocolatey helpers right after the prompt appears instead of before it, which keeps startup fast.

| | [`profile.md`](profile.md) | [`profile-v3.md`](profile-v3.md) |
|---|---|---|
| Theme | This repo's custom theme | The built-in oh-my-posh theme |
| [z](https://www.powershellgallery.com/packages/z) (jump to visited folders) | Yes | No |
| Needs internet | Only the first time, to download the theme | No |

**`profile.md`** is the main profile. It downloads the theme once, saves it to `%LOCALAPPDATA%\oh-my-posh\`, and checks for a newer version in the background once a day. If the download fails, it gives up after 2 seconds and uses the default theme for that session. To pick up a theme change immediately, delete the saved file and open a new terminal.

**`profile-v3.md`** is a lighter version: the default theme and no `z`.

## Install

You need [oh-my-posh](https://ohmyposh.dev/docs/installation/windows) installed and a [Nerd Font](https://www.nerdfonts.com) set as your terminal font.

1. Open your profile: `notepad $PROFILE` (create the file if it doesn't exist).
2. Paste in the PowerShell code from `profile.md` or `profile-v3.md`, without the ```` ``` ```` lines.
3. Open a new terminal.
