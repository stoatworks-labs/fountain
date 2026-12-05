# AGENTS.md: Fountain

Read this before changing the parcels and valve edges, the breakup, the predictor behind
Lead, the mist and its plume, the clock or the onset detector. `CLAUDE.md` has the commands;
the spec is `~/Projects/resolume/specs/SPEC-fountain.md` (its As-built section records where
this repo departs from it).

Public at github.com/stoatworks-labs/fountain, released at **v0.1.0** on 2026-11-18. **v0.1.1**
adds Arena-native presets (six for the source, five for the Over, below) and the fixes under
"Resolume's habits, found for v0.1.1" in the traps. On macOS Resolume has only driven it through
its REST API (the presets); v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 11 presets exactly; the gate passed 13 checks and failed none (4 skipped).

## The idea

**The music opens valves; the water is a ballistic object; the picture is wherever the water
is.** A beat or an onset opens a shooter's solenoid valve through its lag; a band level sets a
pump's head through its lag; water leaves at v = s√(2gH) and flies. An intact column is closed
form; at the age where Rayleigh's instability has grown from the nozzle's disturbance to the
column's radius it pinches into beads one wavelength of material apart, and the beads feel
quadratic drag against the air. The mist bar sprays parcels that relax to the air and are
splatted as Gaussians of optical depth. The source lights the optical depth with lamps; the
Over multiplies the clip by 1 − e^(−τ).

Audio drives the mechanism (valves and pumps), never a parameter wobble. Resolume's FFT buffer
and the host's beats are the only inputs; earshot (the shared capture library being built in
parallel) is not used.

## Decisions taken without asking (the brief says decide and write it down)

- **Identity.** `SW Fountain` `FT01` source and `SW Fountain Over` `FT02` effect (exactly 16
  bytes; oxbow reads it back whole), one `FountainPlugin` class registered twice, each plugin
  with its own dense host order (`HostOrder( isEffect )`), the About block last. Lamps and
  Exposure are the source's, Mix the Over's.
- **All physics on the CPU in double, in metres and seconds**, on the plugin's own relative
  clock. The GPU draws instanced quads (column segments, beads, spray splats) into RGBA32F
  buffers of lamp-weighted optical depth, then one composite pass. From v0.1.1 the spray has its
  own buffer, coarser than the output by a whole factor (`MistFactor`, 1 to 8, chosen so a new
  parcel's σ0 is at least 4 of its texels; a texel of margin all round), and the composite
  reads it back by hand-made bilinear interpolation (a float texture need not filter); the
  columns and beads stay in the full-size buffer. The spray's `Footprint` uniform is an output
  pixel's variance in the coarse buffer's texels. In v0.1.0 the spray went into the single
  full-size buffer too, and its overdraw was hundreds of times the frame. Every coverage is computed
  in the fragment shader as a box filter (a pixel against a strip, a disc, a normalised
  Gaussian widened to σ² + ¼ px²), never by the rasteriser's antialiasing, so a 1 px tolerance
  is a property of the filter and survives another rasteriser.
- **Parcels, not an integrator, for the intact column.** Each jet emits on a fixed 240 Hz
  launch grid plus one parcel at every valve edge, each in closed form. Edges in [t0, t1]
  inclusive, deduplicated by `emittedTo` (an edge exactly at a frame's start used to be missed,
  `e > t0`, and the shot rose 2 px late). With Valve at 0 the opening is a step: right limit at
  an open edge, left limit at a close edge, and a terminal parcel at the close so the shot's
  tail is where it should be.
- **Breakup.** t_b = ln(a/δ0)/q_max, the Breakup control being ln(a/δ0) (chosen: nothing in
  the literature fixes it for a fountain nozzle). Material launched one Rayleigh wavelength
  apart at the nozzle (a launch-time phase) pinches into one bead of radius 1.890887 a.
  Rayleigh's maximum is found by **bisection on the analytic slope** f' = (1 − 3x²)r + (x −
  x³)(1 − r/x − r²), r = I1/I0, in `Water.cpp` and `tools/constants.py`: golden section stalls
  at √eps on a flat maximum and was 1.5e-8 out.
- **Drag.** K = g/v_t², v_t from Atlas, Srivastava & Sekhon's fit, D clamped to its 0.5–5 mm
  range (a Rayleigh bead from a 1.33 mm nozzle is already bigger than any raindrop). RK4 on
  substeps of at most 1/240 s; a bead born inside a step integrates only its remainder.
- **Lead** opens a valve early by `CommandToPeak`: the shot, the valve's opening over it, the
  drag-free flight to apex or, when the column pinches off first, t_b + (v_t/g) atan(v_b/v_t)
  for the bead's rise against drag. Beats only; an onset is never predicted. The host's bar
  phase is unwrapped into a bar position, synced to the host on its first frame.
- **The mist bar is a screen, so it runs steady** at Pressure × 1.6 m of head whatever the
  music. The spec had it following the High band; over Resolume's clips that made the Over's
  picture pulse in and out with the hats, which reads as a parameter wobble, not a fountain.
  Response applies to the shooters (Low band) and the arcs (Mid band) only.
- **The mist model (all chosen).** Drops 50 µm, settling at 0.30 m/s, relaxing to the air
  exactly (linear drag, the air held over the step); an updraft U(y) = U0(1 − y/H_s)₊ standing
  in for entrainment, H_s = 0.7 × a **plume head** that follows the mist pump through a 1 s lag
  (the plume's air keeps moving after the spray changes; without it the wind check's puff
  collapsed the moment the bar stopped); parcels σ0 0.20 m spreading at D_t 0.02 m²/s,
  evaporating with a 4 s e-fold; 0.12 L/s per metre of bar at Screen 1. σ0, D_t and the flow
  were 0.12 m, 0.05 m²/s and 0.4 L/s/m until the clips showed a screen too thick and too
  smooth to read as spray.
- **Gusts** are three travelling sinusoids (wavelengths 23, 9.7, 4.1 m; periods 11, 5.3,
  2.9 s), frozen turbulence carried by the mean wind, amplitude Gust × (2 + |Wind|) m/s. The
  spec's Gust × (1 + |Wind|) left a still night's screen untorn at any Gust.
- **The onset detector** is ferrofluid's (primed first frame, adaptive floor, 80 ms
  refractory) with its **flux taken over the lowest quarter of the bins only**, so kicks and
  snares fire the shooters and hi-hats do not. Over the full spectrum a busy hat fired about
  one frame in five at Sensitivity 0.5. A second-frame seeding of the floor was added for the
  same hats, then removed: once the flux moved to the low quarter, its mutant survived every
  check, and code nothing tests isn't shipped.
