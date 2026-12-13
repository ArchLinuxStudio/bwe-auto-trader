# TODO

This file contains only unfinished, executable work. Current limitations are explained in [`KNOWN_ISSUES.md`](KNOWN_ISSUES.md); stable constraints are in [`DECISIONS.md`](DECISIONS.md).

## P0 — Blocking

No known P0 for the current approximately 10 USDT, actively supervised, dedicated-sub-account scope.

## P1 — Next safety work

- [ ] Re-verify dynamic ChatGPT/Codex remaining-quota updates with a real authenticated account.
  - Dependency: Requires explicit authorization in the current Thread before Codex accesses a private ChatGPT login. Do not record account identifiers, tokens, request payloads, or other session data.
  - Scope:
    - Observe the initial remaining value and at least two 60-second refresh cycles without logging in again.
    - Confirm a real usage change or reset is reflected by notification or the next full poll, and a temporary failed read does not replace the last trusted value with a false reset.
    - Confirm logout stops polling and quota recovery does not automatically re-arm live trading.
  - Done when the authenticated UI changes without reconnecting and only non-sensitive timing/value behavior is recorded in `docs/CURRENT_STATE.md`.

- [ ] Re-verify saved-configuration startup restoration with real services, without arming or ordering.
  - Dependency: Use the reviewed `v0.1.10` Windows package or a later reviewed build. Codex must not access a private Telegram session, ChatGPT login, or OKX account without explicit authorization in that current Thread; a real order is outside this check.
  - Scope:
    - Confirm an application opened with all three valid saved configurations independently restores Telegram, ChatGPT, and OKX, then starts monitoring only after all three are fully connected.
    - Confirm a missing, invalid, expired, or temporarily failing service does not cancel the other configured attempts and prevents automatic monitoring for that startup.
    - Confirm the persisted ChatGPT flag is only an attempt hint and an expired session is rejected by current app-server account/read state.
    - Confirm startup and any recovered Telegram messages remain non-trading, `liveArmed` remains false, and an unresolved OKX journal record retains its existing fail-closed interlock.
  - Done when only non-sensitive connection/state results are recorded and no service restoration creates live authorization or submits a private mutation.

- [ ] Re-verify Telegram target-channel receipt and AI-start latency in the user's real environment.
  - Dependency: Use the reviewed `v0.1.10` Windows package or a later build. Codex must not access a private Telegram session or ChatGPT login without explicit authorization in that current Thread.
  - Scope:
    - Test several new channel posts after an idle period while the application remains visibly connected.
    - Compare the channel publication time with the first timeline `received` state and the first `analyzing` state; retain only non-sensitive aggregate timing.
    - Confirm that a cursor-probe recovery is marked recovered and never submits an order, even if the post is recent and live trading was armed.
    - While no real order is permitted, simulate a temporary network interruption and confirm the application remains in automatic `reconnecting`, retries without restarting monitoring, and returns to `connected` after the network recovers.
    - Confirm recovery/catch-up messages remain non-trading and a later new live message is delivered normally after recovery. Retained-arm trading eligibility is covered by the injected no-order harness; do not claim it as real-environment verified without a separately authorized three-service safety test.
  - Done when repeated healthy-path or cursor-recovery posts begin AI in roughly ten seconds or less, no message waits near the previously observed two minutes, network recovery resumes listening without manual restart, and the verified environment/result is recorded without secrets.

- [ ] Perform the first user-supervised dedicated-sub-account end-to-end test.
  - Scope:
    - Requires explicit authorization in the current Thread before any private service connection or order.
    - Use an otherwise empty dedicated OKX sub-account with minimal expendable funds and the official OKX client visible throughout.
    - Verify at least one controlled LONG or SHORT signal path, REST pending state, private WS fill/terminal state, position refresh, explicitly confirmed `reduceOnly` close, disconnect locking, and redacted audit output. Exercise both directions only if the user accepts the additional real exposure.
  - Done when:
    - Every exchange state is cross-checked in the official OKX client by `instId`, `clOrdId`, and `ordId` where available.
    - No credential, session, verification code, token, or personal network data is captured in source, docs, issue text, or logs.
    - Any unknown result remains locked and is not retried.
    - The verified and unverified scenarios are recorded in `docs/CURRENT_STATE.md` without embedding private data.

