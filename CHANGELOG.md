# Changelog

## 3.5.1

- Update the Windows portable Timeline Desktop to v0.1.1 with Electron 45.5.0, Chromium 156.0.8078.109 and Node.js 24.22.3.
- Verify the embedded Electron version during the packaged native startup and file-link smoke test. Keep the existing sandbox and native-path bridge; support matching Timeline Studio workspace v26 and Smart References v35 backend/frontend contracts. Reject unknown or mixed versions with explicit contract diagnostics.
- Replace the old portable executable with the Windows asset from this release. Updating the custom node alone does not update Electron.

## 3.5.0

Timeline Studio v26 adds a chunk-oriented editing workspace, independently selectable source-video conditioning, generated/guided/source-locked H3 audio, generated/original final audio, physical-timeline prompt imports, per-chunk image references, media management and exact source-timestamp navigation. Existing integrated sampler sockets remain supported; Timeline Studio remains required for Studio queueing.

- Off / Generated / Generated produces H3 audio and video without external source-video or driving-audio conditioning, while preserving explicitly selected still-image/voice references and generated Continuum context.
- Source Audio Locked uses exact masked audio targets. It preserves source audio timing but cannot independently guarantee pose, camera or visual shot fidelity.
- Editor screenshots and save-frame capture controls are not included. Automatic intelligent scene-reference extraction is a deferred feature.
- The tested release also packages an unsigned portable Windows Timeline desktop wrapper, runs its native bridge/startup smoke tests, and attaches the matching binary to the immutable GitHub release.
- Validation includes Python/frontend/browser/native-desktop tests and limited installed-GPU H3 sampling. Full cross-platform media validation, exhaustive long-film export and visual-equivalence qualification remain outstanding.
- Companion versions: VDN-H3-Plus v1.5.11, Flow-Aligned Regenerate v0.3.15, Sol-H3 v0.1.11, Spectrum MiniMax H3 v0.2.29, Latent Upscaler-Plus v0.2.2. Install related components together when using progressive continuation.

- Add an explicit Original soundtrack / Generated H3 audio output selector for newly queued Timeline takes. Keep driving conditioning independent, record the policy per take, and prevent source PCM replacement through either assembly-plan or direct Driving Audio paths when generated output is selected.
- Accepted generated-audio takes replace the original soundtrack within their own span, preserving source sound elsewhere. Keep existing saved takes and legacy routing unchanged. Advance the frontend/backend/desktop contract to v21.

- Add a unified selective importer for ZIP/JSON/text/paste/media and read-only State Manager Text Box or saved preset sources, with component detection, merge/replace, scene/movie timestamp origins, strict header diagnostics and preview-before-apply in one Undo step.
- Use one editable chunk prompt region store for imported and typed actions; migrate legacy chunk prompts, preserve uncovered spans, and make imported Studio ownership explicit with a connected-source relink action.
- Make uncovered imported-chunk spans editable and clear either typed/imported actions back to inheritance. Pin full-chunk migration hash stability; unusual partial legacy chunk clips may invalidate existing takes because their nominal segment transport is normalized. Report retained prompt timing when media-only replacement changes the grid.
- Warn about unsupported unimported connected prompt headers. Advance desktop/frontend/backend compatibility to v20.

- Import pre-cut clip packs with JSON global/chunk prompts, exact source PTS mapping and a continuous original soundtrack routed to H3 driving conditioning and final assembly.
- Expose a global prompt above chunk cards; retain it and Timeline script preambles through connected prompt sources and authored chunk overrides.
- Respect a shorter final source window in exact assembly. Preserve source PCM without final-frame anchor splicing in V3.4 driving-audio exact assembly and post-refinement finalization. Connect sampler Driving Audio to the assembler in Timeline examples. Advance desktop/frontend/backend compatibility to v19.

- Display compact per-chunk Image Conveyor references with readable, non-wrapping identifiers, bounded thumbnails, tooltip/full-size provenance, and unchanged reference-image checkboxes.
- Show a numbered, seekable virtual H3 chunk strip over the full uncut original movie. Chunk boundaries remain logical input windows rather than destructive source cuts.
- Clarify original-video/audio versus derived H3 guidance in per-chunk routing: the linked guide reuses one original asset and has no extra audio track. Bump frontend/backend/native handshake to v18.


- Add pointer-anchored wheel zoom anywhere over the movie ruler/tracks, alongside visible zoom buttons; retain horizontal trackpad panning, track scrolling with Shift+wheel and normal browser Ctrl/Meta zoom.
- Preload the next composition MP4 into a second video element while the current decoded frame stays visible, avoiding the black frame reset from replacing an active source URL on each short segment. Actual browser audio continuity still requires acceptance testing.
- Handle intentionally disconnected waveform and playback FFmpeg workers as client-cancelled responses without flooding the ComfyUI server log. Advance the frontend/backend/desktop compatibility contract to v17.

- Rebuild an uncut original video and its synchronized soundtrack atomically whenever a new H3 scene is created, discarding old clip cuts, muted soundtrack fragments and stale H3 video-guide lanes in one Undo-capable action.
- Make scene creation from the current playhead with a user-selected chunk count/duration the primary workflow; retain manual frame entry, split/merge and advanced audio toggles in expandable sections.
- Refresh the visible chunk cards after scene replacement; fix anchored-scene reroll indexing; bump frontend/backend/Windows native bridge compatibility to v16 to exclude stale cached modules.

- Create scenes from one arbitrary original-film start frame and the selected H3 chunk count/duration; virtual chunk boundaries avoid cutting original footage or moving source audio.
- Add source-continuous Merge adjacent for manual clip splits and Undo-capable Restore original movie without deleting registered media or stored takes.
- Attach embedded movie audio to the original retained video clip as H3 guide and final soundtrack; route authored complete final PCM through the V3.4 assembler instead of H3-generated audio, preserving connected Driving Audio priority.
- Advance frontend/backend/Windows native bridge handshake to v15.

