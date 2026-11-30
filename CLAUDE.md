# BitBuddy: working notes for Claude

An easy, fun chiptune synth: JUCE 8 (submodule `external/JUCE`) and C++, built
with CMake as VST3, AU and a standalone app for Windows and macOS, a Projucer
app for Android, and AUv3 for iOS. Public repo, AGPL.

## Do not invent design

The owner decides what BitBuddy does, sounds like and looks like. What is
already decided is in `README.md` (Features), `docs/BEGINNERS-GUIDE.md` and
`docs/WORKFLOW-NOTES.md`. If building something means deciding behaviour,
sound, wording or layout that those do not settle, **stop and ask**
(`/design-question`). Record the answer as a dated **SETTLED** entry in
`docs/rules.md` (create it with the first one), then build. Never fill a gap
with a sensible default.

Safe without asking: build, tests, CI, tooling, refactors that do not change
what a user hears or sees.

## Build only what was asked

Ideas, including yours, go under **Possible next steps** in
`docs/WORKFLOW-NOTES.md` with what they would cost. Never build part of an
unapproved idea.

## Before you say you are done

Run what matches what you touched, and quote the result. If it failed, say so.
Keep the build at 0 warnings.

| If you touched | Run |
| --- | --- |
| anything in `src/` or `tests/` | `powershell -ExecutionPolicy Bypass -File scripts\build-and-test.ps1`: Release build, the audio tests through the real VST3 (`--test`, including the voice-clarity thresholds), the keyboard-focus test, the CPU benchmark, pluginval at strictness 10, UI snapshots. Reports land in `docs\reports\`; exit code = failed steps |
| how something looks | also look at `build\snapshots\` |
| a fix | mutation-test it: plant the bug, rebuild, see a test fail, restore with `git checkout` (a copy keeps the old timestamp and MSBuild keeps the mutant) |
| `android/`, iOS, macOS, `.github/` | CI (`build.yml`) is the only check for these; watch the run |

Not automated: taste and balance, real-DAW behaviour, MIDI-keyboard feel. Say
when a change needs the owner's ears.

## Report, then stop

Say what works now, the decisions worth surfacing, what you left out and why,
and what is next. Then let the owner steer. Commit only when asked.

## Invariants: breaking these breaks saved projects or sound silently

1. **Parameter ids and choice indexes are permanent.** DAW projects and sound
   codes store them. Add freely (`ParameterID { id, version }` in
   `src/Parameters.cpp`); never rename, reuse or reorder. Adding options to a
   choice changes its 0..1 value per option, so tests compute
   `index / (count - 1)`.
2. **State that outlives `prepareToPlay` is reset in it.** A pitch bend left
   over from one run shifted every later test by +2 semitones, twice. The
   arp and legato tests catch it.
3. **Keep your own sample rate from `prepareToPlay`.** `getSampleRate()` is 0
   when nobody called `setRateAndBufferSizeDetails`: tests and SAVE WAV.
4. **Only the piano takes keyboard focus**, set after `setLookAndFeel`, and
   auto-refocus only when our window is active and no menu is open. The user
   found this one; `--focus-test` reproduces it.
5. **Tests create processors on the heap and never touch the user's
   settings.** The processor is about 100 KB, and on the stack the tests die
   before printing anything. Settings go through `bb::useSettingsFile`.
6. **On iOS and Android, never set a window size or limits**: fit the screen.
   Desktop limits cut the keyboard off on a sideways phone.
7. **Android asks for no permissions**, and `android/Builds/` and
   `android/JuceLibraryCode/` are never committed: CI regenerates them, and
   `local.properties` holds a local SDK path.

## Releasing

Merge to `main`, wait for CI (about 25 minutes; a new push cancels the running
one), then push a `vX.Y.Z` tag, which publishes the Release page. Docs-only
commits carry `[skip ci]`, in the merge commit too. After changing the
version, delete `build/BitBuddy_artefacts/JuceLibraryCode/BitBuddy_resources.rc`
before a local build, or the Windows file version keeps the old number. Android
release signing uses the upload key from GitHub secrets; the owner creates and
types that key's password, never Claude.

## Toolchain

- Write scripts and C++ snippets with the file tool: Git Bash heredocs mangle
  backslashes. Give `git commit` messages with `-F file`: PowerShell 5.1 mangles
  quotes in native arguments.
- `scripts\install-plugin.ps1` updates both VST3 folders with one admin prompt:
  announce it, never two at once. If the owner has BitBuddy open, ask them to
  close it; never close it for them.
- More traps (JUCE 8 API moves, CI, Android, iOS): `docs/WORKFLOW-NOTES.md` §4.
