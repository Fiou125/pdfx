# Personal Codex source for Reliable Translation

## Status and scope

This design covers one personal macOS test build of PDFx. In that build, Reliable
Translation consumes the Codex quota of the account already connected to the user's local
CLIProxyAPI process. It does not use an OpenAI Platform API key and it never falls back to
`api.openai.com`.

The AI assistant is outside this scope. A later commercial build may let each user configure
their own provider credentials, but that mode is not implemented by this work.

The personal source is an experimental third-party bridge, not an official PDFx or OpenAI
Codex integration. The interface must call it `CLIProxyAPI local (personal test)`, not
`Codex local`, because only the first network hop stays on the Mac. CLIProxyAPI can relay the
document content to the remote provider attached to the connected Codex account.

## Goals

1. Use the existing Codex OAuth-backed quota for Reliable Translation on this Mac.
2. Keep the CLIProxyAPI client bearer and all Codex OAuth tokens out of the renderer and app
   bundle.
3. Prove before any document content leaves PDFx that the selected model is reachable through
   the expected local proxy.
4. Fail closed when the proxy, listener identity, local configuration, model, or request
   boundary is not exactly the approved personal configuration.
5. Preserve the existing resumable, cached, structurally checked, atomic translation-job
   workflow.
6. Keep the future commercial provider-key mode structurally separate from the personal build.

## Confirmed personal environment

The initial supported environment is deliberately exact:

- macOS on the current user's account;
- CLIProxyAPI `7.2.104`, commit `c9417c8a`;
- canonical executable `~/.local/bin/cli-proxy-api`;
- canonical configuration `~/.cli-proxy-api/config.yaml`;
- loopback endpoint `127.0.0.1:8317`;
- Chat Completions path `/v1/chat/completions`;
- one client `api-keys` entry;
- one Codex OAuth authentication record and no Codex Platform API-key route;
- model `gpt-5.6-sol`.

The build records the accepted CLIProxyAPI executable digest and the non-secret routing
configuration digest. A binary or routing change invalidates the profile until a new personal
build is reviewed. Token refreshes inside the existing Codex OAuth record do not require a new
build.

CLIProxyAPI's client bearer is distinct from both its management secret and the upstream Codex
OAuth tokens. PDFx reads only the client bearer. It never opens, copies, parses, logs, or exposes
the Codex OAuth record.

## Approaches considered

### Selected: attested local CLIProxyAPI with a main-process gateway

CLIProxyAPI exposes the completion-only protocol the current translation provider already
expects. The Electron main process owns configuration attestation, authorization, transport,
limits, and cancellation. The renderer receives no bearer and cannot choose the URL, model,
headers, or request method.

### Rejected: direct `codex exec` or app-server translation

Codex can constrain the final response with a JSON schema, but its agent runtime retains local
tool capabilities. PDF page text is untrusted input and could contain prompt-injection content.
Adding an agent tool surface to a translation-only operation is unnecessary and expands the
local-data threat boundary.

### Rejected: bearer embedded in a personal bundle

`PDFX_EMBED_AI_KEYS=1` would make the client bearer extractable from the renderer JavaScript or
asar. The fact that this is a personal build does not justify creating a distributable secret.

### Deferred: provider settings and macOS Keychain

Per-user API credentials, provider selection, billing disclosure, and secure credential storage
belong to the future commercial `provider-api` source. Building that settings surface now would
mix two trust models and exceed the test scope.

## Build-profile separation

The personal source exists only when an explicit `PDFX_PERSONAL_CODEX_TRANSLATION=1` build flag
is set. The flag selects the `codex-local` translation source and includes the narrow main/preload
bridge. It does not enable the source for the AI assistant.

A normal or future commercial build must not contain:

- the `codex-local` source option;
- the CLIProxyAPI configuration reader;
- the local-proxy IPC handlers;
- the executable or configuration digests;
- personal paths or personal model defaults;
- UI copy suggesting subscription-backed translation.

Artifact tests inspect both personal and normal bundles to prove this separation. Runtime hiding
alone is insufficient.

## Architecture and data flow

1. The renderer builds the same immutable `TranslationDocumentPlan` used by the current
   Reliable Translation preflight.
2. Before `Prepare translation` becomes available, the renderer asks the main process for a
   source capability check that contains no PDF text.
3. The main process attests the CLIProxyAPI configuration, the listener, the executable, and the
   allowed model.
4. The main process establishes a credential-free loopback connection, verifies that the
   expected process still owns the listener, and only then releases the client bearer on that
   same connection.
5. The renderer submits a closed translation request over IPC. The request contains the
   canonical page identity, protected tokens, ordered source segments, target language, and a
   request id. It contains no URL, model, bearer, headers, or provider choice.
6. The main process reconstructs the fixed Chat Completions request, injects the bearer, enforces
   limits, and returns a bounded status, response headers allowlist, and response body.
7. The renderer validates the structured response with the existing exact-index and protected
   token rules before candidate generation.
8. Candidate construction, response caching, retries, recovery, structural checks, atomic apply,
   and export provenance continue through the existing translation-job pipeline.

