# Ukulele Progression Learning App - Implementation Plan

## Overview
A single-page HTML/JS app that displays ukulele chord charts, lyrics with chords, and helps learn chord progressions.

## Core Features

### 1. Song Display
- Load songs from a `songs.json` file
- Display song title and key at the top
- Show lyrics with chord markers above the text
- Chords positioned inline above the corresponding lyrics
- Song selector with custom autocomplete dropdown (Safari-compatible)
  - Type to search by song title or artist
  - Highlights matching text in results
  - Keyboard navigation (Arrow Up/Down, Enter, Escape)
  - Works on all browsers (replaces native datalist)
- Home page displays clickable list of all songs when no song is selected
- Clicking the header title returns to home
- Songs filtered and sorted alphabetically as you type
- Clear button (×) to reset song selection
- Browser back/forward navigation support (pushState/popstate)
- URL-based song loading with slugified titles (accents normalized)

### 2. Chord Diagram Library
- Visual chord diagrams showing:
  - 4 strings (G, C, E, A)
  - Fret positions
  - Finger numbers (1, 2, 3, 4)
  - Barre indicators
- Common ukulele chords: C, Am, F, G, G7, D, Dm, Em, A, E, etc.

### 3. Chord Reference Section (Top of Page)
- Display all chords used in the current song
- Each chord shows a mini diagram with finger positions
- Chord name displayed with scale degree below (e.g., "Am" with "i" below)
- Located prominently at the top for quick reference
- Click any chord to see enlarged popup

