<div align="center">

# Tilt Your Mix, Shape Your Sound — Video Tool

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://sopianfajar.github.io/goodhertz-tiltshift/)

[![pwsh](https://img.shields.io/badge/PWSH-SCRIPT-f97316?style=social&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-PRODUCTION-2ea44f?style=social&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/RUNS--ON-WINDOWS_11-fb923c?style=social&labelColor=0d1117)]()

</div>

---

Goodhertz Tiltshift treats tone balance like a camera move: one pivot, one rotation, and the whole spectral picture shifts around it. You sweep the tilt control and lows lean one way while highs lean the other, with sag, stereo link, and mix dials ready to refine the gesture into something musical. Built for Windows and hosts, it slots into a session as a VST3 or AAX plug-in that works equally well on a single track, a bus, or the full mix. The workflow is deliberately visual and direct, so a balance decision feels like a quick lean of the wrist rather than a stack of separate filters. All the reference material you need, from engine modes to shortcuts to configuration paths, lives in the sections below.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Pivot Tilt Curve** — rotate low and high energy around a single movable pivot, then ride one linked gain control to lean a track bright, dark, or anywhere between.

**Sag Shaping** — bends the tilt asymmetrically for harmonic weight and bite, giving tracks attitude without stacking a second EQ stage.

**Stereo Link Modes** — choose Linked, Independent, or Mid/Side behavior to tilt the whole image, split channels apart, or move only the sides.

**Oversampling Engine Modes** — Zero-Latency, Standard (2x), High (4x), and Linear Phase options let you trade CPU and latency for a cleaner top end at print time.

**Mix and Output Trim** — blend the tilted signal against dry and compensate level in one gesture, so a bold tilt move stays seated in the mix.

**Preset Banks** — factory and user presets live in the host browser and the built-in panel, ready to recall a signature tilt in a click.

**Offline Activation** — license the plug-in on isolated studio machines with no outbound network access, keeping the workflow uninterrupted.

## How It Works

Tiltshift works by rotating tone around a single shared pivot, so every move you make sweeps the whole spectrum instead of stacking separate shelves. You set the pivot frequency, then drag one linked tilt control; as the curve leans toward the highs, the lows lean the other way by the same musical amount. Strength, sag, and stereo link sit on top of that core rotation, letting you dial in warmth, bite, or width without adding another EQ stage to the chain.

The visual workspace mirrors that motion directly: the curve arcs around the pivot marker as you drag, and the Sag control bends the arc asymmetrically so one side of the spectrum gains weight while the other relaxes. Mix and Output Trim sit side by side, so you can blend the tilted signal against dry and level-match the result in a single pass rather than chasing gain after the fact.

In a session, the natural loop is fast and repeatable: open Tiltshift on a track, sweep the tilt until the part sits where you want it in the arrangement, then A/B against bypass to confirm the move is doing the work. From there, cycle oversampling for tracking versus print, switch stereo link depending on whether you want the tilt locked across both channels or steered independently, and save the result as a preset for the next session.

## Workflow

Start by placing a single instance on the source that needs rebalancing, whether that is a drum bus, a vocal chain, or the master output. Set the pivot frequency first, since every later move rotates around that point. Sweep the pivot until the tonal center of the material feels anchored, then pull the tilt control in either direction to brighten or darken the whole signal in one gesture rather than stacking separate shelves.

Treat the sag control as a second pass. Add a small amount to give the tilt some harmonic weight and character, backing off if the material starts to sound colored rather than shaped. Reach for the stereo link modes when the source is wide: Linked keeps both channels moving together, Independent lets each side tilt on its own, and Mid/Side lets you rotate the center and the edges in opposite directions for a more dimensional result.

Blend with the mix control to keep the dry signal in the picture, especially on buses where a full tilt is too much. Let auto-gain handle level compensation so you can compare against bypass without reaching for the fader. When several tracks need the same balance move, dial in one instance, then copy and paste the settings into the others and adjust pivots per track to fit each voice.

For printing and final trims, switch the engine into the higher oversampling mode and re-check the tilt amount, since aggressive curves expose aliasing at lower rates. A/B against bypass often, and keep an eye on the stereo link mode when a session moves between tracking and mixing, as a mode set early can quietly reshape the whole mix later.

## FAQ

### Where should Tiltshift sit in my signal chain?

Think of it as a tone-shaping lens rather than a corrective tool, so placement depends on intent. On individual tracks, drop it early to set the character before compression and saturation react to the new balance. On buses and the master, place it late so the tilt reflects the summed mix rather than pre-processing a single source. A common visual workflow is to park one instance on the master for broad strokes and a second on a problem track for finer local shaping.

### How do I keep the tilt move musical instead of lopsided?

Start with the pivot frequency, not the amount. Sweep the pivot until the rotation point lands where the mix feels centered, then nudge tilt strength in small gestures while watching the output trim. The sag control is the seasoning: a touch adds harmonic weight, too much tips the curve into a caricature. A/B against bypass often reveals that a smaller tilt with a well-chosen pivot reads more clearly than a dramatic one.

### What is the fastest way to audition presets across a session?

The preset browser supports host-side browsing and the built-in panel, so you can audition factory banks on one track and copy settings to another instance with a single shortcut. For a quick visual pass, load a preset, then drag the tilt slider to taste — the curve display updates live so you can see the rotation before you commit. Import a folder of your own presets to keep a signature starting point within reach.

### Can I use Tiltshift on a machine with no network connection?

Yes. The build includes an offline activation path and a license manager component, so isolated studio machines can be licensed without outbound access. Verify the activation state locally, keep the token in the expected license directory, and confirm the system clock is accurate before checking. The helper binary can also confirm activation state and re-import presets from a backup folder.

### Which engine mode should I reach for first?

For tracking and live monitoring, the Zero-Latency mode keeps the feel immediate. For general mixing, Standard at 2x balances CPU headroom against aliasing. Reach for High 4x or Linear Phase only when printing stems or working on the master, and re-check delay compensation after any mid-session switch since reported latency changes with the mode.

### How do I move a session between machines without losing my setup?

Presets travel as portable files in the user preset directory, and the helper binary can export and import a folder in one gesture. Settings such as oversampling default, stereo link mode, and GUI scaling live in the per-user settings file, so copy that alongside your preset folder to preserve the workflow feel. If an older build renamed a control, import the preset and confirm the mapping before a session.

### Does the tilt behave differently on stereo sources?

The stereo link modes decide that: Linked applies one identical tilt to both channels, Independent lets each side rotate separately, and Mid/Side applies the tilt to the center and sides with different weighting. For a wide pad, Independent can open the image; for a coherent master move, Linked keeps the balance intact. Cycle the mode with the shortcut and listen for the image shifting as well as the tone.

## License

Tiltshift's license is the quiet backstage pass of the whole project: it doesn't touch the tilt curve, the pivot, or the sag control, but it sets the terms under which those moves travel from this build to your session. Think of it as the color grade applied to the finished frame — the shape of everything you can legally do with the tool once it's in your hands.

For personal, non-commercial studio work, the license plays the role of an unrestricted tilt sweep: load it on your own machines, print as many stems as you like, and let the pivot land wherever the mix asks. Commercial sessions sit under the same roof, provided each working seat holds its own activation — one license per operator, the way one tilt control belongs to one channel strip.

Redistribution is where the curve flattens. You may share the unmodified installer bundle with a collaborator exactly as delivered, but the binaries themselves stay put: no repackaging, no rebranding, no folding Tiltshift into another product's installer and calling it a new shade of tone. Reverse work on the engine — decompiling, patching, or otherwise bending the machine underneath the GUI — falls outside the grant, as does removing license or attribution markers from the build.

The project ships "as is," which here means the tilt may swing far and the sag may bite, but the authors carry no liability for what your monitors, your masters, or your CPU decide to do with the result. Warranty and fitness claims are off the table; the only promise is the one embedded in the curve itself, and that promise is musical, not legal.

Attribution travels lightly: if you showcase a session, a preset pack, or a tutorial built around the tool, a nod to Tiltshift keeps the reciprocal tone honest. Offline activations, presets you author, and audio you render remain entirely yours — the license covers the software's shape, never the sound that leaves it. When in doubt, treat the terms the way you'd treat a well-placed pivot: nudge, don't break, and let the balance stay intact.