The main process never silently opens a new connection after the attested connection closes.
Connection loss invalidates the source capability and requires a complete new attestation before
another request.

## CLIProxyAPI configuration attestation

The configuration path comes from the effective user's home directory, not `HOME`, renderer
input, or a build-time absolute user path.

The main process opens the canonical file with no-symbolic-link semantics and validates the open
descriptor with `fstat` before reading:

- regular file;
- owned by the effective user;
- no group or other permission bits;
- bounded byte size;
- canonical parent and filename;
- no replacement between validation and read.

A closed schema parser extracts only:

- `host`;
- `port`;
- `auth-dir`;
- `api-keys`;
- `debug`;
- `logging-to-file`;
- `usage-statistics-enabled`;
- `remote-management.allow-remote`;
- `remote-management.secret-key`;
- provider routing entries relevant to the fixed model.

The personal source requires `host` to resolve only to loopback, port `8317`, exactly one client
key, `debug: false`, `logging-to-file: false`, usage statistics disabled, remote management
disabled, no management secret, and no API-key or custom-upstream route that could serve
`gpt-5.6-sol`. Missing values are resolved against the pinned CLIProxyAPI version's documented
defaults before evaluation. Unknown or ambiguous routing fails closed.

PDFx checks only the authentication inventory metadata needed to prove that the permitted route
is Codex OAuth-backed. It does not read token values. A new credential type or additional route
invalidates the personal profile pending review.

## External proxy logging boundary

CLIProxyAPI may create request-error logs even when ordinary file logging is disabled. Before
real document content is allowed, the personal setup and source preflight therefore attest:

- the proxy working directory and every configured or discovered log directory are owned by the
  effective user and have mode `0700`;
- existing proxy log files are owned by the effective user and have mode `0600`;
- the process is launched with a private-file umask so newly created logs cannot become group- or
  world-readable;
- log retention is bounded and cleanup never follows symbolic links;
- PDFx diagnostics still redact authorization, configuration values, prompts, responses, and
  document text independently of the proxy.

The app does not silently change global proxy configuration or permissions. A dedicated personal
setup step applies the required permissions and restarts the pinned process; preflight reports an
actionable error if that setup has drifted.

Before translating the real leaflet, verification sends synthetic sentinel content through
successful and controlled-failure paths, then inspects newly created PDFx and proxy logs. No
authorization value may appear. If the pinned proxy records request content on failure, that fact
is treated as a local sensitive-data boundary: the private permissions, bounded retention, and
cleanup behavior above become mandatory, and the UI disclosure states that local failure logs
may temporarily contain document excerpts.

## Listener and executable attestation

Before sending a bearer, the main process:

1. opens a TCP connection to `127.0.0.1:8317` without credentials;
2. resolves the listening PID using an argument-vector system call, never a shell command;
3. verifies effective UID, canonical executable path, regular-file ownership and permissions,
   pinned binary digest, expected CLIProxyAPI version, and the canonical `-config` argument;
4. confirms the listener PID is still alive after the socket connects;
5. sends the authenticated HTTP request only on that already-established socket.

The transport uses a single attested keep-alive connection. It never follows redirects, honors no
proxy environment variables, and never reconnects automatically. A listener or connection change
aborts active work and returns the workflow to preflight.

This is a personal macOS control, not a general remote-service identity protocol. It is therefore
compiled out of distributed builds.

## Main-process request boundary

The IPC handler accepts calls only from the current main frame of the current PDFx
`webContents`. It rejects subframes, navigated pages, stale windows, and unknown senders.

The request schema is closed and bounded:

- fixed operation `translate-page`;
- fixed source `codex-local`;
- fixed model `gpt-5.6-sol`;
- known page and request identities;
- supported target-language code;
- ordered, non-empty source segments;
- maximum segment count and UTF-8 request size;
- no renderer-provided headers, URL, method, timeout, or retry policy.

The main process overwrites the model and every transport field. It allows only
`POST /v1/chat/completions`, `application/json`, a fixed request timeout, one translation request
at a time, and a bounded response. It treats every `3xx`, non-JSON response, oversized response,
connection change, malformed schema, and unexpected status as terminal for that attempt.

The renderer assigns a request id. Cancellation sends a separate bounded IPC message; the main
process maps it to an `AbortController`. Unknown, completed, or cross-window request ids are
ignored safely.

No logger, error object, crash report, manifest, response cache metadata, or diagnostic includes
the client bearer, request headers, raw configuration, or OAuth data. Document text follows the
existing local response-cache policy and is removed at the established terminal boundaries.

## Provider identity and job provenance

The provider stored in personal translation manifests is `codex-local`, not `openai`.
`@ai-sdk/openai` remains an internal protocol adapter and does not define the user-facing source
or billing identity.

The manifest stores:

- provider `codex-local`;
- model `gpt-5.6-sol`;
- the attested non-secret source-profile digest;
- existing request, response, source, candidate, apply, and export provenance.

