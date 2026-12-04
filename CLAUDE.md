# boreal

The aurora borealis and australis for Resolume Arena/Avenue, as two FFGL plugins
from one core: `SW Boreal` (`BR01`, source: the night sky) and `SW Boreal Over`
(`BR02`, effect: the aurora added to the clip as light). C++/GLSL, CMake MODULE →
two universal `.bundle`s (macOS) + Windows `.dll`s. MIT. Bundle ids
`com.stoatworks.ffgl.boreal` and `com.stoatworks.ffgl.boreal.over`.

Read `AGENTS.md` before touching the sheet, the emission tables, the update pass
or anything that decides what one lifetime per line means.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install to Resolume: `cmake --install build` (never from `~/Projects`)
- Render the source: `./build/brtest --out /tmp/sky.png --frames 600 --substorm 300`
- Render the Over effect on the harness's card: `./build/brtest --over --out /tmp/o.png`
- List parameters: `./build/brtest --list` (`--over` for the effect's)
- Set anything by name: `./build/brtest --set "Preset=3" --set "Camera=1"`
- Film: `./build/brtest --film 1800 --size 1280x720 --script docs/demo.cues | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - -c:v libx264 -pix_fmt yuv420p docs/demo.mp4`
- A clip through the effect: `ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - | ./build/brtest --over --pipe --size WxH | ffmpeg …`
  A cue line is `frame  Parameter Name  value` (`#` starts a comment), in the same
  units as `--set`. Values interpolate linearly between a name's cues and hold
  before the first and after the last, so a step needs two cues a frame apart and
  a button press is three (0, 1, 0). Frame *n* is clocked at n / 60 s. An unknown
  name exits 2 before any frame; a partial frame at EOF ends the stream with exit
  0; a reader that hangs up ends `--pipe`/`--film` with exit 1 (SIGPIPE is
  ignored), never a silent 141.
- Rebake the atmosphere (needs `pip install pymsis`): `python3 tools/bake_atmosphere.py`

## Verify
- Everything: `tools/verify.sh` (~3 min: shaders through glslc, fresh universal
  build, both bundles through lipo/plist/codesign/oxbow probe+selftest, every
  check, the negative controls, the mutants, the sweep, the Repeats film, the
  bench, the Arena presets; ends "all green")
- **The sheet**: `--kh` (growth rate against the derived σ(k, δ)), `--invariants`
  (circulation, impulse, Hamiltonian over 10 min), `--knight`.
- **The atmosphere**: `--deposition` (Fang 2008 against Fang 2010 and the
  paper's figure), `--quench`, `--lifetime`.
- **The camera**: `--colour`, `--corona` (three rasters, 320x180 up), `--vanrhijn` (two
  rasters), `--extinction` (probes the shipped GLSL).
- **The plugin**: `--over-check`, `--determinism`, `--onset`, `--defaults`,
  `--names`, `--state` (now InitGL and DeInitGL too).
- **What a host does to it** (0.1.1): `--repeats` (three draws an instant are one
  draw's frames, both plugins), `--follower` (an audio update with no time passed
  moves no envelope), `--clock` (the unit decided from Resolume-like draws, the
  switch from the wall clock without a step), `--diag` (constructors in
  microseconds, no disk; the log folder made under a path with a quote and a `$`),
  `--slow` (Resolume's ms clock at 0.3-1 s a frame: the sky keeps pace and beats
  still fire; a 30 s scrub is still a jump), `--heap` (a frame allocates under
  64 KB; it's 1.8 KB).
- `--repeat N` draws every frame N times at the same host time in any mode
  (render, `--pipe`, `--film`, a check). verify's "Repeats" step films 90 frames
  at `--repeat 1` and `--repeat 3` for each plugin and compares the bytes.
- **The checks can fail**: `--negative` (17 wrong models, the repeat guard
  removed among them), `tools/mutate.sh` (one character of GLSL and engine).
- What CI runs: `--offline` (the checks that need no GL context, and their
  negative controls; says loudly that the pixel checks were not run) and
  `tools/glslc.sh`. verify.sh runs both too, plus the `--pipe` format checks.
- No dead controls: `python3 tools/sweep.py` (39 parameters, both plugins).
- Preset rows: `python3 tools/check_presets.py`.
- Resolume's preset menu: `python3 tools/arena_presets_table.py --check` and the
  kit's `build . --check` (verify's "Arena presets" step; see *Arena presets*).
- The demo's shaders, NRLMSIS table and preset rows are still the plugin's:
  `python3 demo/tools/check_shaders.py` (rebake the table's JS copy with
  `python3 demo/tools/bake_atmosphere.py`).
- Cost: `--bench` (720p/1080p/4K), `--engine` (CPU per RK4 step at N = 512,
  2048, 4096).

## Notes
- **Units are km, seconds of sky time, keV, erg cm⁻² s⁻¹.** Every host
  parameter is 0..1 (Arcs and Seed are real integers) and mapped in
  `Controls.cpp`.
- **The engine runs one frame behind, on a worker.** A frame takes the previous
  job's snapshot and posts its own; the render always waits for the job, so the
  picture is a function of frame index and controls, not machine speed.
- **Energy and Flux are applied by the renderer**, not the engine, so Flux 0 is
  dark on the very next frame. The engine's nodes carry the Knight factors only.
- **One lifetime per line is the emission-weighted one**, τ = ∫pτ²/∫pτ. The
  production-weighted mean is dominated by the quenched bottom (0.3 s for red).
- **The discrete Hamiltonian includes the diagonal** (½Σ W² ln c). Leaving it
  out is an O(spacing) error that makes every insertion look like a leak.
- **Everything the populations touch is 32-bit float**: a per-frame decay of
  0.9999 is not representable in half.
- **A sampler bound to texture 0 is "unloadable"** to this driver, which logs
  "unit N" — N counts the program's active samplers, not texture units. The
  source binds a real texture to the unused clip unit.
- **Units 0-7 are bound by hand** and released with `unbindTextureUnits(n)`;
  the scoped bindings cannot unwind that many (millpond's trap).
- The Over group's ids come after the About block, so the source declares a
  prefix of the effect's parameters and the About static_assert holds for both.
- Presets are an OVERRIDE (`Effective()`); row 1 is the defaults. Resolume's own
  preset menu is not: its XML writes the row's values onto the sliders as well as
  setting Preset, so Custom keeps the look.
- **A repeat draw must not step anything.** Resolume draws each instant 2+ times.
  A draw within `kRepeatSeconds` (0.5 ms) of the last re-runs only the march and
  the composite: no engine job, no analyser, no clock vote. More than
  `kMaxRepeats` (8) in a row is a stopped clock and steps again.
- **The audio follower: no time, no change.** dt == 0 moves nothing; only the
  first frame snaps.
- **Sky Mask = Alpha composites premultiplied**: clip + sky × (1 − a).
- **`GLState.h` saves and restores** program, textures on units 0-7, read
  framebuffer, VAO and array buffer, in InitGL and DeInitGL as well as Render.
- **Nothing in the constructors**: the log folder is made with mkdir(2) when the
  log opens. `splat()` reuses its vertex buffer, so a frame allocates ~nothing.
- **macOS make keeps one-second timestamps**: delete the `.o` files to force a
  rebuild after a quick edit; don't touch them.
- GLSL reserved words must not be identifiers; `verify.sh` greps for them.
- Randomness is PCG integer hashing on both sides, never `fract(sin(...))`.
- `boreal_core` is an OBJECT library: the registrations are file-scope
  constructors nothing references.
- Public on GitHub (stoatworks-labs/boreal), released with tags from v0.1.0, and
  listed on the website (`projects.json` slug `boreal`).
- `demo/` is the browser demo at boreal-demo.stoatworks-labs.com: the plugin's
  own ten GLSL pieces copied verbatim, plus `demo/port.js`, a JavaScript port
  of the sheet, the engine and the emission tables (node cap 1024, not 4096).
  `demo/vendor/` is the shared kit — do not edit it; it is copied in by
  `stoatworks-backend/resolume-demo/sync.sh boreal`. Deploy from the repo root
  with `cf-run npx wrangler deploy`, and verify by CONTENT: a wrong page still
  answers 200. Change a shader, the table or a preset row and copy it across;
  change Sheet/Engine/Emission/Atmosphere/Optics/Controls and change port.js.

## Arena presets
- Resolume's own preset menu has ten presets on each plugin: the seven rows of
  `source/Presets.h`, each setting Preset and writing the row's values, plus
  All-Sky, Pink Border and Real Time from `presets/arena-extra.json` (Preset
  Custom). Ledger UID BR01.
- `python3 tools/arena_presets_table.py` regenerates `presets/arena.json` from
  `source/Presets.h` plus `presets/arena-extra.json`; never edit `arena.json` by
  hand. `keep` (Seed, Detail, Audio, Audio Substorm, Audio Flux; Over adds Sky
  Mask, Mask Threshold, Illumination, Mix and Arena's Opacity) is never written.
  Substorm and Calm are buttons and aren't in any preset.
- Then `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build .`
  writes `presets/arena/**.xml`, compiled in and written on first load in Arena
  or Avenue. Commit the XML with the JSON; verify's "Arena presets" step fails if
  either is stale, and says "skipped … UNCHECKED" without the kit.
- Against a running Arena: `arena_presets.py check .` (`--port 18080` for win-lab).
  Arena reads its presets folder once, at startup.
- A shipped preset's name is permanent: dropped or renamed later, it stays on disk.

## Not done yet
- On macOS, Resolume has only checked the preset menus: in Arena 7.29 all 20
  presets are listed and recall exactly (`arena_presets.py check`), drawn as
  stills, never watched moving. On Windows, v0.1.0 met Arena 7.27.1 in the fleet
  gate on win-lab (software rendering; see the README); v0.1.1: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 20 presets exactly; the gate passed 15 checks and failed none (4 skipped).
  No OpenFX port. The browser demo is a port, driven only in desktop Chrome
  on macOS; nothing on it measures anything.
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are provisional hand copies.

## Diagnostics

`source/Diag.{h,cpp}` is a log file only, with no crash handler (this runs
inside Resolume). It records which shader failed to compile and the GL
vendor/renderer.

    ~/Library/Logs/boreal/boreal.YYYY-MM-DD.log