- Route State Manager time-coded scene scripts to the correct Continuum Timeline Studio chunks even when a saved sampler widget still selects List; preserve late movie-absolute sections beyond the native bounded prompt preflight.
- Anchor zero-based scene scripts at the selected movie scene, and reuse that source-specific anchor for subsequent render selections to prevent dialogue restarting or repeating.
- Add bounded per-chunk prompt-source hashes and clock provenance to the Timeline sampler log without recording user-authored text.

- Restore intuitive horizontal navigation: regular mouse wheel and native
  trackpad gestures pan the movie timeline, with explicit left/right pan,
  fit-selection and fit-full-movie toolbar controls.
- Present per-chunk video/audio/footage activation controls ahead of add-media
  controls; collapse media insertion forms by default and clarify locked or
  globally muted track restrictions. Keep per-chunk clip split/mute semantics.
- Preserve horizontal scrollbar visibility and advance Studio protocol and
  browser asset cache to v14.


- Restore navigation across the complete source movie when the H3 render
  range contains only a small chunk selection; keep full timeline width
  independent of generation in/out and add selection/movie fit controls and
  Alt+wheel horizontal panning.
- Add chunk-local enable/disable switches for existing original-footage,
  video-guidance and audio clips. Muted clips remain visible to reactivate.
  Spanning clips isolate the selected logical chunk without moving source
  timestamps or unintentionally disabling adjacent chunks. Refuse unsafe
  implicit splits of clips with nonzero fades.
- Expose full-duration clip activation in the selected-clip Inspector, distinguished from chunk-local media toggles.
- Clarify chunk-editor sections, media activation state, and connected
  source-vs-guidance roles. Add per-chunk Conveyor reference All/None/Reset
  actions and keep chunk headers visible during workspace scrolling.
- Version frontend/browser stylesheet, backend and Windows native desktop
  compatibility to v13.


- Show only available Image Conveyor references in each chunk, with exactly
  one thumbnail/checkbox per active reference output. Eliminate the repeated
  eight-image provenance gallery under every sampler reference socket.
- Respect both pending frontend reference-output toggles and backend
  serialized toggle state, as well as empty shelf slots. Unconnected or
  disabled image sources are omitted from chunk choices without mutating
  the global Conveyor.
- Keep each chunk's chosen physical sampler reference sockets independent,
  including inherited defaults, explicitly disabled references, changes to
  the Conveyor shelf and stale-take semantics. Update the displayed effective
  input inventory and active-reference count accordingly.
- Advance the frontend/backend/Windows desktop cache/compatibility token
  to v12.


- Show definite Image Conveyor upstream shelf thumbnails in an inspectable
  horizontal gallery when an intermediate processor has multiple IMAGE
  inputs. Keep ambiguous processed-output identity explicit rather than
  replacing all previews with an error or guessing a single source.
- Deduplicate source thumbnails per original Conveyor socket and exclude
  scalar/mask/latent controls, graph cycles and unrelated Conveyor nodes from
  traversal. Reference selection and actual H3 IMAGE conditioning remain
  unchanged.
- Update Timeline Studio's frontend/backend/desktop handshake and cached
  browser assets to v11.


- Restore an independently resizable source media viewer and add accessible
  drag handles between the viewer, chunk-input editor and track timeline.
  The timeline remains visible while each pane changes size. The two
  media/inspector sidebars have horizontal drag handles.
- Add live chunk-card width, Conveyor thumbnail size and track-height
  controls, keyboard splitter adjustment, double-click grip reset and an
  overall panel-size reset. Persist preferred sizes in workflow UI
  properties, never the causal H3 project or prompt state.
- Remove competing viewport-based flex heights responsible for the collapsed
  video viewer. Use a bounded responsive dialog layout with aspect-preserving
  preview content and no new decoders or model-input changes.
- Advance Timeline Studio frontend/backend/Windows contract to v10 to
  invalidate stale deployed browser modules.


- Fix missing Image Conveyor thumbnails in Timeline Studio when references
  pass through Media Resolution / wildcard-typed IMAGE processors.
  Follow unambiguous actual graph links, use normalized Conveyor shelf path
  metadata and API-base-aware thumbnail URLs, and report unresolved provenance.
- Preserve strict rejection of ambiguous multi-IMAGE branches, reject unsafe
  source paths, and check known Conveyor reference output indices if the
  frontend omitted their labels.
- Advance frontend/backend/native preview contract to v9 for cache-busting
  and compatible packaged desktop operation.


- Resolve Image Conveyor source images through an unambiguous chain of
  IMAGE-processing nodes (e.g. Media Resolution), displaying live source
  thumbnails and filenames on each chunk with provenance and zoom preview.
  Distinguish original Conveyor thumbnails from processed IMAGE tensors and
  identify dynamically queued/ambiguous sources without guessing.
- Reflow the desktop chunk editor into readable full-width cards with a
  shared scroll region, collapse secondary sampler diagnostics, and update
  Conveyor shelf/toggle displays automatically while preserving prompt edits.
  Reference checkbox edits no longer stop source playback or re-render video.
- Reuse nearby cached filmstrip stills while the high-detail viewer frame
  loads, avoiding duplicate low-res FFmpeg seeks, with explicit failure diagnostics instead of a blank display.
  Keep preview derivatives completely separate from sampling and export.
- Bump Timeline Studio frontend/backend/Windows compatibility protocol to v8.


- Use existing Image Conveyor `ref_image_1..8` → Timeline Sampler `reference_image_1..8` connections as the per-chunk reference source. Show shelf previews/filenames and independent chunk checkboxes, including explicit zero selected images and inherited all-connected defaults; no duplicate media import or reference file materialization.
- Filter actual native reference IMAGE tensors by per-chunk socket selection in both normal H3 sampling and conditioning lookahead. Preserve contiguous Picture numbering for surviving inputs, V3.4 bundled socket groups, causal hashes, and stale-take validation. Preserve legacy file-based reference clips but remove the imported-image picker from new chunk cards.
- Keep Conveyor reference masks aligned when chunk duration changes, rejecting ambiguous collisions before mutation.


