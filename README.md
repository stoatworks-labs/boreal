# boreal

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. As of v0.1.1 both plugins have had
> their **preset menus checked in Arena 7.29 on macOS**, which sets values and reads them back
> rather than looking at the sky; nothing else has been watched there. On Windows v0.1.0 loads
> and renders in Resolume Arena on software rendering; v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 20 presets exactly; the gate passed 15 checks and failed none (4 skipped).
> Everything else is measured by an offline harness that drives the
> plugin's own classes in a headless GL context, and it checks the physics rather than
> screenshots: a wave on the vortex sheet grows at the derived rate to **10⁻⁹**, the
> ionisation peaks sit within **1.5 km** of Fang et al.'s published figure, and the rays meet
> the magnetic zenith within **0.3 px**. The full rundown, and what I haven't checked, is
> under [Status](#status).

The aurora borealis and australis for Resolume Arena and Avenue, worked out from
the physics up, as two FFGL plugins: **SW Boreal**, a source that's the whole night
sky, and **SW Boreal Over**, an effect that adds the aurora to your clip as light.
Unlike the real thing, it turns up when you ask it to.

The [project page](https://stoatworks-labs.com/software/boreal/) has the downloads, the [user guide](https://stoatworks-labs.com/software/boreal/guide/) and the video.

![A corona overhead: green curtains with red tops converging on the magnetic zenith, stars behind](docs/hero.png)

<sub>A corona, a few minutes after a substorm: four arcs overhead at
moderate solar activity, looking up the field line. Every ray points at the
magnetic zenith because each ray is a field line, seen in perspective. Rendered
by the plugin's offline harness (`brtest`) rather than captured from Resolume.</sub>

**[Try it in your browser](https://boreal-demo.stoatworks-labs.com).** It runs
both plugins' six GLSL passes, copied across unedited, in WebGL2, on top of a
JavaScript port of the vortex sheet and the emission tables, with every control
and every preset. It's a port, so it isn't quite the plugin: the sheet stops at
1024 nodes rather than 4096, and there's no audio. The page has
[its own list of what it doesn't reproduce](https://boreal-demo.stoatworks-labs.com).

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/boreal/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`boreal-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/boreal/releases/download/v0.1.0/boreal-0.1.0-macos-universal.dmg) | 706 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`boreal-macos-universal.zip`](https://github.com/stoatworks-labs/boreal/releases/latest/download/boreal-macos-universal.zip) | 637 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`boreal-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/boreal/releases/download/v0.1.0/boreal-0.1.0-windows-x86_64-setup.exe) | 282 KB |
| x64 · .zip archive | [`boreal-windows-x86_64.zip`](https://github.com/stoatworks-labs/boreal/releases/latest/download/boreal-windows-x86_64.zip) | 342 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/boreal/releases](https://github.com/stoatworks-labs/boreal/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

**An auroral arc is a sheet of electric charge drifting in crossed electric
and magnetic fields, and a charge sheet drifting at E×B is a vortex sheet.**
The drift velocity is ẑ×∇φ/B, so the electric potential is a stream function
and the space charge is its vorticity. That means a thin arc obeys the same
equations as a thin sheet of spinning fluid, and it's unstable in the same
way: it rolls itself up (Hallinan & Davis 1970).

So none of it is drawn with a noise function. The **curls**, the **folds** and the
westward-rolling **surge** of a substorm are all one instability at different
scales, and **Curl Size** is a physical length: the smoothing length of the
sheet, which sets the wavelength that grows fastest. Four more models follow on
from that, with every constant out in the open:

- **Precipitation.** Where the sheet is wound up tight, the current along the
  field is high, and by the Knight relation so is the electrons' energy. The
  brightest curls are the hardest.
- **The atmosphere.** The electrons' energy goes into the atmosphere as
  NRLMSIS models it, at the heights Fang et al.'s parameterisation gives, and
  excites each spectral line by its own chemistry.
- **Lifetime.** The green line's atoms live 0.7 s before they glow and the red
  line's live for minutes, and at low altitude the red ones get knocked out of
  it by collisions first. So **the red lives above 200 km, lags behind a moving
  curl and lingers** after it, and nobody had to put it there.
- **A camera on the ground** looks up through all of it, on a curved Earth,
  with the air in between dimming and reddening whatever's low.

What falls out of the physics without anyone arranging it:

- the **pink/violet lower border** of a hard display (the green needs oxygen,
  which thins below 100 km, and nitrogen doesn't);
- the **corona** overhead, rays converging on the magnetic zenith, and arcs on
  the horizon shrinking to bands;
- **red tops** that rise with solar activity;
- the faint **airglow** band low in every long exposure (the brightening toward
  the horizon is just geometry);
- **snow that goes green** under a strong display (the Over effect's
  Illumination, and the source's ground).

![An all-sky view: arcs across the northern half of a fisheye circle, curls brightest, red above](docs/allsky.png)

<sub>The same sky as a research all-sky camera records it: equidistant
fisheye, north up, east on the left. Rendered by `brtest`.</sub>

[![Boreal — the aurora from the physics up, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=nxjoAHW9NI4)

*[Watch it](https://www.youtube.com/watch?v=nxjoAHW9NI4) (91 seconds): a
straight arc rolling itself up into curls, a substorm surging west, the corona
overhead, a red storm, the pink lower border of a hard display, the all-sky
fisheye, the southern lights, the dark-adapted eye, and the Over effect putting
the sky behind and over two of Resolume's demo clips. It's all the plugins' own
output. An FFGL plugin doesn't have a window to film, so the footage comes from
this repo's offline harness (`brtest --film` and `--pipe`, driven by a cue
sheet) rather than a recording of a screen.*

## Controls

- **Sky:** Hemisphere (*Borealis*/*Australis*: the oval moves to the other
  side of the sky and the curls turn the other way), Oval Distance (km poleward
  of you; negative puts it overhead or behind), Dip, Declination, Speed (sky
  time: 0 freezes, 1× is real time, up to 64×), Seed.
- **Arcs:** Arcs (1–5), Arc Spacing, Sheet Strength (the shear, km/s), Curl
  Size, Disturbance, Drift, **Substorm** (the sheet jumps, the poleward arc
  brightens and surges west) and **Calm** (straight arcs again).
- **Precipitation:** Energy (keV), Flux (erg cm⁻² s⁻¹), Knight (0 = every
  curl at the base energy, 1 = the Knight relation), Thickness, Rays.
- **Atmosphere:** Activity (solar minimum to maximum), Neutral Wind (drifts
  the red haze), Airglow, Extinction.
- **Camera:** Camera (*Rectilinear*/*Fisheye*), Look Azimuth, Look
  Elevation, Field of View, Roll, Exposure, Observer (*Camera* keeps the
  sensor's colour; *Eye* is the dark-adapted eye, CIE 191 mesopic: faint aurora
  goes grey-green and the red nearly vanishes), Stars, Star Motion, Horizon
  (*None*, which is transparent below the horizon, *Flat* or *Hills*), Detail
  (the ray march's resolution).
- **Audio:** Audio (Resolume's FFT buffer), Audio Substorm (each onset is a
  substorm), Audio Flux (the level brightens the display).
- **Preset:** *Boreal* (the defaults), *Quiet Arc*, *Corona*, *Red Storm*,
  *Rayed Band*, *Australis*, *Eye*.
- **Over only:** Sky Mask (*Everything*, *Alpha*, where the clip's transparent
  sky becomes the night sky, or *Dark Areas*), Mask Threshold, Illumination,
  Mix.

## Presets in Resolume's preset menu

**Resolume's own preset menu** (the dropdown at the top of the source's or the effect's panel)
has ten from v0.1.1, in both SW Boreal and SW Boreal Over. Seven are the Preset control's,
*Boreal*, *Quiet Arc*, *Corona*, *Red Storm*, *Rayed Band*, *Australis* and *Eye*: each sets
the Preset control to the same row and writes the row's values onto the sliders too, so the
sliders show the sky you're looking at and switching Preset to Custom keeps it. Three the
control doesn't have set the sliders with Preset on Custom. **All-Sky** is the Fisheye camera
with three arcs and the oval about 60 km poleward, so nearly overhead; **Pink Border**
is one hard, bright arc of fast electrons (about 12.6 keV), deep enough that its lower edge
goes pink; **Real Time** is the defaults at Speed 1×, the sky moving as fast as the real one.

There's nothing to install: the first time Arena or Avenue loads each plugin, it writes its own
into `Documents/Resolume Arena/Presets/Sources/SW Boreal/` or
`Documents/Resolume Arena/Presets/Video Effects/SW Boreal Over/` (Avenue's own folder in
Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing.
Like the Preset control, they leave Seed, Detail and the three audio controls alone, and on
SW Boreal Over Sky Mask, Mask Threshold, Illumination, Mix and Arena's Opacity too. Substorm and
Calm are buttons, so no preset presses them. Boreal only replaces a preset it wrote and you
haven't changed: edit one and yours stays, delete one and it stays gone. Delete a plugin's
folder to get all of its back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing
anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 2026-09-24. v0.1.1 adds the
[preset menu](#presets-in-resolumes-preset-menu) and fixes what a host showed:

- **The same sky in every view.** Resolume draws each instant more than once (the output, the
  preview, the thumbnails). The sheet runs one job behind, so in v0.1.0 a second draw of the
  same instant showed the next sheet, and the preview and the output were a frame apart; the
  audio analyser and the clock's unit vote also stepped once per draw. Now a draw at the same
  host time, to within half a millisecond, re-runs only the ray march and the composite, which
  is also about 5.7 ms cheaper per instant drawn three times at 720p and 1080p. More than eight
  in a row is taken as a stopped clock, and then every draw steps again.
- **Audio Flux follows the music.** The level follower moved on a draw that took no time, so
  in Resolume it sat near full for any sound. Now no time means no change, and Audio Flux
  follows the level against its recent peak, as it was meant to.
- **The sky keeps moving on a slow machine.** A step of more than a quarter of a second in the
  host's clock was taken as a jump: no sky time passed and the audio analyser started over.
  Below four frames a second every frame is such a step, so on software rendering the sky could
  stand still, Speed, Sheet Strength, Curl Size, Disturbance and Drift looked dead, and Audio
  Substorm never fired. Now any step up to 4 s is a frame: it moves the sky by up to a second
  (times Speed), and the analyser keeps its history. A step backwards, or of more than 4 s (a
  clip trigger or a scrub), is still a jump. At normal frame rates nothing changes, bit for bit.
- **Keyed edges stay bright** on SW Boreal Over with Sky Mask on *Alpha*: the sky now goes in
  behind the clip's own premultiplied colour (clip + sky × (1 − alpha)), so soft edges no longer
  go dark. Opaque pixels are bit-exact as before.
- **Resolume's drawing state is handed back**, including in InitGL and DeInitGL, and the log
  folder is made without a shell, so a home folder with an apostrophe in it no longer stops it.
  Drawing a frame also stopped allocating about a megabyte on the heap.

On macOS, **Resolume has only checked the preset menus**. In Arena 7.29 every one of the 20
presets (10 per plugin) is listed, and adding each plugin with each preset gives exactly the
values `presets/arena.json` asks for (`arena_presets.py check`, through Arena's REST API). That
check sets values and reads them back; the presets were drawn there as stills, not watched
moving. The fixes above are checked in the harness, not in Resolume. `oxbow probe` reads the
bundles as a host does (`SW Boreal` / `BR01` / source, `SW Boreal Over` /
`BR02` / effect) and `oxbow selftest` renders 120 frames through each.

**v0.1.1 on Windows:** Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 20 presets exactly; the gate passed 15 checks and failed none (4 skipped).

**v0.1.0 on Windows, in Resolume Arena 7.27.1** (win-lab, Mesa llvmpipe, no GPU,
2026-09-24): a CI build of this source loads from Extra Effects, both plugins
register with the right id and type, all 43 (source) and 48 (effect) host
controls match what the plugin declares, both render, and Arena's log stays
clean: 15 of 15 of the fleet gate's checks, with the audio controls skipped
(win-lab has no sound device). 33 of the source's and 38 of the effect's
controls measurably moved the picture; Substorm and Calm are buttons the gate
doesn't press. Software rendering says nothing about a GPU or about speed.

There's a [user guide](docs/USER-GUIDE.md) and a
[browser demo](https://boreal-demo.stoatworks-labs.com) (a port, not the
plugin), and no OpenFX port. I built and measured it on macOS (Apple Silicon,
M4 Max); the Windows build is MSVC's, from CI.

What's measured, on this Mac:

| | |
| --- | --- |
| KH growth | a single mode on the plugin's sheet grows at the derived σ(k, δ) to **2.6×10⁻¹⁰–8.7×10⁻¹⁰ /s** at λ = 512, 256, 128 km; as δ → 0, σ/(γk/2) rises 0.488 → 0.695 → 0.833 → 0.912 toward 1 |
| invariants, 10 min | circulation to **8×10⁻¹⁵** relative; impulse to rounding between insertions; the Hamiltonian's integrator drift **5×10⁻¹⁴** (16× smaller at half the step, as RK4 must be), **3.3×10⁻⁶** through 4756 insertions, shrinking 3.2× when the spacing halves |
| Knight | E₀ ∝ local sheet strength to **1.6×10⁻⁷** on a sheet wound up 0.05–3× |
| deposition | peaks at **118.7 km** (1 keV) and **96.7 km** (10 keV); Fang 2008 Fig. 3a reads 120 and 97.5; Fang 2010 integrated agrees to 0.5 km; the table conserves energy exactly |
| quenching | red/green against the formula at all 721 heights to **1.6×10⁻⁷**; at 5 keV 630.0 nm peaks at **221 km**, 557.7 nm at **104 km** |
| lifetime | with the flux off, 557.7 (τ 0.705 s) and 630.0 (τ 40.9 s) decay as e^{−t/τ} to **8×10⁻⁶** and **5×10⁻⁵** over 3 s and 20 s; 427.8 and 1P are exactly zero the next frame |
| colour | each line alone at its CIE 1931 chromaticity to the fifth decimal (557.7 nm at 0.3569, 0.6401 — outside sRGB, gamut-mapped at constant luminance) |
| corona | rays meet the magnetic zenith to **0.07–0.32 px**, 320×180, 640×360 and 1280×720, both hemispheres |
| airglow | brightens as van Rhijn's function to **8×10⁻⁷ kR** per kR, to 80° zenith, 257² and 513² fisheye (V(80°) = 4.12 against sec 80° = 5.76) |
| extinction | the shipped shader's airmass against Kasten & Young to **9×10⁻⁷**, transmission to **1.2×10⁻⁵**, 8 wavelengths × 91 angles |
| Over | Mix 0, and no light, return the clip **bit-exact**; the Alpha mask keeps every opaque pixel exact, and from v0.1.1 a keyed edge is clip + sky × (1 − alpha) to 1.5×10⁻⁸ (v0.1.0 was 7.5×10⁻² off) |
| determinism | the same seed gives bit-identical frames through a substorm with the worker thread; a different seed does not |
| audio | the first hit after a clip trigger fires a substorm (the primed analyser) |
| GL state | viewport, vertex array, array buffer, program, unit, draw and read framebuffers, pixel store, blend, scissor, clear colour, ten texture units, both plugins; from v0.1.1 InitGL and DeInitGL too |
| repeats | each instant drawn three times, as Resolume does, through 150 frames at 16× with beats into the audio controls and a Substorm: **0 of 8,640,000** floats differ from one draw, both plugins (run against v0.1.0's code, a shorter comparison had 197,434 and 214,022 of 288,000 differ); verify also films 90 frames both ways and compares the bytes |
| follower | a draw that takes no time moves no envelope; 10 s of beats with every frame drawn twice gives the same 19 onsets and **0 of 600** levels differ (v0.1.0: 561 of 600) |
| clock | Resolume-like draws, repeats late in the frame included, decide the unit by instant 4 and the switch from the wall clock takes no step |
| slow | Resolume's millisecond clock at 300 ms, 600 ms and about 1 s a frame, three draws an instant (and twelve), both plugins: the sky runs at **96–100%** of Speed × real time with no frame standing still (the old quarter-second rule: **0%**, 35 of 35 frames still); a hit on a slow frame fires a substorm; a 30 s scrub and a 60 s clip trigger pass no sky time and start the analyser over |
| diag | the first constructors take 88 µs and 8 µs and touch no disk; a log folder with a quote and a `$` in its path is made and written |
| heap | a frame allocates **1.8 KB** on the render thread, the driver's own included (v0.1.0: about 1 MB) |
| presets | `tools/arena_presets_table.py --check` holds `presets/arena.json` to `source/Presets.h`, and the preset kit's `build . --check` holds the compiled-in XML to `presets/arena.json` |
| negative controls | **17** deliberately wrong models, **all 17** detected, a missing repeat guard and the old quarter-second jump among them |
| mutants | **3** one-character changes (two GLSL, one engine), **all 3** caught |
| dead controls | **39** parameters over both plugins, all live |
| browser demo | its ten shader pieces, the NRLMSIS table and the seven preset rows are byte-identical to the plugin's (`demo/tools/check_shaders.py`); its JavaScript port of the CPU half is checked by nobody but a reader |

Render cost (`brtest --bench`, the defaults, Detail Half, the median frame):
**4.4–9 ms at 720p, 6–12 ms at 1080p, 15–32 ms at 4K**. The spread is
between runs, on a machine shared with other builds. Use Detail Quarter at 4K.
The vortex sheet costs **0.4 ms** per RK4 step at 512 nodes, **3.8–4.1 ms** at 2048
and **13–15 ms** at the 4096-node cap (four threads); a step is 0.8 s of sky time
at the defaults, so at 4× one frame in twelve waits for it.

What **isn't** verified, and where this release stops:

- **Some yields are assumptions.** The green line's is calibrated to the
  textbook ~1 kR per erg; the red and the N₂ first positive are assumed (see
  AGENTS.md). The heights and the lifetimes are physics; the brightness of red
  and pink against green is partly a choice.
- **One lifetime and one vertical shape per line.** Exact in steady state; a
  real column decays height by height.
- **The O(¹D) Einstein A is NIST's current 7.5×10⁻³ s⁻¹** (τ 134 s), not the
  older 0.0091 the spec quotes.
- **The red haze's transport** (wind and diffusion) isn't checked, and the
  resampling adds a bit of diffusion of its own near the horizon.
- **Curtains thinner than the footprint map's texel** (0.6 km overhead, ~8 km
  at 1000 km) are widened to it, at constant integrated brightness.
- **At the node cap** (4096) the curls stop being refined; the defaults reach
  it after about a minute of sky time.
- **Eye** adapts per pixel, which CIE 191 doesn't.
- "Curtain Thickness" is **Thickness**: FFGL names stop at 16 characters.
- Rays are the one stochastic texture, a seeded spectrum standing in for the
  field-aligned filamentation the model doesn't resolve.

No OpenFX port yet. The browser demo is a port, so don't treat it as a
measurement: WebGL2 gives you GLSL ES 3.00 rather than desktop GL 4.1 core, and
nothing on the page checks anything.

## Build

C++17 + GLSL 4.10, CMake, FFGL 2.1 (SDK vendored as a submodule). macOS builds
are universal (arm64 + x86_64); Windows needs GLEW via vcpkg.

    git clone --recursive https://github.com/stoatworks-labs/boreal
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build
    cmake --install build          # both bundles into Resolume's Extra Effects

## Building and testing

The offline harness renders the plugin's own classes, headless:

    ./build/brtest --out /tmp/sky.png --frames 600 --substorm 300   the source
    ./build/brtest --over --out /tmp/over.png                       the effect, on a night scene
    ./build/brtest --kh               the growth rate of the sheet against sigma(k, delta)
    ./build/brtest --invariants       circulation, impulse, Hamiltonian over 10 min
    ./build/brtest --knight           E0 follows the sheet strength
    ./build/brtest --deposition       Fang 2008 against Fang 2010 and the paper's figure
    ./build/brtest --quench           red/green by the quenching formula, and where each peaks
    ./build/brtest --lifetime         the populations decay as the table says
    ./build/brtest --colour           each line at its CIE chromaticity
    ./build/brtest --corona           rays converge on the magnetic zenith, three rasters
    ./build/brtest --vanrhijn         the airglow's brightening, two rasters
    ./build/brtest --extinction       the shipped shader's Kasten & Young
    ./build/brtest --over-check       the clip untouched where it must be
    ./build/brtest --determinism      same seed, same frames
    ./build/brtest --onset            the first hit after a trigger counts
    ./build/brtest --defaults --names --state
    ./build/brtest --repeats          three draws an instant give one draw's frames
    ./build/brtest --follower         no time passed, no envelope moved
    ./build/brtest --slow             a frame or two a second still moves the sky; a jump still doesn't
    ./build/brtest --clock --diag --heap
    ./build/brtest --repeat 3 ...     any render or film with every instant drawn 3 times
    ./build/brtest --negative         every check above, against a wrong model
    ./build/brtest --offline          the no-GL subset and its negative controls (what CI runs)
    tools/mutate.sh                   one character changed, a check must fail
    python3 tools/sweep.py            no control is silently dead
    ./build/brtest --bench            720p through 4K
    ./build/brtest --engine           the sheet's CPU cost
    tools/verify.sh                   all of it, in about three minutes

Filming uses the fleet's frame format and cue sheets:

    ./build/brtest --film 1800 --size 1280x720 --script docs/demo.cues \
      | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - demo.mp4

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT.

The physics comes from the papers: Hallinan & Davis and Hallinan on arcs as vortex
sheets, Krasny on the regularised sheet, Knight's current–voltage relation,
Fang et al.'s ionisation parameterisations, NRLMSIS, the NIST atomic data, the
rate coefficients as GLOW uses them, the CIE colour-matching functions, Hansen
& Travis, Kasten & Young, van Rhijn and CIE 191. Nothing is copied from
anyone's source.