- [ ] Implement the accepted cross-client recovery evidence model without enabling automatic absence release.
  - Dependency: The durable journal and fail-closed restart recovery are complete. The evidence model is accepted in `docs/DECISIONS.md`; its visibility-bound gate currently has no authoritative value, so negative evidence must remain locked.
  - Scope:
    - Add strict, complete ordinary order-history and fill-history query primitives with bounded pagination and exchange-time coverage.
    - Define and atomically migrate the strict journal schema before adding evidence fields. Preserve old v1 unresolved records as locked; an interrupted migration, unknown version, or record without a provable exchange-clock transmission lower bound must fail closed and cannot become absence-eligible.
    - Persist account/client/lifecycle/journal revisions, the exchange-clock interval and uncertainty, and multi-epoch endpoint coverage without storing secrets or a replayable request.
    - Keep a matching-account replacement client connected in an explicitly recovery-only state so private order updates and later GET evidence can converge. Enforce read-only behavior through a narrow service facade and the final main-process transmission guard while arm, credential replacement, open, and close remain blocked.
    - Establish the private-order subscription and bounded event buffer before the first GET snapshot. A subscription failure, handoff race, overflow, unclassified exposure event, disconnect, or reconnect invalidates the epoch and requires a new complete snapshot.
    - Do not add an absence resolution enum or delete a record from negative evidence until the consistency gate in `DECISIONS.md` is satisfied and reviewed.
  - Done when:
    - Exact order, ordinary pending, history, fills, positions, time, pagination, and retention gaps all fail closed on malformed or incomplete evidence.
    - Tests cover duplicate/reused `clOrdId`, missing/ambiguous exchange times, local clock jumps, full intermediate history pages, pagination caps/cursor loops, disconnect, origin-client loss, credential-save attempts, delayed visibility, GET/WS handoff, subscription failure, late fill, concurrent terminal evidence, revision changes, journal migration interruption, and restart during evidence collection.
    - The recovery-only client cannot call any POST, mutate, arm, or silently become a full trading connection. Exact terminal resolution after recovery-only mode disconnects/notifies and still requires the explicit full connection and arm flows.
    - The existing repeated cross-client not-found and position-effect-only tests remain locked.

## P2 — Product and operational improvements

- [ ] Display unresolved-operation provenance from the durable mutation journal.
  - Dependency: Read the existing `mutation-journal.v1.json` through the main-process store; do not create a second provenance store or expose the hashed account identity.
  - Done when the UI reads journal state to expose `clOrdId`, operation type, last verified state, and a safe read-only reconciliation action without exposing credentials.

- [ ] Clarify retained OKX exposure after disconnect.
  - Relevant code: `src/main/app-controller.ts`, `src/shared/types.ts`, `src/renderer/src/App.tsx`.
  - Done when the UI distinguishes “currently fetched zero positions” from “old account exposure not freshly verified” and still blocks unsafe credential changes.

- [ ] Explain live-lock revocation when saving identical OKX credentials.
  - Done when the user receives a clear reason that lifecycle reservation revoked authorization even though the account identity did not change.

- [ ] Verify selected system notifications in packaged Windows distributions.
  - Dependency: There is no packaged QA-only trigger for the order-start transition. Before claiming all four transitions without a separately authorized real order, design a reviewed test-only injection path that cannot ship in production, call an OKX mutation, or grant renderer notification/trading authority. Do not use a renderer IPC shortcut to bypass the main-process lifecycle events.
  - Scope: Test the installed NSIS application and Portable ZIP separately because Windows notification identity and shortcut registration can differ.
  - Done when channel receipt, one-per-outage Telegram reconnect, AI-analysis start, and order-submission start each produce one neutral OS notification while the window is hidden; clicking it restores the same window; disabling desktop notifications suppresses all four; ordinary in-app notices do not become global; and notification failure never changes signal or order state.
  - Safety: Use injected/no-private-service events for the order path unless a separate task explicitly authorizes a real minimal-fund order. Do not treat toast visibility as execution evidence.

- [ ] Add an explicit, redacted log export and reconciliation report.
  - Done when exported diagnostics exclude all configured secret/session/token fields and give the user enough `clOrdId`/route/lifecycle context to investigate an unknown order.

- [ ] Build a deterministic end-to-end harness around injected Telegram, AI, OKX REST, and private WS transports.
  - Done when crash/reconnect/late-fill/malformed-ACK timelines can be replayed without real services and assert zero duplicate mutations.

## Scope-dependent — Do not start without a new user requirement

- [ ] If the user requests macOS or Linux publication, add native runtime-license profiles and validate each claimed target on a native runner.
  - Targets: macOS x64/arm64 DMG; Linux x64/arm64 AppImage/deb as currently configured.
  - Done when each target has an exact reviewed runtime manifest/evidence, dependency/build/afterPack gates, archive/install, secure-storage, proxy, Codex binary, UI, isolated cold start, tray lifecycle/fallback, accurate signing status, and platform-specific README/current-state evidence.
- [ ] If the user explicitly reopens publisher trust, choose and validate a real code-signing path under the deferred-signing decision in `DECISIONS.md`. Do not change the project license solely for signing eligibility, use a self-signed release workaround, or store signing keys in the repository.
- [ ] If a real Telegram account requires email-code or CAPTCHA login, reproduce the official flow safely and expand prompts without bypassing Telegram security; cover the new flow with injected tests.
- [ ] If the user requests unattended operation or materially larger funds, design stop loss, take profit, maximum holding time, and exit-risk behavior as a separate safety project.
- [ ] If the user requests images, links, web pages, or attachments, design provenance and content extraction before adding them to the classifier.
- [ ] If the user requests operating-system login autostart, a headless background service, or unattended operation beyond the accepted hide-to-tray behavior, redesign lifecycle, secure login availability, recovery, and user-visible risk controls first. This is separate from restoring saved connections after the user opens the application.
- [ ] If the user requires attribution between application and externally created positions, persist order provenance and reconcile external orders; do not infer ownership from the OKX position list.
