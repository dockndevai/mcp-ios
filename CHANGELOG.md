# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] - 2026-11-30

### Maintenance
- Security: fixed 2 moderate advisories in the transitive `@modelcontextprotocol/sdk` -> `hono`/`@hono/node-server` chain via `npm audit fix` (`hono` 4.13.13 -> 4.13.23, `@hono/node-server` 2.1.5 -> 2.1.11): GHSA-qv5m-9pm6-hqp3, GHSA-jpvv-r467-5p4w, GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6, GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v.
- Dependencies: bumped `@types/node` 26.6.6 -> 26.6.11 and `vitest` 5.1.0 -> 5.1.2 (in-range patch/minor).
- This absorbs Dependabot PR #12 (`@hono/node-server` 2.1.5 -> 2.1.11), PR #13 (`hono` 4.13.13 -> 4.13.21) and PR #14 (`vitest` 5.1.0 -> 5.1.1), which auto-close.
- CI: bumped `actions/checkout` from `v4` to `v7` in `registry-publish.yml` to match the pin already used in the rest of the workflows (same change proposed in Dependabot PR #2).
- Still known, not fixed: the `minimatch` advisory (GHSA-g3hv-75wg-m249) noted below remains — `readdir-glob` still declares `^10.2.2`, which does not reach the patched `11.0.1+`, and the only available fix (`npm audit fix --force`) would downgrade the direct dependency `webdriverio` to a different major, which is out of scope for this maintenance pass.
- Security: fixed 1 critical and 3 moderate advisories via `npm audit fix`: `cross-spawn` 7.0.6 -> 7.1.2 (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f), `glob` 14.0.4 -> 14.0.8 and its `minimatch` 11.0.7 -> 11.0.10 (GHSA-qxr8-q827-836c, GHSA-c6wh-w8c3-cv3g), and `ws` 8.22.2 -> 8.23.1 (GHSA-37g9-w4hg-h9qr). This absorbs Dependabot PR #15 (`glob` 14.0.4 -> 14.0.7), which auto-closes.
- Still known, not fixed: `minimatch` 7.0.0-11.0.7 (GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4) reached through `webdriverio` -> `archiver@8.0.0` -> `readdir-glob@3.0.0`. `archiver@8.0.0` is the latest release and still pins `readdir-glob` to `^3.0.0`; the patched `readdir-glob@4.0.0` (which pulls in fixed `minimatch`) falls outside that range, and `archiver` has not released a version compatible with it. npm's only offered fix (`npm audit fix --force`) would downgrade the direct dependency `webdriverio` to `9.31.9`, a different major, so it was left for a human. Dependabot PR #2 (`actions/checkout` v4 -> v7 in `registry-publish.yml`) is already matched by main's current pin and will auto-close.

### Maintenance — 2026-12-14
- Weekly dependency/security maintenance: bumped `@types/node` 26.6.11 -> 26.6.12 and `tsx` 4.19.2 -> 4.23.16 (in-range patch).
- Still known, not fixed (unchanged from last pass): 8 moderate advisories via `webdriverio@10.2.0` (the latest `10.x`) pulling unpatched `css-what` (GHSA-4x64-245j-54h4, GHSA-2xp8-p559-r942, GHSA-9j36-46c5-8qff, via `cheerio`/`cheerio-select`/`css-select`) and unpatched `minimatch` (GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4, via `archiver`/`readdir-glob`). The patched versions (`css-what@8.1.0+`, `minimatch@11.0.8+`) fall outside the semver ranges their direct parents (`cheerio-select`/`css-select` pin `css-what@^6.1.0`; `readdir-glob@3.0.0` pins `minimatch@^10.2.2`) declare, so no `overrides` entry is semver-safe, and the only offered fix (`npm audit fix --force`) still downgrades the direct dependency `webdriverio` to `8.46.0`, a major version regression. Left for a human.
- Dependabot PR #2 (`actions/checkout` 4 -> 7 in `registry-publish.yml`) remains open but stale — main's `registry-publish.yml` already pins `actions/checkout@v7`; the PR's single commit adds nothing new and should auto-close (or can be closed manually) on GitHub's next sync.
- No new Dependabot PRs; GitHub Actions pins unchanged (already current).

### Maintenance — 2026-12-21
- Weekly dependency/security maintenance: bumped `@modelcontextprotocol/sdk` 1.32.2 -> 1.32.3 and `typescript` 7.0.2 -> 7.1.2 (in-range patch/minor via `npm update`).
- Still known, not fixed (unchanged from last pass): the same 8 moderate advisories via `webdriverio@10.2.0` (still the latest `10.x`) pulling unpatched `css-what` (GHSA-4x64-245j-54h4, GHSA-2xp8-p559-r942, GHSA-9j36-46c5-8qff) and unpatched `minimatch` (GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4). Re-checked: `css-select@5.2.2` (latest `5.x`) still pins `css-what@^6.1.0` and `readdir-glob@3.0.0` (archiver's only compatible release) still pins `minimatch@^10.2.2`, both ranges excluding the patched releases. Only fix remains `npm audit fix --force` -> `webdriverio@8.46.0`, a major regression. Left for a human.
- Dependabot PR #2 (`actions/checkout` 4 -> 7) remains open and stale; main already pins `v7` everywhere. No new Dependabot PRs. GitHub Actions pins unchanged (already current, no deprecated majors).

## [0.2.0] - 2026-11-11

### Security
- `IOS_APP_ALLOWLIST` / `IOS_PROTECTED_APPS` now compare bundle ids case-insensitively, so a differently-cased id cannot slip past a protected entry.
- Strict mode (`*_REQUIRE_HUMAN_APPROVAL`) now refuses an action whose target's version cannot be read (it used to proceed unpinned), and the approval prompt no longer calls reversible changes (moves, config changes) irreversible.
- **Approval prompts are fully reviewable.** Arguments are shown in full up to 16 000 characters (previously cut at 1500, so a padded prefix could hide the tail of a long statement); a longer action is refused instead of approved blind. Secret redaction in prompts matches whole words (`bypass`/`tokenizer` are no longer shown as `[redacted]`).
- **Approval no longer fails open on timeout.** The human-approval prompt used the MCP SDK's default
  60 s request timeout, and a timeout fell through to "approved" (the `IOS_ALLOW_MANAGE` gate had
  already passed). A prompt nobody answered therefore auto-approved a destructive operation. A timeout
  is now a refusal, and the wait defaults to 5 minutes.
- Dependencies: `@modelcontextprotocol/sdk` 1.32.1 -> 1.32.2, `webdriverio` 10.0.2 -> 10.2.0, `npm audit fix`
  and `zod` 3 -> 4 (4.6.7) clear the `body-parser`, `fast-uri`, `qs`, `undici`, `glob` and high `zod`
  advisories in the production tree (the `zod` one had no 3.x fix). No tool schema changed: a new test
  (`test/schemas.test.ts`) pins every tool's advertised input schema. The only differences in the generated
  JSON Schema are cosmetic and do not change what a tool accepts: zod 4 no longer emits
  `additionalProperties: false` (unknown keys are still stripped) and adds safe-integer bounds to integer
  fields.
- **`install_app` now asks the human to approve.** It was the only destructive tool with no
  confirmation (just admin mode + `IOS_ALLOW_MANAGE`), unlike `terminate_app`/`reset_app` here and
  `install_apk` in `mcp-android`. The prompt shows the bundle path, the bundle ID/version/build read from the
  `.ipa`/`.app`, the device and whether it replaces an installed app; the file's size, mtime and inode and the
  device are pinned across the prompt, `IOS_DRY_RUN` returns before it, and `IOS_REQUIRE_HUMAN_APPROVAL=true`
  refuses without a human. `install_app` also now installs only a local path: it is made absolute (so the path shown is
  the path installed, not one Appium resolves against its own working directory) and a URL is refused (Appium's
  `app` argument can be a URL; the approval is about a local file).
- **`install_app` now enforces `IOS_APP_ALLOWLIST` and `IOS_PROTECTED_APPS`.** It called the policy guard
  with no bundle ID, so neither list applied to installs. The bundle ID is now read from the `.ipa`/`.app`
  and passed to the guard before the approval prompt (and before the dry-run return); a bundle outside the
  allowlist, or whose ID is protected (installing replaces the app), is refused. If the ID cannot be read
  the install is refused while an allowlist is set or the protected list is non-empty (it is by default);
  with neither configured there is nothing to enforce and the human still approves as before. A path that
  does not exist is now reported in dry-run as well.
- **`open_url` has a URL-scheme allowlist.** It passed any scheme to `mobile: deepLink`, so `shortcuts://`,
  `prefs:`/`App-Prefs:`, `itms-services://` or any custom app scheme could be opened. Only `http`, `https`,
  `tel`, `mailto`, `facetime` and `maps` are opened by default (`IOS_EXTRA_URL_SCHEMES` adds more); other
  schemes and URLs with control characters are refused before the dry-run branch, in the tool and in the client.
- **`open_url` and `run_shortcut` respect `IOS_APP_ALLOWLIST`.** They launch Safari / Phone / Mail / FaceTime /
  Maps or the Shortcuts app without going through the app scope; they are now checked against the stock app
  for the scheme (`com.apple.shortcuts` for `run_shortcut`). With an allowlist set, an extra scheme (handler
  unknown) is refused. An alternative default browser/mail app chosen on the device is not tracked.
- Known, not fixed: `npm audit --omit=dev` still reports one moderate `minimatch` advisory
  (GHSA-g3hv-75wg-m249) through `webdriverio` -> `archiver@8` -> `readdir-glob@3`. `archiver` is only used by
  `webdriverio`'s `installExtension` (zipping a browser extension), which this server never calls; it is
  not reachable from any tool. npm's only offered fix is a downgrade to `webdriverio@9`, which was not taken.

### Added
- **Approvals are bound to the exact action.** The prompt shows the tool, the full (secret-redacted)
  arguments and a fingerprint; every approval and refusal is written to the audit log as
  `"audit":"approval"` with the fingerprint, resource version and `approvedBy` (`human` / `flag-only`).
- **Approvals are bound to the target's version.** `terminate_app` and `reset_app` read a version token
  before the prompt and again after the human answers, and refuse if it changed: the app's
  CFBundleShortVersionString + CFBundleVersion and the device (UDID + iOS version).
- `IOS_REQUIRE_HUMAN_APPROVAL=true` — refuse destructive ops when the client cannot elicit.
- **Tool annotations.** Every tool now registers `readOnlyHint` / `destructiveHint` / `idempotentHint` /
  `openWorldHint`, derived from its capability (`src/tools/annotations.ts`).

Tracking issue: https://github.com/dockndevai/mcp-core/issues/1

## [0.1.0]

- Initial implementation (Appium + WebDriverAgent).