A recoverable job resumes only when its source pages, provider, model, and source-profile digest
still match. Existing failed `openai` jobs are not migrated because their quota source cannot be
proven from the manifest. The current failed job must be discarded and restarted after the
personal build is installed.

## Preflight and user experience

The translation panel shows:

- `Source: CLIProxyAPI local (personal test)`;
- `Account route: Codex OAuth`;
- `Model: gpt-5.6-sol`;
- `PDFx contacts only the local proxy. CLIProxyAPI relays document content to the provider
  attached to the connected Codex account.`;
- `No OpenAI Platform API fallback`.

The source preflight sends no document text. It checks:

1. build profile;
2. configuration and authentication inventory;
3. listener and binary identity;
4. `/v1/models` authorization;
5. exact model availability;
6. one small schema-constrained capability response with synthetic, non-user content.

`Prepare translation` stays disabled until all checks pass. Errors name the failed boundary:
proxy unavailable, unexpected listener, configuration permissions, route ambiguity,
unauthorized client key, unsupported proxy version, model unavailable, or incompatible response
schema.

The interface never calls the source `local processing`, `offline`, or an official Codex
integration.

## Failure and recovery behavior

- A source-preflight failure creates no translation job and sends no document content.
- A provider failure preserves the existing immutable source and completed page responses.
- An unauthorized response invalidates the source capability before retry is offered.
- A binary, listener, config, route, or model change during a job stops new provider calls.
- Cancellation aborts the active request and preserves the existing recoverable job semantics.
- Restart recovery re-runs source preflight before using any cached provider response or issuing
  a new call.
- There is no provider or model fallback.

## Future commercial seam

Translation code consumes an `AiTranslationSource` boundary with:

- stable source identity;
- readiness check;
- structured page translation;
- cancellation;
- user-facing disclosure;
- provenance fields.

This work implements only `codex-local`. A later `provider-api` implementation may add provider
selection, per-user models, explicit billing disclosure, and secrets stored with platform-secure
credential storage. It must not reuse CLIProxyAPI config readers, local listener attestation, or
personal build flags.

No commercial UI, credential storage, account creation, pricing, or provider agreement is part of
this design.

## Regression coverage

The implementation begins with failing tests for:

1. the personal source using Codex-backed provenance rather than `openai`;
2. normal builds omitting every personal source module, IPC channel, path, and label;
3. personal bundles containing no client bearer, OAuth token, or API key;
4. configuration absence, symlink, wrong owner, weak permissions, oversize, malformed YAML,
   duplicate client keys, management enablement, and ambiguous provider routes;
5. an unexpected executable, UID, digest, version, config argument, PID, or listener;
6. a listener changing between connection and authenticated request;
7. redirects, environment proxy variables, external hosts, alternate paths, methods, models, and
   renderer-supplied authorization;
8. subframe, navigated sender, stale window, oversized payload, excessive concurrency, timeout,
   cancellation, connection loss, oversized response, non-JSON response, and invalid schema;
9. source capability invalidation after `401`;
10. no document text leaving PDFx before source preflight passes;
11. no automatic provider or model fallback;
12. manifest provider and source-profile digest governing recovery;
13. bearer, headers, configuration, prompts, and responses being absent from errors and logs;
14. proxy work and log directories, existing log files, launch umask, bounded retention, and
    symlink-safe cleanup rejecting an unsafe setup before document text is sent;
15. synthetic sentinel and authorization values being absent from PDFx logs, authorization being
    absent from proxy logs, and any proxy request-content logging triggering the required private
    data boundary and disclosure;
16. the current leaflet failure reproducing as `Unauthorized` before the fix and translating
    through `codex-local` after it.

The regression policy gains this failure class and its fail-closed invariants.

## Acceptance evidence

Completion requires:

1. the new regression tests failing before the implementation and passing after it;
2. the full `yarn test`, `yarn typecheck`, and personal macOS build succeeding;
3. artifact inspection proving personal-source presence only in the personal bundle and proving
   all long-lived secrets absent from both bundles;
4. proxy-log sentinel and permission evidence proving the external logging boundary is safe;
5. a source preflight showing Codex OAuth route, exact model, and no Platform fallback;
6. the original seven-page leaflet translated through the personal source;
7. every exported page rendered to images and visually inspected for layout, colour, font,
   accent, citation, artwork, navigation, and page-dimension regressions;
8. text and PDF structure checks on the final export;
9. installation over the personal test app with the prior build retained as a rollback;
10. retry or clean restart of the failed translation job proving the user-visible
   `Unauthorized` defect is gone;
11. a commit containing the reusable implementation, regression coverage, checklist update, and
    verification evidence.

## Non-goals

- connecting the AI assistant to Codex quota;
- embedding or copying Codex OAuth tokens;
- embedding any API or proxy bearer in an application bundle;
- managing CLIProxyAPI OAuth login, account selection, updates, or quota;
- supporting a remote or LAN proxy;
- silently selecting a different model or provider;
- commercial provider settings, key storage, billing, or distribution;
- claiming official OpenAI support for the experimental personal bridge.
