# Decisions (append-only — newest at bottom)

Record: date · what · why · alternatives rejected. One entry per meaningful change.

- 2026-10-16 · `reference_audio` → `reference_wav_b64` in `ttsFromText`. Lemonade's
  OpenMOSS server only reads `reference_wav_b64` (verified in its server code + clone
  test); the old name came from vLLM's MOSS recipe and was silently ignored, so clone
  requests carried no voice info. Field names must be verified against Lemonade, not
  other servers.
- 2026-10-16 · Removed `audio-lab.ttsVoiceMoss` entirely (not just its default).
  OpenMOSS has no voice registry, so the `Ava`/`Bella` enum was an inert hint string.
  MOSS rows now show `Default voice` when no reference is set.
- 2026-10-16 · Cloning scoped to MOSS via `supportsVoiceCloning()` (id substring
  `moss` — deliberate exception to the labels-based capability rule). Kokoro ignores
  `ttsRefVoice`, always sends its preset, default aligned to declared `"nova"`
  (code had hardcoded `"coral"`).
- 2026-10-16 · "Clear Voice Reference" moved from the audio-file context menu to an
  inline × on the picked cloning-capable TTS row (`TTS_PICKED_WITH_REF`, `group:`
  inline). Rationale: clearing acts on the TTS selection, not on a file; inline
  keeps it visible exactly when meaningful.
- 2026-10-16 · Compound setup: added `AGENTS.md` (pointer map + Plan→Work→Review→
  Compound loop) and `docs/` (`architecture`, `tts-voice-cloning`,
  `treeview-commands`, this log). Convention going forward: every behavior change
  appends here and updates the touched doc.
- 2026-10-16 · Compound practice: added `.github/pull_request_template.md` (loop
  checklist + test report) and `npm run verify` (`scripts/verify.js`: tsc + eslint
  + package.json parse) so the loop is enforced at PR time, not just documented.
- 2026-10-18 · Restructured src/extension.ts to match the vscode-emc activation
  pattern: module-level provider state (let treeViewProvider), const rc =
  commands.registerCommand shorthand, flat context.subscriptions.push(rc(...), ...)
  registration block grouped by command category (internal / ncp / palette),
  top-level setupTreeview() hook, and deactivate() with explicit return type.
  All 19 commands and the config-change listener are preserved unchanged; no
  behavior change. npm run verify passes clean.
- 2026-10-18 · Added "Create Text File" command (`audio-lab.ncp.createTextFile`) to the Media Files tree view:
  right-click on `MEDIA_HEADER` (workspace root) or a `MEDIA_DIRECTORY` node to create a `.txt` file,
  which is then opened in the editor. Command is `ncp.*` (context menu only, hidden from palette).
  Menu entry uses `viewItem == MEDIA_HEADER || viewItem == MEDIA_DIRECTORY` with group `1_modification@1`.
  Implementation in `src/server.ts` uses `workspace.fs.writeFile` + `workspace.openTextDocument`.
- 2026-10-18 · Added "Rename" command (`audio-lab.ncp.renameMediaFileItem`) to media file tree items:
  right-click on `AUDIO_ITEM`, `AUDIO_ITEM_TRANSCRIBING`, `SUBTITLE_ITEM`, or `TEXT_ITEM` to rename
  a file via `workspace.fs.rename`, then refreshes the tree. Command is `ncp.*` (context menu only,
  hidden from palette). Menu entry uses group `1_modification@6`.
- 2026-10-18 · VS Code's custom `TreeView` API does **not** support inline label
  rename (no `editable` on `TreeItemLabel`, no `onDidChangeLabel` event). The
  pencil-icon rename is not available for extension-provided tree views. The
  working rename path is: right-click media file → **Rename** →
  `window.showInputBox()` → `workspace.fs.rename()` → `refreshTree()`.
- 2026-11-05 · Documented the Lemonade app's three voice modes (Plain / Describe /
  Clone) in `docs/tts-voice-cloning.md`. Verified against Lemonade source
  (`ChatView.tsx`, `api.ts`, `audio_speech.cpp`): all three POST to
  `/v1/audio/speech`; Describe converges on `reference_wav_b64` like Clone but
  with a VoiceGen-generated sample, so it is not a duplicate of Clone — the
  reference source differs. Server-side `voice_design_description` delivers
  Describe in one call. Records the extension's coverage gap: Describe
  unimplemented, cheapest path is that one field in `ttsFromText`.
