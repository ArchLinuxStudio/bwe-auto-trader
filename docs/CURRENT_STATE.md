# Current State

Release and verification date: 2026-08-28, Asia/Shanghai. Handoff finalized on 2026-12-13.

## Current Objective

No product implementation is active. Windows x64 `v0.1.10` is published; the next Thread should preserve that immutable release baseline and begin only a new explicit user requirement or an authorized item from `docs/TODO.md`.

## Current Status

- Version: `0.1.10`.
- Release source: commit `e542641b96f6df603ff4be0df48312b0243388e6`, annotated tag object `eb42a5188d1e75c7d89c7f652008f4bcde55b2c3`, peeled tag `v0.1.10` at the release source.
- Public release: [`v0.1.10`](https://github.com/ArchLinuxStudio/bwe-auto-trader/releases/tag/v0.1.10), GitHub Release `378431652`, published 2026-08-28 19:12:54 Asia/Shanghai with exactly five verified assets.
- The latest release includes selective native system notifications, saved-configuration startup restoration, the existing fail-closed Telegram reconnect path, and the custom application icon.
- There is no known P0 blocker for the accepted approximately 10 USDT, actively supervised, dedicated-sub-account scope.
- Codex did not access a real Telegram, ChatGPT, or OKX private service or place a real order during the `v0.1.10` implementation, release, or this handoff.

## Completed

- Added native OS notifications only for unique channel receipt, confirmed Telegram reconnect entry, AI-analysis start, and order-operation start. Bodies are privacy-neutral, delivery is best-effort, and click uses the existing guarded window-restoration path.
- Added independent startup restoration attempts for saved Telegram, ChatGPT, and OKX configuration. Monitoring starts automatically only if all three markers existed and all three services fully connect; startup never restores or creates live authorization.
- Added Telegram connection single-flight/lifecycle ownership, non-interactive ChatGPT session restoration, manual-login takeover isolation, and reuse of the existing fail-closed OKX journal/recovery path.
- Preserved same-monitor Telegram automatic reconnect: readiness closes during recovery, old message tokens remain invalid, recovered messages never trade, and only later new live ingress may use a retained process-local arm after full verification.
- Bumped every application/runtime/NOTICE identity to `0.1.10`, passed the release gates, built and inspected Windows x64 NSIS/Portable artifacts, atomically pushed the release commit/tag, verified the draft assets, and published the release.
- Refreshed the persistent handoff documents. Stable behavior belongs in `ARCHITECTURE.md`, rationale and rejected directions in `DECISIONS.md`, unfinished work in `TODO.md`, and active limitations/workarounds in `KNOWN_ISSUES.md`.

## In Progress

None. The release and documentation handoff are complete.

## Relevant Files

| Path | Current responsibility |
|---|---|
| `AGENTS.md` | Persistent Agent entry point, safety rules, reading order, verification commands, and commit/push authority boundary |
| `docs/INDEX.md` | Documentation routing and unique authority map |
| `docs/ARCHITECTURE.md` | Stable process model, startup/recovery flows, notification channel, order flow, and safety invariants |
| `docs/DECISIONS.md` | Accepted constraints and rejected alternatives, including startup restoration, system notifications, recovery, signing deferral, and trading boundaries |
| `docs/TODO.md` | Only unfinished executable or explicitly scope-dependent work |
| `docs/KNOWN_ISSUES.md` | Current integration gaps, limitations, failed approaches, and active workarounds |
| `src/main/index.ts` | Electron startup order, native `Notification` delivery/click behavior, tray/window restoration, and shutdown wiring |
| `src/main/app-controller.ts` | Main-process service lifecycle, startup restoration, Telegram connection ownership, reconnect notification latch, and trading authority |
| `src/main/services/settings-store.ts` | Public saved-configuration markers; ChatGPT marker is a non-authoritative restoration hint |
| `src/main/services/signal-coordinator.ts` | Signal records and the received/analyzing/submitting system-notification transitions |
| `src/main/services/telegram.ts` | Target cursor probes, bounded atomic catch-up, readiness, reconnect classification, and message-time authorization capture |
| `src/main/services/chatgpt.ts` | Codex app-server authentication/readiness, classifier lifecycle, and rate-limit polling |
| `src/main/services/okx.ts` | Strict exchange validation and final guarded mutation transmission |
| `src/main/services/mutation-journal.ts` | Durable non-replayable mutation identity and recovery evidence |
| `tests/unit/app-controller-startup.test.ts` | Startup selection, independent failures, monitoring gate, ChatGPT takeover, startup/Telegram single-flight, cancellation, and shutdown isolation |
| `tests/unit/app-controller-notifications.test.ts` | Notification selection, privacy, settings suppression, reconnect deduplication, obsolete-monitor isolation, and failure isolation |
| `tests/unit/signal-coordinator.test.ts` | Signal-stage notification timing/deduplication and trading-boundary regressions |

## Current Implementation

- `AppController` in the Electron main process is the authority for connections, credentials, capabilities, recovery, positions, close operations, and durable mutation evidence. Renderer state and disabled buttons are not security controls.
- `src/main/index.ts` finishes controller initialization, IPC, the main window, and tray before calling `restoreConfiguredServices()`. Each saved service is attempted independently. All three initial markers plus all three final `connected` states are required for automatic monitoring.
- ChatGPT startup restoration is non-interactive and never opens a login URL. The persisted flag only requests an attempt; the live Codex app-server account, bounded reads, and warm-up are authoritative. Manual login can replace a startup-owned service, and late startup results cannot reclaim ownership.
- Ordinary notices remain in application history. The four selected system events flow from controller/coordinator callbacks to Electron's main-process `Notification`; the desktop-notification setting gates only that channel. Notification success or failure never changes monitoring, authorization, AI, or order state.
- Startup always leaves `liveArmed=false`. Telegram startup/catch-up/cursor-recovery messages are permanently non-trading. Same-monitor reconnect may retain an existing in-memory arm only as suspended intent; it never reconstructs a revoked capability.
- Every OKX mutation still crosses the durable `prepared`/`transmitting` journal boundary and the final synchronous transmission guard. Ambiguous outcomes are never retried, and cross-client negative evidence cannot clear an unresolved mutation.

Read `docs/ARCHITECTURE.md` for the stable flows and `docs/DECISIONS.md` before changing any of these constraints.

## Current Problems

- Real Telegram latency/reconnect, ChatGPT quota refresh, saved-config restoration, and OKX private connectivity remain unverified against authenticated services.
- No real dedicated-sub-account open/close lifecycle has been authorized or performed.
- Native Windows toast visibility and click-to-restore have not been observed in either the installed NSIS build or final Portable ZIP. Unit/injected routing coverage is complete, but OS notification settings or identity can suppress display.
- A cross-client ambiguous mutation can remain locked indefinitely. Repeated not-found, a timer, a credential change, or position state alone must not release it.
- Published Windows application/installer artifacts are `NotSigned`; SmartScreen may warn. Publisher signing is explicitly deferred until a new user requirement and must not be approximated with self-signing or a license change solely for service eligibility.
- macOS/Linux packages and native runtime-license profiles are not release-verified.
- The product remains unsuitable for unattended operation: no automatic stop loss, take profit, maximum holding time, OS-login autostart, or exit-time close exists.

See `docs/KNOWN_ISSUES.md` for symptoms, excluded approaches, and workarounds. See `docs/TODO.md` for executable completion criteria.

## Verification State

The results below cover the `0.1.10` release and the 2026-08-28 handoff checks. The 2026-12-13 documentation update left the product source unchanged. No build or test suite was rerun for that update.

| Verification | State |
|---|---|
| `npm.cmd run check:dependencies` | Passed again during handoff: 16 installed production packages satisfy the reviewed policy |
| `npm.cmd run typecheck` | Passed again during handoff for node and renderer TypeScript projects |
| Focused startup/notification/controller/Telegram/ChatGPT regression | Passed: 6 files, 114 tests |
| `npm.cmd test` | Passed again during handoff: 15 files, 281 tests |
| `npm.cmd run build` | Passed again during handoff: dependency policy, typecheck, electron-vite build, and compiled-output provenance |
| Lint | Not configured; no lint script exists |
| `npm audit --omit=dev` | Passed with process-local system CA: 0 known production vulnerabilities |
| `npm.cmd run package:win` | Passed after the first Electron download timed out and the command was retried with process-local CA/proxy variables; afterPack verified 16 packaged dependencies and runtime notices |
| Final Portable ZIP | Passed: 103 files, package version `0.1.10`, unpacked/ZIP ASAR SHA-256 `1AFCDC408A999AD37D0A0D1257D93AF1A105D6C50E97C2E7462B02A1B9D9592A`, source-matching license/NOTICE |
| Windows icon/signature | Application, Portable application, and installer associated-icon hashes match; project application/installer are `NotSigned`; bundled upstream Codex executable signature was valid |
| Exact-Portable isolated cold start | Passed with fresh ignored user data: version `0.1.10`, live unarmed, zero unresolved mutations, healthy journal, zero configured/connected services, monitoring not started, and no residual package processes |
| GitHub Release | Passed: public, latest, non-draft/non-prerelease, exactly five assets, remote sizes/digests matching the table below |
| Native Windows toast visibility/click | Not verified |
| Real Telegram/ChatGPT/OKX private integration | Not verified |
| Real order open/close | Not verified |
| macOS/Linux package and native lifecycle | Not verified |

Published `v0.1.10` asset facts:

| Asset | Size | SHA-256 |
|---|---:|---|
| `BWE.Auto.Trader-Setup-0.1.10-x64.exe` | 185,016,404 bytes | `09B6D136E42539BD2FFF746E1DC3C91F0B1BD04F44AB32D1E47435F096CBFBFE` |
| `BWE.Auto.Trader-Portable-0.1.10-x64.zip` | 263,917,829 bytes | `3EA07D51912368764C5BBF7C46AEB414FCDB93C78EB158A24E4813F66820B6BE` |
| `LICENSE` | 3,911 bytes | `E35451072886B5799DAC567F5764AEEC6BBD66D75068EA52169E3931263E886A` |
| `SHA256SUMS.txt` | 209 bytes | `F604C9C077ED2DA7DB3C2A6B3FF51DF01985F6EAA21CC944DFAFD6CA965E7744` |
| `THIRD_PARTY_NOTICES.txt` | 8,100 bytes | `57924BD11D9AE84FF9F52FB6E9FA939D7B54317B11D52945897705CB1785C53F` |

## Git Workspace State

- This documentation-only checkpoint on `main` follows `ee88e81`, the release record for `v0.1.10`. The release tag still identifies the product source.
- The handoff commit covers `docs/ARCHITECTURE.md`, `docs/CURRENT_STATE.md`, `docs/DECISIONS.md`, `docs/KNOWN_ISSUES.md`, and `docs/TODO.md`. No unrelated changes or new files were present at handoff.
- Use `git status --short --branch` and `git log -2 --oneline --decorate` for current workspace and branch state.

## Next Recommended Action

1. Read `AGENTS.md`, `docs/INDEX.md`, and this file. Check Git status and inspect any staged or unstaged changes before editing.
2. Recheck for an already running BWE application before any packaged/single-instance QA. Treat an existing non-repository process as user-owned and do not stop or inspect it merely to make a test convenient.
3. There is no active implementation to resume. Continue only from a new explicit user requirement or an authorized item in `docs/TODO.md`.
4. If the user requests the next real-service safety check, the most release-relevant task is an unarmed/no-order `v0.1.10` saved-config startup-restoration verification; it requires current-task permission to access the user's private services and must not place an order.
5. Without private-service authorization, propose either the strict read-only history/fill primitives for the cross-client recovery-evidence project or a safe packaged-notification QA harness. Do not silently choose or implement either without a user request.

## New Thread Bootstrap

1. Read `AGENTS.md`, then `docs/INDEX.md`, then `docs/CURRENT_STATE.md`.
2. Run `git status --short --branch` and inspect any changes before editing.
3. Before package QA, check for a running BWE instance and protect any user-owned processes.
4. Treat `v0.1.8`, `v0.1.9`, and `v0.1.10` plus their public assets as immutable. The prior release/commit/push authorization is fulfilled and does not carry forward.
5. No product task is active. Apply the user's next explicit requirement using the relevant `DECISIONS.md`, `TODO.md`, and `KNOWN_ISSUES.md` sections; never access private services or place an order without new explicit authorization.