- **The clock.** ferrofluid's vote on seconds or milliseconds against the wall clock, plus a
  fallback: after 30 frames of advancing host time with no verdict, the step's size decides (a
  frame is under a second and over a millisecond). A host rendering far faster than real time
  never wins the vote; oxbow's selftest rendered 120 frames in a fifth of a second of wall
  time and the Over came out black. The sim clock is a sum of frame steps quantised to 10 ns
  (so a long run is reproducible across machines); it drifts from the host's by at most 5 ns
  a frame, which the checks allow for (1e-6 s on "fired at its frame's start").
- **The Over's alpha is mix(clip alpha, 1, Mix).** At Mix 1 the Over paints the whole frame,
  black where there is no water, because that is what the camera sees of a fountain at night
  and it keeps "the clip only where there is water" literally true of the output. Making the
  dry pixels transparent (alpha = W) would let the layer below show through the gaps, which a
  user can already get with a blend mode. At Mix 0 the clip comes through bit for bit, alpha
  included. The clip's own alpha is the projector's. **The input is premultiplied** (Resolume
  hands an effect its input that way), so light = rgb as it stands and a transparent clip
  projects nothing; until v0.1.1 it was rgb × a, which counted alpha twice and darkened a keyed
  clip's half-transparent edges (`--screen`'s premultiplied half-alpha case).
- **Below the waterline the Over is black.** The basin would catch the projection too, but the
  model has no basin surface to put it on; the source draws a dark basin with a dim mirror of
  the water there.
- **Defaults, chosen over Resolume's own clips** (the Shop74 set: FogAndDust_3, NeonRoom2_32,
  IntoTheGlow_02, SpaceUniverse_04, Metalive 01, OrganicMotions_06, through `--over --pipe` at
  30 fps, a still at frame 150, with and without `--kicks`): Nozzle 4 mm (3 mm jets were a
  hairline at View 10), Breakup ln 9 (beads near the top of the default shooters rather than
  above the frame), Gust 0.35, the mist steady, the flows above. Response 0.5 and View 10 were
  settled before the clips. Every clip survives: the clip shows through the mist with soft
  edges, the jets are faint lines over dark clips (correctly: they are thin), nothing blows out
  or goes black. SpaceUniverse_04 has only 121 frames, so the script loops its input.