- Make Timeline Studio chunk-first: a selected-chunk workspace shows exactly the connected sampler's logical chunk count/duration, editable prompt text for each chunk, image references, video-guidance cuts, routed audio cuts and exact source PTS; retain full-film editing and native sampler settings. The editor displays project-compiled per-window inputs and calls out persistent node connections/overrides.
- Honor only explicit new chunk-authored prompts over a connected native `sequence_prompt` inside their own chunk, preserving old free-form prompt precedence. Share the transformation with stale-take validation and keep native Run Storage contracts consistent. Realign chunk-owned tracks on duration edits while preserving source-in timestamps.
- Add JS/backend tests for late-film chunk selection, exact 24 fps spans, prompts, media, sampler connections, relayout and external prompt precedence.


- Fix low-resolution main-viewer stills: use high-detail cached JPEGs sized for the actual viewer instead of enlarging 240×136 filmstrip thumbnails; bound very long clip DOM surfaces to the viewport and retain trim-edge accuracy.
- Improve multi-hour-source timeline responsiveness: persist bounded/cancellable thumbnail JPEG derivatives and coalesce duplicate source-frame requests, retain image elements across filmstrip redraws, and debounce rapid still-frame scrubbing without changing playback/export resolution. Report direct-source versus composed playback strategy.
- Preserve DoRA State Manager's fail-closed persistent prompt guard on Timeline queue submissions and explain `Save connected` recovery. Show confirmed submissions on interrupted multi-job batches, without silently writing unrelated preset state.
- Bump the native Python/frontend/desktop contract for these UI and preview changes.


- Default editor clip exports to explicitly resolved **native source pixel dimensions**, separate from the H3 sampling canvas; retain an explicit canvas-size option and the existing Export output-node default. Refuse ambiguous source geometry instead of silently downscaling. Bound RGB export batches and report output pixel dimensions; lossless FFV1 preserves 8-bit compositor pixels, not higher-bit-depth source streams.
- Make original footage's H3 path explicit with a repeat-safe **Guide H3 with selected clip** action and a visible explanation that native video guidance is compiled from the timeline project directly, while export produces a standalone output file. Version the native desktop/frontend/backend compatibility contract.

- Add Timeline Studio's compact project node and resizable editor, scoped image/video/audio conditions, typed native sampler facade, immutable takes, accepted-prefix reuse, bounded previews and composition/export.
- Preserve existing V3.4 identifiers, widget ordering, native continuation and external accelerator ownership.
- Route timed prompt regions through native physical re-basing; serve audio windows from a bounded whole-stream PCM cache; queue multi-job selections in order and give each reroll a fresh nonce; keep editor view state out of prompt inputs; scope guide-audio invalidation to each job.
- Harden PCM eviction/cancellation and oversized-stream fallback, duplicate-import identity checks, exact multi-job guide scope and rejected-revision reuse; preserve strict inner prompt schedules and fill generated-audio gaps against the current final soundtrack. Ripple cuts and extensions preserve spanning-clip source coordinates. Long queue ownership survives reopening, and cancellation rechecks jobs that start while pending deletion is in flight.
- Support imports without hard links and verified repair of corrupt assets, with cancellable per-asset publication. Move reject requeueing to the sampler, preserve selected reroll seed schedules, and prune finished queue IDs without dropping newly queued work.
- Add real-media, editor-operation, ComfyUI HTTP/queue and browser verification plus importable workflows. Trained-H3 quality, AV phase and accelerator/performance qualification remain pending; no release version is assigned.

## 3.4.11

Configure Continuum-Plus for publication under its maintainer-owned Comfy Registry identity, separate from the original H3 Continuum project.

- Set the Comfy Registry publisher to **`xmarre`**, verified against existing xmarre Registry releases. Use a distinct, immutable Registry node ID **`comfyui-h3-continuum-plus`** and display name **H3 Continuum Plus**, to avoid conflating this maintained fork with the original package `comfyui-h3-continuum`.
- Preserve the original project author, `ukr8b3g-cmyk`, and add the Plus maintainer, `xmarre`, in metadata. Runtime node class identifiers, stored data and H3 behavior are unchanged.
- Publish only an already-created, successful GitHub release at the current `main` commit: pin to its tag, verify the package name, publisher, repository and version, require a Registry API token, and retain the verified Comfy CLI installer. Failed, absent, or stale releases cannot publish.
- Remove old repository-variable publication gates that prevented this fork's approved publisher from deploying. The secret `REGISTRY_ACCESS_TOKEN` must contain a **Registry API key issued to the `xmarre` publisher**; GitHub authentication is not a substitute.
- Preserve the v3.4.10 speech-control isolation, legacy workflows, default sampler/assembler settings and the existing production validation suite.

The Registry entry for this fork is distinct from the upstream entry. Existing installations obtained under a different Registry node ID are not automatically reassigned. Do not install the original Continuum and Continuum-Plus simultaneously because their runtime node IDs overlap.

### Compatible component versions

Flow-Aligned Regenerate v0.3.14, Sol-H3 v0.1.11, VDN-H3-Plus v1.5.10, Latent Upscaler-Plus v0.2.2 and Spectrum MiniMax H3 v0.2.29 are unchanged.


## 3.4.10

Prevent internal Continuum timeline-control instructions from entering MiniMax H3's generated speech conditioning ([PR #49](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/pull/49)).

- Exact protected-prefix, fresh-gap, terminal lead-out, and discarded native-grid padding intervals remain in the physical Timeline's precise timing/provenance metadata without injecting synthetic sentences or machine-only timestamp blocks into Qwen text. The existing latent prefix mask and duration/assembly paths are unchanged.
- Causal Qwen dialogue history contains only author-supplied speaker context and dialogue. JSON keys, timestamp wrappers, and implementation instructions are diagnostics only; historical embedding rows remain excluded from the DiT conditioning.
- Bump physical compiler and dialogue-history conditioning identities to invalidate incompatible stored conditioning. Preserve user-authored prompts, `<d>...</d>` dialogue, routed Timeline bodies, reference presentation, and Fixed/List legacy behavior.
- Add regression coverage for the **actual Qwen token stream**, structural interval boundaries and roles, and dialogue-history transport. GitHub CI passes across Python 3.10–3.13; the owner additionally confirmed that the reported synthetic phrases no longer appear as spoken output in their generation test.

