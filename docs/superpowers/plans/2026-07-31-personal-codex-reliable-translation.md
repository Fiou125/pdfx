# Personal Codex Reliable Translation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development
> (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the personal macOS build run Reliable Translation through the pinned local
CLIProxyAPI Codex OAuth route, with no embedded secret, no OpenAI Platform fallback, and no effect
on the AI assistant.

**Architecture:** Keep the existing immutable plan, response cache, recovery, candidate QA,
atomic apply, and export pipeline. Replace only Reliable Translation's renderer-owned generic
provider seam with an `AiTranslationSource`; the personal implementation crosses a narrow IPC
boundary into an Electron main-process gateway that attests the configuration, listener,
executable, route, model, and log posture before releasing the local bearer over the already
attested socket. Separate main and preload entrypoints plus a renderer build alias make
`codex-local` absent from normal and web artifacts.

**Tech Stack:** Electron 38.4, React 19, TypeScript 5.9, Node 24, AI SDK 7, Zod 4, Node
`fs`/`crypto`/`net`/`http`/`child_process`, YAML 2.9.0, N-API 8 with Objective-C++ macOS
process APIs, Vite/electron-vite, Node test runner, pdf.js 5.7, pdf-lib 1.17, Poppler CLI tools.

## Global Constraints

- The source is named `CLIProxyAPI local (personal test)` in the interface and `codex-local` in
  manifests. It is explicitly an experimental third-party bridge, not an official Codex
  integration.
- The source is enabled only by `PDFX_PERSONAL_CODEX_TRANSLATION=1`, only on macOS, and only for
  Reliable Translation. `src/renderer/src/ai/useAiChat.ts` continues to use the existing
  `AiProvider` path.
- The fixed proxy is CLIProxyAPI `7.2.104`, commit `c9417c8a`, executable SHA-256
  `78ffbe83dd61ff7a9ed2fe1669b1ec46310abc20d238a9729f113dccf93fafc8`, at the effective
  user's `~/.local/bin/cli-proxy-api`.
- The fixed non-secret routing-profile SHA-256 is
  `2d65278525251d6fb54d46b0212b40f5bd026cdac606d4fbbcc62f00f6e51c40`; the endpoint is
  `127.0.0.1:8317`, the completion path is `/v1/chat/completions`, and the only model is
  `gpt-5.6-sol`.
- The bearer stays in the Electron main process. It is absent from IPC responses, renderer state,
  error messages, logs, crash data, manifests, caches, source files, built bundles, and commits.
- The main process accepts no renderer-provided host, port, URL, HTTP method, header, model,
  timeout, redirect policy, retry policy, or provider.
- No request follows redirects, honors proxy environment variables, reconnects after attestation,
  or falls back to another provider, model, or `api.openai.com`. Readiness opens one attested
  keep-alive connection; `/v1/models`, the synthetic completion, and every page translation use
  that same socket sequentially until invalidation.
- Source readiness uses only synthetic content. No PDF text reaches the proxy until configuration,
  log, listener, executable, authorization, model, and schema checks all pass.
- The personal gateway allows one translation request at a time. Existing provider builds keep
  their two-request concurrency.
- A `401` invalidates source readiness and is never retried. `429` and `5xx` remain retryable,
  with three total attempts, only after a completely framed response and only while the same
  attested keep-alive socket remains open. A closed or changed socket requires a complete new
  source preflight before any retry.
- Neither runtime PDFx nor its setup script opens or parses Codex OAuth token records. Route
  provenance is proved without trusting filenames alone: the pinned configuration excludes every
  Platform/custom route, the auth directory contains exactly one protected JSON record, and the
  pinned proxy completes the synthetic fixed-model capability request. Any ambiguity fails closed.
- Proxy work and log directories must be owned by the effective user with mode `0700`; proxy log
  files must be `0600`; the canonical launch-agent plist must contain integer `Umask = 63`
  (`077`), because macOS exposes no reliable runtime API for reading another process's umask.
- Exact process argv and established-socket ownership come from a personal-only N-API addon using
  `proc_pidpath`, `proc_pidinfo`, `PROC_PIDLISTFDS`, `PROC_PIDFDSOCKETINFO`, and
  `sysctl(KERN_PROCARGS2)`. Human-readable `ps` or `lsof` connection output is never treated as
  the final argv or connected-socket security boundary.
- Existing failed `openai` jobs are not migrated. A recoverable `codex-local` job requires the
  same source pages, provider, model, and source-profile digest.
- Every new failure class receives a failing-then-passing regression and an invariant in
  `docs/translation-regression-policy.md`.
- Completion requires `corepack yarn test`, `corepack yarn typecheck`, normal/personal packaged
  builds and artifact inspection, a personal macOS build, a forced recovery test, page-by-page
  structural comparison, and visual inspection of every page of the real seven-page leaflet.
- External writes, installation under `/Applications`, and `git push` stay in the primary agent;
  implementation or review subagents do not perform them.

## File Structure

- `src/shared/translation-source.ts`: provider-neutral closed request, identity, capability,
  disclosure, and result contracts.
- `src/shared/canonical-json.ts`: shared deterministic JSON canonicalization used by renderer and
  main without importing either runtime graph into the other.
- `src/shared/translation-prompt.ts`: versioned fixed translation instructions, canonical prompt,
  request-hash input, and main-process message construction.
- `src/shared/personal-codex-contract.ts`: bounded personal IPC request and response contracts.
- `src/main/personal-codex/pinned-profile.ts`: reviewed version, digest, endpoint, model, and
  limit constants included only in the personal main bundle.
- `src/main/personal-codex/config.ts`: secure configuration, opaque auth inventory, routing
  digest, launch-agent, and log-posture attestation.
- `src/main/personal-codex/process.ts`: macOS listener PID, UID, executable, argv, digest, version,
  and exact established-socket ownership attestation using `lsof`, the personal native addon,
  and fixed argument vectors.
- `src/main/personal-codex/transport.ts`: preconnected-socket HTTP primitive with bounded bodies,
  fixed routing, timeout, and no reconnect.
- `src/main/personal-codex/gateway.ts`: source readiness, synthetic capability test, serialized
  page translation, capability invalidation, and cancellation.
- `src/main/personal-codex/ipc.ts`: trusted-main-frame checks and personal IPC registration.
- `src/main/bootstrap.ts`, `src/main/index.ts`, `src/main/personal-index.ts`: shared application
  bootstrap and separate normal/personal main entrypoints.
- `src/preload/api.ts`, `src/preload/index.ts`, `src/preload/personal-index.ts`: shared base API
  and separate normal/personal preload surfaces.
- `src/renderer/src/translation/source.ts`: `AiTranslationSource` interface and active source
  integration.
- `src/renderer/src/translation/sources/provider-api.ts`: existing generic provider behavior for
  normal and web builds.
- `src/renderer/src/translation/sources/codex-local.ts`: personal IPC adapter with no credential
  handling.
- `scripts/setup-personal-codex.mjs`: explicit `--check` and `--apply` setup for private
  permissions, launch-agent umask, audit, restart, and bounded log cleanup.
- `native/personal/binding.gyp`, `native/personal/src/process-attestation.mm`,
  `scripts/build-personal-attestation.mjs`: personal-only exact macOS PID/path/argv and
  established-socket ownership helper.
- `electron-builder.personal.yml`: personal package overlay that includes only that helper.
- `scripts/inspect-personal-codex-artifacts.mjs`: normal/personal bundle and secret inspection.
- `scripts/verify-personal-codex-logs.mjs`: synthetic success/failure sentinels and redacted log
  inspection.
- `scripts/verify-leaflet-export.mjs`: page-by-page PDF boxes, rotation, annotation, link, and
  text-extraction structural comparison before visual review.
- `tests/personal-codex-*.test.mjs`: focused config, process, transport, IPC, source, build, and
  end-to-end regressions.
- `docs/vendor/cliproxyapi-7.2.104-attestation.md`: reviewed pinned-source contract and the
  operational proof used instead of reading OAuth records.

## Execution Preflight

Before Task 1, restore the worktree dependencies because the current Electron install is
incomplete, then prove the inherited branch is green:

```bash
git status --short
corepack yarn install --frozen-lockfile
corepack yarn test
corepack yarn typecheck
git status --short
```

Expected: only the active task's intentional files are present, the full inherited suite passes,
and dependency installation does not change `package.json` or `yarn.lock`. If the baseline fails,
record and resolve that inherited failure before attributing a red test to this plan.

---

### Task 1: Bind jobs and export provenance to one translation source

**Files:**

- Create: `src/shared/translation-source.ts`
- Create: `src/shared/canonical-json.ts`
- Create: `src/shared/translation-prompt.ts`
- Create: `tests/translation-prompt.test.mjs`
- Modify: `tsconfig.node.json`
- Modify: `tsconfig.web.json`
- Modify: `src/renderer/src/translation/types.ts:44-94`
- Modify: `src/renderer/src/translation/hash.ts`
- Modify: `src/main/translation-job-store.ts:166-216`
- Modify: `src/main/translation-job-store.ts:413-461`
- Modify: `src/renderer/src/translation/job.ts:69-94`
- Modify: `src/renderer/src/translation/job.ts:749-870`
- Modify: `tests/translation-manifest.test.mjs`
- Modify: `tests/translation-job-store.test.mjs`
- Modify: `tests/translation-export-report.test.mjs`

**Interfaces:**

- Produces:

```ts
export interface ClosedTranslationPageRequest {
  schema: 1
  task: 'translate-page'
  context: {
    sourceHash: string
    targetLanguage: string
    protectedTokens: string[]
    repeatedTerms: string[]
  }
  page: {
    pageId: string
    segments: Array<{ segment: number; text: string; budget: number }>
  }
}

export interface TranslationSourceIdentity {
  provider: string
  model: string
  sourceProfileDigest: string | null
}

export interface TranslationSourceDisclosure {
  label: string
  accountRoute: string | null
  relayNotice: string
  noPlatformFallback: boolean
  localFailureLogNotice: string | null
}

export interface TranslationSourceCapability {
  identity: TranslationSourceIdentity
  disclosure: TranslationSourceDisclosure
}
```

`translation-prompt.ts` exports one protocol version and one instruction list for both execution
paths:

```ts
export const TRANSLATION_PROMPT_PROTOCOL = 1 as const
export const TRANSLATION_INSTRUCTIONS = Object.freeze([
  'Translate every non-empty source segment into the target language.',
  'Return exactly one replacement per non-empty source segment, preserving indexes and order.',
  'Keep each replacement within its character budget when possible.',
  'Preserve every protected token and use the frozen repeated-term context consistently.'
])

export function buildTranslationPrompt(request: ClosedTranslationPageRequest): string
export function buildTranslationMessages(
  request: ClosedTranslationPageRequest
): ReadonlyArray<{ role: 'system' | 'user'; content: string }>
export function canonicalTranslationRequestHashInput(
  request: ClosedTranslationPageRequest
): string
```

The normal provider uses `buildTranslationPrompt`. The personal main process uses
`buildTranslationMessages`, whose system content is the same four joined instructions and whose
user content is the same canonical request JSON. `canonicalTranslationRequestHashInput`
canonicalizes `{ promptProtocol: 1, requestSchema: request.schema, prompt }`; changing instructions
therefore requires incrementing `TRANSLATION_PROMPT_PROTOCOL` and cannot reuse an old response
cache entry.

- Extends `TranslationJobManifest` with `sourceProfileDigest?: string`.
- Extends `TranslationExportSnapshot` and `TranslationExportReport` with immutable `provider`,
  `model`, and `sourceProfileDigest: string | null`.

- [ ] **Step 1: Write the manifest and export provenance failures**

Add tests that create a personal manifest and prove the profile survives export:

```js
const manifest = makeManifest({
  sourceHash: 'a'.repeat(64),
  targetLanguage: 'fr',
  pageIds: ['page-1'],
  provider: 'codex-local',
  model: 'gpt-5.6-sol',
  sourceProfileDigest: 'b'.repeat(64),
  now: new Date('2026-07-31T09:00:00Z')
})
assert.equal(manifest.sourceProfileDigest, 'b'.repeat(64))

const report = buildTranslationExportReport(
  appliedSnapshot(manifest),
  'c'.repeat(64)
)
assert.deepEqual(
  {
    provider: report.provider,
    model: report.model,
    sourceProfileDigest: report.sourceProfileDigest
  },
  {
    provider: 'codex-local',
    model: 'gpt-5.6-sol',
    sourceProfileDigest: 'b'.repeat(64)
  }
)
```

Also prove that `codex-local` without a 64-character lowercase SHA-256 is rejected, while an
existing `mock` or `openai` manifest without the optional field remains readable.

In `tests/translation-prompt.test.mjs`, prove the normal prompt and personal message array contain
the same ordered instructions and byte-identical canonical request payload, and that either a
request change or prompt-protocol bump changes the canonical request-hash input.

- [ ] **Step 2: Run the focused tests in red**

Run:

```bash
node --test tests/translation-manifest.test.mjs \
  tests/translation-job-store.test.mjs \
  tests/translation-export-report.test.mjs \
  tests/translation-prompt.test.mjs
```

Expected: FAIL because `sourceProfileDigest` is not retained, validated, or exported and the
shared prompt protocol module does not exist.

- [ ] **Step 3: Add the shared contracts and manifest field**

Include `src/shared/**/*` in both TypeScript projects. Add the exact interfaces and versioned
prompt builders above. Move the stable JSON canonicalizer needed by the shared builder out of the
renderer-only module without changing its behavior, and keep a renderer re-export if existing
imports need it. Extend
`MakeManifestInput` and `makeManifest`:

```ts
const sourceProfileDigest =
  input.sourceProfileDigest === undefined ? undefined : input.sourceProfileDigest
if (input.provider === 'codex-local' && !/^[a-f0-9]{64}$/.test(sourceProfileDigest ?? '')) {
  throw new Error('codex-local requires an attested source profile digest')
}
```

Keep the manifest at `schema: 1`; this is an additive field, and old non-personal jobs remain
readable.

- [ ] **Step 4: Make the complete source identity immutable in the main store**

Allow `sourceProfileDigest` in the closed manifest key set. Validate it as optional SHA-256 and
require it for `provider === 'codex-local'`. Extend `assertImmutableIdentity`:

```ts
if (
  replacement.targetLanguage !== existing.targetLanguage ||
  replacement.provider !== existing.provider ||
  replacement.model !== existing.model ||
  replacement.sourceProfileDigest !== existing.sourceProfileDigest
) {
  throw new Error('immutable translation source identity cannot be changed')
}
```

Add one test per field so a renderer cannot rewrite provenance after the first manifest write.

- [ ] **Step 5: Carry source identity through snapshots and sidecars**

Freeze `provider`, `model`, and `sourceProfileDigest ?? null` into the snapshot, include them in
`provenanceToken`, and copy them to `TranslationExportReport`. Assert that mutating any one before
the second export validation invalidates the captured snapshot.

- [ ] **Step 6: Verify and commit**

Run:

```bash
node --test tests/translation-manifest.test.mjs \
  tests/translation-job-store.test.mjs \
  tests/translation-export-report.test.mjs \
  tests/translation-prompt.test.mjs
corepack yarn typecheck
```

Expected: all focused tests and both TypeScript projects pass.

```bash
git add src/shared/translation-source.ts src/shared/canonical-json.ts \
  src/shared/translation-prompt.ts \
  tests/translation-prompt.test.mjs tsconfig.node.json tsconfig.web.json \
  src/renderer/src/translation/types.ts src/renderer/src/translation/hash.ts \
  src/main/translation-job-store.ts \
  src/renderer/src/translation/job.ts tests/translation-manifest.test.mjs \
  tests/translation-job-store.test.mjs tests/translation-export-report.test.mjs
git commit -m "feat(translate): bind jobs to source profiles"
```

---

### Task 2: Attest the personal configuration and private logging posture

**Files:**

- Create: `src/main/personal-codex/errors.ts`
- Create: `src/main/personal-codex/pinned-profile.ts`
- Create: `src/main/personal-codex/config.ts`
- Create: `scripts/setup-personal-codex.mjs`
- Create: `docs/vendor/cliproxyapi-7.2.104-attestation.md`
- Create: `tests/personal-codex-config-attestation.test.mjs`
- Create: `tests/personal-codex-setup.test.mjs`
- Modify: `package.json`
- Modify: `yarn.lock`

**Interfaces:**

- Produces:

```ts
export type PersonalCodexBoundaryCode =
  | 'proxy-unavailable'
  | 'unexpected-listener'
  | 'configuration-permissions'
  | 'route-ambiguity'
  | 'unauthorized-client-key'
  | 'unsupported-proxy-version'
  | 'model-unavailable'
  | 'incompatible-response-schema'
  | 'unsafe-proxy-logging'
  | 'cancelled'

export interface PersonalCodexPublicProfile {
  source: 'codex-local'
  model: 'gpt-5.6-sol'
  proxyVersion: '7.2.104'
  proxyCommit: 'c9417c8a'
  executableDigest: string
  attestationHelperDigest: string
  routingDigest: string
  sourceProfileDigest: string
}

export interface AttestedPersonalCodexConfig {
  readonly configPath: string
  readonly authDir: string
  readonly publicProfile: PersonalCodexPublicProfile
  withBearer<T>(operation: (bearer: string) => Promise<T>): Promise<T>
}

export function attestPersonalCodexConfig(
  dependencies?: PersonalCodexConfigDependencies
): Promise<AttestedPersonalCodexConfig>
```

- `AttestedPersonalCodexConfig` has no serializable bearer property; `JSON.stringify` and error
  formatting cannot reveal it.
- Task 2 tests inject a valid `attestationHelperDigest`; production accepts no fallback or dummy
  value. Task 3 produces the real digest, and Task 4 wires it into the personal main graph.

- [ ] **Step 1: Pin the upstream route-provenance contract before writing code**

Review only the immutable CLIProxyAPI source at commit
`c9417c8ae9b16fabc0386ca35d36f13bf8b1d678`. Record exact source links and line references in
`docs/vendor/cliproxyapi-7.2.104-attestation.md`. At minimum review `internal/config/config.go`,
`internal/config/config_load.go`, `cmd/server/main.go`, `sdk/cliproxy/service_config.go`, and
`internal/api/handlers/management/auth_files.go` for:

- the separate `codex-api-key` configuration route;
- file-backed Codex OAuth support;
- client `api-keys` being inbound proxy authorization, not upstream Platform credentials;
- management endpoints being disabled when `remote-management.secret-key` is empty;
- the model registry and completion request being served from the loaded auth manager.
- omitted retry/quota/routing fields resolving to the exact effective values hashed below, and
  the working-directory `.env` plus process environment keys that can select alternate stores.

Also record that these are CLIProxyAPI's technical contracts, not an OpenAI endorsement or a
commercial authorization. This personal experiment remains unsupported by OpenAI unless a
separate official contract is obtained; do not turn upstream README claims into official-product
copy.

The document must state the executable digest and the operational proof used by PDFx:

```text
closed config has zero codex-api-key/openai-compatible/custom upstream routes
+ exactly one regular protected JSON auth record
+ pinned CLIProxyAPI process and argv
+ gpt-5.6-sol appears in /v1/models
+ a strict synthetic completion succeeds
= accepted codex-oauth route for this personal profile
```

Do not introduce a management key and do not call `/v0/management/auth-files`; that response can
include account metadata and its fallback implementation opens credential files. If the pinned
source review cannot prove the operational chain above, stop this plan before adding the
integration.

- [ ] **Step 2: Add YAML 2.9.0 and write the red matrix**

Run:

```bash
corepack yarn add --dev yaml@2.9.0
```

Build temporary fixtures in `tests/personal-codex-config-attestation.test.mjs`. Cover:

- missing config;
- symlinked config;
- wrong owner;
- group or other mode bits;
- file larger than 64 KiB;
- malformed YAML and duplicate keys;
- zero or two `api-keys`;
- non-loopback host or wrong port;
- any extra top-level/nested configuration key, `.env` in the working directory, TLS, global
  proxy, plugin/store, alias/mapping, payload override, retry, quota fallback, or session affinity;
- `debug: true`, `logging-to-file: true`, or usage statistics enabled;
- remote management or management secret enabled;
- any API-key/custom-upstream provider route;
- missing, extra, symlinked, wrong-owner, or non-`0600` auth inventory file;
- work/auth/log directory not `0700`;
- existing log file not `0600`, oversized launch-agent log, excess archive/error-log retention,
  or log symlink;
- canonical LaunchAgent missing, symlinked, wrong-owner, group/world-writable, wrong label,
  wrong executable/config argv, wrong working directory, wrong log paths, or missing integer
  `Umask: 63`;
- a sentinel bearer appearing in `JSON.stringify(result)`, thrown errors, or captured logger
  arguments.

- [ ] **Step 3: Run the config and setup tests in red**

Run:

```bash
node --test tests/personal-codex-config-attestation.test.mjs \
  tests/personal-codex-setup.test.mjs
```

Expected: FAIL because the personal config and setup modules do not exist.

- [ ] **Step 4: Pin the reviewed profile**

Implement:

```ts
export const PERSONAL_CODEX_PIN = Object.freeze({
  source: 'codex-local' as const,
  model: 'gpt-5.6-sol' as const,
  proxyVersion: '7.2.104' as const,
  proxyCommit: 'c9417c8a' as const,
  executableSha256: '78ffbe83dd61ff7a9ed2fe1669b1ec46310abc20d238a9729f113dccf93fafc8',
  routingSha256: '2d65278525251d6fb54d46b0212b40f5bd026cdac606d4fbbcc62f00f6e51c40',
  host: '127.0.0.1' as const,
  port: 8317 as const,
  modelsPath: '/v1/models' as const,
  completionsPath: '/v1/chat/completions' as const,
  launchAgentLabel: 'com.pe.cliproxyapi' as const,
  launchAgentRelativePath: 'Library/LaunchAgents/com.pe.cliproxyapi.plist' as const,
  workRelativePath: '.cli-proxy-api' as const,
  configRelativePath: '.cli-proxy-api/config.yaml' as const,
  launchAgentLogRelativePath: '.cli-proxy-api/logs/launchagent.log' as const,
  maximumConfigBytes: 64 * 1024,
  maximumRequestBytes: 1024 * 1024,
  maximumResponseBytes: 2 * 1024 * 1024,
  maximumLaunchAgentLogBytes: 8 * 1024 * 1024,
  maximumErrorLogFiles: 10,
  maximumArchivedLaunchAgentLogs: 3,
  requestTimeoutMs: 120_000
})
```

Derive executable and configuration paths from `userInfo().homedir`; never consult `HOME`.

- [ ] **Step 5: Open and parse the config without path races**

Use `open(path, O_RDONLY | O_NOFOLLOW)`, then `FileHandle.stat()` and descriptor-based
`readFile()`. Require a regular file owned by `process.geteuid()`, mode `0600`, bounded size, and
the canonical parent/name.

Parse with:

```ts
const document = parseDocument(source, {
  schema: 'core',
  uniqueKeys: true,
  maxAliasCount: 0
})
if (document.errors.length > 0 || document.warnings.length > 0) {
  throw boundaryError('route-ambiguity', 'CLIProxyAPI configuration is not canonical.')
}
const value = document.toJS({ maxAliasCount: 0 })
```

Require the exact top-level key set currently reviewed:

```text
api-keys
auth-dir
disable-cooling
host
port
remote-management
```

Resolve omitted fields only through the audited `7.2.104` defaults. This closed set rejects TLS,
global proxy, `.env`-selected stores, plugins, `codex-api-key`, OpenAI-compatible routes, model
aliases/mappings, payload overrides, pprof, management UI, and proxy-side retry/fallback
configuration. Require the proxy working directory to contain no `.env`.
Require the exact `remote-management` key set
`allow-remote | disable-control-panel`, with values `false | true`; `secret-key` must be absent.

Build and canonicalize exactly this non-secret routing object:

```ts
{
  apiKeyCount: 1,
  authDir: '~/.cli-proxy-api',
  debug: false,
  disableCooling: true,
  errorLogsMaxFiles: 10,
  globalProxyConfigured: false,
  host: '127.0.0.1',
  loggingToFile: false,
  maxRetryCredentials: 0,
  port: 8317,
  providerRouteCount: 0,
  quotaAntigravityCredits: false,
  quotaSwitchPreviewModel: false,
  quotaSwitchProject: false,
  remoteManagementAllowRemote: false,
  remoteManagementDisableControlPanel: true,
  remoteManagementHasSecret: false,
  requestRetry: 0,
  routingSessionAffinity: false,
  routingStrategy: 'round-robin',
  tlsEnabled: false,
  usageStatisticsEnabled: false
}
```

Require its SHA-256 to equal the pinned routing digest. Reject ambiguous provider routes rather
than choosing one. With one opaque auth record, `maxRetryCredentials: 0` has no alternate
credential to select; proxy-side request retries and every quota/model fallback resolve to
disabled.

- [ ] **Step 6: Attest the opaque auth inventory, LaunchAgent, and logs**

At runtime, list the canonical auth directory without following links. Require exactly one
regular, user-owned, mode-`0600` JSON authentication record and no other credential record. Do
not open it and do not infer its provider from its filename. Require the work directory and
`logs` directory to be `0700`, every existing log file to be regular/user-owned/`0600`, and
reject every symlink. Require `launchagent.log` to be at most 8 MiB, no more than three archived
launch-agent logs, and no more than ten request-error logs.

Open the canonical LaunchAgent plist with `O_NOFOLLOW`, bound its size, and parse it through
`/usr/bin/plutil -convert json -o - -- <descriptor-backed temporary copy>` created mode `0600`
inside a validated `mkdtemp` directory. Require:

```text
Label = com.pe.cliproxyapi
ProgramArguments = [canonicalExecutable, -config, canonicalConfigPath]
WorkingDirectory = canonicalWorkDirectory
StandardOutPath = canonicalLaunchAgentLog
StandardErrorPath = canonicalLaunchAgentLog
KeepAlive = true
ProcessType = Interactive
RunAtLoad = true
ThrottleInterval = 30
Umask = 63
```

Require that exact plist key set. In particular, reject `EnvironmentVariables`, alternate
program fields, sockets, or inherited proxy configuration.

Delete only the exact validated temporary directory. This plist is the runtime evidence for
private-file umask; do not claim to read an already-running process's umask.

Compute `sourceProfileDigest` from the pinned source/model/version/commit/executable/routing
digests, build-attested native-helper digest, canonical LaunchAgent digest,
`TRANSLATION_PROMPT_PROTOCOL`, and the operational route kind `codex-oauth`. A prompt protocol
change therefore prevents personal recovery against responses created under different
instructions. Keep the bearer only inside a closure:

```ts
return Object.freeze({
  configPath,
  authDir,
  publicProfile,
  async withBearer(operation) {
    return operation(clientBearer)
  }
})
```

Never attach the raw YAML, auth filename, email, account id, or bearer to an error.

- [ ] **Step 7: Implement explicit setup audit and repair**

`node scripts/setup-personal-codex.mjs --check` performs a read-only audit. `--apply` first
validates these exact targets:

```text
~/.cli-proxy-api
~/.cli-proxy-api/logs
~/.cli-proxy-api/config.yaml
~/Library/LaunchAgents/com.pe.cliproxyapi.plist
```

It verifies the one opaque auth record's path, ownership, regular-file type, and permissions
without opening it. It then:

1. creates or attests `~/.cli-proxy-api/backups` as `0700`;
2. copies the launch-agent descriptor bytes to a new `O_EXCL`, mode-`0600`, timestamped backup;
3. applies `0700` to the work and log directories;
4. applies `0600` to config, auth, existing log, and backup files;
5. runs `/usr/bin/plutil -replace Umask -integer 63` against the exact plist;
6. rotates a regular `launchagent.log` over 8 MiB to a mode-`0600` timestamped sibling, keeps the
   newest three, and removes only excess regular request-error logs beyond the newest ten,
   refusing symlinks throughout;
7. restarts the exact label with `/bin/launchctl bootout` then `/bin/launchctl bootstrap`;
8. reruns `--check`.

Use `execFile`/`spawn` with argument arrays and `shell: false`; do not interpolate a command
string. `--check` must initially fail on the live snapshot observed on 31 July 2026: work/log
directories `0755`, log files `0644`, and no LaunchAgent `Umask`.

- [ ] **Step 8: Verify and commit**

Run:

```bash
node --test tests/personal-codex-config-attestation.test.mjs \
  tests/personal-codex-setup.test.mjs
corepack yarn typecheck:node
```

Expected: the complete negative matrix and redaction tests pass. Do not run `--apply` yet.

```bash
git add package.json yarn.lock src/main/personal-codex/errors.ts \
  src/main/personal-codex/pinned-profile.ts src/main/personal-codex/config.ts \
  scripts/setup-personal-codex.mjs tests/personal-codex-config-attestation.test.mjs \
  tests/personal-codex-setup.test.mjs docs/vendor/cliproxyapi-7.2.104-attestation.md
git commit -m "feat(translate): attest personal Codex profile"
```

---

### Task 3: Authenticate the listener and send fixed bounded HTTP requests

**Files:**

- Create: `native/personal/binding.gyp`
- Create: `native/personal/src/process-attestation.mm`
- Create: `scripts/build-personal-attestation.mjs`
- Create: `src/main/personal-codex/process.ts`
- Create: `src/main/personal-codex/strict-json.ts`
- Create: `src/main/personal-codex/transport.ts`
- Create: `src/main/personal-codex/gateway.ts`
- Create: `tests/personal-codex-native-process.test.mjs`
- Create: `tests/personal-codex-listener-transport.test.mjs`
- Create: `tests/personal-codex-gateway.test.mjs`
- Modify: `.gitignore`
- Modify: `package.json`

**Interfaces:**

- Produces:

```ts
export interface AttestedLoopbackConnection {
  readonly socket: Socket
  readonly tuple: {
    readonly clientAddress: '127.0.0.1'
    readonly clientPort: number
    readonly serverAddress: '127.0.0.1'
    readonly serverPort: 8317
  }
  readonly listenerPid: number
  readonly publicProfile: PersonalCodexPublicProfile
}

export interface PersonalCodexGateway {
  checkReadiness(signal: AbortSignal): Promise<TranslationSourceCapability>
  translate(
    request: ClosedTranslationPageRequest,
    requestId: string,
    signal: AbortSignal
  ): Promise<unknown>
  invalidate(): void
}
```

- Consumes `AttestedPersonalCodexConfig` from Task 2.
- Produces sanitized boundary errors with only `PersonalCodexBoundaryCode` and safe messages.

- [ ] **Step 1: Write process and transport failures with injected dependencies**

The tests must prove rejection for:

- no listener;
- multiple listener PIDs;
- native helper unsupported platform, invalid PID, vanished process, overlong argv, malformed
  `KERN_PROCARGS2`, or embedded NUL;
- wrong PID, parent PID, effective UID, LaunchAgent label/PID, canonical executable path,
  executable owner, executable write permissions, executable SHA-256, proxy version, proxy
  commit, or exact `-config` argv;
- forbidden proxy, provider, Home, Git, Postgres, or object-store process environment key;
- listener replacement after socket connection;
- missing, wrong, or changed owner for the exact established client/server socket tuple;
- process death before the authenticated write;
- redirect, alternate host/path/method/model, proxy environment variables, reconnect attempt,
  timeout, early close, non-JSON body, oversized headers/body/response, duplicate response fields,
  empty choices, and malformed structured content;
- any wire-observed request header outside the exact fixed allowlist, or any missing fixed `host`
  header;
- a second concurrent translation request;
- `401` invalidating a previously successful readiness result;
- `429`/`5xx` retry on the same open connection, and refusal to retry after that connection
  closes;
- bearer, request body, and response body appearing in an error or logger.

- [ ] **Step 2: Run the listener and gateway tests in red**

Run:

```bash
node --test tests/personal-codex-native-process.test.mjs \
  tests/personal-codex-listener-transport.test.mjs \
  tests/personal-codex-gateway.test.mjs
```

Expected: FAIL because the listener, transport, and gateway modules do not exist.

- [ ] **Step 3: Build a personal-only exact process identity helper**

Create a second N-API target under `native/personal`; do not add exports to `glass.node`. Export
only:

```ts
inspectProcess(pid: number): {
  pid: number
  parentPid: number
  effectiveUid: number
  executablePath: string
  argv: string[]
  environmentKeys: string[]
}

ownsTcpConnection(
  pid: number,
  tuple: {
    clientAddress: '127.0.0.1'
    clientPort: number
    serverAddress: '127.0.0.1'
    serverPort: 8317
  }
): boolean
```

On macOS, implement `executablePath` with `proc_pidpath`, effective UID with
`proc_pidinfo(PROC_PIDTBSDINFO)`, take `parentPid` from the same kernel record, and read the real
NUL-delimited argv/environment with `sysctl(CTL_KERN, KERN_PROCARGS2, pid)`. Require a positive
bounded PID, cap returned bytes at 64 KiB, parse `argc` and every terminator exactly, reject
truncation/trailing ambiguity, and return copied argv plus environment key names only. Never
return environment values. On every native error, return only a stable code and never raw process
memory.

Implement `ownsTcpConnection` with `proc_pidinfo(PROC_PIDLISTFDS)` followed by
`proc_pidfdinfo(PROC_PIDFDSOCKETINFO)` for socket descriptors. Accept only one exact `AF_INET`,
TCP, established server-side tuple whose local endpoint is `127.0.0.1:8317` and whose remote
endpoint is the supplied ephemeral client port. Reject IPv4-mapped IPv6, wildcard addresses,
multiple matches, vanished descriptors, truncation, and every unsupported socket family. The
function receives no bearer and returns only a boolean or stable native error code.

`scripts/build-personal-attestation.mjs` mirrors the existing universal build but writes only
`native/personal/build/Release/personal-attestation.node`. Add
`"build:personal-native": "node scripts/build-personal-attestation.mjs"`. After the universal
binary is final, write its lowercase SHA-256 to
`native/personal/build/Release/personal-attestation.sha256`; this generated file is gitignored.
This script is never called by normal `postinstall` or normal builds.

- [ ] **Step 4: Resolve listener ownership and attest the exact native result**

After `net.createConnection({ host: '127.0.0.1', port: 8317, family: 4 })` succeeds, require
`socket.address()`, `socket.remoteAddress`, and `socket.remotePort` to yield the exact IPv4 tuple,
then call only:

```ts
execFile('/usr/sbin/lsof', [
  '-nP',
  '-a',
  '-iTCP@127.0.0.1:8317',
  '-sTCP:LISTEN',
  '-Fpcu'
])
execFile('/bin/launchctl', [
  'print',
  `gui/${effectiveUid}/com.pe.cliproxyapi`
])
execFile(canonicalExecutable, ['-h'])
```

Parse one PID and UID from `lsof`, then require the native result to report the same PID and UID,
parent PID `1`, the canonical executable, and the exact argv
`[executable, '-config', configPath]`. Require the canonical `launchctl print` domain/label to
report that same PID; this binds the live process to the already-attested plist and its umask.
Pass the client tuple to `ownsTcpConnection` and require the same attested PID to own exactly the
reverse established server tuple. This is the ownership proof for the already-connected socket;
the listening PID alone is insufficient.
Reject environment keys for proxy/store/provider overrides, including all case variants of
`HOME_JWT`, `PGSTORE_*`, `GITSTORE_*`, `OBJECTSTORE_*`, `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`,
`OPENAI_API_KEY`, and `CODEX_API_KEY`. Never parse `ps` output for this boundary. Hash an
`O_NOFOLLOW` descriptor for the executable; require a regular file owned by the effective UID and
not group/world-writable. Parse the first version line as exactly `7.2.104` / `c9417c8a`.
Immediately before every authenticated write, repeat config/profile attestation, require the same
PID and process identity, repeat `process.kill(pid, 0)`, and repeat exact tuple ownership against
the live socket. Any mismatch destroys the socket and invalidates readiness before the bearer is
released.

Bound every `execFile` output to 64 KiB, parse only the required PID/UID/version fields, and
discard stdout/stderr before constructing any error. Never attach raw `launchctl`, `lsof`, or
binary-help output to a logger or boundary error.

- [ ] **Step 5: Reuse exactly one attested keep-alive socket**

Create one custom `http.Agent` with `keepAlive: true`, `maxSockets: 1`, and `maxFreeSockets: 1`.
Its `createConnection` returns only the attested socket on the first invocation and throws on
every later invocation. Reuse that same agent for `/v1/models`, the synthetic completion, and all
page requests. Pass it to `http.request`; set `host`, `port`, `method`, `path`, `maxHeaderSize`,
and timeout from pinned constants. Never use `fetch`, a proxy-environment agent, or a URL supplied
by a caller. A `close` or unexpected `agentRemove` event invalidates the capability; no code path
may create a replacement socket inside that readiness lifecycle.

Every outgoing request has only:

```ts
{
  host: '127.0.0.1:8317',
  authorization: `Bearer ${bearer}`,
  accept: 'application/json',
  'accept-encoding': 'identity',
  connection: 'keep-alive'
}
```

POST additionally has `content-type: application/json` and the exact `content-length`; GET has no
body headers. In the transport tests, inspect the fake server's `rawHeaders` on the wire and
require exactly that fixed lowercase key set, plus the two POST-only keys; do not rely only on
request options. Buffer at most 2 MiB, abort at 120 seconds, reject every `3xx`, destroy the
socket on abort/framing/protocol error, reject any response `content-encoding` other than
absent/`identity`, and require an `application/json` media type. Expose only `status`,
`retry-after`, and provider request-id headers after strict type, character, and length
validation. Sanitize all failures before returning them.

Parse bounded JSON through `strict-json.ts`: first require native `JSON.parse` syntax, then parse
the same bytes with YAML's JSON schema and `uniqueKeys: true`, reject every parser
error/warning/alias, and require the two parsed values to canonicalize identically. Use this for
both the outer provider response and `choices[0].message.content`; never include parser excerpts
in errors.

- [ ] **Step 6: Build readiness and translation bodies in the main process**

Readiness creates and attests one connection, then performs two sequential authenticated requests
on that same keep-alive socket with synthetic content:

1. `GET /v1/models`, requiring an exact `gpt-5.6-sol` id;
2. `POST /v1/chat/completions` with the fixed model and a synthetic
   `PDFX_CAPABILITY_SENTINEL_20260731`, requiring the same strict replacement schema as a page.

Translation calls the shared `buildTranslationMessages(closedRequest)` from Task 1. This gives
the personal main process the same ordered fixed instructions and canonical request bytes as the
normal provider without accepting renderer-supplied instructions. It reconstructs:

```ts
{
  model: 'gpt-5.6-sol',
  temperature: 0,
  stream: false,
  max_completion_tokens: 8192,
  messages: buildTranslationMessages(closedRequest),
  response_format: {
    type: 'json_schema',
    json_schema: {
      name: 'pdfx_translation_page',
      strict: true,
      schema: {
        type: 'object',
        additionalProperties: false,
        required: ['replacements'],
        properties: {
          replacements: {
            type: 'array',
            items: {
              type: 'object',
              additionalProperties: false,
              required: ['segment', 'text'],
              properties: {
                segment: { type: 'integer', minimum: 0 },
                text: { type: 'string', minLength: 1 }
              }
            }
          }
        }
      }
    }
  }
}
```

Parse only `choices[0].message.content`, then JSON-parse it. The renderer will independently apply
Zod, exact-index, order, and protected-token checks.

- [ ] **Step 7: Serialize calls, cache readiness, and invalidate safely**

Allow one translation call at a time. A readiness result is valid only for the exact
`sourceProfileDigest`, process identity, and still-open established connection. Re-attest the
config, listener, process, and exact socket-owner tuple immediately before releasing the bearer
for every request, including both readiness requests and every page attempt; compare the profile
digest to the cached capability before sending PDF text.

Each attempt uses `withBearer` from that freshly attested configuration object and discards the
closure after the request settles; the gateway never caches a bearer string or an old
`withBearer` closure across attempts.

Classify responses explicitly:

- `401` is terminal, never retried, and invalidates readiness;
- `429` and `5xx` may use the existing maximum of three total attempts only when the prior
  response framing completed and the same attested socket remains open; repeat all pre-write
  attestations before each retry;
- other well-formed `4xx` responses are terminal for that page attempt but do not invalidate an
  otherwise unchanged capability;
- `3xx`, `1xx`, impossible status values, framing/security violations, config/profile/process/
  tuple changes, socket close, abort, or reconnect attempt destroy the socket and invalidate
  readiness.

After invalidation, translation is disabled until `checkReadiness` establishes and proves a new
socket from the beginning. The gateway receives an `AbortSignal`; request ownership and
cancellation remain the IPC layer's responsibility.

- [ ] **Step 8: Verify and commit**

Run:

```bash
corepack yarn build:personal-native
node --test tests/personal-codex-native-process.test.mjs \
  tests/personal-codex-listener-transport.test.mjs \
  tests/personal-codex-gateway.test.mjs
corepack yarn typecheck:node
```

Expected: all process, transport, redaction, concurrency, and invalidation tests pass without
contacting the real proxy.

```bash
git add native/personal/binding.gyp native/personal/src/process-attestation.mm \
  scripts/build-personal-attestation.mjs .gitignore package.json \
  src/main/personal-codex/process.ts src/main/personal-codex/strict-json.ts \
  src/main/personal-codex/transport.ts \
  src/main/personal-codex/gateway.ts tests/personal-codex-listener-transport.test.mjs \
  tests/personal-codex-native-process.test.mjs tests/personal-codex-gateway.test.mjs
git commit -m "feat(translate): add attested Codex gateway"
```

---

### Task 4: Expose the gateway only through the personal main and preload entrypoints

**Files:**

- Create: `src/shared/personal-codex-contract.ts`
- Create: `src/main/bootstrap.ts`
- Create: `src/main/personal-index.ts`
- Create: `src/main/personal-codex/ipc.ts`
- Modify: `src/main/index.ts:1-88`
- Modify: `src/main/window.ts:34-84`
- Create: `src/preload/api.ts`
- Create: `src/preload/personal-index.ts`
- Modify: `src/preload/index.ts:1-98`
- Modify: `src/preload/index.d.ts`
- Modify: `electron.vite.config.ts:1-51`
- Modify: `vite.config.web.ts:19-27`
- Modify: `dev-vars.ts:79-96`
- Modify: `src/renderer/src/env.d.ts`
- Modify: `electron-builder.yml`
- Create: `electron-builder.personal.yml`
- Modify: `package.json`
- Create: `tests/personal-codex-ipc.test.mjs`
- Create: `tests/personal-codex-build-profile.test.mjs`

**Interfaces:**

- Produces optional personal preload surface:

```ts
export interface PersonalCodexRendererApi {
  checkReadiness(requestId: string): Promise<PersonalCodexReadinessEnvelope>
  translatePage(request: PersonalCodexTranslationRequest): Promise<PersonalCodexResultEnvelope>
  cancel(requestId: string): Promise<void>
}

export interface PersonalCodexTranslationRequest {
  operation: 'translate-page'
  requestId: string
  payload: ClosedTranslationPageRequest
}
```

The only channel names are fixed in the personal graph:

```ts
export const PERSONAL_CODEX_CHANNELS = Object.freeze({
  readiness: 'personal-codex:readiness',
  translatePage: 'personal-codex:translate-page',
  cancel: 'personal-codex:cancel'
})
```

- Normal `window.api` has no runtime `codexTranslation` property.
- `codex-local` and `gpt-5.6-sol` are fixed by the personal IPC channel and returned capability,
  not serialized as renderer choices. This resolves the design's two descriptions safely: the
  page payload contains no provider/model, while the handler validates against one fixed
  source/model and overwrites every upstream field.

- [ ] **Step 1: Write IPC boundary and build-profile tests**

Test trusted sender acceptance and rejection for:

- wrong `webContents`;
- subframe;
- URL different from the main-process-pinned approved app URL/origin;
- a navigated page whose sender URL equals `webContents.getURL()` but whose URL or navigation
  epoch differs from the original approved binding;
- destroyed, navigated, closed, or stale window;
- unknown operation or any renderer-provided source/model field;
- renderer-provided URL/header/method/provider/timeout/retry fields;
- invalid UUID request id;
- language outside the exact `fr | en | de | es | it | pt` allowlist;
- empty, duplicate, reordered, negative, or excessive segment indexes;
- more than 5,000 segments;
- individual text over 128 KiB or aggregate UTF-8 request over 1 MiB;
- source-readiness cancellation using its own validated request id;
- cancellation from another window or an unknown/completed request id.

The build-profile test must also prove `PDFX_PERSONAL_CODEX_TRANSLATION=1` combined with
`PDFX_EMBED_AI_KEYS=1` throws before a build starts, and that a missing, malformed, or tampered
personal native addon/digest aborts the personal build or load before IPC registration. Assert
that renderer CSP still has no `127.0.0.1` or other new `connect-src`; only main may use the
loopback transport.

- [ ] **Step 2: Run the focused tests in red**

Run:

```bash
node --test tests/personal-codex-ipc.test.mjs \
  tests/personal-codex-build-profile.test.mjs
```

Expected: FAIL because contracts, guards, and profile entrypoints do not exist.

- [ ] **Step 3: Define a closed runtime validator**

In `src/shared/personal-codex-contract.ts`, validate plain records with exact key sets. Do not
accept class instances, accessors, symbols, extra keys, non-finite numbers, or shared/mutated
arrays. Clone accepted data into fresh arrays and strings before passing it to the gateway.

Return envelopes instead of throwing Electron-serialized provider errors:

```ts
export type PersonalCodexReadinessEnvelope =
  | {
      ok: true
      requestId: string
      capability: TranslationSourceCapability
    }
  | {
      ok: false
      requestId: string
      error: PersonalCodexPublicError
    }

export interface PersonalCodexPublicError {
  code: PersonalCodexBoundaryCode
  message: string
  status: number | null
  retryable: boolean
  retryAfterMs: number | null
}

export type PersonalCodexResultEnvelope =
  | { ok: true; requestId: string; object: unknown }
  | {
      ok: false
      requestId: string
      error: PersonalCodexPublicError
    }
```

- [ ] **Step 4: Add trusted-main-frame IPC registration**

When the main process creates the window, derive the intended packaged file URL or fixed
development-server URL from the same trusted bootstrap constants used by `loadFile`/`loadURL`,
not from `webContents.getURL()` after navigation. Create an opaque monotonically increasing
navigation epoch and pin:

```ts
interface ApprovedPersonalCodexRenderer {
  webContentsId: number
  exactUrl: string
  httpOrigin: string | null
  navigationEpoch: number
  active: boolean
}
```

For `file:` builds, require the exact canonical app file URL; for the fixed development server,
require both the exact normalized URL and its predeclared origin. Only bootstrap code may approve
a binding after the intended main frame finishes loading. The renderer cannot request approval.

`assertTrustedPersonalCodexSender(event, expectedWindow, approvedBinding)` requires:

```ts
event.sender === expectedWindow.webContents
event.senderFrame !== null
event.senderFrame === expectedWindow.webContents.mainFrame
approvedBinding.active
approvedBinding.webContentsId === expectedWindow.webContents.id
approvedBinding.navigationEpoch === currentNavigationEpoch(expectedWindow.webContents.id)
event.senderFrame.url === approvedBinding.exactUrl
expectedWindow.webContents.getURL() === approvedBinding.exactUrl
approvedBinding.httpOrigin === null ||
  new URL(event.senderFrame.url).origin === approvedBinding.httpOrigin
!event.senderFrame.isDestroyed()
!event.senderFrame.detached
!expectedWindow.isDestroyed()
!expectedWindow.webContents.isDestroyed()
expectedWindow === getMainWindow()
```

Bind active requests to `{ webContentsId, frameTreeNodeId, requestId, controller }`. Abort all
requests and call `gateway.invalidate()` on `will-navigate`, main-frame
`did-start-navigation`, redirects, reload, `render-process-gone`, or window close. Increment the
epoch and mark the binding inactive before those events complete. Even if a malicious navigation
causes `event.senderFrame.url === webContents.getURL()`, IPC remains rejected because it differs
from the pinned URL/epoch. Keep IPC disabled after any navigation until trusted bootstrap code
explicitly approves a completed load of the known app URL or creates a new window. Unknown,
completed, cross-window, or stale-frame cancellation is a safe no-op.

- [ ] **Step 5: Split normal and personal process entrypoints**

Move the existing startup body from `src/main/index.ts` into `startPdfx`. Split window creation
from navigation: bootstrap computes a closed `RendererLoadTarget`, creates the `BrowserWindow`,
registers any personal IPC security context while the binding is still inactive, and only then
calls `loadFile`/`loadURL`. Use:

```ts
export interface PdfxWindowSecurityContext {
  window: BrowserWindow
  loadTarget: RendererLoadTarget
}

export function startPdfx(
  registerAdditionalIpc?: (context: PdfxWindowSecurityContext) => void
): void
```

This gives personal registration the intended URL from trusted bootstrap constants before the
first navigation. It registers handlers immediately, but they reject while inactive; the known
main-frame `did-finish-load` activates the matching URL/epoch. Normal startup passes no callback.

Use:

```ts
// src/main/index.ts
import { startPdfx } from './bootstrap'
startPdfx()

// src/main/personal-index.ts
import { startPdfx } from './bootstrap'
import { registerPersonalCodexIpc } from './personal-codex/ipc'
startPdfx(registerPersonalCodexIpc)
```

Extract the current base preload object and exposure helper to `src/preload/api.ts`. The normal
entry exposes only the base API; `personal-index.ts` spreads the base API and adds
`codexTranslation`.

- [ ] **Step 6: Select entrypoints and renderer profile at build time**

In `electron.vite.config.ts`, compute:

```ts
const personal = process.env.PDFX_PERSONAL_CODEX_TRANSLATION === '1'
```

Use `personal-index.ts` only for the personal main/preload inputs; both still emit
`out/main/index.js` and `out/preload/index.js`. The input decision happens before Rollup builds
the graph, so a normal build never imports the personal modules. Define
`import.meta.env.PDFX_PERSONAL_CODEX_TRANSLATION` as `'1'` or `''` for the desktop renderer. Force
it to `''` in `vite.config.web.ts`.

For a personal build, read the generated native SHA-256 file, validate it as exactly 64 lowercase
hex characters, and define that digest only in the personal main graph. Before `require()` of the
packaged addon, hash its `O_NOFOLLOW` descriptor and require equality. The normal graph never
reads the digest file and contains neither the expected digest nor the addon path.

Add:

```json
"build:mac:normal": "yarn typecheck && electron-vite build && electron-builder --mac --config.directories.output=dist-normal",
"build:personal": "yarn build:personal-native && PDFX_PERSONAL_CODEX_TRANSLATION=1 yarn build",
"build:mac:personal": "yarn typecheck && yarn build:personal-native && PDFX_PERSONAL_CODEX_TRANSLATION=1 electron-vite build && electron-builder --mac --config electron-builder.personal.yml --config.directories.output=dist-personal"
```

Reject secret embedding in `devVarsDefine` whenever the personal flag is active.

- [ ] **Step 7: Restrict package contents and isolate the personal native addon**

Replace the broad `electron-builder.yml` `files: ['**/*', ...]` rule with an allowlist containing
only:

```text
out/**/*
package.json
node_modules/**/*
native/build/Release/glass.node
```

Keep `resources/ocr` and `resources/pdf` as the existing `extraResources`. Unpack only the exact
`glass.node`; never use `native/build/Release/*.node`. Prove normal packages exclude source,
tests, docs, `.superpowers`, `AGENTS.md`, and the personal addon.

`electron-builder.personal.yml` extends the normal configuration and repeats the complete
allowlist with only `native/personal/build/Release/personal-attestation.node` added to `files`
and `asarUnpack`; do not depend on array-merge behavior. The personal main module loads that
exact unpacked path, verifies the build-defined digest before loading it, and fails closed if it
is absent or changed; it never falls back to `glass.node` or a system search path. The generated
`.sha256` file is build input only and is not packaged.

- [ ] **Step 8: Verify and commit**

Run:

```bash
node --test tests/personal-codex-ipc.test.mjs \
  tests/personal-codex-build-profile.test.mjs
corepack yarn typecheck
corepack yarn build
```

Expected: focused tests, typecheck, and the normal build pass. The normal build contains no
personal IPC registration.

```bash
git add src/shared/personal-codex-contract.ts src/main/bootstrap.ts \
  src/main/index.ts src/main/window.ts src/main/personal-index.ts \
  src/main/personal-codex/ipc.ts \
  src/preload/api.ts src/preload/index.ts src/preload/personal-index.ts \
  src/preload/index.d.ts electron.vite.config.ts vite.config.web.ts dev-vars.ts \
  src/renderer/src/env.d.ts electron-builder.yml electron-builder.personal.yml \
  package.json tests/personal-codex-ipc.test.mjs tests/personal-codex-build-profile.test.mjs
git commit -m "feat(translate): isolate personal Codex IPC"
```

---

### Task 5: Adapt Reliable Translation to `AiTranslationSource`

**Files:**

- Create: `src/renderer/src/translation/source.ts`
- Create: `src/renderer/src/translation/sources/provider-api.ts`
- Create: `src/renderer/src/translation/sources/codex-local.ts`
- Modify: `src/renderer/src/translation/provider.ts:54-71`
- Modify: `src/renderer/src/translation/provider.ts:109-268`
- Modify: `src/renderer/src/translation/provider.ts:402-516`
- Modify: `electron.vite.config.ts`
- Modify: `vite.config.web.ts`
- Modify: `tsconfig.web.json`
- Modify: `tests/translation-provider.test.mjs`
- Create: `tests/personal-codex-source.test.mjs`

**Interfaces:**

- Produces:

```ts
export interface AiTranslationSource {
  readonly identity: TranslationSourceIdentity
  readonly disclosure: TranslationSourceDisclosure
  checkReadiness(signal: AbortSignal): Promise<TranslationSourceCapability>
  generateObject(
    request: ClosedTranslationPageRequest,
    signal: AbortSignal
  ): Promise<unknown>
  invalidate(): void
}

export interface TranslationObjectGenerationInput {
  model?: LanguageModel
  schema: typeof structuredPageSchema
  prompt: string
  request: ClosedTranslationPageRequest
  abortSignal: AbortSignal
}

export interface CreatePageTranslatorOptions {
  model?: LanguageModel
  cache: TranslationResponseCache
  generateObject?: TranslationObjectGenerator
  sleep?: Sleep
  onAttempt?: (pageId: string, attempt: number) => void
  maximumConcurrency?: 1 | 2
}
```

- `provider-api.ts` preserves existing normal/web behavior.
- `codex-local.ts` calls only `window.api.codexTranslation`; it has no bearer, URL, headers, or
  fallback.

- [ ] **Step 1: Add source and protected-token red tests**

Prove:

- `codex-local` readiness returns only the non-secret identity/disclosure/profile digest;
- page generation sends the closed request and a fresh UUID but no URL, header, bearer, provider,
  timeout, or retry setting;
- abort during readiness or page generation sends exactly one matching cancellation;
- a `401` envelope becomes a non-retryable `APICallError` and triggers readiness invalidation;
- `429` and `5xx` retain existing retry behavior;
- those retries reuse the gateway's same attested connection; a socket-close/invalidation
  envelope is non-retryable until source readiness is rerun;
- the normal AI SDK generator receives the exact result of `buildTranslationPrompt(request)`,
  and the personal gateway messages are semantically identical;
- personal translation concurrency is one while generic provider concurrency remains two;
- a response that preserves indexes but drops, duplicates, or moves a critical token between
  segments fails before response-cache write and candidate construction;
- `src/renderer/src/ai/provider.ts` and `useAiChat.ts` do not contain `codex-local`.

- [ ] **Step 2: Run source/provider tests in red**

Run:

```bash
node --test tests/translation-provider.test.mjs \
  tests/personal-codex-source.test.mjs
```

Expected: FAIL because the source abstraction and IPC adapter do not exist and protected tokens
are still checked only after candidate rewriting.

- [ ] **Step 3: Make the canonical page request a typed shared object**

Change the request builder to return `ClosedTranslationPageRequest`. Build the normal prompt with
`buildTranslationPrompt(request)` and derive the request hash from
`canonicalTranslationRequestHashInput(request)`, which binds the request schema, prompt protocol,
fixed instructions, and canonical payload. The personal IPC payload contains no instructions or
transport choices; main calls `buildTranslationMessages(request)`. Tests assert the two builders
retain the same instruction order and canonical request bytes. Any future instruction change must
bump `TRANSLATION_PROMPT_PROTOCOL`, so old cache entries and personal source-profile digests cannot
cross prompt protocols. Include the typed request in `TranslationObjectGenerationInput`.

Keep the default AI SDK generator:

```ts
if (!input.model) throw new Error('provider-api translation requires a language model')
return generateAiObject({
  model: input.model,
  schema: input.schema,
  prompt: input.prompt,
  abortSignal: input.abortSignal
})
```

- [ ] **Step 4: Validate critical tokens before durable cache writes**

For each source segment and its exact replacement, call `compareCriticalTokens`. Use the same
validator for freshly generated and durably cached responses, before either can reach candidate
construction. Reject any difference with a safe message containing only the segment index:

```ts
throw new TranslationResponseValidationError(
  `Translation replacement ${replacement.segment} changed protected tokens`
)
```

Do this immediately after Zod/index/order validation and before hashing or writing the response.
Keep candidate-level token QA as independent defense in depth.

- [ ] **Step 5: Implement provider and personal sources**

`provider-api.ts` wraps `resolveAiConfig`, `createAiModel`, and `generateAiObject`. Its readiness
preserves the current credential/configured-endpoint checks. `useTranslationJob` passes:

```ts
createPageTranslator({
  cache,
  generateObject: ({ request, abortSignal }) => source.generateObject(request, abortSignal),
  maximumConcurrency: source.identity.provider === 'codex-local' ? 1 : 2
})
```

The normal source closes over its AI SDK model internally. The personal source never imports or
creates an AI SDK model. `CreatePageTranslatorOptions.model` remains optional only for direct
legacy/test use of the default generator; providing neither `model` nor `generateObject` is a
closed validation error.

`codex-local.ts` uses the personal preload API and maps sanitized envelopes to values or
`APICallError`:

```ts
throw new APICallError({
  message: envelope.error.message,
  url: 'http://127.0.0.1:8317/v1/chat/completions',
  requestBodyValues: {},
  statusCode: envelope.error.status ?? undefined,
  responseBody: undefined,
  isRetryable: envelope.error.retryable
})
```

The URL is a non-secret fixed diagnostic constant; the request body and headers remain absent.
On `401`, call `invalidate()` before throwing. The abort listener calls
`window.api.codexTranslation.cancel(requestId)` exactly once and is removed on settlement.

- [ ] **Step 6: Select the source module by build alias**

Map `@translation-source-profile` to:

- `sources/codex-local.ts` for personal desktop builds;
- `sources/provider-api.ts` for normal desktop and web builds.

Set the TypeScript path to `provider-api.ts` for static checking. Update Vite middleware tests
that load `useTranslationJob.ts` to use the normal alias explicitly. Directly import
`codex-local.ts` in personal source tests.

- [ ] **Step 7: Verify and commit**

Run:

```bash
node --test tests/translation-provider.test.mjs \
  tests/personal-codex-source.test.mjs
corepack yarn typecheck
```

Expected: generic provider tests remain green, personal tests pass, and the assistant provider
surface remains unchanged.

```bash
git add src/renderer/src/translation/source.ts \
  src/renderer/src/translation/sources/provider-api.ts \
  src/renderer/src/translation/sources/codex-local.ts \
  src/renderer/src/translation/provider.ts electron.vite.config.ts vite.config.web.ts \
  tsconfig.web.json tests/translation-provider.test.mjs \
  tests/personal-codex-source.test.mjs
git commit -m "feat(translate): add personal Codex source"
```

---

### Task 6: Gate preflight, recovery, and UI on the attested source

**Files:**

- Modify: `src/renderer/src/app/useTranslationJob.ts:73-140`
- Modify: `src/renderer/src/app/useTranslationJob.ts:1076-1205`
- Modify: `src/renderer/src/app/useTranslationJob.ts:1445-1533`
- Modify: `src/renderer/src/components/translation/TranslationPanel.tsx:133-251`
- Modify: `src/renderer/src/styles.css`
- Modify: `tests/translation-preflight.test.mjs`
- Modify: `tests/translation-ui-state.test.mjs`
- Modify: `tests/translation-recovery.test.mjs`

**Interfaces:**

- Extends preflight state:

```ts
export interface TranslationPreflightSummary {
  status: 'idle' | 'loading' | 'ready' | 'error'
  sourceStatus: 'idle' | 'checking' | 'ready' | 'error'
  sourceCapability: TranslationSourceCapability | null
  supportedPages: number
  reviewPages: number
  reviewItems: TranslationPreflightReviewItem[]
  estimatedCalls: number
  error: string | null
}
```

- `BuiltPlan` carries the exact capability used before manifest creation or recovery.

- [ ] **Step 1: Add preflight and recovery failures**

Prove:

- source preflight receives no page text, source hash, filename, segment, or protected token;
- page extraction may run locally in parallel, but `Prepare translation` remains disabled until
  both page and source status are `ready`;
- start creates no manifest when source readiness fails;
- resume/retry reruns source readiness before reading cached responses or candidates;
- provider/model/profile mismatch is non-resumable;
- an old failed `openai` job is offered only for deletion, never migration;
- `401` changes source status to error and requires `Run preflight again`;
- no cached page can bypass a changed listener/config/model/profile.

- [ ] **Step 2: Run focused UI/recovery tests in red**

Run:

```bash
node --test tests/translation-preflight.test.mjs \
  tests/translation-ui-state.test.mjs \
  tests/translation-recovery.test.mjs
```

Expected: FAIL because preflight tracks only document pages and recovery matches only
provider/model.

- [ ] **Step 3: Resolve Reliable Translation's source independently of the assistant**

Replace the `resolveAiConfig`/`createAiModel` use inside `useTranslationJob` with
`createTranslationSource` from `@translation-source-profile`. Do not modify
`src/renderer/src/ai/useAiChat.ts`.

Run source readiness and local plan construction together, then return only when both succeed:

```ts
const [capability, built] = await Promise.all([
  source.checkReadiness(sourceController.signal),
  buildPlanForBindings(docsRef.current, bindings, language, getOcrWordsRef.current)
])
```

Source readiness has no arguments derived from `docs`.

- [ ] **Step 4: Bind every operation to the capability**

On start, pass `source.identity.provider`, `source.identity.model`, and
`capability.identity.sourceProfileDigest` to `makeManifest`.

Before `runTranslationJob`, cache lookup, candidate reuse, resume, or retry, require:

```ts
manifest.provider === capability.identity.provider
manifest.model === capability.identity.model
manifest.sourceProfileDigest === capability.identity.sourceProfileDigest
```

Use `source.generateObject` with `maximumConcurrency: 1` for `codex-local`. Keep normal providers
at two.

- [ ] **Step 5: Render exact personal copy and actionable errors**

The panel displays:

```text
Source: CLIProxyAPI local (personal test)
Account route: Codex OAuth
Model: gpt-5.6-sol
PDFx contacts only the local proxy. CLIProxyAPI relays document content to the provider attached
to the connected Codex account.
No OpenAI Platform API fallback
Local failure logs may temporarily contain document excerpts.
```

Map boundary codes to: proxy unavailable, unexpected listener, configuration permissions, route
ambiguity, unauthorized client key, unsupported proxy version, model unavailable, incompatible
response schema, or unsafe proxy logging. Never display raw provider/configuration errors.

Disable `Prepare translation` unless:

```ts
job.preflight.status === 'ready' &&
job.preflight.sourceStatus === 'ready' &&
job.preflight.reviewPages === 0 &&
!job.running &&
!job.configError
```

The interface never says `offline`, `local processing`, `Codex local`, or `official`.

- [ ] **Step 6: Preserve source invalidation through cancellation and restart**

Abort source preflight when the panel closes, a newer preflight begins, or the component unmounts.
After a `401` or profile change, keep immutable source/candidate/response staging but block resume,
retry, and provider calls until readiness passes again.

- [ ] **Step 7: Verify and commit**

Run:

```bash
node --test tests/translation-preflight.test.mjs \
  tests/translation-ui-state.test.mjs \
  tests/translation-recovery.test.mjs
corepack yarn test
corepack yarn typecheck
```

Expected: focused and full suites pass; no source text is observed in readiness mocks.

```bash
git add src/renderer/src/app/useTranslationJob.ts \
  src/renderer/src/components/translation/TranslationPanel.tsx \
  src/renderer/src/styles.css tests/translation-preflight.test.mjs \
  tests/translation-ui-state.test.mjs tests/translation-recovery.test.mjs
git commit -m "feat(translate): gate jobs on source readiness"
```

---

### Task 7: Prove bundle isolation, log safety, and the permanent policy

**Files:**

- Create: `scripts/inspect-personal-codex-artifacts.mjs`
- Create: `scripts/install-personal-build.mjs`
- Create: `scripts/verify-personal-codex-logs.mjs`
- Create: `scripts/verify-leaflet-export.mjs`
- Create: `tests/personal-codex-artifacts.test.mjs`
- Create: `tests/personal-codex-install.test.mjs`
- Create: `tests/personal-codex-log-verification.test.mjs`
- Create: `tests/personal-codex-leaflet-verification.test.mjs`
- Modify: `tests/translation-regression-corpus.test.mjs`
- Modify: `package.json`
- Modify: `.dev.vars.example`
- Modify: `README.md:42-81`
- Modify: `PRODUCT.md:40-44`
- Modify: `docs/translation-regression-policy.md`

**Interfaces:**

- Produces:

```ts
export interface ArtifactInspection {
  normalPersonalMarkers: string[]
  personalRequiredMarkers: string[]
  secretMatches: string[]
}

export interface ProxyLogVerification {
  authorizationFound: boolean
  successSentinelFound: boolean
  failureSentinelFound: boolean
  permissionsSafe: boolean
}

export interface LeafletStructuralVerification {
  sourceSha256: string
  exportSha256: string
  pageCount: number
  encrypted: false
  pages: Array<{
    page: number
    boxesMatch: boolean
    rotationMatch: boolean
    dimensionsMatch: boolean
    annotationsMatch: boolean
    textExtractable: boolean
    replacementCharacterFound: boolean
  }>
}
```

- None of these inspection scripts prints matched secret values or document/log contents.

- [ ] **Step 1: Write artifact and log verifier tests in red**

Fixture directories must prove:

- normal bundles fail if they contain any exact personal marker:
  `codex-local`, `CLIProxyAPI local (personal test)`, `.cli-proxy-api`,
  `.local/bin/cli-proxy-api`, `com.pe.cliproxyapi`,
  `Library/LaunchAgents/com.pe.cliproxyapi.plist`, `gpt-5.6-sol`,
  `personal-codex:readiness`, `personal-codex:translate-page`, `personal-codex:cancel`,
  `native/personal`, `personal-attestation.node`,
  `/Users/fiou/.local/bin/cli-proxy-api`, `/Users/fiou/.cli-proxy-api`,
  `/Users/fiou/Library/LaunchAgents/com.pe.cliproxyapi.plist`, commits `c9417c8a` and
  `c9417c8ae9b16fabc0386ca35d36f13bf8b1d678`, executable digest
  `78ffbe83dd61ff7a9ed2fe1669b1ec46310abc20d238a9729f113dccf93fafc8`, routing digest
  `2d65278525251d6fb54d46b0212b40f5bd026cdac606d4fbbcc62f00f6e51c40`, or the
  build-attested native-helper digest;
- normal packages fail if they contain the personal native addon, source, tests, docs,
  `.superpowers`, or `AGENTS.md`;
- personal packages fail if the source label, model, three IPC channels, LaunchAgent label,
  executable path suffix, both pinned digests, build-attested helper digest, or exact
  `personal-attestation.node` path are absent;
- both fail on `Bearer `, the synthetic client bearer, OAuth token field values, `sk-`-shaped API
  keys, any of the three exact absolute CLIProxyAPI personal paths above, or any value loaded from
  `.dev.vars`;
- install rejects zero/multiple `.app` candidates, uninspected builds, a running destination,
  paths outside the two exact roots, and copy failure; copy failure restores the original app;
- log verification fails on authorization values or unsafe permissions;
- request sentinel detection is reported as a boolean without printing the matching line.
- leaflet fixtures fail independently for page-count/encryption changes, any changed
  MediaBox/CropBox/BleedBox/TrimBox/ArtBox, rotation/dimension changes, removed or retargeted
  annotations/links, lost page text, or U+FFFD in extracted export text.

- [ ] **Step 2: Run verifier tests in red**

Run:

```bash
node --test tests/personal-codex-artifacts.test.mjs \
  tests/personal-codex-install.test.mjs \
  tests/personal-codex-log-verification.test.mjs \
  tests/personal-codex-leaflet-verification.test.mjs
```

Expected: FAIL because the artifact, install, log, and leaflet-verification scripts are absent.

- [ ] **Step 3: Implement normal/personal artifact inspection**

Build both packaged apps, then walk only regular files under each `.app`, cap total inspected
bytes, and refuse unexpected symlinks. Inspect the full `app.asar` extraction,
`app.asar.unpacked`, all other `Contents/Resources` files, the native modules, and
`Contents/Info.plist`. Add:

```json
"test:build-artifacts": "node scripts/inspect-personal-codex-artifacts.mjs"
```

The script runs `build:mac:normal` and `build:mac:personal` in sequence, resolves exactly one
`.app` from each output root, extracts each `app.asar` to its own `mkdtemp` child with the
installed asar CLI, scans both packages, and removes only those validated temporary roots. It
must not rely on an architecture-specific `mac-arm64` directory name. On success it writes a
non-secret inspection receipt containing the canonical app path plus package hash under each
build root.

`install-personal-build.mjs` accepts only the canonical `dist-personal` root and
`/Applications/PDFx.app`. It requires a matching inspection receipt and a stopped PDFx process,
renames the current app to a unique sibling backup, copies the exact inspected `.app` with
`/usr/bin/ditto`, verifies the installed package hash, and restores the prior app if any step
fails. It never deletes either app and never follows a caller-provided source path.

Keep the normal forbidden-marker list literal and complete in the inspector; do not infer it by
loading personal application modules. For the helper digest, read the validated 64-character
build digest as scanner input and require it in the personal main bundle while rejecting it in
the normal bundle. Scan binary and text files as bytes so minification or native packaging cannot
hide a marker. Do not use the generic prefix `/Users/fiou` as a failure marker: the existing
required `glass.node` contains a native compiler source path with that prefix. Reject the exact
CLIProxyAPI executable, work-directory, and LaunchAgent paths instead; this preserves the personal
integration boundary without making the unchanged normal addon an unavoidable false positive.

- [ ] **Step 4: Implement the synthetic log probe**

`verify-personal-codex-logs.mjs`:

1. attests the proxy first and snapshots existing regular PDFx/proxy log paths and sizes;
2. sends a successful synthetic capability request using
   `PDFX_LOG_SUCCESS_SENTINEL_20260731`;
3. sends a controlled invalid-model request using
   `PDFX_LOG_FAILURE_SENTINEL_20260731`;
4. scans only new/appended bytes for the sentinels and an in-memory bearer match;
5. reports booleans and file permission status, never matching content;
6. returns nonzero if authorization appears or permissions are unsafe.

If failure content is logged, the conservative UI disclosure from Task 6 remains mandatory and
the private `0700`/`0600` boundary is recorded as acceptance evidence.

- [ ] **Step 5: Implement page-by-page structural PDF verification**

`verify-leaflet-export.mjs` accepts only explicit `--source`, `--export`, and `--report` paths.
Open both inputs without following symlinks, require bounded regular files, and use the installed
`pdf-lib`/`pdfjs` libraries to compare every page:

- encrypted state and page count;
- effective MediaBox, CropBox, BleedBox, TrimBox, and ArtBox coordinates within `0.01 pt`;
- rotation exactly and width/height within `0.01 pt`;
- annotation count, subtype, rectangle, action kind, and SHA-256 of normalized link URI or
  destination, without writing raw targets to the report;
- text extraction on both PDFs, non-empty parity per page, a broad `0.25x` to `4x` extracted
  character-count bound for each non-empty translated page, and no U+FFFD.

The script writes a canonical non-secret JSON report with hashes, counts, booleans, and numeric
geometry only; it never writes extracted text or link targets. The fixture test builds a minimal
source/export pair and mutates each property separately, proving every new failure class fails
before the matching implementation passes.

- [ ] **Step 6: Record the permanent invariant and user-facing boundary**

Add to `docs/translation-regression-policy.md`:

- personal subscription-backed translation is main-process-only and build-profile-only;
- configuration, listener, executable, model, and log posture are attested before document text;
- renderer IPC is closed and bounded;
- `codex-local` recovery is bound to the profile digest;
- no secret or Platform fallback is permitted;
- normal/web artifacts contain no personal source implementation.
- page-by-page structural verification of boxes, rotation, dimensions, annotations/links, and
  extractable text is mandatory before exported-page visual review;
- the real leaflet regression remains in the corpus, including page-label 7/10 overlay,
  orange/green preservation, `classées en 2 catégories`, the normal `é`, and superscript `5`
  checks before final visual review.

Update `.dev.vars.example` to state that the generic custom endpoint is a development provider
path and is not the personal Codex translation profile. Update README/PRODUCT with the
experimental relay disclosure, assistant separation, and future per-user provider-key seam.

- [ ] **Step 7: Verify and commit**

Run:

```bash
node --test tests/personal-codex-artifacts.test.mjs \
  tests/personal-codex-install.test.mjs \
  tests/personal-codex-log-verification.test.mjs \
  tests/personal-codex-leaflet-verification.test.mjs
corepack yarn test
corepack yarn typecheck
corepack yarn test:build-artifacts
```

Expected: full tests/typecheck/builds pass; the normal bundle has zero personal markers; the
personal bundle has the required source but no secret.

```bash
git add scripts/inspect-personal-codex-artifacts.mjs scripts/install-personal-build.mjs \
  scripts/verify-personal-codex-logs.mjs scripts/verify-leaflet-export.mjs \
  tests/personal-codex-artifacts.test.mjs \
  tests/personal-codex-install.test.mjs tests/personal-codex-log-verification.test.mjs \
  tests/personal-codex-leaflet-verification.test.mjs \
  package.json .dev.vars.example \
  README.md PRODUCT.md docs/translation-regression-policy.md \
  tests/translation-regression-corpus.test.mjs
git commit -m "test(translate): enforce personal source boundaries"
```

---

### Task 8: Prove unauthorized recovery and export end to end with a fake proxy

**Files:**

- Create: `tests/personal-codex-integration.test.mjs`
- Modify: `tests/translation-recovery.test.mjs`
- Modify: `tests/translation-export-report.test.mjs`

**Interfaces:**

- Consumes the real gateway, source adapter, durable job store, runner, candidate path, recovery
  matcher, and export report.
- Produces deterministic evidence without contacting the real proxy or consuming quota.

- [ ] **Step 1: Write the integrated failing test**

Start a loopback fake with injected expected process/config attestation. Require its fixed local
bearer. First call the legacy credential-free path and assert `401`; then call through the main
gateway and assert the bearer is present only at the fake server.

Run a three-page job:

1. readiness with synthetic content;
2. translate and durably persist pages 1 and 2;
3. simulate process loss before page 3;
4. create a fresh gateway, source, store, runner, and plan;
5. rerun readiness;
6. resume with only page 3 reaching the fake provider;
7. apply atomically;
8. export and assert the sidecar carries `codex-local`, `gpt-5.6-sol`, profile digest, source
   hashes, candidate hashes, and exact export hash.

Assert the fake server never receives `api.openai.com`, another model, another path, or a second
call for cached pages.

- [ ] **Step 2: Run the integrated test in red**

Run:

```bash
node --test tests/personal-codex-integration.test.mjs
```

Expected: FAIL at the first missing or incorrectly wired boundary.

- [ ] **Step 3: Fix only integration seams exposed by the test**

Use the public interfaces from Tasks 1-7. Do not add a test-only provider branch. Keep dependency
injection at the config/process/socket boundary, then run the same production gateway, IPC
validator, source adapter, provider cache, runner, and export code.

- [ ] **Step 4: Run the complete automated gate**

Run:

```bash
node --test tests/personal-codex-integration.test.mjs \
  tests/translation-recovery.test.mjs \
  tests/translation-export-report.test.mjs
corepack yarn test
corepack yarn typecheck
corepack yarn test:build-artifacts
```

Expected: all tests and both builds pass; the fake proxy records exactly readiness calls plus one
page call per uncached page.

- [ ] **Step 5: Commit**

```bash
git add tests/personal-codex-integration.test.mjs \
  tests/translation-recovery.test.mjs tests/translation-export-report.test.mjs
git commit -m "test(translate): prove personal Codex recovery"
```

---

### Task 9: Harden the live proxy, install the personal build, and verify the real leaflet

**Files:**

- Create: `docs/verification/2026-07-31-personal-codex-leaflet.md`
- Local-only evidence:
  `.superpowers/sdd/2026-07-31-personal-codex-translation/artifacts/`
- Deliverable:
  `/Users/fiou/Desktop/leaflet-translated-codex-local.pdf`

**Interfaces:**

- Source PDF:
  `/Users/fiou/Library/Mobile Documents/com~apple~CloudDocs/URGO/Edition 2026 - Madrid/CID/CID Leaflet_2026.pdf`
- Expected source SHA-256:
  `6109ec7e564b43ebd5746da69821b88d48ac016c857ec28fc011630466f3ba01`
- Expected geometry: seven unencrypted A5 pages, `420.945 x 595.276 pt`, rotation `0`.

- [ ] **Step 1: Re-run the complete code gate from a clean worktree**

Run:

```bash
git status --short
corepack yarn test
corepack yarn typecheck
corepack yarn test:build-artifacts
git diff --check
```

Expected: clean status before generated output, all commands pass, no whitespace errors.

- [ ] **Step 2: Apply and attest the live proxy setup**

Run:

```bash
node scripts/setup-personal-codex.mjs --check
node scripts/setup-personal-codex.mjs --apply
node scripts/setup-personal-codex.mjs --check
node scripts/verify-personal-codex-logs.mjs
```

The first check is expected to report the currently observed `0755` directories and `0644` logs.
After `--apply`, require `0700` directories, `0600` files, launch-agent umask `077`, the pinned
PID/executable/version/config argv, successful synthetic readiness, no authorization in logs, and
the documented request-content logging result.

- [ ] **Step 3: Re-inspect the packages produced by the final gate**

Run:

```bash
node scripts/inspect-personal-codex-artifacts.mjs --scan-existing dist-normal dist-personal
```

The inspector resolves exactly one normal and one personal `.app`, performs its own safe
`mkdtemp` extraction, prints only their canonical package paths and summary counts, and removes
only its validated temporary roots. Record the actual personal package path; do not manually
extract to a shared `/tmp` name.

- [ ] **Step 4: Install with a recoverable backup**

Quit PDFx, verify no PDFx process remains, then invoke the tested installer. It resolves only the
package bound to the Step 3 inspection receipt, retains the old app as a uniquely named sibling,
and rolls back automatically on failure:

```bash
/usr/bin/osascript -e 'if application "PDFx" is running then tell application "PDFx" to quit'
node scripts/install-personal-build.mjs \
  --app-root dist-personal \
  --destination /Applications/PDFx.app
open -a /Applications/PDFx.app
```

Verify the installer's reported backup path, the installed app's version, native-addon presence,
and source disclosure before opening a document. The existing
`/Applications/PDFx 1.0.0 Backup 2026-07-31.app` remains untouched as a second rollback.

- [ ] **Step 5: Reproduce the old boundary and start a clean personal job**

Keep the automated fake-proxy `401` as the deterministic before-fix regression. In the app,
discard the failed `openai` job instead of migrating it. Open the exact source PDF, choose French,
run source/page preflight, and confirm:

- source `CLIProxyAPI local (personal test)`;
- route `Codex OAuth`;
- model `gpt-5.6-sol`;
- no Platform fallback;
- proxy relay and local failure-log disclosures;
- `Prepare translation` is enabled only after both preflights pass.

- [ ] **Step 6: Force one real recovery and export**

Begin translation, quit after at least two page responses are durably staged, reopen the app,
rerun source preflight, and choose `Resume`. Confirm completed pages are not called again. Apply
the complete accepted batch once. Require the destination not to exist; if it does, require
`/Users/fiou/Desktop/leaflet-translated-codex-local.previous-2026-07-31.pdf` to be absent and move
the old file there before export. Export to:

```text
/Users/fiou/Desktop/leaflet-translated-codex-local.pdf
```

Confirm the sidecar name uses the full exported PDF SHA-256 and contains provider
`codex-local`, model `gpt-5.6-sol`, the source-profile digest, and no text, prompt, response,
path, bearer, token, or email.

- [ ] **Step 7: Render and inspect every page**

Run:

```bash
mkdir -p .superpowers/sdd/2026-07-31-personal-codex-translation/artifacts/source
mkdir -p .superpowers/sdd/2026-07-31-personal-codex-translation/artifacts/translated
node scripts/verify-leaflet-export.mjs \
  --source "/Users/fiou/Library/Mobile Documents/com~apple~CloudDocs/URGO/Edition 2026 - Madrid/CID/CID Leaflet_2026.pdf" \
  --export /Users/fiou/Desktop/leaflet-translated-codex-local.pdf \
  --report .superpowers/sdd/2026-07-31-personal-codex-translation/artifacts/structure.json
pdfinfo -box \
  "/Users/fiou/Library/Mobile Documents/com~apple~CloudDocs/URGO/Edition 2026 - Madrid/CID/CID Leaflet_2026.pdf"
pdfinfo -box /Users/fiou/Desktop/leaflet-translated-codex-local.pdf
pdftoppm -png -r 144 \
  "/Users/fiou/Library/Mobile Documents/com~apple~CloudDocs/URGO/Edition 2026 - Madrid/CID/CID Leaflet_2026.pdf" \
  .superpowers/sdd/2026-07-31-personal-codex-translation/artifacts/source/page
pdftoppm -png -r 144 \
  /Users/fiou/Desktop/leaflet-translated-codex-local.pdf \
  .superpowers/sdd/2026-07-31-personal-codex-translation/artifacts/translated/page
pdftotext -layout /Users/fiou/Desktop/leaflet-translated-codex-local.pdf \
  .superpowers/sdd/2026-07-31-personal-codex-translation/artifacts/translated.txt
pdftotext -layout \
  "/Users/fiou/Library/Mobile Documents/com~apple~CloudDocs/URGO/Edition 2026 - Madrid/CID/CID Leaflet_2026.pdf" \
  .superpowers/sdd/2026-07-31-personal-codex-translation/artifacts/source.txt
shasum -a 256 \
  "/Users/fiou/Library/Mobile Documents/com~apple~CloudDocs/URGO/Edition 2026 - Madrid/CID/CID Leaflet_2026.pdf" \
  /Users/fiou/Desktop/leaflet-translated-codex-local.pdf
```

Require the structural verifier to pass first: both files are unencrypted; page counts,
MediaBox/CropBox/BleedBox/TrimBox/ArtBox, rotations, and dimensions match page by page;
annotation/link counts, types, rectangles, actions, and target hashes match; text remains
extractable without U+FFFD. Corroborate boxes with `pdfinfo -box` and extraction with
`pdftotext`, then inspect all seven translated PNGs at original resolution. Record:

- no source/translation superimposition;
- printed pages 7 and 10 legible;
- source orange `(249, 171, 30)` and green `(110, 199, 46)` retained;
- `classées en 2 catégories` has a normal `é`;
- citation `5` remains a distinct superscript;
- no Unicode replacement character;
- bullets, warnings, artwork, product images, logos, QR code, photographs, page numbers, links,
  spread order, page boxes, and rotations remain intact.

- [ ] **Step 8: Record evidence, commit, and push only to the user's fork**

Write exact versions, commands, hashes, source-profile digest, fake and real recovery call counts,
bundle-scan result, log-sentinel result, structural-verifier report path and summary,
page count/boxes/dimensions/annotations, and visual observations to
`docs/verification/2026-07-31-personal-codex-leaflet.md`. Do not include secrets, token-shaped
values, document text beyond the named regression phrase, or personal account identifiers.

Run:

```bash
git add docs/verification/2026-07-31-personal-codex-leaflet.md
git commit -m "test(translate): verify personal Codex leaflet"
git status --short
git push fork codex/reliable-translation-jobs
```

Expected: clean worktree, verified PDF delivered on the Desktop, rollback app retained, and the
branch pushed only to `Fiou125/pdfx`.

## Deferred Commercial Follow-up

The commercial `provider-api` source is a separate design and plan. It will need per-user
provider selection, platform-secure credential storage, explicit billing disclosure, provider
agreements, model policy, and distribution review. It must not reuse the personal CLIProxyAPI
configuration reader, pinned listener, personal build entrypoints, or local bearer.

## Reference Material

- Approved design:
  `docs/superpowers/specs/2026-07-31-personal-codex-reliable-translation-design.md`
- Existing job architecture:
  `docs/superpowers/plans/2026-07-30-reliable-translation-jobs.md`
- Permanent defect policy: `docs/translation-regression-policy.md`
- Pinned CLIProxyAPI source and configuration:
  <https://github.com/router-for-me/CLIProxyAPI/tree/c9417c8ae9b16fabc0386ca35d36f13bf8b1d678>
  and
  <https://github.com/router-for-me/CLIProxyAPI/blob/c9417c8ae9b16fabc0386ca35d36f13bf8b1d678/config.example.yaml>
- YAML 2.9.0 package and API: <https://www.npmjs.com/package/yaml>

## Self-Review

- **Spec coverage:** Tasks 1-9 cover build separation, secret ownership, config/auth/log
  attestation, native exact-argv/LaunchAgent/established-socket identity, one attested keep-alive
  transport, navigation-epoch-bound IPC, model/schema capability, one-call concurrency,
  cancellation, classified retries, `401` invalidation,
  manifest/recovery/export provenance, disclosures, package/log inspection, setup, real recovery,
  install/rollback, page-by-page PDF structure comparison, and seven-page visual QA.
- **Scope boundary:** The assistant remains on `AiProvider`; no Keychain, commercial settings,
  provider fallback, OAuth management, remote proxy, or alternate model enters this plan.
- **Type consistency:** `ClosedTranslationPageRequest`, `TranslationSourceIdentity`,
  `TranslationSourceCapability`, `PersonalCodexTranslationRequest`,
  `PersonalCodexResultEnvelope`, `AttestedPersonalCodexConfig`, `PersonalCodexGateway`, and
  `AiTranslationSource` are each defined before their consumers and retain the same property
  names throughout. Normal and personal execution consume the same versioned prompt contract.
- **Security consistency:** Runtime and setup never open OAuth token records; route provenance is
  operational and fail-closed; bearer access is closure-only; every authenticated request
  re-attests the exact established socket owner and uses the one preconnected socket; navigated
  renderers lose capability; normal/web packages use separate entrypoints/source resolution and
  are scanned in full for exact personal markers.
- **Regression consistency:** The deterministic fake-proxy test supplies the failing-then-passing
  `Unauthorized` evidence; the structural verifier plus all-page PNG inspection supply exported
  PDF evidence; the policy and final verification note make the learning reusable.
- **Incomplete-step scan:** Every implementation step names exact files, interfaces, limits,
  commands, expected failures, and acceptance evidence. Commercial work is explicitly excluded
  rather than implied.
