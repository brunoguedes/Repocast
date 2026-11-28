# Repocast — Ideation Notes

## Concept

Repocast turns a GitHub repository (public or the user's own) into a playlist of audio episodes, playable in the car via CarPlay. It reads the README and main files, generates narrated episodes, and lets a developer learn or keep up with a codebase hands-free.

Two use cases, both wanted:

- **Onboarding** to an unfamiliar repo — first priority: what it is about and how it is architected.
- **Keeping up** with repos you already know (later: "what changed this week" from commits, PRs as episodes).

## Episode structure for a newly added repo

A short series rather than one long file:

1. **Intro episode** — purpose and audience, drawn from the README.
2. **Architecture episode** — built from the folder layout, entry points and dependency manifest. Told as a narrative of how data flows ("requests come in through the API layer, get validated here, then hit the database via the repository pattern"), not as a list of file names.
3. **One episode per major module.**

### Describe and critique pairs

Each module gets a pair of episodes:

- **Describe** — what the module does and how it fits.
- **Critique (optional)** — what could improve: code smells, missing tests, tangled dependencies.

Ideas: the critique unlocks after the description has been played so suggestions always have context; the critique could end with a spoken offer to save the findings as tasks or GitHub issues.

## Length and pacing

- Handmade \~30-minute test episode (ElevenLabs) felt good in the car — the tone is validated.
- Target: **15 minutes max per episode**, roughly one commute leg.
- At \~150 words per minute that is a \~2,000-word script — a hard cap for the generator. If a module overruns, split into Part 1 / Part 2 rather than compress.

## Playlist behaviour

- Chapter markers inside each episode so "skip forward" in CarPlay jumps to the next concept.
- Remember the playback position per repo so the next drive carries on where you left off.
- Prefetch the next episode while the current one plays, so there is no dead air.

## Repo classification

Not every repo is a codebase — some are documents-only. The eager index step classifies each repo before planning episodes:

- **Codebase** — source tree plus a dependency manifest. Full plan: intro, architecture, module describe/critique pairs.
- **Documents** — mostly Markdown, PDFs and text, no manifest or source tree. One episode per document or section; no architecture or critique tracks.
- **Mixed** — e.g. a docs site living beside code. Both shapes, grouped.

Classify by file-extension ratio and presence of a manifest. The user can override the guess.

## Incremental changes (keeping up)

After the first tour, each sync diffs against the last indexed commit and yields:

- A short **"what changed" episode** — commits grouped by theme, told as a story ("most of this week's work was in the payments module: a new retry path and two bug fixes"), not a changelog read aloud.
- A list of **stale module episodes** to regenerate selectively, keeping lazy generation honest.

**Cadence** is chosen by the user when adding the repo, with the app suggesting the better fit:

- **Per merged PR** — a mini-episode each; suits the user's own repos.
- **Weekly digest** — one batched episode; the sane option for large, busy public repos.

Suggestion heuristic: commit frequency and contributor count from the index step, plus whether the repo is the user's own.

## Generation strategy

- **Lazy generation**: episodes are produced on demand after a repo is added, not all up front. Keeps cost tied to actual listening.
- **Eager, cheap index** on add: file tree, README, manifest and a one-paragraph summary, so the episode list (titles, estimated durations) appears immediately even though no audio exists yet.

## Voice / TTS

- Current: native iOS, on-device only; audio generated manually via ElevenLabs.
- Options: ElevenLabs API (great voice, per-character cost, key must not ship in the app) vs. Apple on-device speech (free, offline, flatter).
- Possible hybrid: on-device voice by default, premium voices as a paid upgrade — doubles as the monetisation story.

## Backend (under discussion)

- AWS to keep costs low: Lambda, DynamoDB and S3 — a good fit for a bursty, mostly idle workload. Chain generation as steps (index → script → audio) via Step Functions or SQS so a TTS failure does not redo the model call. S3 holds scripts and audio; DynamoDB tracks repos, episodes and generation status; the app polls or gets a push when an episode is ready. ElevenLabs: the standard text-to-speech endpoint is synchronous (no polling or callbacks); chunk the script into paragraphs under \~1,000 characters, stitch the audio, cap concurrency. The Studio API is whitelist-only.

## Status against the codebase

The first slice is built on both sides: Intro and Architecture episodes generate on device and in the cloud, and play as ordinary narrations. The repo does not show whether the backend has been deployed. Checked against `brunoguedes/Repocast` at commit `86ab27b` (16 Nov 2026); the backend's 23 tests and typecheck pass, the iOS tests were not run.

| Idea | In the repo today |
| --- | --- |
| Add a public repo or your own | Built: paste a URL or `owner/repo`, or connect a token to list your own, including private ones. |
| CarPlay playback | Built: Tracks, Playlists and Narrations tabs driving the same player as the phone. |
| Resume where you left off | Built for narrations, which now includes tour episodes. Tracks and playlists do not remember position. |
| Chapter skipping | Built for tour episodes: one part per script section, so next/previous jumps between sections. No markers inside a single file. |
| Repo tour (intro, architecture, modules) | Intro and Architecture built, on device and in the cloud. Module episodes not built. |
| Describe and critique pairs | Not built. |
| 15-minute episodes | Built in the cloud: intro capped at 900 words (about 6 minutes), architecture at 2,000 (about 14). On device, material over 3,000 characters is condensed first, so episodes are shorter. |
| Eager index, lazy generation, prefetch | Index on add and generate on tap are built. Prefetch of the next episode is not. |
| Repo classification | Built: codebase, documents or mixed, from one shared rule with test cases run by both the app and the backend, and a user override. |
| Incremental changes and cadence | Not built: the only episode types are intro and architecture. A repo now stores its last indexed commit. |
| ElevenLabs and the AWS backend | Built: SST on AWS, Claude on Bedrock for scripts, ElevenLabs for audio, narration package to S3, plus a local runner (`npm run tour`). Public repos only. Cloud voice runs only in Debug and TestFlight builds. |
| Paid tier and quota | Quota built: 60 generation minutes per user per month. The paid gate is not: access is an email allowlist, with no StoreKit subscription or server-side transaction check. |

### Things to decide or fix

- **Listening test.** Run the local tour on Repocast and judge the architecture episode: it is the test of whether the backend is worth it.
- **Deploy a stage and go end to end from TestFlight.** Needs the Apple Services ID, the secrets and `ios/Config/Backend.xcconfig`. Confirm the default model ID (`anthropic.claude-opus-5`) is enabled in the Bedrock account.
- **Build the paid gate.** StoreKit subscription plus a server-side transaction check. Cloud voice cannot ship to the App Store until then, and the App Privacy answers change when it does.
- **Commit `backend/package-lock.json`.** The backend has no lockfile, so installs and deploys can resolve different dependency versions.
- **Pick the next episode type.** Module episodes, the critique track, incremental changes and prefetch are all unbuilt.
- Resolved since the first check: the privacy split is decided (free on device, cloud opt-in), the narration package is the backend output, and the README and `CLAUDE.md` were rewritten.

## Decision: free on-device, paid cloud

The driver is cost, not privacy. The free tier runs entirely on the user's device at zero cost (today's app: Apple Intelligence summaries, Apple speech). The AWS backend, cloud model and ElevenLabs voices are only for subscribed users who opt in.