- **Test hooks.** `SimHooks` (gravity scale, speed law, wavelength, drag scale, Euler beads,
  angle offset, the predictor ignoring the valve, the valve held per frame, the mist deaf to
  the wind, a solo mask, the clock scale), the plugin's `Set...ForTest` setters (from v0.1.1
  `SetMistFactorForTest`, which forces the spray's factor, 1 being the output's raster) and the
  read-outs `RepeatDraws()` and `MistFactor()` exist for the
  harness and its negative controls; nothing in the plugin's own operation calls them, and
  every default is the physics.
- **The harness's music** (`feedKicks`): a steady bass bed in the low quarter, a hi-hat of
  random level at the top, a kick every half second, soft and hard by turns, and with `--kicks`
  a ghost note a thirtieth of a soft kick between them that only a high Sensitivity hears
  (6 onsets in 3 s at Sensitivity 0 and 0.5, 10 at 1).
- **CI.** `.github/workflows/ci.yml` and `release.yml` are ferrofluid's, adapted, and were
  brought up to radar's and xenon's when the repo went public on 2026-11-18: macOS on
  macos-15, vcpkg's applocal copy off (two plugins once raced it), both DLLs loaded as a host
  loads them by `tools/wincheck.ps1`, ATTRIBUTIONS.md in each zip, and the Windows installer
  built with release-lib's `--ffgl` (per user, into Documents\Resolume Arena\Extra Effects).
  `scripts/release-lib.sh` is stoatworks-backend's. GitHub Actions belongs on public repos
  only; if this repo is ever made private, delete them first.
- **Registered on 2026-11-18**: `source/StoatworksAbout.h` and `ATTRIBUTIONS.md` stopped
  being hand copies and are generated by stoatworks-backend's `sync-about.py` and
  `sync-attributions.py`. The guide link adds a User guide button, second in the About block
  as on every plugin, so the source declares 24 parameters and the Over 23.

## The traps actually hit

- **Golden section on Rayleigh's flat maximum** stalls at √eps: x was 1.5e-8 out and
  `--constants` caught it. Bisection on the analytic slope.
- **The sim clock is a sum of quantised steps**, so at frame 30 it was 1e-7 s from the host's
  time and "fired at its frame's start" said NO at a 1e-9 tolerance. Tolerance 1e-6 s, with
  the reason in the check.
- **A valve edge exactly at a frame's start was not a launch time** (`e > t0`): the shot rose
  2 px late at 720p. Edges in [t0, t1], deduplicated.
- **The cold-start onset floor climbs from zero**, and over the full spectrum the harness's
  hi-hat fired shots from frame 1, burying the kick at 0.25 s. Low-quarter flux (above).
- **The pump was not settled at the first kick** (head 0.14 m short at 0.25 s), so `--late`
  fits its vertex to the second kick's shot, 4 s on.
- **The wind check's puff** was low, landed parcels, and its centroid was biased 1.1 px by the
  ones that landed: now 3 s of Screen 1 at Pressure 20, View 40, measured a second apart
  after the bar stops, allowing at most 1% of parcels to go; and the plume persists.
- **Lead was checked modulo the beat.** The mutant that subtracts the beads' rise moved the
  prediction by 0.467 s, 0.033 s short of a whole beat, and passed `--lead` at 2.07 frames by
  aliasing. The tall case now fires once a bar.
- **oxbow's selftest renders faster than real time**, so the clock vote never settled and the
  Over was black. The fallback above.
- **A segment's first end mirrored passed `--apex`**: a column's top is each segment's far
  end, and those were untouched. It's `--range`'s mutant now, which it fails by 29 px.
- **A Fire press on a frame with no time in it was lost** (found by the browser demo's
  checks, fixed before v0.1.0 on 2026-11-18). ProcessOpenGL handed `firePresses` to the
  simulation and zeroed it, and `Sim::Advance` returned before the valves when `dt <= 0`: the
  first frame (no clock to step from), the frame the clock vote settles on, and any frame a
  host draws twice at one time. The Sim now holds a press (and an onset) from such a frame
  and fires it at the start of the next frame that has time; `--clock` checks both cases, and
  its mutant forgets the held press. No other frame's result changed (every bit-exact check
  still is).
- **The sweep's first run**: Fire pressed at frame 40 had landed by frame 180 (now 150);
  Sensitivity was dead because the harness's kicks fire at any sensitivity (the ghost note);
  Lead and Sensitivity were too faint on the Over behind the full mist screen (swept on the
  Row layout with the mist off, Sensitivity at Response 0).
