# Fork history

What this fork (`guideaxon/GitDesktop`) changes relative to upstream
(`theBGuy/GitDesktop`). Use it as the checklist when syncing upstream, so the
customizations survive the merge.

- **Fork base:** `b5677e89` (2026-10-20, "fix(git,history,repository): close stale
  dialogs and guard squash operations (#577)"), app version 0.13.5. Everything
  before it is upstream history.
- **Fork commits:** 2 original customizations (GuideAxon, 2026-10-20), plus the
  browser-automation security hardening (customization 4) and the fork's own
  updater endpoint and signing key (customization 5).
- **Last upstream sync:** 2026-12-01, merge of `upstream/master` `08c3daad`
  ("update Rust TLS dependencies (#758)", v0.16.0, 89 upstream commits since the
  previous sync), made on branch `sync/upstream-2026-12-01` and merge commit
  `0f9586fc`. One textual conflict, in `RepositoryView.tsx` imports (see
  [Merge hotspots](#merge-hotspots)). The previous syncs merged `49197523`
  (v0.13.8, 2026-11-06) and `630e992e` (v0.13.7+).
- **Security review of the 2026-12-01 merge:** done before merging, over the whole
  diff (frontend, Rust process/exec, Rust network/files, capabilities, lockfiles,
  vendored agent tooling). No exfiltration, hidden endpoints or malicious code
  found. See [Security notes](#security-notes-2026-12-01-sync).
- Gathered from `git log` / `git show`, and the `upstream/*` refs are fetched now.

## Customizations

### 1. Local-server AI providers: LM Studio and Unsloth (`b9e2c5eb`)

Two new providers (`lm-studio`, `unsloth`) in the Provider dropdown for the
generation, review and security-audit pickers. Both speak the OpenAI-compatible
chat API, need no API key, and live at `<server>/v1`.

| Behavior | Detail |
| --- | --- |
| Default URLs | LM Studio `http://localhost:1234`, Unsloth `http://localhost:8888` (the Unsloth port is a guess; confirm it). A trailing `/` or `/v1` in the typed URL is tolerated. |
| Default model | Switching to LM Studio pre-fills `qwen/qwen3.6-35b-a3b`. Unsloth has none. |
| Auto-detect | Models come from `<server>/v1/models`, embedding models skipped. A blank model at run time uses the first listed model; LM Studio falls back to the Qwen id when the server is unreachable or lists nothing. |
| Host allow-list | A non-localhost URL goes through the existing Allowed hosts check and "Allow host" prompt. |
| Default provider | Unchanged (still Anthropic). |

Files:

- **New:** `src/lib/ai/local-server.ts` (`listLocalServerModels`,
  `resolveLocalModel`).
- **Edited, AI core:**
  - `src/lib/ai/providers.ts`: labels, `LocalServerProviderId`,
    `LOCAL_SERVER_DEFAULT_URLS`, `isLocalServerProvider`, `localServerApiRoot`,
    `MODEL_SUGGESTIONS`, and `isLocalProvider` now includes both.
  - `src/lib/ai/types.ts`: the two provider ids plus `lmStudioBaseUrl` /
    `unslothBaseUrl` on the AI settings.
  - `src/lib/ai/model-factory.ts`: `createOpenAI(...).chat(model)` branch for both.
  - `src/lib/ai/models.ts`: model listing branch.
  - `src/lib/ai/client.ts`: resolves the model through `resolveLocalModel` before
    `createModel`.
  - `src/lib/ai/context-budget.ts`: the two ids in the provider switch.
- **Edited, settings UI:** `src/features/settings/AiProviderSection.tsx`
  (`LocalServerConfig` URL field, "Auto-detect from server" placeholder, host-allow
  wiring and in-use hints for the new URLs).
- **Docs:** README bullet, `src/features/help/content.ts` guide entry, and a
  changelog fragment `changelog.d/added-lm-studio-unsloth-providers.md`. No site
  capability entry was added for this one.

### 2. Auto-switch the GitHub CLI account per repository (`b9e2c5eb`)

On opening a repo, read its `credential.username` for the GitHub host and, if
`gh` already holds that account and it isn't active, switch to it and show a toast.

- Reads the value with `git config --get-urlmatch`, so it matches what a push
  would use, including `includeIf` files.
- No-ops when no username is pinned, the account is already active, `gh` doesn't
  know the account, or the setting is off.
- The switch is global to `gh`, not per repo. A failed switch toasts an error on
  every repo open.
- Setting: "Switch GitHub account to match the repository" in Settings → General,
  on by default (`autoSwitchGhAccount`).

Files:

- **New:** `src/features/repository/useAutoSwitchGhAccount.ts`.
- **Edited, backend:** `src-tauri/src/github/pr.rs` (new
  `gh_repo_credential_username` command), `src-tauri/src/lib.rs` (registered in the
  invoke handler, next to `gh_switch_account`).
- **Edited, frontend:**
  - `src/features/repository/RepositoryView.tsx`: calls the hook.
  - `src/lib/git/api/accounts.ts`: `ghRepoCredentialUsername`.
  - `src/lib/settings/api.ts`: `autoSwitchGhAccount` type and default `true`.
  - `src/features/settings/GeneralSection.tsx`: the checkbox and help text.
- **Docs:** README, `src/features/help/content.ts`,
  `site/src/data/capabilities.ts` (5 lines), and a changelog fragment
  `changelog.d/added-auto-switch-gh-account.md`.

### 3. README edits (`ff3da8f0`, plus one uncommitted line)

Small README changes (7 insertions, 3 deletions). Re-check the Install section
after a merge, since upstream edits there too.

### 4. Browser-automation security hardening (2026-11-06)

Result of auditing this repo for stale or unsafe bundled browsers. GitDesktop is a
Tauri app on the system WebView2 and has no Playwright, Puppeteer, Remotion or
Electron dependency, so the changes are guardrails and docs, not dependency bumps.

| Change | Detail |
| --- | --- |
| Agent guide rules | A "Browser automation safety" section appended to `CLAUDE.md` and `AGENTS.md` (identical text): bundled Chromium only, `chromiumSandbox: true` set explicitly, never `--no-sandbox`, non-root containers, no weakening flags, CDP and debug-port rules, secrets out of git. |
| MCP config | `.mcp.json` runs `pnpm exec shadcn mcp` instead of `npx shadcn@latest mcp`. `shadcn` is already a devDependency, so the lockfile pins it and Renovate bumps it. Needs `pnpm install` first. |
| Agent Dockerfile starter | The commented Playwright example in `src-tauri/src/agent_sandbox.rs` now uses `playwright@<version>` (not `@latest`), says to keep the Chromium sandbox on, and says to install as root then switch back to `USER node`. A doc comment on `CUSTOM_DOCKERFILE_STARTER` records why. |
| Debug port note | `TROUBLESHOOTING.md`: close GitDesktop when finished with the WebView2 remote-debugging port. |

Files:

- **Edited:** `CLAUDE.md`, `AGENTS.md`, `.mcp.json`, `TROUBLESHOOTING.md`,
  `src-tauri/src/agent_sandbox.rs`.
- **New:** `changelog.d/changed-agent-dockerfile-starter-playwright.md`.

Audit findings left as they are:

- The vendored `impeccable` skill passes `--no-sandbox` when `CI` is set
  (`.claude/skills/impeccable/scripts/detector/engines/browser/detect-url.mjs`, and
  the `.agents/` copy). Puppeteer is not installed and the scan targets the user's
  own dev server. Left alone because `skills-lock.json` tracks the vendored files.
- `pnpm audit --prod` findings are all reached only through the `shadcn` CLI or the
  site RSS package (see the 2026-12-01 notes below), not the shipped app.
- No committed credentials, Dockerfiles, deep-link WebViews or capability changes
  were found in this repo or in the upstream commits merged on 2026-11-06.

### 5. Own updater endpoint and signing key (2026-12-01)

Upstream's `tauri.conf.json` pointed the updater at
`theBGuy/GitDesktop/releases/latest/download/latest.json` and trusted upstream's
public key. A fork install would therefore be offered upstream's next release,
validly signed, and replace the fork's customizations. Both are now the fork's own.

| Change | Detail |
| --- | --- |
| Endpoint | `plugins.updater.endpoints` is `https://github.com/guideaxon/GitDesktop/releases/latest/download/latest.json`. |
| Public key | `plugins.updater.pubkey` is the fork key's `.pub` contents (key id `75F422B8040951EA`). Upstream's was `CD6FB5B8235C4C3E`. |
| Private key | `%USERPROFILE%\.tauri\gitdesktop-fork.key`, password in `gitdesktop-fork.key.password` beside it, both restricted to the owning user. Never in the repo. Back both up (password manager): a lost key means every installed copy must be reinstalled by hand. |

Files: `src-tauri/tauri.conf.json` only.

Signing a build (the signing step fails with "A public key has been found, but no
private key" if the variables are missing; the installers are still written):

```powershell
$env:TAURI_SIGNING_PRIVATE_KEY_PATH = "$env:USERPROFILE\.tauri\gitdesktop-fork.key"
$env:TAURI_SIGNING_PRIVATE_KEY = Get-Content -Raw $env:TAURI_SIGNING_PRIVATE_KEY_PATH
$env:TAURI_SIGNING_PRIVATE_KEY_PASSWORD = Get-Content -Raw "$env:USERPROFILE\.tauri\gitdesktop-fork.key.password"
pnpm tauri build
```

This writes `GitDesktop_<version>_x64-setup.exe.sig` next to the NSIS installer.
Publishing a release needs three assets: the installer, its `.sig`, and a
`latest.json` (`version`, `notes`, `pub_date`, and `platforms."windows-x86_64"` with
`signature` = the `.sig` contents and `url` = the installer's release-asset URL).
The updater follows `releases/latest`, which GitHub resolves from the newest
non-draft, non-prerelease release regardless of tag name.

Consequences:

- Builds made before this change carry upstream's key and endpoint. They can never
  update to a fork-signed release and must be reinstalled once by hand.
- Upstream's `.github/workflows/release.yml`, `scripts/release.mjs` and the
  `homebrew` workflow still reference upstream and its secrets. They are unused in
  the fork: release locally with a tag that does not start with `v` (for example
  `gaxon-0.16.0`), since any pushed `v*` tag starts the multi-platform workflow.
- MSI installs never auto-update (the manifest offers NSIS only).

## Merge hotspots

Files both sides are likely to touch, ordered by conflict risk. Resolve by keeping
upstream's change and re-adding the fork lines listed above.

1. `src/lib/ai/providers.ts`, `types.ts`, `model-factory.ts`, `models.ts`,
   `client.ts`, `context-budget.ts`: every new upstream provider edits the same
   unions and switches. Upstream may add exhaustive `Record<AiProviderId, ...>`
   maps, which fail `tsc` until `lm-studio` and `unsloth` entries are added.
2. `src/features/settings/AiProviderSection.tsx` and `GeneralSection.tsx`.
3. `src/features/help/content.ts`, `README.md`, `site/src/data/capabilities.ts`.
4. `src-tauri/src/github/pr.rs` and `src-tauri/src/lib.rs` (the invoke handler
   list).
5. `src/lib/settings/api.ts`: settings type and defaults.
6. `src/features/repository/RepositoryView.tsx`: upstream edits the import block
   and moves components out. The 2026-11-06 sync conflicted on one line: keep
   upstream's `TabPanel` import and the fork's `useAutoSwitchGhAccount` import,
   in that sort order. The 2026-12-01 sync conflicted on the same block: keep the
   fork's import plus upstream's new `useNavLensSync` import.
7. `src-tauri/tauri.conf.json`: upstream bumps the updater block rarely, but any
   conflict must keep the fork's `pubkey` and `endpoints` (customization 5).
8. Security hardening files: the appended section at the end of `CLAUDE.md` and
   `AGENTS.md` (conflicts if upstream appends there too), `.mcp.json`,
   `TROUBLESHOOTING.md`, and the starter text in `agent_sandbox.rs`. Keep the
   fork's wording and re-check that `.mcp.json` still points at `pnpm exec`.

## Sync checklist

1. `git fetch upstream`, then compare from the last synced commit:
   `git log 08c3daad..upstream/master --oneline`.
2. Merge (or rebase) on a branch, not `master`.
3. Resolve the hotspots above, then verify with `pnpm build`,
   `pnpm exec biome check ./src/`, and
   `cargo test --manifest-path src-tauri/Cargo.toml`.
4. In the app, confirm both local providers still appear and resolve a model, and
   the auto-switch checkbox is still in Settings → General.
5. Update the "Last upstream sync" line in this file to the new upstream commit.
   Run `git merge --no-commit` first and do not run `git stash` mid-merge: it
   discards `MERGE_HEAD`, and the merge has to be redone.
6. Re-run the security checks: `pnpm audit --prod`, a diff of
   `src-tauri/capabilities/` and `tauri.conf.json` (the updater `pubkey` and
   `endpoints` must still be the fork's), and a scan of the merged
   upstream diff for new process spawns, HTML sinks and dependencies.

## Security notes (2026-12-01 sync)

- **New dependencies:** `serde-saphyr` (workflow-dispatch YAML parsing, with parse
  budgets), `sha2`, and `tauri-plugin-clipboard-manager` (Windows only) plus about 50
  transitive crates (`arboard`, `image`, `wayland-*`, `x11rb` and similar). All come
  from crates.io with checksums. No git or path sources, no new `[patch]`, no
  changed `build.rs`, no npm install scripts.
- **Permissions:** `capabilities/default.json` adds `set-webview-zoom`,
  `set-min-size`, `set-size` and `set-position` (GUI zoom). New
  `windows-clipboard.json` grants write-only `clipboard-manager:allow-write-text` on
  Windows. `tauri.conf.json` (CSP, updater key and endpoints) is unchanged.
- **New attack surface, reviewed:** hosted `user-attachments` image fetch
  (`hosted_image.rs`: strict URL grammar, token on the first hop only, manual
  redirects), attachment staging, keep-local pre-push hook, `opencode2.rs` and its
  container sign-in import, 14 MCP Projects tools (writes are behind the existing
  write gate).
- **Residual, accepted:** DNS rebinding on redirect hops of the hosted-image fetch
  (no token on those hops); the agent image now installs floating
  `@opencode/cli@2` from npm (the legitimate package); `mcp.rs` config files are
  owner-only on unix but plain `fs::write` on Windows.
- **`pnpm audit --prod`:** critical `cross-spawn` (Windows batch-file command
  injection, via the `shadcn` CLI's `execa`) and low `fast-xml-parser` (via the
  site's `@astrojs/rss`). Neither ships in the app. Revisit when `shadcn` and Astro
  bump them.
- **Not read line by line:** the roughly 29k-line `github/pr.rs` and 8.8k-line
  `forge/gitlab.rs` diffs (only the attachment and network paths were followed), and
  the rustfmt-only module splits.

## Loose ends

- The earlier loose ends are cleared: the stray build-path line in `README.md` and
  the untracked `2.md` no longer exist.
- The two fork changelog fragments, `added-lm-studio-unsloth-providers.md` and
  `added-auto-switch-gh-account.md`, are not in the repo. They were never committed,
  and upstream's release process deletes consumed fragments. Recreate them only if
  the next release should list these features.
- No site `FeatureRow` or capability entry exists for the local providers.