- The current App Store listing and privacy page stay true for free users; cloud generation is disclosed at subscription time.
- Paid usage is metered by a **monthly quota of generation minutes**, not a repo cap, so ElevenLabs' per-character cost can never exceed the subscription.
- The repo tour logic (index, intro, architecture, modules) is written once and runs on Apple Intelligence for free users and on a larger model for paid: same plan, different executor and voice.

## Decision: output contract is the narration package

The backend emits exactly what `NarrationImporter` already accepts: a folder with a base name, numbered `<base>_partN.mp3` files, a `.txt` transcript per part, and a `<base>.m3u8` playlist carrying titles and order. The Studio exports in `Tests/Fixtures/` are already in this shape.

Added, backwards-compatibly: a `manifest.json` beside the playlist with the repo and commit it was built from, the episode type, the module it covers, and the quota minutes it cost. The importer ignores unknown files, so old packages still load.

App-side work is one download step: fetch a zip from a signed S3 URL, unzip into the narrations store, call the existing importer. Lazy generation follows: the episode list comes from the index, each row downloads on tap. Episodes appear under Narrations, not Tracks.

## Decision: first slice

A two-episode tour, intro then architecture, for one public repo. No modules, no critique, no incremental changes. First test repo: Repocast itself.

Lambda chain of three steps:

1. **Index** — shallow-clone; read the README, file tree and manifest; classify codebase vs docs; write a one-paragraph summary and the episode list to DynamoDB.
2. **Script** — one model call per episode under the 2,000-word cap, output as paragraphs.
3. **Audio** — ElevenLabs per paragraph, stitched into parts, packaged with the manifest, zipped to S3.

The test: is the architecture episode, built only from the tree, manifests and entry points, actually good? It is the one thing a per-file approach cannot produce, and the whole case for the backend.

On-device, the same two episodes run through Apple Intelligence with the existing 6,000-character chunking. Expected to be weaker; that is the upgrade pitch.