- **zsh has no PIPESTATUS**: run the `| head -c 1` check under bash (verify.sh is bash).
- **`--flight`'s 3%-weak-gravity negative passes the 320×180 rise** (0.69 px against 1 px);
  it fails at 720p and on the landing frame, so it is caught, but only at the finer raster.

### Resolume's habits, found for v0.1.1

Each was a real defect, and each has a check that fails on v0.1.0's code.

- **A `dt > 0 ? … : 1` coefficient snaps on every Resolume repeat draw; it showed up as
  Response stuck at full and nearly double the onsets.** Resolume draws each instant two or
  more times (preview, output, thumbnails) at one SetTime. `Audio.cpp`'s one-pole coefficient
  returned 1 for a frame with no time in it, so every repeat applied a whole release: the
  followers never released, each band's normalising peak collapsed to its level, and the band
  levels read 1.0. `--redraw` on the old code: onsets 16 for 9, 112 shots for 63 on Onset,
  Low and Mid at 1.0000 against 0.6673 and 0.7976. **A frame with no time now returns 0** (no
  attack, release or decay), except the very first (`snap`, nothing to filter from).
  `--follower` checks the analyser alone, offline; its mutant (`0 -> 1`) is the old snap.
- **The fleet's repeat guard** (`FountainPlugin::IsRepeat`, `kRepeatSeconds` 0.0005,
  `kMaxRepeats` 8) sits in front of all of it: a draw whose host time moved by less than that
  (and not backwards) redraws the last frame's water, with no clock step, no audio, no beat and
  no simulation. Before the unit is settled only an identical raw host time is a repeat (the
  wall clock moves between two draws of one moment). More than 8 in a row is a stopped clock,
  and every draw counts again. A Fire press that lands on a repeat stays in `firePresses` for
  the next real frame. The audio fix alone already passes `--redraw`; the guard is kept as the
  fleet's, and it spares a repeat the simulation and its cost.
- **The Over read Resolume's premultiplied input as straight colour** and multiplied by alpha
  again (above). `--screen` now has a half-alpha case: the card at alpha 128/255,
  premultiplied, must be rgb × M to 2 codes; it is 0.0000.
- **The GL state.** `SavedGLState` left the program, the 2D textures on units 0–2, the draw
  and read framebuffers and the renderbuffer at 0 (ffglex's scoped bindings clear rather than
  restore). It now saves and restores all of them, `ScopedGLState` sets unit 0 active for the
  passes (a scoped binding lands on whatever unit is active), and InitGL and DeInitGL are
  wrapped too. `--glstate` dirties a host state first (program, VAO and buffer, textures on
  units 0–3 with unit 3 active, separate draw and read framebuffers, a renderbuffer, blend,
  depth, scissor, cull, pixel-store alignments, clear colour) and requires every item back
  after InitGL, 30 frames and DeInitGL, both plugins. `GLState.h`'s comments are the authority
  on what is saved.
- **`Diag` made its log folder with `std::system( "mkdir -p '…'" )`**: milliseconds, a fork
  inside a host that may hold a malloc lock on another thread, and a quote in `$HOME` broke the
  command. Now mkdir(2) one component at a time. `--diag` times the process's first source and
  Over constructors (14 µs, limit 1 ms; run it on its own, or the log is already open) and
  checks the constructor made no log folder, then that InitGL makes it through a path with a
  quote and a space. The constructor is **not** diskless: inside Arena or Avenue the first
  instance calls `installBundled` (the presets), whose logger `presetLog` calls `diag::init`
  itself so the line is not lost.
- **The spray's cost grew with the raster.** Each parcel is a Gaussian 7σ across that grows past
  a metre, thousands aloft, so at the output's raster the overdraw was hundreds of times the
  frame: half a second a frame at 640×360 on Apple's software renderer. The coarse buffer
  (above) took the 4K GPU time from 8.3 to 0.8 ms and 720p software 5.6× faster; `--mist`
  holds the picture within 2 codes of the full-size draw (worst 1.53). Where the factor is
  already 1 (640×360 and below at View 10) software cost is unchanged, and with full mist
  software has a floor of roughly 150–300 ms a frame. The stress case (Row, Steady, 20 m, 1 mm,
  Breakup 1, ~59k beads) is CPU-bound: ~19 ms wall a frame, 82 ms for a stalled host frame.

## Verified, and assumed