### 3a. Scale Reference (Collapsible)
- Collapsible section showing all 7 diatonic chords in the current key
- Displays roman numeral above each chord name
- Click any chord to see its diagram popup
- Uses native HTML `<details>`/`<summary>` for expand/collapse
- Updates when transposing to show the new key's scale
- Shows warning for uncommon keys (e.g., A#m) with suggestion to use enharmonic equivalent (e.g., Bbm)

### 3b. Progression Summary (Collapsible)
- Collapsible section showing chord progressions used in the song
- Groups progressions by song section (Verse, Chorus, etc.)
- Displays roman numerals with chord names in parentheses
- Shows repeat count (×2, ×3) when same progression appears multiple times

### 3c. Music Trivia (Collapsible)
- Collapsible section with educational information about the song's chords
- **Key Information**: Displays whether song is in major or minor key
- **Relative Key**: Shows the relative major/minor key
- **Key Confidence Analysis**: Intelligent analysis to validate/suggest the correct key:
  - 🎯 Shows opening and closing chords
  - 📊 Identifies most frequent chord
  - 🔄 Detects V→I cadences and what key they resolve to
  - 🎹 Detects ii-V-I progressions (strongest key indicator) - requires minor ii chord
  - 🎵 Tracks section openings (stronger indicator than endings for key detection)
  - 🎭 Detects "tension pattern" when sections end on different chord than they start
  - 🚫 Warns if tonic chord is missing from the song
  - ⚠️ Warns if dominant (V) chord is missing
  - 💡 Suggests alternative key when evidence points elsewhere
  - ✅ Confirms when all chords are diatonic (belong to the scale)
  - **Candidate key validation**:
    - Requires candidate key's dominant (V) chord to exist in song
    - Penalizes keys with non-diatonic chords (-3 per chord, -10 if >25% chromatic)
  - Confidence levels: strong, ambiguous, likely different, weak
  - Analysis updates when switching to relative key view
- **Famous Progressions Detection**: Identifies well-known chord patterns:
  - I-V-vi-IV "Axis of Awesome" progression
  - vi-IV-I-V "Sensitive Female" progression
  - ii-V-I Jazz turnaround
  - I-IV-V Classic rock/blues progression
  - i-VII-VI-V Andalusian cadence (flamenco)
  - V-VI Phrygian flavor (Middle Eastern/Spanish)
  - i-iv-v Minor blues
  - I-vi-IV-V "50s Doo-Wop" progression
- **Borrowed Chords**: Identifies chords outside the diatonic scale (modal interchange)
- Only shows trivia items that are relevant to the current song

### 3d. Circle of Fifths (Collapsible)
- Interactive SVG circle (480px) showing all 12 major keys arranged clockwise (C at top)
- Inner ring displays relative minor keys
- **Ukulele-friendly notation**: Uses F# instead of Gb at 6 o'clock (sharps preferred)
  - Displays "F#/Gb" and "D#m/Ebm" (stacked on two lines) to show both options
- **Larger fonts**: Major keys 22px, minor keys 16px for better readability
- Current song's key highlighted with orange/blue glow effect
- **Suggested key highlighting**: When analysis suggests a different key:
  - Current key shown with dimmed highlight
  - Suggested key shown with green highlight
  - Note at bottom: "💡 Analysis suggests: [key]"
- Click any key to open modal showing:
  - Key name and relative minor
  - All 7 diatonic chords with roman numerals
  - **Play button** under each chord to hear it
  - **Keyboard shortcuts**: Press 1-7 to play corresponding diatonic chord
  - **Enharmonic chord support**: Chords like Cb display as "Cb/B" and are playable
  - Each chord clickable to view its diagram
  - "Transpose to this key" button to quickly transpose the song
- Updates when toggling relative key view
- Useful for understanding key relationships and planning transpositions

### 3e. Songwriter's Circle (Collapsible)
- Arc-shaped "chord wheel" showing diatonic chords and their relationships
- Structure (from left to right):
  - Inner ring: Relative minors (ii, vi, iii)
  - Middle ring: Primary chords (IV, I, V/V7)
  - Outer extensions: Secondary dominants (II7, VI7, III7)
- **Current key highlighting**: The actual selected key's chord is highlighted with orange dotted border
  - For minor keys (e.g., Em), highlights the vi position (not I) since that's where the minor key sits
- **Suggested key highlighting**: When analysis suggests a different key:
  - Current key shown with dimmed dotted border
  - Suggested key shown with green dotted border and fill
  - Note at bottom: "💡 Analysis suggests: [key]"
- Click any chord to see:
  - Chord diagram (V/V7 shows both options side by side)
  - Roman numeral function
  - Explanation of harmonic role (tonic, dominant, subdominant, etc.)
- Minor keys: Shows relative major with note at bottom (e.g., "Showing relative major: G" when in Em)
- Updates when toggling relative key view
- Useful for:
  - Understanding chord relationships within a key
  - Building progressions using common patterns
  - Adding secondary dominants for jazzy color
  - Visualizing why the analysis suggests a different key

### 3f. Chord Finder (Collapsible)
- Interactive fretboard tool to identify chords by clicking on fret positions
- **Visual fretboard**: 12 frets × 4 strings displayed horizontally
  - Default view: A-E-C-G (high to low, top to bottom)
  - Flip button toggles to G-C-E-A orientation
- **Click interactions**:
  - Click any fret position to place a finger dot (click again to remove)
  - Click the open-string column, left of the nut, to toggle: open (O) ↔ muted (X)
  - All strings default to **open** (green circles)

#### Hit-target geometry (createFretboardSVG)

The open string has a **column of its own to the left of the nut**, with a gap of
dead space before fret 1. This is load-bearing rather than cosmetic. The original
layout gave the open string a 24×20 area at x 23-47 while fret 1 occupied
x 35-70, and the fret areas are appended to the SVG *after* the open ones, so in
hit-test order fret 1 sat on top and won every click in the 12px overlap. The
open marker was itself drawn at x 35 - fret 1's first pixel - so clicking the
visible centre of the "O" selected fret 1. It was reported from real use as
misclicking between open and the first frets.

The rules now, asserted in `tests/fretboard-hitboxes.test.js`:
- the open column and fret 1 **must not overlap**, and there must be a positive
  gap between them
- the open marker is drawn at the **centre of its own hit area**, so what you aim
  at is what you hit
- the open target is **as tall as a fret cell** (`stringSpacing`, not a fixed 20),
  so an open note is no harder to hit than a fretted one
- the string label stays clear of the open column

Canvas width went 480 → 500 and `leftPadding` 35 → 86 to make room; fret spacing
went 35.4 → 33.5.

**The target must also survive scaling.** The SVG is `max-width: 100%`, so on a
phone (~362px of content width) it renders at roughly 0.72. Removing the overlap
alone left the open column at 18.8 CSS px with a 2.9px gap on an iPhone —
narrower than the fingertip aiming at it, against Apple's 44px guideline — and
the first fix was correctly reported as making no practical difference. The
column is now 56 viewBox units, which is ~40px on an iPhone 14 and ~32px on an
SE. Judge these targets in CSS pixels at phone width, not in viewBox units.
- **Notes display**:
  - Shows which note is playing on each string (e.g., "G: G  C: C  E: E  A: A")
  - Muted strings show × and appear dimmed
  - Updates in real-time as you click
- **Two-tier chord matching**:
  - **From Library**: Exact matches from the CHORDS database (clickable to open modal)
  - **Computed**: Music theory analysis identifying chords by interval patterns
    - Analyzes all possible roots and matches against chord patterns
    - Supports: major, minor, 7, m7, maj7, 6, m6, dim, aug, sus2, sus4, dim7, m7b5, add9
    - Prioritizes root position chords over inversions
    - Subsumption filtering: hides simpler chords when extended version matches (e.g., shows Am7, not Am)
- **Controls**:
  - **Flip** button (purple): Toggle string order between A-E-C-G and G-C-E-A
  - **Clear** button (red): Resets to all open strings
  - **Play** button (green): Hear the current fingering
- **Visual indicators**:
  - Orange filled dots for fretted positions (shows fret number inside)
  - Green filled circles for open strings
  - Red X for muted strings
  - Fret markers at positions 3, 5, 7, 9 (single dot) and 12 (double dot)
  - Fret numbers displayed below (1, 3, 5, 7, 9, 12)
- **Initial state**: All strings open (shows Am7 in computed, C6 in library)
- Uses same audio synthesis as other chord playback features

### 3h. Chord Library (Collapsible)
- Browsable library of all available chords in the app
- Grouped by type for easy navigation:
  - Major (C, D, E, F, G, A, B)
  - Minor (Cm, Dm, Em, etc.)
  - 7th (C7, D7, G7, etc.)
  - Major 7th (Cmaj7, Dmaj7, etc.)
  - Minor 7th (Cm7, Dm7, etc.)
  - Diminished, Augmented, Suspended, Other
- Click any chord to open modal with diagram and variations
- Useful for experimenting with alternative chords while playing a song
- Only renders once (cached) since library doesn't change per song

### 3i. Harmonic Analysis (Collapsible)
- Collapsible table showing detailed harmonic analysis of each chord in the song
- **Columns**:
  - Chord: Clickable chord name (opens diagram modal)
  - Degree: Roman numeral scale degree
  - Function: Harmonic function with color coding
- **Play button**: Small play button next to each chord to hear it
- **Function types** (color coded):
  - Tonic (green): I/i - home base
  - Dominant (red): V, VII - tension/resolution
  - Subdominant (purple): II, IV - pre-dominant
  - Mediant (blue): III, VI - color/transitions
  - Borrowed (orange): Chromatic/modal interchange
- **Extended chord detection**: Shows [maj7], [m7], [dom7], [diminished], [augmented], [suspended], [added tone]
- **Special annotations**:
  - Relative Major/Minor identification
  - Dorian IV in minor keys
  - Natural vs harmonic minor dominant
  - Borrowed chord sources (Mixolydian, Parallel Minor)
- **Secondary Dominant Detection**:
  - Identifies non-diatonic major chords functioning as V/x
  - Major keys: V/ii, V/iii, V/IV, V/V, V/vi, V/vii°
  - Minor keys: V/III, V/iv, V/v, V/VI, V/VII
  - Displayed in both Harmonic Analysis table and lyrics (when "Show as Numbers" enabled)
  - Example: E major in key of C shown as "V/vi (Secondary Dominant)"

### 3k. Chord Melody Voicing Generator (voicings.js)
Engine layer only - no UI yet. Given a chord and a melody note, produces the playable
voicings in which the melody note is the **highest-sounding** note of the chord. This is the
core technique of chord-melody playing: the tune must ring on top of the harmony.

**API**: `findMelodyVoicings(chordSymbol, melodyNote, options)` → array of voicings, best first
- `chordSymbol`: `"C"`, `"Am7"`, `"Cmaj7"`, `"Eb/G"` - the same vocabulary songs already use
- `melodyNote`: `"E5"` for an exact pitch, or `"E"` to search every reachable octave
- Each result carries `name`, `frets`, `fingers` (per-string 1-4), `barre`, `baseFret` -
  the same field shape as a CHORDS entry, so it can be passed to `createChordSVG()` -
  plus `fingerCount`, `notes`, `degrees` per string, `melodyString`, `melodyNote`,
  `melodyDegree`, `melodyIsChordTone`, `bassNote`, `span`, `openStrings`, `mutedStrings`,
  `clearance`, `score`, `warnings`
- Barre basis matches `chords.js`: `fromString`/`toString` are **0-indexed array
  positions**, and a barre may span under a string fretted higher (`Bb7 [1,2,1,1]`).
  Verified against all 63 stored barre shapes - 63 exact matches, 0 disagreements.
- **Rendering caveat**: `createChordSVG()` derives its own 5-fret window from `frets` and
  ignores `baseFret`. The `maxSpan` limit keeps fretted notes inside that window, but a
  high-position voicing that also has open strings renders as "7fr" plus open markers -
  readable, but worth eyeballing when the UI is built.

**Options**: `maxFret` (12), `maxSpan` (4), `minNotes` (3, or 2 in shell mode), `maxFingers`
(4), `allowMutes` (true), `allowNonChordMelody` (true), `allowRootless` (false), `shell`
(false), `limit` (8)

**Shell voicings (`shell: true`) - the two-finger escape hatch.** 47.5% of chord+melody pairs
in the song library have no voicing playable with two fingers, which is a real problem when a
four-finger shape lands in an awkward position. Shell mode strips the chord to
`CHORD_TYPES.characteristic` - the tones that define its quality - so the **root and 5th can
be dropped**. That is normal chord-melody practice: the harmony around you supplies the root.

The rule that matters: for a triad the characteristic tone is the 3rd; for a seventh chord it
is the **guide-tone pair (3rd + 7th)**. A looser rule that kept any one characteristic tone
reached 100% coverage but produced `A7 / E5 -> [9 9 9 0]`, which contains no G at all - an A
major triad labelled A7. Requiring both costs ~10% coverage and is worth it.

Results are tagged `isShell`, `shellTier` ('solid' for 3+ notes, 'fragment' for a two-note
double stop), `noteCount` and `hasRoot`. Shell ranking prefers fuller voicings and a present
root, so a shape only degrades as far as it must.

**`findEasiestVoicing(chordSymbol, melodyNote, options)`** escalates only as far as needed and
tags the result `easyTier`:
1. `'normal'` - a full voicing already fits the finger limit (default 2)
2. `'solid'` - a shell with 3+ notes; the root may be gone but it stands on its own
3. `'fragment'` - a two-note double stop; honest, but needs the harmony around it

Measured over all 89 library chords x every reachable melody pitch (997 valid pairs):
523 `normal`, 335 `solid`, 94 `fragment`, 45 with no two-finger option at all - so **90.5% of
the hard cases get a two-finger version**, and no easy option ever loses a defining tone.
Escalating solid-before-fragment matters: it cut fragments from 162 to 94.

**Re-entrant tuning drives the design.** G4 (MIDI 67) is the second-highest string, not the
lowest, so all comparisons are on absolute pitch rather than string index. This means the
melody sometimes belongs on the G string (E5 at fret 9), muting the G string is often the
correct answer, and some melody notes are genuinely impossible as a top note.

**Ranking** (`scoreVoicing()`, lower is better): fret span, finger count (barres counted as
one), position on the neck, open strings, mute difficulty (interior C/E strings are heavily
penalized, the outer G lightly), melody clearance above the next-highest note, root or
slash-bass in the bass, chord-tone melody over passing tone.

**Tests**: `node tests/voicings.test.js` - 72 assertions covering pitch math, symbol parsing,
the melody-on-top invariant, re-entrant G behavior, passing tones, 7th chords, slash chords,
options, barre/fingering rules, the `createChordSVG()` field contract, and a
1134-combination invariant sweep.
`node tests/voicings-crosscheck.js` replays all 230 hand-authored CHORDS shapes through the
generator; it rediscovers 84.8%, and the remainder are stored shapes whose frets do not match
their names (confirmed independently by `computeChordFromFrets`) - see below.

**Known CHORDS naming mismatches** surfaced by the cross-check (unfixed, pre-existing):
`Am7b5` `[2 0 0 0]` is really Am; `Fm7b5`, `F#m7b5`/`Gbm7b5` are augmented shapes;
`Ebsus2`/`D#sus2` and `Ebsus4`/`Ebsus`/`D#sus4` are voiced in the wrong root; `Dadd9` is
plain D; `Gadd9`/`Gadd2` are G6; several `9` and all `11` entries omit the b7 or the extension.

**Next step (engine)**: a `melody` array in song JSON, so a whole line can be walked
note-by-note with a voicing per chord change (see 3l for the UI that exists today).

### 3l. Chord Melody UI (Collapsible)
Collapsible section below Chord Finder. Two steps: pick a chord chip, tap a melody note on
the fretboard, get the voicings. Renders lazily on first open, like Chord Finder.

- **Chord chips**: the chords actually used in the current song, from `getUsedChords()`, so
  they follow the current transpose. First chip auto-selected.
- **Fretboard**: reuses `createFretboardSVG()`. Only the tapped note is marked (all other
  strings passed as `null`), so the board reads as "choose a note" rather than "build a
  shape". Tapping the same spot again clears it. Flip button matches Chord Finder.
- **Result cards**: one per voicing, `createChordSVG()` with the melody note ringed in
  orange, notes listed **in pitch order** (not string order - the re-entrant G makes those
  differ), which string carries the melody, and honest cost badges: finger count, barre,
  3+ fret stretch, muted strings (interior C/E flagged as a warning), melody doubled in
  unison, and the degree when the melody is a passing tone.
- **Teaching line**: names what the melody note is doing - "E5 is the major 3rd of C", or
  "D5 is not in C - it sounds as the 9th, a passing tone".
- **Empty state**: uses `explainNoVoicings()` rather than showing "no results". Real
  examples: "C4 is too low to carry the melody: only 1 of the four strings can sound at or
  below it... C4 is the lowest pitch on a ukulele, so nothing can sit under it." / "G needs
  a B, and it cannot be played at or below A4."
- **Playback**: `playChordMelody()` in `audio.js` plucks in ascending pitch order, 20ms
  apart, melody louder (0.42 vs 0.2) with a longer tail (2.2s vs 1.4s) so the tune sings
  on top. Calls `stopAllSources()` first, like `playChord()`.

**Easy versions (2 fingers).** Two ways in, because three or four fingers in an awkward
position is the main thing that stops a shape being playable:
- **Appended card**: when nothing in the normal list is holdable with two fingers, one extra
  card is appended via `findEasiestVoicing()`. A `'solid'` tier gets a green "Easiest way to
  play it:" heading and says what it dropped ("Same chord, 2 fingers - drops the root (F),
  keeps what makes it F"). A `'fragment'` is demoted: orange "Last resort - needs the harmony
  around it:" heading, dashed border, reduced opacity, and `2 notes only` / `no root` badges.
  Nothing is appended when the normal list already has a two-finger option.
- **Easy mode toggle**: restricts the whole list to `{maxFingers: 2, shell: true}` so a full
  song can be practised in easy mode. If even a shell is impossible (the 45 pairs), it does
  **not** claim the note is unplayable - it explains and falls back to the full shapes.

Shell cards carry honest badges wherever they appear (`no root`, `2 notes only`), so an easy
version is never mistaken for a complete voicing.

**State**: `chordMelodyChord`, `chordMelodyPick` ({stringIndex, fret}), `chordMelodyFlipped`,
`chordMelodyRendered`, `chordMelodySongTitle` in `app.js`. The melody pick survives a
transpose (the pitch you tapped is still that pitch) but resets when the song changes.

**Supporting changes to `createChordSVG()`**. Checked against all 252 stored shapes (`CHORDS`
plus `CHORD_VARIATIONS`): 246 render byte-identically, and the other 6 are all
`CHORD_VARIATIONS` entries that render **better** than before - the changes fixed
pre-existing bugs rather than introducing any:
- `F (bar) [5,5,5,8]`, `F (alt) [5,5,6,5]` and `D (alt) [7,7,7,5]` were drawing dots
  *outside* the diagram (the old rule left the window at fret 1, so `F (bar)`'s 8th-fret dot
  computed to cy=204 in a 160px canvas and simply vanished). They now show a "5fr" label with
  every dot inside the canvas.
- `G (bar) [7,7,7,10]`, `Em (bar) [7,7,7,7]` and `A#m (6th) [6,6,6,6]` were already
  high-position but had their fret label clipped and colliding with the first dot; they now
  get the left padding.
- The one shape with `baseFret: 5` (`A (bar) [4,4,4,4]`) renders unchanged. Note that
  `createChordSVG()` ignores `baseFret` and derives the window from `frets`.

The changes themselves:
1. The fret window now keys off **maxFret**, not minFret - `[0,0,3,7]` has minFret 3 but
   still needs the window moved or the 7th-fret dot lands off-canvas. The diagram also grows
   its height for shapes spanning more than 5 frets, so no caller can draw outside the area.
2. Open-string markers are drawn in high position too. They were suppressed, which left a
   voicing like `[0,0,0,7]` showing a single dot and three blank strings.
3. High-position diagrams get left padding via a negative `viewBox` origin, and the "12fr"
   label is right-anchored - previously it clipped at the edge and collided with the first dot.
4. A voicing carrying `melodyString` gets that note ringed in `#f39c12`. Done as a pass over
   the finished diagram so it works whether the note is fretted, open, or inside a barre.

### 3n. High-G / Low-G Tuning Switch

A **Low-G tuning** checkbox in the Chord Melody controls (`#chord-melody-lowg`),
persisted in a cookie so it survives a reload and carries across to Practice Mode.

**What low-G is.** Standard ukulele tuning is *re-entrant*: the 4th string sounds G4,
a tone ABOVE the C and E strings, so the strings are not in ascending pitch order. A
low-G set re-strings that course an octave down to G3, making the instrument linear -
the G string becomes the lowest note, and the range widens downward by a fifth.

**Why it drives the lookup rather than just relabelling.** The voicing generator is
built entirely on absolute pitch, so dropping the G string changes which shapes exist:

| Chord / melody note | High-G | Low-G |
|---|---|---|
| C with E4 on top | impossible - only C4 sits under E4, and a chord needs 3 notes | `[0,0,0,-1]`: the open G3 finally fits underneath |
| F with C5 on top | `[5,5,5,0]`, a 5th-position barre | `[2,0,1,3]`, open position |
| C with G4 on top | `[0,0,0,-1]`, the open G string | `[12,0,0,-1]` - G4 is now the 12th fret |

**Implementation.**
- `voicings.js` owns the tuning: `TUNINGS`, `setUkuleleTuning()`, `getUkuleleTuning()`,
  `isReentrantTuning()`.
- `UKULELE_MIDI` is **mutated in place, never reassigned** - `scales.js` captures the
  array by reference at load time, so a reassignment would leave the Scales tab
  silently on high-G while the rest of the app moved. This is the one detail that
  makes the whole feature work; `tests/tuning-cookie.test.js` pins it.
- `setUkuleleTuning()` also retunes `audio.js`'s `UKULELE_TUNING` in place, so a
  voicing found for low-G is never heard through high-G frequencies. It reaches it by
  bare identifier lookup across a file boundary (`const` at a script's top level lives
  in the global lexical scope, not on `window`), guarded by `typeof`.
- `scales.js`'s `lowestMidi()` / `highestMidi()` are now **derived** from the live
  tuning. They were hardcoded `60` / `81`, which would have made every range check
  quietly wrong for a low-G player.
- Persistence is `state.js` → `applyStoredTuning()` / `setAndStoreTuning()`, a cookie
  named `ukeflow_tuning` (`path=/`, `SameSite=Lax`, one year). Reads are defensive: a
  blocked cookie jar or an unrecognised value falls back to high-G rather than
  throwing, and `setUkuleleTuning()` ignores names it does not know.
- Applied from `init()` (app.js) and `initPractice()` (practice.js), **after** every
  script has loaded - `setUkuleleTuning()` touches `audio.js`, which does not exist
  yet while `state.js` itself is being parsed.

**Consequence for the Scales tab.** "The melody box never uses the G string" is a
*high-G* fact. Measured under low-G, the box uses the G string in 86 of the same 144
root x scale-type combinations, so `melody.js` branches on `isReentrantTuning()`
rather than printing the re-entrant explanation as a fact of the instrument.

**Known scope limit.** The Scales tab has no tuning control of its own - it follows
the cookie set in Chord Melody. Its measured findings in this document and in
`CLAUDE.md` are documented for high-G.

### 3o. Low-G Slash Chord Voicings (LOW_G_CHORDS)

When the low-G tuning is active, slash chords are re-voiced so the named bass
note really is the lowest-sounding note, and the diagram is badged **Low-G**.

**Why slash chords specifically.** The point of a slash chord is which note sits
underneath, and that is exactly what low-G moves. On high-G the G string sounds
G4 - second-highest, so it can never be the bass - which is why the uke
convention is to voice the bass where reachable or fall back to the parent
triad. On low-G the G string becomes G3, the lowest note on the instrument.

**Measured across the 16 slash chords used in the library and songs:**

| | high-G | low-G |
|---|---|---|
| named bass is genuinely the lowest note | 5/16 | **15/16** |

Three examples of what changes:

| Chord | High-G | Low-G |
|---|---|---|
| `A/G#` | `[6,-1,4,0]`, 6th position | `[1,1,0,0]` - one-finger barre |
| `Am/G` | `[0,-1,5,3]` | `[0,0,0,0]` - all open strings |
| `F/A` | impossible | `[2,0,1,0]` - the ordinary F shape |

**Four chords need no entry at all.** `F/A`, `F#/A#`, `G/B` and `Am/G` are
already correct on low-G, because the ordinary F, F#, G and Am/G shapes put the
right note on the now-lowest string. `tests/lowg-slash.test.js` asserts they are
NOT in `LOW_G_CHORDS` - adding an override there would be a silent regression in
playability.

**Muting the G string is deliberate.** Entries like `B/D#` `[-1,3,2,2]` mute the
low G because an open G would sit *under* the intended bass and steal it. That
is a correctness requirement, not a comfort choice.

**Two bass notes are below the instrument.** F#3 (54) and D#3 (51) are both under
the open low G (55):
- `G/F#` gets no shape; it is listed in `LOW_G_BASS_UNREACHABLE` with a reason
  the UI can display, and the parent G is shown instead.
- `E/D#` is voiced bass-correct as `[-1,3,0,2]` but **loses its 3rd** (G# cannot
  sit above D#4 in that position). Its `note` field says so and the badge shows
  it on hover. Left as the plain `[1,3,0,2]` it would sound G#3-D#4-E4-B4, i.e.
  an E/G# - the wrong chord.

**The display layers have to agree.** `createChordDiagram()` draws
`resolveChord()`'s shape but builds its `+N` list from `getChordVariations()`,
and the modal decides between a slash chord's own variations and its parent's.
All three now follow the tuning: otherwise low-G drew `E/D#` as `[-1,3,0,2]`
while offering the stored `[1,3,0,2]` under the same name - a shape that sounds
E/G# on a low-G uke, so it was wrong rather than merely inconsistent. A low-G
override also counts as "has its own shape" in the modal, or `A/G#` (which has
no `CHORDS` entry) would list plain A's variations beside a low-G A/G# diagram.

**Implementation.** `LOW_G_CHORDS` in `chords.js`, consulted by `resolveChord()`
via `activeTuningName()`. That helper exists because `chords.js` loads BEFORE
`voicings.js` in the browser and is a separate module scope under `require()`,
so it tries the bare identifier, then `globalThis`, then a lazy require - the
failure mode is silent (the override just never fires). The badge is drawn in
`ui.js` → `createChordDiagram()` and styled by `.chord-lowg-badge`.

### 3p. Remembered Transposition (per song)

Transposing a song is remembered in `localStorage`, so reopening it, from the
dropdown or a fresh visit, comes back in the key you last played it in.

- **Per song, not global.** One key for every song would be wrong: transposing
  one song into an easier key says nothing about the next. Stored as a map
  `{ songSlug: semitones }` under `ukeflow_transpose`. Choosing *Original*
  deletes the entry rather than storing 0.
- **The URL wins.** A `?transpose=` in the URL (a shared link, or back/forward
  history) is applied as-is and is NOT saved, because it is the sender's choice,
  not this user's. Without one, the remembered value is applied and the URL is
  rewritten with `replaceState` so it matches what is on screen.
- **Every control goes through `setTranspose()`** (app.js): the dropdown, the
  "Easy key" suggestion and the key modal's "Transpose to" button. It is the
  only caller of `storeTranspose()`, so a new control that set `state.transpose`
  directly would work on screen and silently not be remembered.
- Helpers live in `state.js`: `getStoredTranspose()`, `storeTranspose()`,
  `isValidTranspose()` (-5..+6, the range of the `<select>`). Reads are defensive:
  blocked storage, unparseable JSON or an out-of-range value all read as 0.
  Guarded by `tests/transpose-storage.test.js`.

### 3q. Make it Minor (parallel minor swap)

A **Make it Minor** button in the song controls shows a major-key song in its
parallel minor: same tonic, every diatonic chord moved to the quality that
degree carries in minor. It is a chord-only transform (the melody and lyrics
are as written) and it is applied at render time, like transposition - the
song file is never changed.

- **The table.** I→i, ii→ii°, iii→III, IV→iv, **V→V**, vi→VI, vii°→VII. The
  3rd, 6th and 7th degrees drop a semitone; the others keep their root.
  Sevenths carry their degree (Fmaj7→Fm7, Am7→Abmaj7, Dm7→Dm7b5, Bm7b5→Bb7).
  `PARALLEL_MINOR_PLAN` in `chords.js` is the table; `describeParallelMinor()`
  applies it and `toParallelMinor()` is the string-only wrapper.
- **V stays major (harmonic minor), by decision.** Natural minor's v is what
  nobody plays; the leading tone is what makes the dominant pull. The result is
  flagged `kept: 'dominant'` so the UI can say so instead of looking like it
  forgot a chord.
- **Only diatonic chords move.** A chord moves when its root is on a scale
  degree AND its quality is the one that degree carries in the major key.
  Everything else (secondary dominants like E7 or D in C, borrowed Bb or Fm,
  aug) comes back unchanged with `kept: 'foreign'`: a chord the major key does
  not own has no single right minor-key counterpart, and guessing one would be
  worse than leaving it. The Music Trivia panel lists these.
- **Spelling comes from `SCALE_DEGREES_MINOR`**, not from `transposeChord()`:
  C major yields Eb/Ab/Bb rather than D#/G#/A#. A root that does not move keeps
  the author's spelling. The exception is a white key under an accidental
  (Ebm's VI is Cb, Abm's VI is Fb): no library has a "Cb" diagram and
  `respellChord()` never touches white keys, so `playableSpelling()` turns
  those into B/E. `parallelMinorKey()` folds the flat-side keys without
  a minor table onto their enharmonic (Db→C#m, Gb→F#m, Cb→Bm, Fb→Em); `Dbm`
  was added to `ENHARMONIC_EQUIVALENTS` for this.
- **Chords without a third** (sus, power chords) are diatonic in both modes, so
  they keep their suffix and only follow the root (Esus4→Ebsus4 in C).
- **Slash basses follow the same degrees** (Em/B→Eb/Bb, C/E→Cm/Eb) and are
  left alone when the chord is (G/B stays, D/F# in C stays).
- **Swap first, transpose second.** `state.js` has `baseSongKey()` /
  `baseSongChord()` (swap only) and `songKey()` / `songChord()` (swap, then
  transpose). The swap is a lookup in the song's own key, so it always has a
  table; transposition is a rigid shift, so the order does not change the
  pitches. **Every place that turns a chord from the song file into something
  on screen goes through `songChord()`** - lyrics, chord reference, progression
  summary, key analysis, easy-key scoring, Chord Melody chips. A new call site
  that used `transposeChord(c.chord, state.transpose)` directly would show the
  major chord in a page that is otherwise in minor.
- **Ignored on a song already in minor.** `isMinorModeActive()` is false for a
  minor-key song whatever the flag says, and the button is hidden there.
- **Remembered per song** under `ukeflow_minor` (`{ songSlug: true }`), with
  the same rules as transposition: `?minor=1` in the URL wins and is not saved,
  turning it off deletes the entry, every control goes through
  `setMinorMode()` in `app.js`. Guarded by `tests/parallel-minor.test.js`,
  which also asserts that all 19 major keys x 7 degrees land on the matching
  minor-key roman numeral.

### 3m. Scales & Melody Practice (scales.js, melody.js)

A tab in Practice Mode (`practice.html?mode=scales`) for learning to play melodies
in a key, so that songs written in that key come naturally. It is a drill, not a
reference chart, which is why it lives in Practice Mode rather than as a
collapsible on the song page - you practise a key on its own, not only while a
song in that key happens to be loaded.

**Not to be confused with "Scale Reference" (§3a)**, which lists the CHORDS in a
key. This feature is about individual NOTES on the fretboard.

#### The melody box

`getMelodyBox(root, type)` in `scales.js` returns ONE hand position that plays a
single ascending octave of the scale, chosen by widening the fret window until a
fingering exists with no *backward string jumps* - no point where the pitch keeps
rising but the fingering has to move back toward the G string.

Four facts about the instrument, measured by enumerating every fret 0-12 on all
four strings and locked into `tests/scales.test.js`:

1. **The melody box never uses the G string** - in all 144 combinations of 12
   roots and 12 scale types. Melody lives on C-E-A. The G string is tuned to G4,
   higher than the C and E strings, so including it is what forces a backward
   jump. This is precisely why guitar scale charts mislead on a ukulele, and the
   UI states it as a teaching point rather than hiding it.
2. **Major scales fit a 4-fret hand position; natural minor needs a 5-fret
   stretch.** That comes from the interval pattern, not from a code choice.
3. **Two octaves never fit, in any key.** The instrument spans C4 (MIDI 60, the
   open C string - NOT the open G) to A5 (MIDI 81 at fret 12), 21 semitones.
4. **Bb and B roots cannot complete even one octave**, since a tonic octave needs
   the tonic at or below A4. Those keys get a truncated 7-note run plus an
   explanation from `explainScaleRange()`, in the manner of
   `explainNoVoicings()` - a specific musical reason, printed verbatim.

#### The three drills (melody.js)

| Drill | Trains | How it works |
|-------|--------|--------------|
| Listen | The ear | Plays the box over a held tonic drone, lighting each note as it sounds |
| Ear Drill | Ear to fretboard | Sounds one degree; you tap where it is. Scored with a streak |
| Play Along | The hand | Metronome names the next note and sounds nothing; you play it |

The **tonic drone** is what makes this ear training rather than finger drilling:
against a held tonic the degrees stop being abstract pitches and start sounding
like functions - the b3 sounds minor, the 5 settles, the b7 wants to fall.

Ear-drill answers are judged on **pitch, not fret position**: on a re-entrant
instrument the same note genuinely exists in more than one place (G4 is both the
open G string and C-string fret 7), so finding it elsewhere is a right answer and
is acknowledged as such.

##### Ear drill scaffolding

The first version of this drill asked about all eight notes on a blank neck with
one hearing, which is an expert-level task and teaches nothing to a learner who
cannot place any of the notes yet. It now starts at the easy end and provides the
method rather than assuming it:

- `EAR_LEVELS` in `scales.js` with `filterPathByLevel()` restricts which degrees
  may be asked about. Selection is by **semitone above the tonic**, not by degree
  label, so one level definition covers a major scale, a natural minor, a
  pentatonic and the blues scale without a table per scale type. It falls back to
  the whole path if a level would leave fewer than two notes, since a drill with
  one possible answer is not a drill (locrian, which has no perfect 5th, is the
  case that exercises this).
  Default is **Anchors**: tonic, third, fifth.
- **Show the shape** (default on) leaves the dots up, so the question is "which
  of these" rather than "where on the neck". Blanking the neck also tests recall
  of the shape, which is a different skill from identifying the pitch.
- **Hear it again** replays the target without limit - it is not a memory test.
- **Walk up from the tonic** plays 1, 2, b3, 4, 5... to the target, naming each
  degree as it sounds. This demonstrates the technique the drill is really about:
  you do not recognise a pitch, you count steps up from a reference you can
  always hear. It names degrees but never highlights positions, so it reveals the
  answer without revealing where the answer lives. Such questions increment
  `score.assisted` and are excluded from the score, which stays a measure of
  unaided ability.

#### Audio (audio.js additions)

- `startDrone(freq)` / `stopDrone()` / `isDroneRunning()` - two oscillators
  (tonic plus its bare fifth, no third, so it does not fight a minor scale) into
  their own gain node. Held **outside** `activeSources`, because every pluck calls
  `stopAllSources()` and would otherwise cut the drone off.
- Karplus-Strong is deliberately not used for the drone: `pluckString()` renders
  a fixed-length DECAYING buffer in a synchronous per-sample loop, so it would
  both fade out and block the main thread.
- `restartDroneIfRunning()` is called from `watchAudioContextState()`. After iOS
  parks the context in `'interrupted'` (screen lock, phone call), oscillators
  started beforehand are silent though nominally running - a dead drone under a
  toggle still showing ON. Plucks recover by themselves because each makes a new
  source; a long-lived drone must be torn down and rebuilt.
- `playFretNote(string, fret)` - a single note.

#### Fretboard rendering (ui.js)

`createFretboardSVG()` gained an optional 4th argument, `markers`, drawn in
addition to `fretState`. This was necessary because `fretState` holds one value
per string and so can only describe a chord shape, whereas a scale needs several
notes on the same string at once. Markers are `pointer-events: none` so they do
not intercept taps meant for the fret underneath. The Chord Finder and Chord
Melody callers pass no markers and are unchanged.

#### Deliberately out of scope

- **Melodies from the song library.** No song file contains melody data (they hold
  chords and lyrics only), so this would mean authoring note data per song.
- **Microphone pitch detection** to check what you actually played.

### 3j. Spotify Integration
- Embedded Spotify player for songs with a `spotify` field
- Displays above "Chords Used" section when available
- Supports various Spotify URL formats (open.spotify.com, spotify: URI)
- 152px height compact player with playback controls

### 4. Interactive Chord Popups
- Click any chord in the lyrics section
- Shows a popup/modal with the chord diagram
- Displays finger positions clearly
- Easy to dismiss (click outside, X button, or Escape key)

### 4a. Chord Audio Playback
- Play button on each chord diagram to hear the chord
- Based on standard ukulele tuning (G4-C4-E4-A4), or low-G
- Visual feedback when playing (button pulses)
- **Sampled notes** (`samples/*.m4a`, ~150 KB): recordings of the owner's concert ukulele
  with Worth CM-LG fluorocarbon strings (low-G) - open G3/E4/A4, the A string at frets
  5/7/12, and a muted chuck. (A C4 was recorded too but is NOT in the bank: it was a
  harder, slower nail pluck than the rest, and every attempt to normalise it left a
  swell-and-open shape heard as a "whiplash" on a C chord next to an Em, whose clips are
  all untouched. C4 plays the clean E4 clip 4 semitones down instead - the same shift
  every other note already gets.) Each was trimmed to 3 ms before its onset, given a 2 ms fade-in
  and a 350 ms fade-out ending in the noise floor, peak-normalised to -1 dBFS and encoded
  as 96 kbps AAC (`tools/prepare-samples.js`, then `afconvert`). Why samples: the synthesis
  below was fitted to these very recordings on every measurable axis and its owner still
  heard it as synthetic. A recording of the instrument is the instrument.
  - `chooseSample()` plays the nearest clip within its `reach`, rate-shifted by the exact
    pitch ratio. Below the 12th-fret A no note is shifted more than 4 semitones; above it
    (nothing was recorded there) at most 5. The **open-A clip only plays the open A**: on
    this instrument 440 Hz sits on the body's plate resonance and the note dies three
    times faster than any other, which is right for that one note and wrong for A#, G#, B.
    A reach of exactly 4 lost A#4 and G#4 to floating point and handed A#4 to that clip -
    hence 4.5.
  - The bank is fetched at page start (`preloadUkuleleSamples()`) and decoded in an
    `OfflineAudioContext`, so the live `AudioContext` is still created only on the first
    tap and the iOS audio-session claim in `configureAudioSession()` stays lazy. A failed
    fetch (file://, a blocked request) is final and quiet: `playPluck()` keeps using the
    synthesis. Clips skip the synthetic body chain (they already contain the real body)
    and join at the compressor through `getDirectInput()`; the chuck replaces the
    synthetic one in `playChunk()`.
  - Still humanised and choked exactly like the synthesis: +-1 dB and under a cent per
    hit, re-pluck chokes the ringing string, a 150 ms fade to the requested duration.
  - **Spectral gate** (in `tools/prepare-samples.js`). Each recording has ~1 s of room
    tone before the note (-45 to -52 dBFS), and peak-normalising a quiet take lifted it by
    up to 19 dB - a "whoosh" under the decay and in the tail, stacked four times in a
    chord. The gate takes the lead-in's own power spectrum out of every frame (3x
    oversubtraction, -28 dB floor, gains smoothed over time), which leaves the note's
    harmonics within 0.2 dB and drops the room tone by 10-20 dB.
  - **Attack normalisation** (in `tools/prepare-samples.js`, baked into the clips). The
    recordings were plucked unevenly - the low G with the flesh of the thumb (11 ms to
    peak, no transient) and the E and the fretted notes with the nail (3-5 ms, a click) -
    so walking up the G string changed the pluck at fret 4 and again at fret 8, which was
    heard. Two steps, each measured against the fast clips (E4, D5, E5, A5): a gain curve
    lifts a slow rise to the reference envelope (capped at +8 dB, smoothed, and a clip
    that already rises as fast is untouched); then a clip short of energy above 3 kHz
    in its first 12 ms gets the A5 clip's own nail tick layered on, scaled to the
    reference level; a clip with too much (the C4 and the 12th-fret A, 12 dB over) has
    its first 15 ms crossfaded toward a zero-phase lowpassed copy until it measures the
    same - what a softer pluck does physically. Reported from real use as "Em sounds less
    clicky than C": Em is G3/E4/E4/D5, C brings in the C4 clip. Lessons: the tick must
    be isolated with a steep highpass (4 poles; 2 leaked the source note's 2nd harmonic
    into every clip it touched) and scaled by its energy as seen *through* that highpass
    (or it lands 5 dB short); and "too much nail" cannot be fixed by subtracting the
    content above 3 kHz - a one-way 4-pole filter is 180 degrees out at its corner, so
    the subtraction added energy there, and the nail's brightness also lives in the
    2-3 kHz harmonics it excites. And the envelope the gain curve is built on must be
    measured over ONE PERIOD of the clip's pitch: a fixed 1 ms window rode the waveform
    of a 262 Hz note and turned the gain into a 3-7-8-7-4 dB wobble, amplitude modulation
    stamped onto the attack, reported as a "whiplash" on the C chord. Every clip now
    measures within 2 dB of the reference, and the fast clips are not touched at all.
  - **Not panned.** The strings were briefly spread G-left to A-right, a habit from piano
    and guitar sample libraries. A ukulele's strings are stacked top to bottom a couple of
    centimetres apart - a point source from anywhere - and the spread put every melody
    note on the A string off to the right. Reported from real use; keep it mono.
- **Synthesis fallback** (extended Karplus-Strong) - plays until the clips have decoded, and
  wherever they cannot load. Fitted to the same recordings:
- **Sound design of the fallback** (extended Karplus-Strong, Jaffe & Smith style;
  `pluckString()` renders, `playPluck()` plays). **Fitted to the recordings** (open G/C/E/A, the
  A string at frets 5/7/12, a strummed chord, a muted "chuck", and a knock on the body),
  by measuring the same things on the recording and on the model and adjusting until they
  agreed: harmonic levels over time, spectral centroid, non-harmonic share of the attack,
  RMS decay at 0.25/0.5/1/2 s, and attack pitch. Measured facts are pinned by
  `tests/pluck-synthesis.test.js`:
  - **Fractional delay line**, as a first-order allpass. The original rounded the line to
    whole samples, so every note up the neck was sharp - A5 at fret 12 by 4 cents, C6 at
    A-string fret 15 by 6. A linear interpolator fixed the pitch but had its own
    high-frequency loss (another 14 dB/s off an A5's fundamental); the allpass has none.
    Pitch is within a cent everywhere, at 44.1 and 48 kHz.
  - **Pluck-shaped excitation**: a rectangular pulse whose width is the pluck position.
    The recordings notch the 3rd harmonic 10-40 dB below the 2nd on every string, which is
    a pluck at a THIRD of the string (0.33 for a fingerpick, 0.36 for a strum). Plus
    comb-filtered noise for finger texture, rolled off with two poles at **3.5x the
    pitch** - the open strings are 25-30 dB down by 2-3 kHz and their 4th harmonic and up
    are weak from the first milliseconds, while a 12th-fret note keeps more top - and a
    14 ms lowpassed finger thump outside the loop. The first version of the excitation was
    mostly a sine (2nd harmonic 35 dB down: an organ); the second was far brighter and
    noisier than the instrument and was heard as a twang.
  - **Per-pitch loop filter.** The one-zero loss grows with frequency squared, so a fixed
    S=0.5 gave 1 dB/s of extra loss on a G3's 3rd harmonic and 80 dB/s on an A5's - high
    notes turned into sine waves within 100 ms. S is now solved per pitch for ~18 dB/s of
    extra loss on the 3rd harmonic, which is what the recordings show across the neck.
  - **Two string planes** detuned by a fixed 0.12 Hz (an 8 s beat at any pitch), the second
    decaying 2.2x slower at 35% of the mix. This is the recordings' two-stage decay: ~13 dB
    in the first second, ~8 in the next. A ratio detune (0.05%) gave A5 a 2.3 s beat with a
    6 dB dip mid-note; 2 cents gave a wobble.
  - **Decay as a T60 in seconds per pitch** (`decayTimeFor()`: ~5.2 s at G3, 4.5 at C4, 2.7
    at A5), with the loop filter's loss on the fundamental divided out. The first guess
    (2.8 s at C4) was half the real value. Not modelled on purpose: the recorded open A
    decays 3x faster than every other note because 440 Hz sits on the body's plate
    resonance (a "wolf"); that is a quirk of one instrument, not the sound of a ukulele.
  - **No attack bend.** Real nylon does bend sharp when struck (+10 to +30 cents in the
    first 20 ms on the recordings), but a 10-cent version was heard as a twang, and even
    1.7 cents interacted with the allpass at some delay lengths. The pitch is nailed down
    from the first millisecond; the test reads `bendDepth` and the plane detune from the
    source to keep it that way.
  - **A shared body** (`getBodyChain()`) fitted to the knock recording and to the
    harmonic balance of the notes: a low shelf (-10 dB below 400 Hz - the box radiates
    poorly under its air resonance, which is why the 2nd harmonic of G, C and E is as loud
    as the fundamental), a +5 dB bump at the 460 Hz plate modes (why the open A keeps its
    fundamental 12 dB over its 2nd harmonic), a +6 dB presence lift at 1.3 kHz, a high
    shelf, then a synthetic 120 ms stereo impulse response built from the measured modes
    (223, 252, 410, 457, 486, 670, 1250, 1380 Hz with their measured ring times) through a
    `ConvolverNode` at 30% wet, then a soft compressor so stacked strings cannot clip. Note
    that `normalize = true` scales the IR to -58 dB RMS, so the convolver is a subtle
    "air" rather than the resonances themselves - those are the biquads. Mode phases are
    deterministic: random phases carved a measured 11 dB notch where a mode cancelled the
    dry path. The drone bypasses the chain on purpose - it is not a string.
  - **Playback realism**: every hit gets +-1 dB and under a cent of hand wobble and a
    strum gets +-4 ms of sweep jitter;
    upstrokes are a little lighter. **Re-plucking a string chokes the one already
    ringing** (6 ms fade) instead of stacking a second copy; `stopAllSources()` fades the
    same way, so a chunk no longer clicks. Single notes for the ear drill are unhumanised
    so they land exactly in tune.
  - Buffers are peak-normalised and cached by (pitch, duration, pluck position), so a
    strum pattern that hits the same chord eight times renders it once (~2 ms a render).

- **iOS / Safari audio lifecycle** (`ensureAudioReady()` in audio.js):
  - Safari parks an `AudioContext` in a WebKit-only **`'interrupted'`** state when the screen
    locks, a call arrives, the tab is backgrounded, or another app takes the audio session.
    It is *not* `'suspended'`. The original check handled only `'suspended'`, so after any of
    those the context stayed dead and every later tap was silent until the page was reloaded
    — the "sometimes nothing plays on my iPhone" symptom.
  - `RESUMABLE_AUDIO_STATES = ['suspended', 'interrupted']` now covers both.
  - `ctx.resume()` can hang forever instead of rejecting when a gesture is not accepted, which
    left the caller awaiting and playing nothing. It is raced against
    `AUDIO_RESUME_TIMEOUT_MS` (1s) and warns to the console rather than failing silently.
  - A `visibilitychange` listener retries the resume on return to the page. This is
    best-effort — iOS often refuses a resume outside a user gesture, so the load-bearing path
    is `ensureAudioReady()` retrying on the next tap.
  - **Ringer switch** (`configureAudioSession()`): on iOS the hardware silent switch mutes
    Web Audio (HTML `<audio>` is exempt), so the app was mute for anyone with their phone on
    silent, with no visible cause — the actual cause of the reported "sounds don't play".
    Safari 16.4+ lets a page opt out by setting `navigator.audioSession.type = 'playback'`,
    which we do. Safari-only, `try`/`catch`-guarded, a no-op elsewhere.
    - **Accepted trade-off:** `'playback'` is an *exclusive* type that per spec "will pause
      other playback audio on the device" — possibly the Spotify embed each song carries.
      Behaving like an instrument app (always audible) was chosen over play-along mixing.
      `'ambient'` mixes but is still muted by the switch, so it is not an alternative.
    - It is claimed lazily, at context creation, so a visitor who only plays the Spotify
      embed and never taps a chord never has the session taken from them.
  - Verified by logic tests in `tests/audio-context.test.js` (stubbed contexts in each state).
    A real WebKit `'interrupted'` state cannot be reproduced headlessly — it needs a device.

- **Play Style Selector** with grouped options:

  **Strums** (D=down, U=up, x=muted chunk):
  - Down Strums (D D D D) - simple down strums
  - Island Strum (D D U U D U) - classic Hawaiian feel
  - Basic (D U D U) - alternating pattern
  - Rock (D D U D) - driving rhythm
  - Calypso (D U U D U) - Caribbean feel
  - Chunk/Muted (D x U x) - percussive with muted hits
    - Soft, subtle palm-mute sound
    - Mutes currently ringing strings (realistic palm behavior)
    - Gentle body thump and woody resonance
  - Reggae Chunk (x U x U) - off-beat with chunks
  - Ska Upstroke (x U x U) - ska style
  - Funky Chunk (D x D U x U) - syncopated funk
  - Bossa Nova (D x D U D x) - Brazilian feel
  - Shuffle (D x D x) - swing feel with chunks
  - Latin Fire (D D x U x U D x) - energetic Latin
  - Flamenco (D x x U D U x D) - passionate style
  - Waltz (D D D) - 3/4 time
  - Reggae Skank (x U x U) - off-beat style
  - Merengue (D U x U) - fast Dominican 2/4 feel
  - Salsa (D x U D x U x D) - montuno-style with clave feel

  **Arpeggios** (fingerpicking patterns):
  - Down Roll - G→C→E→A (default)
  - Up Roll - A→E→C→G
  - Pinch & Roll - bass+treble pinch then roll
  - Travis Pick - alternating bass fingerpicking
  - Fingerpick (p-i-m-i) - thumb, index, middle, index
  - Fingerpick (p-i-m-a) - thumb, index, middle, ring
  - Campanella - bell-like cascading pattern
  - Classical - p-i-m-a-m-i pattern
  - Waltz Arpeggio - bass then chord (3/4 feel)
  - Folk Pattern - alternating bass with melody
  - Tremolo - rapid repeated high string
  - Cascade - flowing waterfall pattern
  - Spanish Roll - rasgueado-inspired
  - Jazz Comp - jazz comping style
  - Island Roll - Hawaiian style
  - Good Riddance - classic fingerpicking (G-E-C-A-C-E-C-A)

- **Tempo Selector** (80-160 BPM):
  - Controls timing for both strums and arpeggios
  - Strums use beat-based timing for authentic rhythm feel
  - Arpeggios scale proportionally (120 BPM = base speed)
  - Default: 120 BPM

- **Pattern Display**:
  - Shows visual representation of selected pattern
  - Strums: ↓ ↑ ✕ arrows (down, up, muted)
  - Arpeggios: G → C → E → A string sequence

### 4b. Alternative Chord Voicings
- Chords with multiple voicings show a "+N" indicator badge
- Click chord to open modal showing all available voicings side-by-side
- Default voicing highlighted with green border
- Each voicing has its own play button
- High position chords (fret > 5) show fret number indicator (e.g., "6fr")
- Voicings include descriptions (e.g., "Barre chord shape", "Higher position")
- Currently supported: C, Am, F, G, D, A, E, Em, Dm, Bm, A#m, F#, G#, C7, G7

### 5. Progression Toggle
- Button to switch between:
  - **Chord Names**: C, Am, F, G
  - **Scale Degrees**: I, vi, IV, V (major keys) or i, ii°, III, iv, v, VI, VII (minor keys)
- Based on the song's key
- Supports both major and minor keys with appropriate roman numeral notation
- Minor keys include borrowed chords: major IV (from Dorian) and major V (from harmonic minor)

### 6. Transpose Feature
- Dropdown to transpose song up or down by semitones (-5 to +6)
- Updates key display, chord reference, and all chords in lyrics
- Resets to original when switching songs

### 6a. Relative Key Toggle
- Button (↔) next to key display to switch between original key and relative major/minor
- Example: C major ↔ Am (relative minor), or Em ↔ G (relative major)
- Updates all harmonic analysis (roman numerals, functions) without changing chord names
- Useful for songs that could be analyzed in either key
- Visual indicator when viewing relative key
- Resets when switching songs

### 6b. Accidental Notation Toggle (Flats ↔ Sharps)
- Button in the song controls that respells chord names between flats and sharps
  (`Db` ↔ `C#`, `Bbm` ↔ `A#m`). Label names the action, so it reads "Use Sharps (♯)"
  while flats are showing.
- Applies to the song view: lyric chord markers, chord reference diagrams, scale
  reference, progression summary, key display, easy-key suggestion, chord modal title.
- **Purely cosmetic.** `respellChord()` (chords.js) is applied at the DOM boundary only,
  via `displayChordName()` (state.js). The respelled name is never fed back into
  `CHORDS[]`, `resolveChord()`, `getScaleDegree()`, `getChordVariations()` or analysis.js
  — those match chord names as exact strings, so a leaked respelling silently turns a
  scale degree into `?`. Chord markers keep the original name in `data-chord`, which is
  what clicks and voicing lookups use.
- **Only black keys are respelled.** `B`↔`Cb` and `E`↔`Fb` are deliberately excluded:
  they change the name's length, and `renderLyrics()` builds the chord row as a
  character-positioned string, so a length change would shift every chord after it.
- Each song opens in the notation it was authored in — `detectAccidentalStyle()` counts
  the accidentals actually used (key + all chords) rather than trusting the key, since a
  natural key like C fills up with sharps once transposed. Ties fall back to `sharp`,
  matching `transposeChord()`'s default.
- **Deliberately not covered:** the Circle of Fifths and Songwriter's Circle (their
  sharp/flat sides are conventional, and `D#m`/`Ebm` is already dual-labelled), the Chord
  Library browser and Chord Finder chips (they enumerate actual `CHORDS` keys, and both
  spellings exist as separate entries — respelling would show visible duplicates).
- The toggle changes only what is displayed, so scale degrees read the same in both
  notations. (Degrees used to break in four keys regardless of the toggle — see
  "Chord Spelling and Scale Degrees" below, now fixed.)

### 6c. Touch: hover styles are gated
On touch devices `:hover` **sticks** to the last-tapped element until you tap somewhere else.
Three rules painted exactly the same as a persistent state class, so a control that had just
been switched OFF kept looking ON — the state was correct, the pixels lied:

| selector | `:hover` | state class |
|---|---|---|
| `.toggle-btn` | `background:#3498db; color:#fff` | `.active` — identical |
| `.tap-to-play-btn` | `background:#2ecc71; color:#fff` | `.active` — identical |
| `.song-dropdown li` | `background:#3d4a5f` | `.highlighted` — identical |

Each `:hover` rule is now wrapped in `@media (hover: hover)`, so it only applies to pointers
that can actually hover. The state classes are deliberately left ungated — they must always
apply. The `.song-dropdown` rule had to be split out of a comma group it shared with
`.highlighted`.

Only these three collided; the other ~47 `:hover` rules paint differently from any state
class, so a stuck hover on them is merely a transient highlight, not a false state.

`tests/hover-styles.test.js` re-derives the collision set from `styles.css` and fails if a new
one appears (verified to fail when a gate is removed).

**Debugging note:** `getComputedStyle()` under headless Chrome's `--virtual-time-budget`
returns *pre-transition* values, because CSS transitions do not tick on the virtual clock.
Anything with `transition: all 0.2s` reads as its starting value and looks broken. Disable
transitions (`* { transition: none !important }`) or verify from a screenshot instead.

### 7. URL Bookmarking
- URL updates when selecting a song (e.g., `?song=somewhere-over-the-rainbow`)
- Transpose value included in URL when not 0 (e.g., `?song=riptide&transpose=2`)
- `minor=1` included when "Make it Minor" is on (see 3q)
- Opening a bookmarked URL loads the song and transpose automatically
- Song titles converted to URL-friendly slugs

## File Structure

```
ukeflow/
├── index.html      # Main HTML structure
├── styles.css      # Styling for chord diagrams, layout
├── chords.js       # Chord definitions, music theory data (scales, transposition)
├── state.js        # Application state management
├── patterns.js     # Play styles (strums, arpeggios) and tempo settings
├── audio.js        # Sampled notes (samples/) with Karplus-Strong fallback, playback
├── samples/        # Recorded ukulele clips: g3 e4 a4 d5 e5 a5 chuck (.m4a)
├── tools/          # prepare-samples.js: trim/fade/normalise recordings into clips
├── scales.js       # Scale definitions and the single-position "melody box" finder
├── analysis.js     # Music theory analysis (progressions, harmonic functions)
├── ui.js           # UI utilities, DOM elements, chord diagram rendering
├── app.js          # Main application logic, event handlers, rendering
├── songs.json      # Index file pointing to individual song files
└── songs/          # Individual song JSON files
    ├── somewhere-over-the-rainbow.json
    ├── riptide.json
    ├── im-yours.json
    ├── stand-by-me.json
    ├── house-of-the-rising-sun.json  # Minor key (Am)
    ├── mad-world.json                 # Minor key (Fm)
    ├── la-bamba.json                  # Latin American (C)
    ├── guantanamera.json              # Latin American (C)
    ├── cielito-lindo.json             # Latin American (C)
    ├── besame-mucho.json              # Latin American, Minor key (Fm)
    ├── waka-waka.json                 # Shakira (G)
    ├── hips-dont-lie.json             # Shakira, Minor key (A#m)
    ├── whenever-wherever.json         # Shakira, Minor key (G#m)
    ├── la-tortura.json                # Shakira, Minor key (Am)
    ├── ojos-asi.json                  # Shakira 90s, Minor key (F#m)
    ├── bamboleo.json                  # Gipsy Kings, Flamenco (Em)
    ├── estoy-aqui.json                # Shakira 90s (D)
    ├── ciega-sordomuda.json           # Shakira 90s, Minor key (Am)
    ├── antologia.json                 # Shakira 90s (C)
    ├── andar-conmigo.json             # Julieta Venegas (C)
    ├── i-really-want-to-stay-at-your-house.json  # Cyberpunk 2077 (B)
    ├── a-la-nanita-nana.json          # Traditional Spanish lullaby (A)
    ├── good-riddance.json             # Green Day (G)
    ├── en-el-muelle-de-san-blas.json  # Maná (D)
    ├── cant-help-falling-in-love.json # Elvis Presley (D)
    ├── whats-up.json                  # 4 Non Blondes (A)
    ├── ill-be-there-for-you.json      # The Rembrandts (C)
    ├── salvame.json                   # RBD
    ├── vuelve.json                    # Latin Dreams (B)
    ├── happy-birthday.json            # Traditional (F)
    ├── despacito.json                 # Luis Fonsi ft. Daddy Yankee (Bm)
    ├── titanium.json                  # David Guetta ft. Sia (Eb)
    ├── wonderwall.json                # Oasis (Em)
    ├── stan.json                      # Eminem ft. Dido (Am)
    ├── vivir-lo-nuestro.json          # La India & Marc Anthony (Am)
    ├── youseebiggirl.json             # Hiroyuki Sawano - Attack on Titan (Em)
    ├── stairway-to-heaven.json        # Led Zeppelin (Am)
    ├── basket-case.json               # Green Day (Eb)
    ├── sweet-child-o-mine.json        # Guns N' Roses (C#)
    ├── la-bilirrubina.json            # Juan Luis Guerra (C#)
    ├── el-niagara-en-bicicleta.json   # Juan Luis Guerra (A#)
    ├── dia-de-enero.json              # Shakira (A#)
    ├── mi-corazon-encantado.json      # Ricardo Silva - Dragon Ball GT (C)
    ├── limon-y-sal.json               # Julieta Venegas (B)
    ├── chala-head-chala.json          # Ricardo Silva - Dragon Ball Z (E)
    ├── chala-head-chala-jp.json       # Hironobu Kageyama - Dragon Ball Z (G#)
    ├── chala-head-chala-en.json       # Dragon Ball Z English version (E)
    ├── whistle.json                   # Flo Rida (Am)
    ├── la-flaca.json                  # Jarabe de Palo (Am)
    ├── sola-nunca-estaras.json        # Ricardo Silva - Dragon Ball GT (Am)
    ├── we-gotta-power.json            # Hironobu Kageyama - Dragon Ball Z (Em)
    ├── vivir-sin-aire.json            # Maná (G)
    ├── the-sound-of-silence.json      # Simon & Garfunkel (D#m)
    ├── piel-canela.json               # Bobby Capó (Ab)
    ├── te-quiero-tanto.json           # Onda Vaselina (Ab)
    ├── bajo-del-mar.json              # La Sirenita - Disney (C)
    ├── tu-cumpleanos.json             # Diomedes Díaz (G)
    ├── me-dedique-a-perderte.json     # Alejandro Fernández (Ab)
    ├── estoy-enamorado.json           # Thalía & Pedro Capó (D)
    ├── te-amo.json                    # Franco de Vita (C)
    ├── sin-miedo-a-nada.json          # Alex Ubago feat. Amaia Montero (Bm)
    ├── mientes-tan-bien.json          # Sin Bandera (G)
    ├── donde-estan-los-ladrones.json  # Shakira 90s (A)
    ├── libre-soy.json                 # Carmen Sarahí - Frozen (Ab)
    ├── tan-natural.json               # Felipe Peláez (E)
    ├── tan-natural-v2.json            # Felipe Peláez - versión con tríadas (E)
    ├── dos-oruguitas.json             # Sebastián Yatra - Encanto (C)
    ├── cuan-lejos-voy.json            # Sara Paula Gómez Arias - Moana (E, key change to F)
    ├── lo-mejor-para-los-dos.json     # Kaleth Morales (C)
    ├── eres-mi-religion.json          # Maná (E)
    ├── mucho-mas-alla.json            # Carmen Sarahí & AURORA - Frozen 2 (D#m, modulates)
    ├── y-si-hacemos-un-muneco.json    # Romina Marroquín Payró - Frozen (D#)
    ├── un-mundo-ideal.json            # Analy & Demián Bichir - Aladdin (D, modulates to F and F#)
    ├── just-the-two-of-us.json        # Grover Washington Jr. feat. Bill Withers (C)
    ├── colgando-en-tus-manos.json     # Carlos Baute ft. Marta Sánchez (F)
    ├── fabula-ancestral.json          # Rocío Banquells y Manuel Mijares - La bella y la bestia, versión fácil (D)
    ├── fabula-ancestral-norma-herrera.json # Norma Herrera - La bella y la bestia, film version (F, modulates to D, G and E)
    ├── obsesion.json                  # Peter Manjarrés (D#, transposed up from D)
    ├── feliz-navidad.json             # José Feliciano (D)
    ├── burrito-sabanero.json          # Villancicos Populares (G)
    ├── noche-de-paz.json              # Villancicos Populares - versión difícil, jazz reharmonisation (A, modulates to Bb)
    ├── campanas-sobre-campanas.json   # Villancicos Populares (E)
    ├── el-tamborilero.json            # Villancicos Populares (G)
    ├── los-peces-en-el-rio.json       # Villancicos Populares (Gm)
    ├── arre-borriquito.json           # Villancicos Populares (C; verses in G, final choruses modulate to D)
    ├── hoy-es-navidad.json            # Villancicos Populares (D)
    └── all-i-want-for-christmas-is-you.json # Mariah Carey (G)
```

### JavaScript Module Organization

The application JavaScript is split into modules for maintainability:

| Module | Purpose |
|--------|---------|
| `chords.js` | Chord definitions (CHORDS), scale degrees, transposition functions, chord variations |
| `voicings.js` | Chord-melody voicing generator: findMelodyVoicings, parseChordSymbol, note/MIDI helpers |
| `scales.js` | Scale definitions (SCALE_TYPES), melody box finder: getMelodyBox, getScalePositions, explainScaleRange |
| `state.js` | Application state object, slugify utility, getDisplayKey |
| `patterns.js` | PLAY_STYLES (strums/arpeggios), tempo (currentBPM), getPlayStyle |
| `audio.js` | AudioContext, sample bank + Karplus-Strong fallback, playChord, playStrum, playChunk |
| `analysis.js` | getRelativeKey, detectFamousProgressions, getHarmonicFunction, detectSecondaryDominant, getUsedChords, analyzeKeyConfidence |
| `ui.js` | DOM elements, createChordDiagram, createChordSVG, populatePlayStyleSelector, updatePatternDisplay |
| `app.js` | Main app: init, event handlers, rendering functions (displaySong, renderLyrics, etc.) |

Scripts are loaded in dependency order in `index.html`:
1. `chords.js` - Core data
2. `voicings.js` - Chord-melody voicing generator (self-contained, no dependencies)
3. `state.js` - App state (depends on nothing)
4. `patterns.js` - Play patterns (depends on nothing)
5. `audio.js` - Audio (depends on patterns.js globals)
6. `analysis.js` - Analysis (depends on state.js, chords.js)
7. `ui.js` - UI (depends on state.js, patterns.js, chords.js)
8. `app.js` - Main app (depends on all above)

## Data Structures

### songs.json (Index File with Metadata)
```json
{
  "songs": [
    { "path": "songs/somewhere-over-the-rainbow.json", "title": "Somewhere Over the Rainbow", "artist": "Israel Kamakawiwo'ole" },
    { "path": "songs/riptide.json", "title": "Riptide", "artist": "Vance Joy" }
  ]
}
```
- Title and artist in index enables lazy loading (songs fetched only when selected)
- Song data cached after first load to avoid re-fetching

### Individual Song File Format
```json
{
  "title": "Song Name",
  "artist": "Artist Name",
  "key": "C",
  "spotify": "https://open.spotify.com/track/TRACK_ID",
  "lines": [
    { "section": "Verse 1" },
    {
      "lyrics": "Somewhere over the rainbow",
      "chords": [
        { "chord": "C", "position": 0 },
        { "chord": "Em", "position": 15 }
      ]
    }
  ]
}
```
- `spotify`: Optional Spotify track URL for embedded player

### Chord Definition Format
```javascript
{
  "C": {
    "name": "C",
    "frets": [0, 0, 0, 3],  // G, C, E, A strings
    "fingers": [0, 0, 0, 3], // 0 = open, 1-4 = finger number
    "barre": null
  },
  "Bm": {
    "name": "Bm",
    "frets": [2, 2, 2, 2],
    "fingers": [1, 1, 1, 1],
    "barre": { "fret": 2, "strings": [0, 1, 2, 3] }
  }
}
```

### Chord Variations Format
```javascript
const CHORD_VARIATIONS = {
  "C": [
    {
      "name": "C (high)",
      "description": "Higher position",
      "frets": [5, 4, 3, 3],
      "fingers": [4, 3, 1, 1],
      "barre": { "fret": 3, "fromString": 2, "toString": 3 }
    }
  ]
}
```

## Implementation Steps

### Step 1: Create HTML Structure
- Header with song selector and key display
- Chord reference section
- Lyrics container with chord overlay
- Progression toggle button
- Modal for chord popups

### Step 2: Build CSS Styling
- Chord diagram grid (4 strings × 5 frets)
- Finger position indicators (circles with numbers)
- Barre chord visualization
- Popup/modal styling
- Responsive layout

### Step 3: Implement Chord Definitions (chords.js)
- Define all common ukulele chords
- Include finger positions
- Include barre chord information

### Step 4: Build Core App Logic (app.js)
- Load songs from JSON
- Render chord diagrams (SVG-based)
- Position chords above lyrics
- Handle chord click events
- Implement progression toggle (chord ↔ numbers)

### Step 5: Create Sample Songs (songs.json)
- Include 2-3 sample songs with different keys
- Common progressions (I-V-vi-IV, etc.)

## Progression Number Mapping

For converting chords to scale degrees based on key:

### Major Keys
| Key | I | ii | iii | IV | V | vi | vii° |
|-----|---|-----|-----|----|----|-----|------|
| C   | C | Dm  | Em  | F  | G  | Am  | Bdim |
| G   | G | Am  | Bm  | C  | D  | Em  | F#dim|
| D   | D | Em  | F#m | G  | A  | Bm  | C#dim|
| A   | A | Bm  | C#m | D  | E  | F#m | G#dim|
| E   | E | F#m | G#m | A  | B  | C#m | D#dim|
| F   | F | Gm  | Am  | Bb | C  | Dm  | Edim |

### Minor Keys (Natural Minor + Borrowed Chords)
| Key | i | ii° | III | iv | v | VI | VII | IV | V |
|-----|---|-----|-----|----|----|-----|-----|----|----|
| Am  | Am | Bdim | C  | Dm | Em | F   | G   | D  | E  |
| Em  | Em | F#dim| G  | Am | Bm | C   | D   | A  | B  |
| Dm  | Dm | Edim | F  | Gm | Am | Bb  | C   | G  | A  |
| Bm  | Bm | C#dim| D  | Em | F#m| G   | A   | E  | F# |

*IV and V are borrowed chords commonly used in minor keys*

### Enharmonic Keys
Uncommon keys are supported but display a notice suggesting the common equivalent:
- A# → Bb, D# → Eb, G# → Ab
- A#m → Bbm, D#m → Ebm, G#m → Abm
- Cb → B, Fb → E

### Chord Spelling and Scale Degrees
Two spelling vocabularies meet inside `getScaleDegree()`:

- `transposeChord()` emits **sharps**, unless the source chord happened to contain a
  flat. Transposing anything out of C gives `A#`, `D#`, `G#`.
- `SCALE_DEGREES_MAJOR`/`MINOR` spell each key the **musically correct** way: `Bb` is the
  IV of F, `E#m` is the vi of G#, `Fxdim` (F double sharp) is its vii°. Those tables are
  right — G# major really does have eight sharps — but nothing else in the app speaks
  that vocabulary.

Comparing the two as raw strings made perfectly diatonic chords look foreign, so
`getScaleDegree()` returned `?`. It broke **four keys**, and not only exotic ones:

| key | I–vi–IV–V after transposing | was |
|-----|-----------------------------|-----|
| D#  | `D# Cm G# A#`               | `I ? IV V` |
| F   | `F Dm A# C`                 | `I vi ? V` |
| G#  | `G# Fm C# D#`               | `I ? IV V` |
| A#  | `A# Gm D# F`                | `I ? IV V` |

`F` is the giveaway that this was never about theoretical keys — the table says `Bb`,
transposition produces `A#`.

**Fix:** `canonicalRoot()` in chords.js rewrites a chord's root to one spelling
(sharps) while leaving the suffix alone — `Fxm`→`Gm`, `Bb`→`A#`, `B#dim`→`Cdim`. It
handles double accidentals (`x`, `##`, `bb`) and wraps at `B#`/`Cb`. `getScaleDegree()`
canonicalises both the chord and each scale entry before its existing string comparison,
so all the 7th/dim suffix handling is untouched.

`analyzeKeyConfidence()` in analysis.js canonicalises `uniqueChords` at construction for
the same reason — it was emitting spurious "missing dominant" warnings when a song
spelled the V as `Gb` and the key expected `F#`. **Its stated-key skip must be compared
canonically too** (`candidateCanonical === canonicalRoot(keyRoot)`): without that, a song
in `Ab` gets offered `G#` as an "alternative key", which is the same key respelled.
Measured over 768 song/transpose states, 760 are unchanged and the 8 that differ are all
improvements — 7 false "missing dominant" warnings removed, plus Mad World at +2
(`Gm C F Bb`) now correctly reads as **ii–V–I–IV in F** rather than a strong `Gm`.

Notes for anyone touching this:
- `suffix` must keep being derived from the **un-canonicalised** `baseChord`, or 7th
  detection breaks.
- `canonicalRoot()` handles the root only. `D/F#` comes back unchanged, because the bass
  note lands in the suffix — slash chords still report `?`.
- Verified in `tests/degrees.test.js`: all 12 keys resolve I–vi–IV–V, every table entry
  resolves to its own numeral under both spellings, and no diatonic chord reports `?` in
  any key across the song library at all 12 transpositions. A before/after differential
  over the library's 1219 chord/key pairs showed 84 improved and **0 regressed**.

Still `?` by design, and correctly so: borrowed chords and secondary dominants (the major
tables hold only the 7 diatonic chords; those are picked up downstream by
`detectBorrowedChords()` / `detectSecondaryDominant()`), and slash chords.

#### Chord quality and the 7th suffix
A second bug lived in the same comparison. The suffix regex `/7|maj7|m7|dim7|aug/`
stripped `m7` **whole**, so `Am7` reduced to `A` — losing the chord's minor quality. Two
consequences:

- In a major key it matched no scale entry at all: `Am7` in C reported `?` even though
  `Am` is `vi`. 60 of 72 minor-7th chord/key cells in the library were affected.
- In a **minor** key it was worse than unknown — it silently matched the wrong chord.
  `SCALE_DEGREES_MINOR['Em']` holds both `Am` (index 3, the minor `iv`) and `A`
  (index 7, the borrowed major `IV`). Stripped to `A`, an `Am7` matched the *borrowed
  major* and was reported as `IV7` instead of `iv7`.

`chordBaseName()` in chords.js now strips extensions while keeping quality — `Am7`→`Am`,
`Cmaj7`→`C`, `G7`→`G`, `Bdim7`→`Bdim`, `Caug`→`C`. `maj7` is matched before the bare `7`
so `Cmaj7` loses the whole suffix rather than just its digit. Both `getScaleDegree()` and
`detectBorrowedChords()` call it; keeping the regex in one place is the point, since
having it in two files is how the two copies drifted.

`detectBorrowedChords()` also needed `canonicalRoot()` — it was flagging diatonic chords
as borrowed for the same spelling reason as everything above.

Measured: `getScaleDegree` over the library's 1219 chord/key pairs — 55 `?` resolved, 12
corrected from `IV7` to `iv7`, 0 regressed. `detectBorrowedChords` over 768
song/transpose states — **523 false "borrowed chord" reports removed, 0 newly flagged**.

Still pinned in `tests/degrees.test.js` and deliberately not changed: `maj7` reports as a
plain `7` (`Cmaj7` → `I7`).

## UI Mockup

```
┌─────────────────────────────────────────────────┐
│  🎸 UkeFlow         [Song Selector ▼]           │
│                                                 │
│  Key: C           [Show as Numbers] [Toggle]    │
│                                                 │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐               │
│  │  C  │ │ Am  │ │  F  │ │  G  │  ← Used chords│
│  │ ○○○ │ │ ○○○ │ │ ○●○ │ │ ○●● │               │
│  │ ○○○ │ │ ○○○ │ │ ●○○ │ │ ○●○ │               │
│  │ ○○○ │ │ ●○○ │ │ ○○○ │ │ ○○○ │               │
│  │ ○○○③│ │ ○○○ │ │ ○○○ │ │ ○○○ │               │
│  └─────┘ └─────┘ └─────┘ └─────┘               │
│                                                 │
│  ─────────────────────────────────────────────  │
│                                                 │
│       C              Em                         │
│  Somewhere over the rainbow                     │
│                                                 │
│       C        G          Am        F           │
│  Way up high, there's a land that I             │
│                                                 │
└─────────────────────────────────────────────────┘
```

## Technical Notes

- Use SVG for chord diagrams (scalable, crisp)
- No external dependencies (vanilla JS)
- Mobile-friendly design
- Local file loading (fetch API for JSON)
