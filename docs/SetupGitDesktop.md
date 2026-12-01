# Set up GitDesktop on a new machine

Steps to run the fork's `GitDesktop.exe` on a fresh Windows machine, with the
GitHub account switching automatically by folder (`D:\Github`, `D:\GAXON`,
`D:\A_Me`). Build details are in [README.md](README.md) (scratch notes) and
[CONTRIBUTING.md](../CONTRIBUTING.md).

## How the account switching works

Two layers, and both must be set up:

1. **Git** picks the identity and the credential per folder, through `includeIf`
   blocks in `~/.gitconfig`. Each folder's include file sets `user.name`,
   `user.email` and `credential.https://github.com` `username`.
2. **GitDesktop** (Settings → General → "Switch GitHub account to match the
   repository", on by default) reads that `credential.username` when a repo opens.
   If `gh` already holds an account with that login and it is not the active one,
   the app switches to it and shows a toast.

The app only switches to accounts that `gh` is already signed in to. It does
nothing when the repo pins no username, the account is already active, `gh` does
not know the account, or the setting is off. The switch applies to `gh`
everywhere, not per repo, so with two repos open in two windows the last one
opened wins.

## 1. Install the prerequisites

```powershell
winget install --id Git.Git
winget install --id GitHub.cli
winget install --id Git.Git-LFS      # only if you use LFS repos
```

Restart the terminal afterwards so the new PATH entries are picked up. Windows 11
already includes the WebView2 runtime that GitDesktop needs. On Windows 10, install
the Evergreen WebView2 runtime from Microsoft first.

Git for Windows ships Git Credential Manager, which stores one credential per
username. That is what lets two accounts coexist for `github.com`.

## 2. Create the folders

```powershell
New-Item -ItemType Directory -Force D:\Github, D:\GAXON, D:\A_Me
```

Clone every repo under the folder that matches its account. The folder decides the
identity, so a repo cloned to the wrong folder commits and pushes as the wrong
person.

## 3. Create one include file per folder

Placeholders: `<login>` is the GitHub username, `<name>` and `<email>` the commit
identity for that account.

`D:\Github\.gitconfig-personal`

```ini
[user]
    name = <name>
    email = <email>
[credential "https://github.com"]
    username = <personal-login>
```

`D:\GAXON\.gitconfig-guideaxon`

```ini
[user]
    name = <name>
    email = <email>
[credential "https://github.com"]
    username = <guideaxon-login>
```

`D:\A_Me\.gitconfig-work`

```ini
[user]
    name = <name>
    email = <email>
[credential "https://github.com"]
    username = <work-login>
```

The `credential` block in the work file matters. On the current machine
`D:\A_Me\.gitconfig-work` has no `username` line, so opening a repo there does not
trigger a switch and pushes can use whichever account is active. Add it here.

## 4. Wire them into `~/.gitconfig`

Edit `C:\Users\<you>\.gitconfig`:

```ini
[core]
    longpaths = true
    autocrlf = true

[includeIf "gitdir/i:D:/Github/**"]
    path = D:/Github/.gitconfig-personal

[includeIf "gitdir/i:D:/GAXON/**"]
    path = D:/GAXON/.gitconfig-guideaxon

[includeIf "gitdir/i:D:/A_Me/**"]
    path = D:/A_Me/.gitconfig-work

[credential "https://github.com"]
    # No username here: each include above sets it.
```

Rules that bite:

- Use forward slashes and a trailing `/**` in `gitdir/i:`. The `/i` makes the match
  case-insensitive, which Windows needs (`D:\GAXON` and `D:\GAxon` are the same
  folder).
- Do not set `user.email` or `credential.username` at the top level of the global
  file, or it applies to every folder that has no include.
- Add the same `includeIf` for any other tree you keep repos in (for example a
  vault folder).
- Keep the credential-helper lines from the old machine's `[credential]` section.
  Copying the whole `.gitconfig` over is simplest, then fix drive letters if they
  differ.

## 5. Sign in to every account in `gh`

Run once per account. The browser flow lets you pick which GitHub user to
authorize:

```powershell
gh auth login -h github.com -p https -w
gh auth login -h github.com -p https -w   # second account
gh auth login -h github.com -p https -w   # third account
gh auth refresh -h github.com -s workflow # only if you dispatch workflows
gh auth status
```

`gh auth status` should list all three accounts. The login names must match the
`username` values from step 3 exactly (case does not matter). A mismatch means the
app silently skips the switch.

## 6. Install GitDesktop

Prefer the installer over copying the bare exe, because it also registers the app
for uninstall and puts it in the Start menu:

- `GitDesktop_<version>_x64-setup.exe` from
  `src-tauri\target\release\bundle\nsis\` on the build machine.

A bare `gitdesktop.exe` from `src-tauri\target\release\` also runs if you only copy
the file, as long as WebView2 is present. It is unsigned, so SmartScreen may ask you
to confirm the first launch.

The fork has no release feed, so the app will not auto-update. To update, build a
new installer and run it over the existing install. Settings and keychain entries
live outside the install folder and survive that.

## 7. Configure the app

1. Open GitDesktop and add a repo from each folder (**Open** or drag the folder in).
2. Settings → General: confirm "Switch GitHub account to match the repository" is
   on.
3. Settings → AI (optional): pick the provider. LM Studio and Unsloth are local
   providers with a server URL field (`http://localhost:1234` and
   `http://localhost:8888` by default) and need no API key. Provider keys for
   Anthropic and OpenAI are entered here and stored in the OS keychain, so they do
   not transfer with the exe. Enter them again on the new machine.

## 8. Verify

From a terminal, check what Git resolves in each folder:

```powershell
git -C D:\Github\some-repo config --get-urlmatch credential.username https://github.com
git -C D:\GAXON\some-repo  config --get-urlmatch credential.username https://github.com
git -C D:\A_Me\some-repo   config --get-urlmatch credential.username https://github.com
git -C D:\GAXON\some-repo  config user.email
```

Each should print the login or email for that folder's account. This is the same
command the app runs, so if it prints the right login the app will switch.

Then in the app, open a repo from each folder in turn. When the account changes you
get a "GitHub account switched to `<login>`" toast, and `gh auth status` shows the
new active account.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| No toast, account does not change | `git config --get-urlmatch` printed nothing: the include path is wrong, the folder is not under the `gitdir/i:` pattern, or the include has no `credential.username`. Fix the include, reopen the repo. |
| Printed login, still no switch | `gh` does not hold that account. Run `gh auth login` for it and check `gh auth status`. |
| Toast on every repo open | The account matches but the switch fails. The error toast shows what `gh` reported. Run `gh auth switch -u <login>` in a terminal to see the same failure. |
| Push asks for a password or uses the wrong account | Git Credential Manager has no entry for that username yet, or the repo remote uses SSH. Push once and sign in when prompted, or use HTTPS remotes. |
| Commit shows the wrong email | The repo is outside the `includeIf` folders. Move it or add another `includeIf`. |
| App window is blank | WebView2 runtime missing. Install it, restart the app. |