Verified, by `tools/verify.sh` on 16 November 2026 (numbers in README's Status): every claim
in the table there, at 1280×720 and 320×180 on this Mac's GPU, ten of them again on Apple's
software renderer; the negative controls and mutants; the sweep; both bundles universal,
signed ad hoc, read and rendered by oxbow.

Assumed: Rayleigh's inviscid, air-free regime; the Atlas fit for beads bigger than its range
(clamped); a valve law linear in the opening; the mist model and gust spectrum; Q_ext = 2;
that Resolume's 64 FFT bins put kicks in the lowest quarter (nobody in the fleet has measured
where they sit in frequency); that Resolume sends SetTime and SetBeatInfo every frame as
ferrofluid assumes.

In Arena (2026-11-18, v0.1.0): on win-lab (7.27.1, llvmpipe, no sound device) the release's
Windows DLLs load and register, every control matches its declaration (the Over's 23 plus
Arena's Opacity), both render, and all 16 testable controls of each move the picture (Audio and
Sensitivity need sound, Fire is a button the gate never presses); Arena's clock arrived in
milliseconds and the vote settled on them. On this Mac (7.29.0) Arena loaded and registered
both bundles; neither was put on a clip. The expectation is plugin-bench's
`arena/expect/fountain.json`.

v0.1.1 (2026-12-05): `tools/verify.sh` green on this Mac, its oxbow step, "Repeat draws" and
"Arena presets" steps included: 21 checks at both rasters on the GPU, 12 on the software
renderer, 18 negative controls and 18 mutants caught, the sweep clean. In Arena 7.29 on this
Mac, through its REST API only: both plugins loaded, every preset listed and recalled exactly
(`arena_presets.py check`), each drawn as a still (`shots`, the Over on a test picture); none
watched moving. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 11 presets exactly; the gate passed 13 checks and failed none (4 skipped).

Not done: Arena rendering it moving on a Mac; real music; Windows on a GPU; an OpenFX port.

## Would this hold on another rasteriser, at another raster?

One line per check.

- `--constants`: no GL; double arithmetic only.
- `--apex`: yes; the column's end is the fragment shader's box filter, 1 px is the filter's width.
- `--range`: yes; row centroids of a box-filtered strip are rasteriser-independent to well under 1 px (0.20 px worst at 320×180).
- `--flight`: yes for the rise (a filtered end); the landing frame is a threshold crossing between frames, 1 frame tolerance.
- `--drag`: yes; the top is a bead's filtered disc, 1.5 px allows its edge plus the filter.
- `--rk4`: no GL in the measurement (state against state); raster-free.
- `--breakup`: yes at both rasters because the check zooms (View 1 m) until a wavelength is over 6 px at 320×180; at a raster where it is under 3 px the blobs would merge.
- `--lead`: yes; a peak time fitted over 25 frames, so a pixel's quantisation enters as ~0.3 px over 25 samples.
- `--late`: as `--lead`; the "heard" part is state.
- `--louder`: yes, as `--apex`.
- `--lag`: yes, as `--apex`, 1.5 px for the envelope's corner.
- `--screen`: yes to 2 codes (two 8-bit roundings); the support comparison is exact on any renderer that writes the same τ to the same pixel, which the shared fragment code guarantees.
- `--alpha`: yes to 1 code; Mix 0's bit-exactness needs only a texelFetch and a copy.
- `--wind`: yes; a τ-weighted centroid over ~2 400 splats, 2 px.
- `--state`: bit-exact, same context only (Apple's software renderer differs across contexts: honeydew's trap); on another renderer the claim is the same frame, not the same bits.
- `--clock`: bit-exact, same context only, as `--state`; the unit check and the press on a frame with no time are state (shot counts and exact times).
- `--follower`: no GL; the analyser's state only.
- `--redraw`: bit-exact between two runs on one renderer (drawn once against drawn three times); the shot, onset and band counts are state. On the software list.
- `--glstate`: GL queries, exact on any driver that reports state; on the software list.
- `--diag`: no picture; wall time and the file system.
- `--mist`: yes to 2 codes; the coarse buffer and the reference are drawn by the same shaders in one context. At 320×180 the factor is 1 at the defaults, so the check bites only at 720p and up (and the Screen case at View 4 m).

## The negative controls and mutants

`fttest --negative`, each wrong model required to fail (checks failed of those run):