- 2026-11-05 · Processing group elapsed time. Fixed: the "Processing" group in the
- 2026-11-05 · Cancelable processing items. Made the Processing tree rows and the
  transcription/subtitle notifications cancellable. Each in-flight task now
  stores an AbortController in a new ProcessingTask object, registered through
  setTranscribing(filePath, transcribing, controller). The notification uses
  cancellable: true and forwards cancellation to the controller via
  token.onCancellationRequested. Processing rows are marked
  PROCESSING_ITEM_CANCELABLE with a command audio-lab.ncp.cancelProcessingItem
  (registered in extension.ts) that aborts and clears the task. Abort errors are
  reported as a clean stop instead of a failure. Verified with npm run verify.
  Dashboard (`AUDIO_LAB_DASHBOARD`) displayed a static elapsed time because
  `getProcessingChildren()` only recomputed `{taskType} {elapsed} elapsed` when the
  tree re-rendered — there was no timer ticking the elapsed time. Added a 1s
  `setInterval` started in `LemonadeTreeDataProvider.setTranscribing()` when the
  first task starts and cleared when the last task ends. Each tick calls
  `refreshProcessingDescriptions()` → fires `onDidChangeTreeData` → `getProcessingChildren()`
  so displayed elapsed times now update every second. Verified with `npm run verify`

- 2026-11-08 · Subtitle generation rows now label the in-flight task as `createSub`
  instead of `transcribe`. `setTranscribing()` gained a `taskType` parameter so both
  transcription and subtitle creation can be distinguished in the Processing tree.


- 2026-11-08 · Fixed "Processing" header icon: it used to show the spinning icon
  whenever a task was present, even after all tasks completed. The header now
  shows a green check when every processing task is done and the spinning icon
  only while a task is still active.

  (tsc + eslint + package.json parse). No change to how processing tasks run, only
  to the displayed elapsed time.

- 2026-11-08 · Fixed media-file processing spinner: media-file rows no longer show
  a spinner while their transcription or subtitle creation is running. The tree
  view now sets a spinning icon (`loading~spin`) on audio-file rows while
  `transcribingPaths` reports them in-flight.

- 2026-11-08 · Fixed spinner coverage for subtitling and spinner stop-on-done:
  `setTranscribing()` and `cancelProcessing()` now call `refreshTree()` instead of
  `refreshProcessingRows()` whenever `transcribingPaths` changes. `refreshProcessingRows()`
  only updates the Processing header and never re-queries `getMediaFilesChildren()`,
  so media-file rows kept stale spinner icons (missing for subtitling when not the
  first concurrent task, and never stopping after a task finished). `refreshTree()`
  re-queries the whole tree so media-file icons reflect the current
  `transcribingPaths` membership.

- 2026-11-08 · Context menu while a media file is spinning now lists only
  "Reveal in Explorer". Removed `AUDIO_ITEM_TRANSCRIBING` from the
  `renameMediaFileItem` menu entry and removed the `cancelProcessingItem` menu
  entry entirely (its only `when` clause was `AUDIO_ITEM_TRANSCRIBING`), so an
  in-flight audio file row shows no actions other than revealing it in Explorer.

- 2026-11-08 · Tooltip removed from the Processing header (`'Transcription and
  subtitle creation tasks (in progress or done)'`). The Processing group
  refreshes every second via `setInterval`, so a static tooltip would flicker on
  each render; the tooltip is now omitted entirely.
- 2026-11-09 · Added "Crop 10s Sample as WAV" (`audio-lab.ncp.cropSampleItem`,
  `cropAudioSample()` in `src/utils.ts`): right-click an audio file, enter a
  start time (seconds or `M:SS`), and a 10-second sample is produced next to
  the source as `<name>-cropped.wav` — sized and formatted to become a voice
  reference via "Set as Voice Reference". The media work is delegated to the
  Easy Media Converter extension: Audio Lab builds an `M:SS - M:SS` range
  string and calls `emc.ncp.cropMedia` (Uri + range), then `emc.ncp.convertWav`
  when the crop is not already WAV. EMC-side companion change: `cropMedia`
  accepts an optional pre-built range argument and skips its prompt (same
  parse/validation). Alternatives rejected: bundling ffmpeg in Audio Lab
  (duplicates EMC), and an EMC exports API (heavier than the command contract
  this needed). EMC absence is a soft check with an install offer, not an
  `extensionDependencies` entry — cropping is one optional feature.