**Limitations:** This removes known *machine-authored* speech contamination; it does not guarantee that MiniMax H3 never produces unsolicited speech, that speech always ends before trimming, or that every cross-boundary utterance is complete. The terminal lead-out no longer contains a natural-language silencing instruction; final speech timing remains model-dependent. See [Audio prompt boundaries](docs/AUDIO_PROMPT_BOUNDARIES.md).

**Publication:** GitHub release only. This fork retains `PublisherId=ukr8b3g-cmyk`, so Comfy Registry publication remains gated pending explicitly authorized credentials and publisher identity. No companion repository or Keyless changes are included.

### Compatible companion versions (unchanged)

- [Flow-Aligned Regenerate v0.3.14](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/releases/tag/v0.3.14)
- [Sol-H3 v0.1.11](https://github.com/xmarre/ComfyUI-Sol-H3/releases/tag/v0.1.11)
- [VDN-H3-Plus v1.5.10](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/releases/tag/v1.5.10)
- [Latent Upscaler-Plus v0.2.2](https://github.com/xmarre/Comfyui_Minimax_h3_latent_Upscaler-Plus/releases/tag/v0.2.2)
- [Spectrum MiniMax H3 v0.2.29](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3/releases/tag/v0.2.29)


## 3.4.9

Coordinated continuation release for VDN-H3-Plus v1.5.10, Sol-H3 v0.1.11 and Flow-Aligned Regenerate v0.3.14.

- **#44:** extend decoded seam evidence to delayed single-frame flashes, and fix bounded Auto 3 tone-affine release so a corrected segment fades out rather than ending at a hard cutoff. Auto 3 is still a guarded **experimental post-decode** photometric repair; it cannot guarantee that a checkpoint-induced exposure step or lost detail will be fixed.
- **#46:** experiment with causal Qwen overlap-dialogue history: history participates in prompt encoding but its rows are removed before H3 conditioning. The candidate is not proven to eliminate boundary gibberish. Set `H3C_CAUSAL_DIALOGUE_HISTORY=0` for a controlled disabled comparison; no training-model or latent continuity assumptions have changed.
- **#47:** bounded, descriptor-checked adjacent Qwen conditioning lookahead with at most 256 MiB of detached CPU conditioning. It is enabled by default only for eligible fixed-geometry continuations and can be disabled via the advanced `Qwen Lookahead` input or `H3C_CONDITIONING_LOOKAHEAD=0`. Owner 02181 logs show `H3C-PT236 status=prepared` and `H3C-PT237 prefetched_reused=True`, confirming actual reuse rather than just a configured toggle. This moves encoding earlier; it does not remove Qwen work.

V3.4 standard/Turbo example workflows preserve native masked continuation, 39-frame strong context, audio seam Auto, video seam Auto 3 and Preserve audible tail. The optional Qwen Lookahead defaults to on for eligible clips. Saved node widget values remain user-owned.

The Plus GitHub source repository is `xmarre`, but current `[tool.comfy].PublisherId` still identifies the original upstream publisher (`ukr8b3g-cmyk`). GitHub releases and archives are independent of registry publication. Registry pushes are gated until an authorized registry publisher identity is explicitly configured; this release does **not** assume that the fork owns the upstream registry listing. All Keyless PRs are excluded.

### Companion versions

- [Flow-Aligned Regenerate v0.3.14](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/releases/tag/v0.3.14) — #102, #103, #105, #107, #108
- [Sol-H3 v0.1.11](https://github.com/xmarre/ComfyUI-Sol-H3/releases/tag/v0.1.11) — #41
- [VDN-H3-Plus v1.5.10](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/releases/tag/v1.5.10) — #41–#44


## 3.4.8

Align the V3.4 assembler's new-node defaults, maintained standard/Turbo
ComfyUI workflows, and documentation with the validated sustained-tone
continuation profile.

- Default **Video Seam** to `Auto 3 (Sustained Tone)` on the **V3.4**
  assembler only; keep `Auto` and `Auto 2` selectable and leave the
  older V3 experimental seam node's default unchanged.
- Update both V3.4 workflow templates with a complete positional and named
  assembler widget payload: `Audio Seam = Auto`,
  `Video Seam = Auto 3 (Sustained Tone)`,
  `Image Output Device = Auto`, and
  `Timeline Output = Preserve audible tail (recommended)`.
- Retain `Native Masked` / `Strong — 39 frames` on the sample V3.4
  samplers, and preserve separate standard and Turbo acceleration settings.
- Document these defaults and backward compatibility in the English/Japanese
  READMEs. Include a V3.4 recommended-settings reference and tests validating
  the saved node schema and both JSON workflow variants.
- Preserve all previously selected modes in existing saved workflows. No
  migration overwrites user-owned widget values.

Auto 3 is a bounded decoded RGB photometric correction only. It does not
guarantee correction of cumulative geometry/zoom, lost scene detail, or
interrupted dialogue. Generated audio completion remains model-dependent.

### Compatible companion versions (unchanged)

Flow-Aligned Regenerate [v0.3.12](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/releases/tag/v0.3.12) ([#99](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/pull/99));
Sol-H3 [v0.1.10](https://github.com/xmarre/ComfyUI-Sol-H3/releases/tag/v0.1.10);
VDN-H3-Plus [v1.5.9](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/releases/tag/v1.5.9);
Latent Upscaler-Plus [v0.2.2](https://github.com/xmarre/Comfyui_Minimax_h3_latent_Upscaler-Plus/releases/tag/v0.2.2);
Spectrum MiniMax H3 [v0.2.29](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3/releases/tag/v0.2.29).
No companion source changes are part of this release.

## 3.4.7

Protect generated speech/audio at the requested duration boundary, improve
physical Timeline prompt routing for partial previews and explicitly authored
subject replacement, and provide an opt-in decoded-video tone repair.

- **Preserve audible tail (recommended)** keeps the exact requested output when
  the decoder overrun is quiet. When truncation would discard meaningfully
  active PCM, it retains the natural video and audio timeline together.
  **Strict exact duration** remains available. Previously saved
  `Exact requested duration (Recommended)` selections are interpreted as
  audible-tail-safe rather than silently truncating active audio.
- **Partial Timeline previews** preserve the active last-chunk dialogue
  semantics through the native-frame overrun when later authored sections
  extend beyond the requested render horizon. Future chunk bodies are not
  imported into the current chunk's prompt.
- **Explicit subject replacement** canonicalizes generated visual role
  references to the requested `<Subject N>` across scoped physical chunks.
  It does not infer missing mappings or rewrite spoken `<d>...</d>` text.
- **Video Seam Auto 3 (Sustained Tone)** optionally applies bounded,
  background-anchored RGB corrections to generated decoded frames within
  eligible continuous shots. It retains existing transient correction behavior,
  never modifies the authoritative prefix or audio, and adds no H3 or VAE calls.
  Existing Auto and Auto 2 modes remain unchanged.

### Validation and limitations

Automated tests cover audible/quiet finalization, strict and legacy modes,
preview prompt scoping, explicit subject binding, and experimental tone
correction. Rendered output confirmed synchronized 14.375-second natural
video/audio retention and successful Auto 3 darkening mitigation in an observed
case. These observations do not establish universal output quality.

**Not fixed:** semantic dialogue interruption or unintelligible speech at an
internal chunk join, inability to fit oversized scripted dialogue into its
authored interval, incomplete speech beyond the last generated sample, and
some continuation zoom/detail loss or wardrobe inconsistency. The tone
correction is photometric only; it does not restore geometry or fine detail.
These issues require separate generation/conditioning investigation. Prompt
completion and facial/wardrobe fidelity are not guaranteed.

### Compatible companion versions

These are independently released components; no companion source changes
are included in this Continuum release.

| Component | Release | Implementation PR |
| --- | --- | --- |
| Flow-Aligned Regenerate | [v0.3.12](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/releases/tag/v0.3.12) | [#99](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/pull/99) |
| Sol-H3 | [v0.1.10](https://github.com/xmarre/ComfyUI-Sol-H3/releases/tag/v0.1.10) | [#40](https://github.com/xmarre/ComfyUI-Sol-H3/pull/40) |
| VDN-H3-Plus | [v1.5.9](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/releases/tag/v1.5.9) | [#39](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/39), [#40](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/40) |
| H3 Continuum-Plus | **v3.4.7** | [#42](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/pull/42) |
| Latent Upscaler-Plus | [v0.2.2](https://github.com/xmarre/Comfyui_Minimax_h3_latent_Upscaler-Plus/releases/tag/v0.2.2) | unchanged |
| Spectrum MiniMax H3 | [v0.2.29](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3/releases/tag/v0.2.29) | unchanged |

## 3.4.6

Let a post-refinement branch keep the natural retained timeline through the
duration finalizer.

- Add Timeline Output to H3 Continuum Finalize Duration V3.4. Natural retained
  timeline keeps all physical-group frames and aligns audio to their duration;
  exact requested duration remains the default for existing workflows.
- Selecting the natural timeline on both Assemble + Seam and Finalize Duration
  keeps the generated tail through a refinement branch. The output can exceed
  the requested duration, and retaining generated samples does not guarantee
  that the model completed a spoken line.
- Prompt routing, continuation state, assembly geometry and the exact-duration
  default are unchanged.

### Coordinated release set

Update the coordinated components together. Every release links this same
version set and identifies its implementation PRs.

| Component | Release | Included PRs |
| --- | --- | --- |
| Flow-Aligned Regenerate | [v0.3.10](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/releases/tag/v0.3.10) | [#96](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/pull/96) |
| Sol-H3 | [v0.1.9](https://github.com/xmarre/ComfyUI-Sol-H3/releases/tag/v0.1.9) | [#39](https://github.com/xmarre/ComfyUI-Sol-H3/pull/39) |
| VDN-H3-Plus | [v1.5.8](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/releases/tag/v1.5.8) | [#38](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/38) |
| H3 Continuum-Plus | [v3.4.6](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/releases/tag/v3.4.6) | [#39](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/pull/39), [#40](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/pull/40) |
| Latent Upscaler-Plus | [v0.2.2](https://github.com/xmarre/Comfyui_Minimax_h3_latent_Upscaler-Plus/releases/tag/v0.2.2) | unchanged |

[Spectrum MiniMax H3 v0.2.28](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3/releases/tag/v0.2.28)
is the unchanged companion. Separate Keyless, audio-training and rejected
decoded-geometry experiments are outside this release set.

The tested Core adapter repair is
[ComfyUI #16783](https://github.com/Comfy-Org/ComfyUI/pull/16783).
For INT8 fused MLP runtime adapters, retain that ComfyUI Patcher PR overlay until
the repair is available upstream. The independent Core #16720 optimization is
not included in this release set.

## 3.4.5

Preserve native PCM endpoints in aligned audio seam patches and expose decoded
tone/guard observations without changing video geometry.

- Use convex blending for correlated overlap and taper bounded level/DC
  correction to identity before the unchanged fresh suffix. Matching overlap
  stays exact, the stereo alignment offset remains shared, and both patch
  endpoints retain their native samples.
- Emit the audio seam receipt after the corrected patch is copied.
- Measure bounded raw RGB/luma means, deviations, percentiles and plan-aligned
  duplicate overlap before the current video patch. Tone observation does not
  modify images or add H3/VAE calls; measurement failures preserve assembly.
- Keep existing prompt transport, continuation state/session schemas, temporal
  phase, duration finalization and seam widgets. Rejected decoded-overlap reuse
  and decoded rigid geometry correction are not merged.

The coordinated target-grid profile has reported clean video/audio boundaries.
This release does not claim universal soundtrack or photometric acceptance.

### Coordinated release set

Update the coordinated components together. Every release links this same
version set and identifies its implementation PRs.

| Component | Release | Included PRs |
| --- | --- | --- |
| Flow-Aligned Regenerate | [v0.3.9](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/releases/tag/v0.3.9) | [#89](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/pull/89), [#93](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/pull/93) |
| Sol-H3 | [v0.1.8](https://github.com/xmarre/ComfyUI-Sol-H3/releases/tag/v0.1.8) | [#37](https://github.com/xmarre/ComfyUI-Sol-H3/pull/37) |
| VDN-H3-Plus | [v1.5.7](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/releases/tag/v1.5.7) | [#33](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/33), [#34](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/34), [#35](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/35), [#36](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/36), [#37](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/37) |
| H3 Continuum-Plus | [v3.4.5](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/releases/tag/v3.4.5) | [#37](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/pull/37), [#38](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/pull/38) |
| Latent Upscaler-Plus | [v0.2.2](https://github.com/xmarre/Comfyui_Minimax_h3_latent_Upscaler-Plus/releases/tag/v0.2.2) | [#16](https://github.com/xmarre/Comfyui_Minimax_h3_latent_Upscaler-Plus/pull/16) |

[Spectrum MiniMax H3 v0.2.28](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3/releases/tag/v0.2.28)
is the unchanged companion. Separate Keyless, audio-training and rejected
decoded-geometry experiments are outside this release set.

The tested Core adapter repair is
[ComfyUI #16783](https://github.com/Comfy-Org/ComfyUI/pull/16783).
It remains an upstream review item, with upstream workflow approval and merge
controlled by Comfy-Org maintainers. For INT8 fused MLP runtime adapters,
retain that ComfyUI Patcher PR overlay until the repair is available upstream.
The independent Core #16720 optimization is not included in this release set.

## 3.4.4

Coordinated production release with [ComfyUI-Sol-H3 v0.1.6](https://github.com/xmarre/ComfyUI-Sol-H3/releases/tag/v0.1.6), [ComfyUI-VDN-H3-Plus v1.5.6](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/releases/tag/v1.5.6), and [MiniMax H3 Flow-Aligned Regenerate v0.3.6](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/releases/tag/v0.3.6). [Spectrum MiniMax H3 v0.2.28](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3/releases/tag/v0.2.28) remains unchanged.

Production consolidation PRs: [Continuum #34](https://github.com/xmarre/ComfyUI-H3-Continuum-Plus/pull/34), [Sol-H3 #32](https://github.com/xmarre/ComfyUI-Sol-H3/pull/32), [VDN-H3-Plus #32](https://github.com/xmarre/ComfyUI-VDN-H3-Plus/pull/32), and [Flow #73](https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate/pull/73). Continuum #34 consolidates the validated Continuum #33 source line without merging its intermediate diagnostic PRs.

### Physical carried-audio phase

- Adds phase-aware external audio assembly using exact carried H3 audio prefixes as the proof of the global 40 Hz latent origin.
- Applies only mathematically proven phase corrections; unanchored, broken or insufficient-tail cases fail closed to the existing native assembly path.
- Preserves raw audio latents, avoids resampling, and leaves legacy plans byte-for-byte on their established path when no phase proof exists.

### Structural terminal duration

- Makes the end-of-sequence speech-free lead-out a real timed physical interval rather than relying on authored speech extending into native-grid padding.
- Replaces discarded native-grid overrun with neutral terminal padding and records the exact terminal trim.
- Removes the globally active natural-language "Terminal audio completion contract" preamble after hardware evidence showed that H3 could literally vocalize that control prose at the beginning of the final chunk.

### Fresh post-prefix ownership

- Keeps the exact Native Masked prefix immutable and separate from newly generated time.
- Gives an uncovered fresh interval immediately after the protected prefix its own continuity bridge instead of extending protected-context prose into generated time.
- The bridge preserves the existing shot/action/ambient context without importing the previous logical chunk body, restaging a Reference Image, or beginning the next timed event early.
- Adds bounded prompt-source/compiler/Qwen receipts so the authoritative State Manager prompt, compiled physical text and actual Qwen input can be distinguished without logging user prompt contents.

### Hardware validation

Two production confirmation renders, 00603 and 00604, were both reported clean:

- no Reference Image / `<Picture 1>` restage at the chunk-2 → chunk-3 boundary;
- no chunk-2 speech or gibberish repeated into chunk 3;
- no vocalized terminal-control prose;
- exact carried-audio interior correlation remained approximately `0.999997`;
- frame 328 remained a continuous-shot candidate with `scene_cut=False`;
- the terminal finalizer trimmed the expected 11-frame native-grid overrun from 515 to 504 frames.

The two runs used different authoritative chunk-3 prompt bodies and both remained clean, which closes the prompt-boundary behavioral gate for the Continuum fix.

Validation-scope note: these later Continuum confirmation runs also had a separate Flow diagnostic overlay enabled. That Flow diagnostic remains unreleased. The evidence here establishes the Continuum prompt/audio-boundary behavior; the coordinated Flow v0.3.6 release is independently based on Flow #70 / run 00575.

### Release scope

Keyless research, decoded-boundary diagnostic PRs and prompt-provenance diagnostic PRs are not merged as independent production PRs. Their evidence informed the final implementation, but v3.4.4 ships the consolidated production tree only.

## 3.4.3

- Scope First Frame Qwen visual presentation to the initial physical sample only. Continuation chunks now use carried/generated context plus persistent Reference Images, and conditioning cache identity distinguishes initial First-Frame-bearing embeddings from continuation embeddings.
- Promote physical Timeline text transport with prompt-plan schema 2, physical-window compilation, strict inner-range remapping, and logical outer-chunk routing so shared preamble remains global while adjacent `[start-end]` / `[Chunk N]` bodies cannot leak across overlap or overrun.
- Keep exact Native Masked carried-prefix time immutable at fresh-generation conditioning: protected prefix instructions are not replayed as new action, while only the remaining suffix of the active logical instruction is exposed to generation.
- Add the managed State Manager prompt-transport adapter. Explicit Fixed/List/Timeline documents remain authoritative; legacy presets without `prompt_document` may recover exact chunk-aligned separators such as `[0-7s]` / `[7-14s]` only after structural, geometry, and pre/post-Impact verification, without persisting inferred metadata.
- Add bounded PT209/PT210/PT211 receipts for prompt routing, actual Qwen/reference presentation, and continuation-source provenance. Diagnostics record hashes/structure only and do not log prompt or image contents.
- Production validation confirmed verified Timeline routing, seven stable Reference Images in exact public order, no continuation First Frame presentation, and prior-tail rather than prior-head continuation. The remaining slight visual boundary shift is isolated to downstream Flow exact-prefix/seam handling and is not part of this release.

## 3.4.2

- Adapted upstream's V3.4 FL2VA terminal merge as an explicit physical-decode-group contract: 2×5-second FL2VA uses one Core-equivalent initial sample, while 3+ chunk merging is limited to Guide / Motion Context with the validated Balanced 22-frame prefix.
- Preserved the fork's Native Masked 39-video-frame / 65-audio-step generated-AV boundary by retaining per-logical-chunk sampling for long Native Masked sequences.
- Made terminal Run Storage pairs atomic, versioned their fingerprints and plan markers, and required bit-exact latent overlap before reconstructing one physical Core VAE decode unit.
- Added First/Last Frame images to hybrid Qwen presentation while preserving public Reference Image `<Picture 1>` through `<Picture 8>` numbering and keeping Last Frame out of non-final conditioning.
- Added explicit V3.4 assembler timeline output modes: exact requested duration remains the default, while Natural retained timeline (Refinement) exposes the complete physical retained timeline for downstream global tracking/refinement.
- Added `H3 Continuum Finalize Duration V3.4` so downstream refinement can operate on the natural timeline and then reapply Continuum's validated exact target-frame, final-frame, generated/Driving Audio, and final-anchor duration policy once after stitch-back.
- Added strict natural-timeline/finalizer validation so already-compacted input cannot be silently trimmed a second time.
- Corrected Timeline documentation so section headers and prompt text match the parser's line-based syntax.

## 3.4.1

- Completed the post-v3.4.0 V3.4 hotfix set: package registration/runtime-contract synchronization, Core-aligned prompt validation, finalized package metadata, and conditional-widget visibility are all included in this release.
- Fixed hybrid First/Last/Reference conditioning so Reference Images remain additive to the temporal keyframe mode instead of suppressing First Frame or Last Frame semantics. Native Masked and Guide continuation preserve the correct keyframe/reference composition, Run Storage fingerprints keyframes and references independently, and the V3.4 facade supports the full ordered Reference Image 1..8 range.
- Added tested-main GitHub Release automation and Comfy Registry publishing with the expanded Python/runtime validation matrix used by the current V3.4 package.
- Added V3.4 **Native Masked — exact continuation** as the recommended/default exact chunk-continuation mechanism using ComfyUI Core MiniMax H3 per-token denoise masks from PR #15375.
- Preserved **Guide / Motion Context** as a separate softer continuation method and kept V2/V3.3 workflow behavior on the legacy guide/RoPE path.
- Reused accepted generated H3 video/audio latents directly for protected target prefixes without decode/re-encode, with exact 39-frame/65-audio-step generated-AV boundary validation.
- Kept Driving Audio authoritative by protecting video only in that mode, retaining absolute source-audio guide slices, and preserving final source-audio assembly behavior.
- Versioned Native Masked continuation chunk fingerprints/plans so Run Storage never silently reuses Guide chunks as Native Masked while preserving reusable chunk 1 where possible.
- Kept Spectrum Interop API v1 Actual Prefix 2 independent of the old layout rewrite.
- Added exact per-chunk `refine_state` output for learned-latent sampler-2 workflows. Each state carries a fresh clone of the exact Continuum MODEL wrapper plus the exact positive CONDITIONING used for that chunk.
- Restored the exact captured Native Masked video/audio denoise-mask members onto the matching split LATENT outputs when refinement-state capture is requested, keeping chunk N's video, audio, model, conditioning and masks aligned.
- Made refinement capture output-link-driven so ordinary Continuum workflows keep the previous runtime/memory behavior when `refine_state` is unused.
- Kept Run Storage fail-closed for exact refinement when a stored prefix would leave raw runtime MODEL/CONDITIONING state unavailable; use Run Storage Off or regenerate from Chunk 1 for an exact refinement run.
- Added regression coverage and documentation for native masks, temporal mapping, references/keyframes, restartability, assembly, refinement-state capture, output ordering, Run Storage alignment and compatibility requirements.
- Completed coordinated real CUDA validation with the integrated MiniMax H3 latent upscaler/refiner, Spectrum and DiffAid. The exact handoff ran through target-resolution sampler 2 successfully, and the validated three-step refinement used `actual -> forecast -> actual` with user-confirmed impeccable media quality.

## 3.4.0

- Completed the V3.4 runtime path from the public sampler through V3/V2 to `run_sequence()`.
- Added Driving Audio with absolute-time guide slices while preserving the original source for final output.
- Added persistent Video Reference conditioning with Efficient 0.4 MP, Balanced 0.6 MP, and Match Output modes.
- Included Driving Audio and Video Reference identities in Run Storage contracts.
- Changed malformed or empty prompts to warning-and-fallback behavior instead of stopping generation.
- Removed independent compatibility, model, and upstream-node restrictions that were stricter than ComfyUI Core.
- Added V3.4 runtime, driving-audio, and context diagnostics coverage.

## 3.3.0

- Promoted Timeline Video to a stable public node with chunk-local slicing and a 0.4 MP default.
- Added `H3 Continuum Assemble + Seam` with stable Audio Seam Auto and guarded Video Seam Auto defaults.
- Kept `Auto 2` as an experimental exposure-ramp extension without widening the visible option label.
- Added native Reference Audio conditioning and retained up to three ordered Reference Images.
- Preserved stable sampler Node IDs, Run Storage compatibility, Core VAE Decode, and Spectrum Interop API v1 Actual Prefix 2 behavior.
- Added consolidated runtime validation results and documented known Timeline Video and Auto 2 limitations.

## 3.2.4

- Added native MiniMax H3 Reference Audio 1 conditioning with deferred Audio VAE encoding.
- Matched Core's permissive prompt handling by warning instead of stopping on unavailable Picture or Audio tags.
- Matched Core's dynamic Reference behavior by compacting active image inputs into Picture 1 through Picture N.
- Kept Sampling, Continuation, Spectrum Interop, external Core VAE Decode, and assembly semantics unchanged.

## 3.2.3

- Formalized the third ordered Reference Image as a compatibility-preserving extension.
- Kept V3.2.2 zero, one, and two-image Reference Contract JSON unchanged.
- Added Image 3 shape, dtype, exact SHA-256, position, and preprocess metadata only for three-image runs.
- Added Golden Contract and Revision identity regression coverage for V3.2.2 saved runs.
- Kept Sampling, Continuation, Spectrum Interop, Core VAE Decode, and assembly semantics unchanged.

## 3.2.2

- Allowed Ref2VA, FL2VA, and unverified checkpoints with Reference conditioning.
- Kept checkpoint classification as diagnostics without automatic MODEL switching.
- Kept Strict Compatibility for genuinely unsafe or unsupported H3 contracts.

## 3.2.1

- Declared V3.2.1 stable after GitHub Actions, Windows Ref2VA generation, Spectrum Actual Prefix 2, chunk integrity and complete Auto Resume passed.
- Added T2VA, First/Last Frame, FL2VA and persistent two-image Reference conditioning to the production sampler.
- Added crash-safe raw AV Run Storage, automatic resume, deterministic Revisions and partial regeneration.
- Combined ordered upstream graph fingerprints with runtime MODEL/CLIP/VAE weight probes for fail-closed reuse.
- Added per-chunk SHA-256 verification and rejected Regenerate From when Run Storage is disabled.
- Added official MiniMax H3 Sigma Shift graph-contract support.
- Updated CI dependencies, Windows runtime verification and package metadata for V3.2.1.
- Standardized project licensing as MIT.
- Kept sampling, Continuation, Spectrum Interop and external Core VAE decode semantics unchanged.

## 2.1.7

- Added the compact static `H3 Continuum Sampler` facade over the unchanged V2 execution core.
- Added Clip Overrides, Advanced, and Result pack helper nodes.
- Preserved `H3ContinuumSamplerV2` as a Legacy/Core workflow compatibility node.
- Removed the frontend display controller and all dynamic socket, proxy-widget, DOM, resize, and serialization workarounds.
- Kept State, Session, Prompt Plan, Sampling, Native Continuity, and Spectrum Interop contracts unchanged.

## 2.1.6

- Rebuilt the Sampler V2 frontend as one Vue-aware display controller.
- Removed the Individual Clip Overrides accordion; only active Clip Prompt sockets are shown.
- Kept connected out-of-range Clip Prompt sockets visible when chunks is reduced.
- Added one Advanced Settings control; connected advanced sockets stay visible while collapsed.
- Removed fixed node-height handling and all input/output add/remove UI folding.
- Kept backend socket/widget order, types, serialization, State/Session/Prompt Plan schemas, sampling, and Spectrum Interop unchanged.
- Exposed show_preview as a per-node basic control and removed the duplicate global preview setting.

## 2.0.1

- Fixed the bundled V2 example workflow widget serialization for `base_seed` with `control_after_generate`.
- Added an in-memory migration guard for the malformed 2.0.0 example where later widgets were shifted by one slot (`diagnostics` arrived as `0`).
- Preserved valid 2.0.0 workflows and all V1/V2 node identifiers and schemas.
- Added regression coverage for the legacy shifted-widget signature.

## 2.0.0

- Added production **H3 Continuum Sampler V2** for integrated N-chunk generation.
- Kept the V1 continuation algorithm and all V1 node identifiers unchanged.
- Added Fixed, List, and Timeline prompt planning plus a connectable Prompt Plan node.
- Cached each unique Qwen prompt conditioning before H3 sampling.
- Reused one externally accelerator-patched MODEL, sampler, and sigma schedule across all chunks.
- Deferred Video/Audio VAE decoding until every H3 chunk finished.
- Captured full raw AV chunk latents and next-state tails on CPU before decoding.
- Removed the second device-to-host state transfer by deriving next-state tails from committed CPU entries.
- Added conservative latent-motion Auto Context selection with 5/22/39-frame profiles.
- Added deterministic independent 64-bit per-chunk seeds and reroll nonces.
- Added V2 Session resume, accepted-prefix reuse, branch-safe reroll, and atomic safetensors/JSON persistence.
- Added exact cumulative audio sample-boundary assembly to prevent long-chain rounding drift.
- Added exact total-duration correction.
- Added single-allocation decoded IMAGE assembly and preflight RAM safety checks.
- Added Basic and Full diagnostics, including video overlap MAE/PSNR and audio correlation/boundary jump.
- Added optional V1 State entry point and V2 Session-to-V1 State conversion.
- Added V2 public API modules and regression/orchestration tests.
- Updated installer runtime verification for all ten registered nodes.

## 1.0.1

- Fixed a false strict-compatibility failure when Sol-Attn wraps MiniMax H3
  `PackedLayout.__init__` with `*args` / `**kwargs` for Morton/span tracking.
- Strict checking still fails closed when the native H3 constructor genuinely
  removes required positional or keyword capabilities.
- Added regression tests for the native signature, Sol-Attn forwarding wrapper,
  and a genuinely incompatible constructor.

## 1.0.0

- Added **H3 Continuum Join** for initial and continuation clips.
- Added direct native video/audio latent state capture with 5/22/39-frame profiles.
- Represented continuation history as one native H3 `video` / `video_audio` reference block.
- Added Finish, Assemble, atomic State Save/Load, signed audio-grid offsets, in-place MM-RoPE adjustment, strict compatibility tests, and accelerator composition.