| check | wrong model | failed |
| --- | --- | --- |
| constants | the running Sim on the long-wave wavelength | 1 |
| constants | Rayleigh's table recomputed from the long-wave formula | 1 |
| apex | exit speed √(gH) | 6 |
| range | every launch angle 3° off (the spec said sin 2θ → sin θ; a 3° error is the subtler test) | 4 |
| flight | gravity 3% weak | 3 |
| drag | K = 0 | 2 |
| rk4 | beads stepped by forward Euler | 2 |
| breakup | Plateau's 2πa for Rayleigh's wavelength | 2 |
| lead | the predictor forgets the valve's lag | 4 |
| lead | Lead 0 | 4 |
| late | gravity 3% weak | 2 |
| late | the onset detector never primed | 4 |
| louder | speed in proportion to the head | 2 |
| lag | the valve's lag held a frame, then one Euler step | 2 |
| screen | the water added to the clip | 2 |
| wind | the mist deaf to the wind | 2 |
| state | a new raster empties the fountain | 2 |
| clock | the host's clock read in single precision | 4 |

`--alpha` has no negative control; its mutant (alpha mixed toward 0) is caught.

`tools/mutate.sh`, 18 one-character mutants, each built arm64 and run at 320×180 under a
300 s alarm, all caught: a segment's first end mirrored (`--range`), the source's Beer–Lambert
sign (`--apex`), a bead mirrored (`--breakup`), a spray splat mirrored (`--wind`), the Over
lighting dry air (`--screen`), the Over's alpha toward 0 (`--alpha`), Torricelli with 3 for 2
(`--apex`), an arc flying backwards (`--range`), gt²/2 with 0.6 (`--flight`), the lag's
exponent h·τ (`--lag`), the beads' rise subtracted from the lead (`--lead`), the mist carried
against the wind (`--wind`), the drag constant g·v_t² (`--drag`), the breakup age ln × q
(`--breakup`), the clock fallback upside down (`--clock`), the cold start primed with 1
(`--late`), a press on a frame with no time in it forgotten by the next frame (`--clock`), a
frame with no time in it releasing the audio followers whole (`--follower`, v0.1.1).

## The sweep's honest list

`python3 tools/sweep.py --bare` (every per-control context dropped):

- **Sensitivity** is dead on both plugins: it needs music with a soft onset in it and Fire On
  Onset.
- **Fire** is barely alive on the Over (0.023): with Fire On Beat the press is one shot among
  many and the mist screen covers most of it.
- **Lead** is barely alive on the Over (0.019): it moves a jet a few frames, which the Over
  shows only where the jet is lit, a sliver against the full screen.

## The browser demo (2026-11-18)

https://fountain-demo.stoatworks-labs.com/, from `demo/`, deployed by `wrangler.toml` (a
Worker route: the zone is at Cloudflare's 100 custom domains, so `fountain-demo` is a proxied
AAAA `100::` record made through the API) and `.github/workflows/deploy.yml` on every push to
main. Both plugins on one page; `?plugin=over` opens the Over.

- **It runs the plugin, it doesn't port it.** `demo/fountain-core.wasm` is `Fountain.cpp` and
  everything it calls (Sim, Water, Layout, Controls, Audio, PassBuffer, Shaders, Diag) plus the
  FFGL SDK's plugin classes, FFGLShader and FFGLFBO, compiled unmodified by emscripten
  (`demo/tools/build-wasm.sh`, polyhedral's pattern). Chosen over a JavaScript port because
  the physics is 1,500 lines of double and state machines a port would only have a reader to
  check. Left out: the two registration files.
- **What is the page's**: `demo/wasm/glue.cpp` plays the host (constructs the plugin, reads
  its declarations back through the SDK so the panel is built from them, forwards
  SetFloatParameter, SetTime, SetBeatInfo, the Audio buffer and ProcessOpenGL, as fttest's
  Rig does); `demo/wasm/gl_shim.cpp` takes four GL calls (glShaderSource, refusing any text
  that isn't byte for byte the page's assembly of `demo/shaders.js`, then the kit's `port()`;
  glEnable/glDisable/glIsEnabled, for GL_PROGRAM_POINT_SIZE, which WebGL2 lacks); the host
  row (a tempo menu, and the Audio buffer: nothing, or fttest's `feedKicks` copied into the
  glue); the read-outs' units, the tooltips and the presets (written in metres and seconds,
  converted by the plugin's own inverse functions).