- 2026-11-09 · Version gate for the EMC crop integration: `cropAudioSample`
  reads the installed EMC version (`extensions.getExtension(...).packageJSON.
  version`) and requires `MIN_EMC_VERSION` = 3.1.0 — the first EMC release
  whose `cropMedia` accepts the range argument. Older builds silently ignore
  the extra argument and show their interactive prompt, so instead of calling
  through, Audio Lab explains and offers "Update Easy Media Converter"
  (`workbench.extensions.installExtension`). EMC companion: version bumped to
  3.1.0 with a CHANGELOG entry in its crop-range PR.
- 2026-11-09 · Voice description (Describe mode) wired: `ttsVoiceDescription`
  is sent as `voice_design_description` for MOSS models — but only when no
  reference WAV is set; a configured reference always wins and the two are
  never sent together. The setting's default is empty (a non-empty default
  would silently redesign every MOSS request). The picked MOSS row label
  reflects the active source: `Voice reference:` / `Voice design:` /
  `Default voice`.
- 2026-11-09 · Inline pencil on the picked MOSS row when no reference is set
  (new context value `TTS_PICKED_NO_REF`, mutually exclusive with
  `TTS_PICKED_WITH_REF`'s ×): `editVoiceDescriptionItem` prompts with the
  current description prefilled and persists at the settings level the value
  already lives at (same smart-target rule as `setTtsRefVoice`); submitting
  empty clears it.


- 2026-11-09 · Crop ranges retain fractional seconds (for example, `30.5`
  produces `0:30.5 - 0:40.5`) while whole seconds and `M:SS` parsing stay
  unchanged. Conversion and tree refresh require `emc.ncp.cropMedia` to
  return `true`; a pre-existing crop file cannot establish success.
- 2026-11-20 · Correction to the entry above (which a CodeRabbit autofix
  commit wrote): `emc.ncp.cropMedia` returns **void** — no build of EMC
  returns `true`, so that check silently skipped conversion on every crop.
  Success is now proven by the output file: EMC overwrites `-cropped`
  (ffmpeg `-y`) only when the crop runs, so `cropAudioSample` compares the
  output's mtime before/after the call and proceeds only when it was
  (re)written by this run. Also: `formatCropTime` rounds to milliseconds
  first (start + 10 in floating point could emit `11.120000000000001`),
  and the crop call is back to `(Uri, range)` — an inserted `Uri[]`
  argument landed in EMC's `range` parameter and would have crashed its
  parser. The autofix's `coderabbit-ai-generated` marker comments were
  removed from both docs.
- 2026-11-20 · Voice reference validation added to `setTtsRefVoice()`:
  rejected unless the file has a `.wav` extension and parses as a valid WAV
  with a duration of 10 seconds or less (computed from the WAV header:
  `data chunk size / byte rate`). Validation runs before the path is saved
  to settings and fires `onDidChangeTreeData` only on success, so an
  invalid selection leaves the previous reference intact.
- 2026-11-20 · Voice recorder status bar button added:
  New `audio-lab.showVoiceRecorder` setting (default true) controls visibility
  of a `$(record)` status bar item bound to `audio-lab.ncp.recordVoiceItem`.
  Clicking records 10 seconds of audio from the default microphone using ffmpeg
  (`-f dshow -i audio=Microphone -t 10 -ac 1 -ar 16000 -y`), saves it as a WAV
  file in the workspace root (or home directory if no workspace), and auto-sets
  it as the voice reference via `setTtsRefVoice()`. Recording state is tracked
  to prevent concurrent recordings; the status bar icon spins while recording.
  The recorder logic lives in `src/voiceRecorder.ts` (`VoiceRecorder` class),
  separated from `src/treeview.ts` for modularity. The tree view creates the
  `VoiceRecorder` instance in `createOrGet()` and passes `setTtsRefVoice` as
  the completion callback so recordings are auto-registered as voice references.

- 2026-11-20 · Voice recorder now checks ffmpeg availability before recording:
  `checkFfmpegAvailable()` runs `ffmpeg -version` first; if ffmpeg is not on
  PATH, a clear error message is shown instead of a cryptic spawn failure.
  There is no reliable pure-Node.js microphone recording solution without native
  dependencies (packages like `node-record-lpcm16` require SoX build tools, and
  the Web Audio API is browser-only), so ffmpeg remains the dependency.

- 2026-11-20 · Voice recorder dependency changed from system ffmpeg to EMC
  extension: `checkEmcAvailable()` now checks that
  `lanly-dev.easymediaconverter` is installed and at least version 3.1.0,
  offering to install/update it if missing. This follows the same pattern as
  `cropAudioSample()` in `src/utils.ts`. Voice recording still uses ffmpeg
  directly via `child_process.spawn` (EMC exposes no record command), but EMC
  is the declared dependency so users get ffmpeg bundled rather than needing
  a system installation.
- 2026-11-24 · Voice recorder dependency changed again (supersedes the EMC
  entry above): recording now runs in a bundled native helper,
  `audiolab-recorder` — ~150 lines of C on vendored miniaudio 0.11.22
  (`native/`), one binary per platform in `bin/<platform>-<arch>/`
  (WASAPI/CoreAudio/ALSA-Pulse from miniaudio). The EMC gate was removed:
  EMC never put an ffmpeg on the extension host's PATH (it keeps its own
  private copy and exposes no record command), so the old check passed
  while the `spawn('ffmpeg', ...)` it guarded still failed — and its
  `dshow` arguments were Windows-only anyway. The helper writes the WAV
  by hand (fixed 44-byte PCM header): in miniaudio 0.11.22 the WAV
  encoder backend sits under the decoding gate, so `MA_NO_DECODING`
  silently removes it; writing the one fixed format (16 kHz mono s16)
  directly keeps every size trim on (~335 KB stripped on Linux vs tens
  of MB for an ffmpeg bundle). `VoiceRecorder` now takes the extension
  path, resolves the platform binary, surfaces its stderr on failure,
  and confirms the output file exists before firing the completion
  callback. Binaries for other platforms build with `native/build.sh` /
  `native/build.bat`; `native/` is excluded from the VSIX.