- **Checked by `tools/verify.sh`** (`demo/tools/check_shaders.py`): every GLSL piece
  character for character, the order AssembleVertex()/Assemble() join them and InitGL's
  stage list, the glue's `pcg`, `hash01`, `writeSpectrum` and `feedKicks` against fttest's,
  and the hashes of every input the .wasm was built from (`demo/wasm/inputs.sha256`). Any
  change under `source/` needs `demo/tools/build-wasm.sh` rerun and its outputs committed.
- **Compared with fttest, once (2026-11-18; the scripts are not in the repo and nothing
  repeats them).** Headless Chrome on a hand-stepped 60 fps clock, 960x540, page frame 241
  against `fttest --frames 240`: Fire On Steady, the source, max 1 code, no pixel off by more,
  PSNR 92.6 dB; the Over on colour bars (the clip read back from the page at Mix 0 and fed to
  `--clip`), max 1 code, PSNR 95.4 dB. At the defaults (beat-fired) the shot and bead counts
  agree (63, 159) and 0.19% of pixels differ by more than a code, all at the next shots'
  columns near the nozzles. The one-frame offset is the plugin's own: the frame its clock
  vote settles on advances nothing (`settledJump`), which fttest skips with
  `SetClockScaleForTest`, so the page's simulation runs a frame behind its host clock. The
  beat stays aligned in host frames (the valves are timed from the host's bar phase and the
  flight in simulation time), so this moves only which fttest frame a page frame equals.
- **Also checked on the page**: every read-out in the plugin's units; View changes the
  picture; Fire adds 7 shots playing; tempo 60, 120 and 174 BPM at Beat gives 28, 56 and 78
  shots in 4 s; the kicks with Fire On Onset give 8 onsets and 56 shots in 4 s; the Plugin
  switch resets to that constructor's defaults; a raster change; embed mode; no horizontal
  scroll at 390 px; no console errors locally, and on the live host only the zone's injected
  challenge-platform script refused by the CSP.
- **Flashes**: measured on the real GPU, every preset and the defaults, both plugins (the
  Over on the scene, bars and lights-on-black clips), with no audio and with the kicks, plus
  a stress case outside the presets (Half Beat at 174 BPM, Exposure ×4, Screen and Gust at 1,
  Pressure at its maximum, View 3 m). Relative luminance over the whole frame and 25
  overlapping windows a third of the frame each way, WCAG's pair-of-opposing-0.1-changes
  rule: **0 flashes a second in every case**; the largest one-frame change in any window was
  0.011 on the shipped presets and 0.05 in the stress case. The mist bar, the only element
  with a large area, runs at a drive of 1 whatever the music and changes with the gusts over
  seconds; jets and beads are lines a few pixels wide.
- **Every gap, as the page discloses it** (banner, the "does not reproduce" list): no audio
  (the Audio buffer is the host row's; with nothing in it the heads run at 1 − Response, Onset
  never fires, Sensitivity is dead); the tempo and bar phase are the page's; the clock is the
  page's frame deltas (the vote settles in seconds within four frames, wall clock before
  that, the settling frame advances nothing; Restart is a backward jump the plugin treats as
  no time, so the water carries on); a Fire press while paused waits for Play (below); frames
  are display refreshes; WebAssembly has no fused multiply-add and musl's libm (doubles
  may differ in the last digits, not measured here; the PCG hashes cannot); the Over's clip is generated or the visitor's,
  premultiplied by the kit, which from v0.1.1 is what the plugin takes (as Resolume hands an
  effect its input), so the kit's alpha clip is back among the sources; in v0.1.0 the
  plugin expected straight colour and the alpha clip was left out; Fire is a press-and-release button; the About block is off the panel; GL is
  WebGL2 with float render targets and float blending, refused without them; nothing is
  measured here (the plugin's own Arena results are in the README's Status).
- **Found in the plugin, and fixed before the release**: a Fire press arriving on a frame
  where no time passes was lost (ProcessOpenGL zeroed `firePresses`, and `Sim::Advance`
  returned before the valves when `dt <= 0`). A paused page showed it (a redraw is such a
  frame); a host that renders a frame twice at one time would have too. The Sim now holds the
  press and fires it at the start of the next frame with time (traps, above), so a press
  while paused fires on Play.
- **Traps hit**: SwiftShader is far too slow for this page's spray (a 30-frame step outran a
  30 s timeout), so the headless checks ran on the real GPU through a Chrome wrapper that
  drops cdpshot's `--disable-gpu` and adds `--use-angle=metal`; the kit's `?clip=` silently
  falls back to the first clip for an id not in `sources`; `readPixels` must run in the same
  task as the frame (`preserveDrawingBuffer` is false); the read-outs need a converter
  instance before the renderer exists, or they show 0..1 until first touched; a long Audio
  buffer option overflowed a 390 px screen.
- **v0.1.1**: `demo/shaders.js` regenerated (the spray's `Footprint`, the composite's `Mist`
  and `MistFactor`, the premultiplied light) and `demo/fountain-core.{js,wasm}` rebuilt with
  `demo/wasm/inputs.sha256`. The preset installer is compiled out under `__EMSCRIPTEN__` (the
  page has no preset folder), and `check_shaders.py` skips `ArenaPresets.cpp` when it hashes
  the .wasm's sources. The page's own presets are its own; the Arena presets are not ported.
- **Done at the release** (2026-11-18): `stoatworks-backend/resolume-demo/sync.sh` lists
  fountain, and `index.html` has the `project-page` meta, an `og:image` (the site's thumbnail)
  with a large `twitter:card`, and project-page and guide links in its `<noscript>`.

## Arena-native presets (v0.1.1)

Six presets in Resolume's own preset menu for SW Fountain (`presets/arena/Sources/SW Fountain/`)
and five for SW Fountain Over (`presets/arena/Video Effects/SW Fountain Over/`), written by the
fleet kit (`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`): Night Show (the
defaults), Fan in a Breeze (Fan, Wind 0.7 m/s), Row Once a Bar (Row, 10 m, Bar, 8 mm nozzles,
View 14 m), Steady Beading Jets (Show, 9 m, Steady, View 14 m), Mist Screen in Gusts (Screen,
Wind 2 m/s, Gust 1, Screen 1) and, for the source only, Warm and Close (Screen 0, View 7 m,
Warm lamps). Every one sets the Fountain, Water and Air groups and View (the source's also Lamps
and Exposure). A preset that raises Pressure widens View so the columns stay in frame. Ledger
keyed `FT01` (`arena_presets_embed(fountain_core … FT01)` in `CMakeLists.txt`).

- **There is no Preset control, so every preset is Arena-only and `presets/arena.json` is
  written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake` compiles that in, so commit
  both: the build needs nothing but CMake. verify.sh's "Arena presets" step runs the kit's
  `build . --check` and fails if the XML is stale; it is skipped loudly when the kit is missing
  (`ARENA_PRESETS_KIT` overrides the path).
- **Values are the host's 0..1**, options by NAME ("Show", "Beat", "Rainbow"), looked up in
  `presets/arena-schema.json`. Convert with the plugin's own inverse functions in
  `Controls.cpp` (Pressure, Nozzle and View are geometric, Wind linear).
- **`keep` (no preset touches them):** Audio and Sensitivity on both (they depend on the
  operator's audio), and on the Over Mix and Arena's Opacity. Fire is a button and is never
  carried; nor is the About block.
- **Flashing:** 0 flashes a second measured for these looks. No preset uses Half Beat (4 shots
  a second per column at 120 BPM) or Onset (follows the music, up to 12.5 a second); keep it so.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the control list
  into `presets/arena-schema.json` (redo it when a control changes); `check` and `shots` need
  Arena restarted on the new build, because it reads the preset folder once, at startup.
- **The install:** the constructor calls `installBundled` once per process, only inside Arena or
  Avenue (never under `__EMSCRIPTEN__`). It replaces only a preset it wrote and the user hasn't
  edited, and never deletes one, so a renamed or dropped preset stays on users' disks: keep the
  names stable. `STOATWORKS_ARENA_PRESETS=off` stops it. `source/ArenaPresets.{h,cpp}` and
  `cmake/ArenaPresets.cmake` are vendored by the kit's `sync.sh`: fix the master, never here.
- Names are file names: Arena drops commas from a listed name, and the kit's `build` refuses
  one.
- In Arena 7.29 on macOS all eleven were listed, recalled exactly and drawn as stills, never
  watched moving.

## Open questions

- Should the mist follow the music at all? It's steady now (above); a slow follower of the
  overall level, over seconds, might read as a fountain's show rather than a wobble.
- Is ln 9 a fair default disturbance? Real nozzles at fountain speeds break up sooner because
  of the air, which the model leaves out.
- Where do Resolume's 64 bins sit in frequency? The onset's "lowest quarter" and the bands
  assume kicks are in it.
- Should the Over light the basin? It's black below the waterline.
- Does Arena send SetTime in seconds or milliseconds on this Mac today, and does the fallback
  ever fire in a real host? It shouldn't: Arena renders in real time.