- 2026-11-24 · Recorder binaries ship as ONE combined file (Lan's call):
  `bin/audiolab-recorder-all` — a small index (magic `ALREC1`, per-entry
  platform key + offset/length) followed by every platform's binary
  concatenated, packed by `native/pack.mjs`. At ~335 KB per platform the
  total is insignificant, so there are no per-platform packages: the
  extension reads the index, extracts its own platform's binary into
  global storage (file name carries a hash of the payload, so a refreshed
  bundle never leaves a stale binary), chmods it, and runs it. The
  per-platform `bin/<platform>-<arch>/` folders are now build
  intermediates (gitignored); the bundle is the only tracked artifact,
  and `pack.mjs` prints exactly which platforms it contains — a bundle
  missing a platform fails that platform with an error naming what IS
  inside, not a silent no-op.
- 2026-11-26 · Voice recorder backend swapped to the Voica all-in-one
  binary (supersedes both 2026-11-24 entries above): recording now runs
  `bin/voica-all.com` (~5 MB), an Actually Portable Executable built by
  the separate `voica` project (lanly-dev/voica) — one file that runs on
  Windows, macOS and Linux, containing the three per-OS Voica hosts
  (WAMR interpreter + miniaudio bridge) plus the `recorder.wasm` app; at
  run time it extracts its own platform's host and records through it.
  The bundled helper grew into that runtime, so `native/` and
  `bin/audiolab-recorder-all` are removed: the recorder's source of truth
  now lives in the voica repo, and refreshing the recorder means dropping
  in a newly built `voica-all.com`. `VoiceRecorder` copies the binary
  into global storage under a content-hash name (`.exe` on Windows,
  where the APE runs under either name; chmod 755 elsewhere) and spawns
  it with `--seconds 10 --out <path>`, the host-side overrides the Voica
  host accepts. The recording contract is unchanged: 10 s, 16 kHz mono
  s16 WAV, stderr surfaced on failure, output-file existence confirmed
  before the completion callback, and `setTtsRefVoice`'s WAV validation
  remains the backstop against a silent null-device recording.
  Trade-off: the shipped binary grows from ~0.34 MB to ~5 MB in exchange
  for one artifact maintained as its own project, instead of per-platform
  helpers packed by hand.
- 2026-11-26 · Recorder failure handling hardened after the first Windows
  run failed with a bare "Recorder exited with code 256": the extension
  captured only stderr, but the Voica host reports on stdout, so the real
  error was swallowed (256 is a raw `system()` wait status — host exit 1
  shifted — leaking through the launcher). `recordVoice` now captures
  both streams and surfaces them on failure, and trusts the artifact over
  the exit code: a WAV at the (run-unique) output path counts as success
  even on a nonzero exit, with the completion callback's WAV validation
  as the backstop against a partial file.
- 2026-11-26 · Record into global storage, move into the workspace
  (fixes the Windows "Recorder exited with code 256"): the Voica
  launcher re-quotes its arguments into a `system()` command line, and
  the host rejects a workspace `--out` path it dislikes with EINVAL
  before the app runs — the launcher then surfaces the host's exit 1 as
  a raw wait status, 256. Reproduced outside VS Code with an illegal
  path; a controlled path records fine. `recordVoice` now spawns the
  recorder with `cwd` = global storage and a bare `--out` file name
  (nothing to reject), then copies the finished WAV into the workspace
  folder and deletes the staging copy. End state unchanged: the WAV
  lands in the workspace and the callback validates it as before.
- 2026-11-26 · Same fix, simpler shape (Lan's question — why stage in
  global storage at all?): the staging + copy detour is gone. The
  recorder now spawns with `cwd` = the workspace folder and the same
  bare `--out` file name, so the WAV is born in the workspace as
  originally designed; the folder path travels as an OS parameter (the
  working directory), never as command-line text for the launcher to
  mangle. Verified with a spaced folder name as the working directory.
- 2026-11-26 · Voica binary refreshed to the direct-spawn launcher build
  (4,633,861 B, voica commits 9ec2c0bc–ecf07abc, runner run 45909090075
  green on all four platforms): the APE launcher no longer routes the
  host launch through a `system()` command string — it `posix_spawn`s
  the host with an argv array, so arguments arrive byte-for-byte (a
  `--out` path containing `<`/`>` now reaches the host intact and earns
  the host's own precise error instead of a shell-mangled "Invalid
  argument"), and a host that cannot start prints
  `voica-all: cannot start host <path>: <reason>` and exits 127 instead
  of dying silently. Caveat measured by the voica project: under
  Cosmopolitan's Windows exit layer the caller-visible code is still
  encoded (nonzero, distinct per host code; plain on Unix) — the
  reliable channel is stderr, which `recordVoice` already surfaces
  first, and success is still judged by the WAV artifact.
- 2026-12-03 · Updated `recordVoice` for the refreshed direct-spawn Voica
  launcher: pass the absolute workspace output path directly to `--out`
  instead of relying on `cwd` plus a bare filename to avoid the old
  `system()` argument-requoting issue. Updated the exit-code note to
  reflect the Windows launcher's encoded host codes. The output
  existence check and completion callback validation remain unchanged.
- 2026-12-03 · Refreshed `bin/voica-all.com` from upstream Voica v0.0.4
  (4,668,493 bytes; SHA-256
  `f32bd27c74f45ddeaa616a6ca71c789526fd200251cb3a55ab9963fbcfa184aa`).
  This release adds the all-in-one runtime/app mode while retaining the
  recorder CLI used here. Verified the downloaded checksum and that the
  bundled executable reports `voica 0.0.4`.
- 2026-12-03 · Removed `bin/*/` from `.gitignore`: Audio Lab now ships the
  Voica all-in-one binary directly in `bin/`; it no longer generates the
  per-platform build directories this pattern was added to exclude.
- 2026-12-11 · Refreshed `bin/voica-all.com` to upstream Voica v0.0.5
  (1,133,016 bytes; SHA-256
  `9b81b5456e1a9ef42ae3ebf4659c2ccc89bf7949dcc351a11766f74d062afaed`).
  The release reduces the APE size and improves extraction failure cleanup;
  verified the asset checksum and that the binary reports `voica 0.0.5`.
