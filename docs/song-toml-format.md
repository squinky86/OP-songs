# OpenPsalm Song TOML Format

This document describes the `.toml` file format used to define songs in OpenPsalm. Every song lives in a directory named for its integer ID, holding a `song.toml` — `{N}/song.toml` in the [OP-songs](https://github.com/squinky86/OP-songs) repo, which OpenPsalm mounts as a submodule at `songs/`, so the same file is `songs/{N}/song.toml` from inside OpenPsalm.

This is the *syntax* reference. For *which* construct to use when (melismas, beaming, slur vs. tie, phrase-break placement, …), follow the [Song Style Guide](song-style-guide.md).

---

## Canonical File Organization

Use this order when authoring songs. OpenPsalmEditor applies it with
**Source ▸ Standardize TOML**; ordinary saves preserve existing authored order.
This is a source-formatting convention, not a change to lyric inheritance or
playback order. All top-level keys must precede the first table header, or TOML
will assign them to that table instead of the song.

1. **Top-level fields**, omitting optional fields that are not needed:
   `title`, `subtitle`, `headnote`, `language`, `active`, `copyrights`, `key_signature`,
   `time_sig_numerator`, `time_sig_denominator`, `tempo_bpm`, `verse_count`,
   `default_verses`, `phrase_breaks`, `optional_phrase_breaks`,
   `non_breaking_phrase_breaks`, `non_breaking_format_resets`, `optional_break_threshold_ticks`, `commentary`,
   `converge_verses`, `interleave_verse_lyrics`. Keep the three phrase-break fields adjacent. Omit
   `subtitle` when it is empty; standardization removes an empty string while
   keeping its comments.
2. **Time-signature changes** (`[[time_sig_changes]]`), if any. Within each
   entry, write `measure`, `numerator`, `denominator`, `duration`. Entries retain
   their authored array order.
3. **All part definitions** (`[parts.Name]`) in role order: `soprano`, `tenor1`,
   `alto`, `tenor2`, `tenor`, `baritone`, `bass`, then unrecognized or omitted
   roles. This gives Soprano–Alto–Tenor–Bass for SATB and
   Tenor1–Tenor2–Baritone–Bass for TTBB. Within a role, trailing numeric suffixes
   sort numerically (`Bass`, `Bass2`, `Bass10`), then names break ties.
   Within each part, write `choral_type`, `clef`, `staff_number`,
   `splice_lyrics_into`, `suppress_verses`, `suppress_verses_when`, `notes`.
4. **Lyrics grouped by section**, after all part definitions: numbered verses
   in numeric order (`1`, `2`, …, `10`), then `chorus`, `coda`, and shared
   sections in numeric order (`s1`, `s2`, …, `s10`). Other section keys follow
   in lexical order. For each section, put the default `[lyrics.KEY]` first,
   then its `[parts.Name.lyrics.KEY]` overrides in the same voice order as the
   parts. An override without a default still belongs in that section's
   position; do not invent a default just to fill the group. Put `text` first
   within each lyric table.

For example, the lyric portion of a file can contain:

```toml
[lyrics.1]
text = "Default verse text"

[parts.Tenor.lyrics.1]
text = "Tenor verse response"

[parts.Bass.lyrics.1]
text = "Bass verse response"

[lyrics.2]
text = "Second verse text"

[lyrics.chorus]
text = "Default chorus text"

[parts.Tenor.lyrics.chorus]
text = "Tenor chorus response"

[lyrics.s1]
text = "Shared line"

[parts.Bass.lyrics.s1]
text = "Shared response"
```

The dotted table path determines ownership: a part's lyric override remains
part of that voice even when it appears beside the global default rather than
beside the voice's notes. Leave a blank line between tables. Standardization
preserves comments, unfamiliar fields and tables, and existing value formatting;
unfamiliar fields follow the known fields in their table. It supports Undo and
only changes the file on disk when you Save. Translation overlays use the same
ordering for the fields and sections they actually contain; omitted values
remain inherited.

---

## Top-level Fields

```toml
title = "Jesus Loves Me"
subtitle = "Optional subtitle or tune name"
copyrights = [
  "Words: Anna B. Warner, 1860 (public domain)",
  "Music: William B. Bradbury, 1862 (public domain)",
  "Obtained from the Open Hymnal Project, 2006 (public domain)",
  "Arrangement by OpenPsalm, 2026 and released under the CC-BY 4.0 license",
]
key_signature = "Eb"
time_sig_numerator = 4
time_sig_denominator = 4
tempo_bpm = 120
verse_count = 3
phrase_breaks = ["4:64", "8:64", "12:64"]
optional_phrase_breaks = ["2:64", "6:64", "10:64"]
```

| Field | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes | Full song title |
| `subtitle` | string | no | Subtitle, meter, or tune name; omit when empty |
| `headnote` | string | no | Text the author printed with the title — a dedication, inscription, source line ("From a sermon by …") or epigraph. **Plain text, not HTML**; `\n` forces a line break. Shown in italics under the title and subtitle on the song page, the PDF/SVG score, the slide and PPTX title slides, and the MusicXML credits (not on the social card). Copy it exactly as printed — spelling, commas and capitalization unchanged, with no typo fixes — and without wrapping quotation marks. A translation overlay inherits it, or restates it in its own language. |
| `language` | string | no | Base song language (BCP-47 code); defaults to `en`. Translation language comes from the `song_{lang}.toml` filename (see [Translations](#translations)). |
| `tune_name` | string | with melodies | Name of this file's melody, as the song page's Melody menu shows it. Required in every `tune_{slug}.toml` and in the `song.toml` beside one (see [Alternate Melodies](#alternate-melodies)). |
| `tune_number` | integer | melodies only | Permanent number, 1–20, of an alternate melody within its song (see [Alternate Melodies](#alternate-melodies)). |
| `inherit_lyrics` | boolean | no | Melodies only. `false` stops the file inheriting any of the song's lyrics. Defaults to `true`. |
| `active` | boolean | no | If `false`, song is not loaded into the database. Defaults to `true`. |
| `copyrights` | string array | no | Copyright lines displayed in the PDF footer (see [Copyright Format](#copyright-format)) |
| `key_signature` | string | yes | Key: `C G D A E B F# F Bb Eb Ab` (major) or append `m` for minor |
| `time_sig_numerator` | integer | yes | Beats per measure |
| `time_sig_denominator` | integer | yes | Beat unit (2, 4, 8, etc.) |
| `tempo_bpm` | integer | yes | Base quarter-note BPM for MIDI/MP3 and the printed header. Tempo marks (`\rit`, `\allegro`, …) are relative to it (see [Tempo Marks](#tempo-marks)) |
| `verse_count` | integer | yes | Number of numbered verses |
| `default_verses` | integer array | no | Verse numbers ticked in the song page's "Verses" column when the page first loads. Omit it (the usual case) and every verse starts selected. See [Default Verse Selection](#default-verse-selection). |
| `phrase_breaks` | string array | no | `"M:T"` entries that break both the poetry line and the sheet music/slide layout (see [Phrase Breaks](#phrase-breaks)) |
| `optional_phrase_breaks` | string array | no | `"M:T"` candidate breaks: the lyrics page always breaks there, the sheet music/slides only when the line has grown long enough (see [Phrase Breaks](#phrase-breaks)) |
| `non_breaking_phrase_breaks` | string array | no | `"M:T"` entries used only as phrase boundaries for cross-voice lyric deduplication — they never break the poetry line or the layout (see [Phrase Breaks](#phrase-breaks)) |
| `non_breaking_format_resets` | string array | no | `"M:T"` positions enabling reuse of printed lyric rows between voices; no line break ([details](#non-breaking-lyric-row-resets)) |
| `optional_break_threshold_ticks` | integer | no | Line length, in ticks (quarter = 16), at which an optional phrase break is taken in the sheet music/slides. Omit it to let OpenPsalm calculate the length (see [Optional Break Threshold](#optional-break-threshold)) |
| `commentary` | string | no | The maintainer's editorial notes, as HTML, displayed below the sheet music on the song's detail page (historical context, musical notes, etc.). Text the author printed with the title belongs in `headnote` instead. |
| `converge_verses` | boolean | no | When `true`, any phrase sung identically by every verse is printed once in the PDF (kept in verse 1, skipped in later verses) instead of stacked in each numbered row. Defaults to `true` when the song uses shared lyric sections (`[lyrics.sN]`), otherwise `false` — ordinary hymns whose verses intentionally repeat a tag line keep the repeat (see [Converged Verses](#converged-verses-shared-lyric-sections)). |
| `interleave_verse_lyrics` | boolean | no | Sheet-score lyric row order. `false` (default) stacks surviving rows voice by voice; `true` stacks them verse by verse — each verse's lead row, then that verse's response rows. Changes only the PDF/SVG/LilyPond score (see [Interleaved Verse Lyrics](#interleaved-verse-lyrics)). |
| `time_sig_changes` | array of tables | no | Mid-song time signature changes (see [Time Signature Changes](#time-signature-changes)) |

---

## Default Verse Selection

A long hymn is often sung from only its first few stanzas, with the rest printed
for completeness. `default_verses` lets the song say which ones the page starts
with:

```toml
verse_count = 8
default_verses = [1, 2, 3]
```

Verses 1–3 load ticked; 4–8 load unticked. It only sets the **initial state** of
the checkboxes — the reader can tick any of them, and everything downstream
(sheet music, lyrics, MIDI/MP3, presentation) follows the boxes as it always
has.

Notes:

- Omitting the key means "all verses", which is what every song did before the
  key existed. Listing every verse is the same thing.
- Numbers outside `1..=verse_count` are dropped, and the list is sorted and
  deduplicated, so `[3, 1, 3, 99]` on a 4-verse song stores as verses 1 and 3.
- A list that selects nothing at all is treated as "all verses" rather than
  rendering a page with no verse chosen.
- The export API is unaffected: `/api/songs/{n}/export/...` with no `verses`
  parameter still returns every verse. The song page always sends its checkbox
  state explicitly, and a link shared from the page carries `verses=` whenever
  the selection differs from the song's default.
- A translation overlay inherits the base song's `default_verses` unless it
  states its own.

---

## Time Signature Changes

Some songs temporarily change time signature for a few measures before reverting to the main time signature. Use the `time_sig_changes` array to define these mid-song changes.

Place these tables after all top-level fields and before the part definitions.
Each entry specifies:

| Field | Type | Description |
|---|---|---|
| `measure` | integer | 1-based measure number where the change begins |
| `numerator` | integer | New beats per measure |
| `denominator` | integer | New beat unit (2, 4, 8, etc.) |
| `duration` | integer | Number of consecutive measures the change applies to |

After the specified `duration` measures, the time signature automatically reverts to the song's default (`time_sig_numerator`/`time_sig_denominator`).

### Example

A song in 4/4 that switches to 3/4 for measures 9–10, then back to 4/4:

```toml
time_sig_numerator = 4
time_sig_denominator = 4

[[time_sig_changes]]
measure = 9
numerator = 3
denominator = 4
duration = 2
```

Measures 1–8 are 4/4, measures 9–10 are 3/4, and measure 11 onward reverts to 4/4. The notes in measures 9–10 must sum to 3/4 (12 ticks) rather than 4/4 (16 ticks).

### Multiple Changes

Multiple time signature changes can coexist:

```toml
[[time_sig_changes]]
measure = 5
numerator = 3
denominator = 4
duration = 2

[[time_sig_changes]]
measure = 12
numerator = 2
denominator = 4
duration = 1
```

### Export Behavior

- **MusicXML**: A `<time>` element is emitted in the `<attributes>` block of each measure where the time signature differs from the previous measure.
- **MIDI**: A time signature meta event (0xFF 0x58) is emitted at the tick position of each time signature change.
- **LilyPond**: A `\time N/D` command is emitted inline before the first note of each measure where the time signature changes.

### Validation

During import, each measure is validated against its effective time signature. A whole-bar breve supplies the sounding time for its starting bar and every explicit `=` continuation. If a measure's notes don't sum to the expected tick count for its time signature, the seeder will report an error with the correct expected time signature (not just the song default).

---

## Parts

Each voice is defined in a `[parts.Name]` section. The name (`Soprano`, `Alto`, `Tenor`, `Bass`, or any custom name) becomes the variable name in the LilyPond export.

```toml
[parts.Soprano]
choral_type = "soprano"
clef = "treble"
staff_number = 1
notes = """
bes'4 g'4 g'4 f'4 | g'4 bes'4 bes'2 | ...
"""
```

| Field | Values | Description |
|---|---|---|
| `choral_type` | `soprano alto tenor bass tenor1 tenor2 baritone` | Used for filtering voices on export. Several parts may share one choral type (e.g. `Bass` and `Bass2` both `"bass"`); export filters then include or exclude them together |
| `clef` | `treble bass treble_8 alto tenor` | Display clef; `alto` = C/line-3, `tenor` = C/line-4, `treble_8` = G/line-2 with an 8 below (read as treble, sung an octave lower) |
| `staff_number` | positive integer | Parts sharing a staff number are combined onto one staff; staves are ordered by number. The standard layout is S+A on staff 1, T+B on staff 2, but any number of staves and voices is allowed (e.g. an independent second bass voice alone on staff 3). Parts alone on a staff keep free stem directions; parts sharing a staff get opposing stems (S/T up, A/B down; duplicates fall back to the next free LilyPond voice) |
| `splice_lyrics_into` | string | Choral type of the voice whose verse row absorbs this part's echo syllables (see [Echo Lyric Splice](#echo-lyric-splice-splice_lyrics_into)) |
| `suppress_verses` | int array | Verse numbers to omit from the PDF/LilyPond output for this part (see [Verse Suppression](#verse-suppression)) |
| `suppress_verses_when` | string array | Choral types (lowercase) whose presence triggers the suppression (see [Verse Suppression](#verse-suppression)) |
| `notes` | string | Note stream in OpenPsalm note notation (see below) |

### TTBB arrangements and sounding pitch

Song 369, “Hide Me, Lord, in Thy Pavilion!” (HYFRYDOL), is the TTBB example.
Use four independent parts:

| Part | `choral_type` | Staff | `clef` | Shared-staff stem |
| --- | --- | --- | --- | --- |
| Tenor1 | tenor1 | 1 | treble_8 | Up |
| Tenor2 | tenor2 | 1 | treble_8 | Down |
| Baritone | baritone | 2 | bass | Up |
| Bass | bass | 2 | bass | Down |

The page labels the tenors **Tenor I** and **Tenor II**. Roles are independent
of part names, ranges and clefs. Author the upper staff in `treble_8`: its
notes sit exactly where treble puts them, one octave lower, so singers who
read SATB treble can read the tenor staff unchanged. The song page's **Use
tenor clef** option (`?tenor_clef=true`) re-engraves Tenor I and II in the
standard tenor C clef (C4 on the fourth line from the bottom) instead. Neither
clef transposes. `baritone` is a voice role here,
not a historical clef name. A bare `C` is not a supported clef alias. Explicit
unsupported clefs or conflicting clefs on one staff are import errors.

Notes always encode absolute sounding pitch: `c` = C3, `c'` = C4. Changing a
clef never shifts MIDI or stored pitches. The one-time repair to song 369
lowered its upper voices one octave in the authored data; never repeat that
shift in an exporter. Its upper staff is engraved in `treble_8` instead of
the source's historical suboctave treble glyph.

Filters remain exact: `?choral_types=tenor1,tenor2` selects the upper pair;
`?choral_types=baritone,bass` the lower pair. `tenor` still means the SATB role,
and `bass` never includes baritone. No filter means all voices; an explicit
empty filter returns HTTP 422 and the page disables generated play/download.
Suppression and splice targets accept the same distinct role strings.
Numbered siblings such as Bass2 keep grouped filtering and numeric ordering.

Tempo marks belong to the arrangement lead. Voice subsets preserve the
original performance tempo map. Printed labels attach to the surviving lead's
covering notes when its rhythm differs. The external sight-singing handoff
currently supports SATB only: TTBB pages omit its active link, and direct TTBB
handoff requests return HTTP 422. Instrumental MIDI/MP3 remains available.

### Verse Suppression

In call-and-response songs, a responding voice (e.g. tenor/bass) may repeat the same verse lyrics that are already visible in the calling voice (e.g. soprano/alto). Printing all verses again under the responding voice clutters the page. The `suppress_verses` and `suppress_verses_when` fields work together to conditionally hide extra verse lyrics:

```toml
[parts.Tenor]
choral_type = "tenor"
suppress_verses = [2, 3, 4, 5]
suppress_verses_when = ["soprano", "alto"]
```

**Behavior:** When any choral type listed in `suppress_verses_when` is among the selected voices for export, the verse numbers in `suppress_verses` are omitted from this part's lyric output. The first verse is still shown so the singer knows what notes to sing; verses 2-5 are implied since the reader can see them on the soprano/alto staff above.

**Rules:**
- Both fields must be present for suppression to take effect. If either is missing, all verses are printed normally.
- The choral type comparison is case-insensitive.
- Suppression only affects verse lyrics; chorus lyrics are unaffected.
- If none of the `suppress_verses_when` types are present (e.g. the user exports only tenor and bass), all verses are printed normally.

### Echo Lyric Splice (`splice_lyrics_into`)

Many hymns answer a verse line with an **echo**: the melody holds a long note
while a lower voice replies with a short tag. The echo is part of the same
numbered verse, and hymnals print it that way — inline in the melody's verse
row, positioned under the notes that actually sing it — not as a second stack of
lyric rows below the staff.

`splice_lyrics_into` goes on the *echoing* part and names the `choral_type` of
the voice whose verse row should absorb the tag. The echo may close the line
(song 13, "A Beautiful Life", whose alto answers `(the best I can)` at the end
of the verse) or fall in the middle of it (song 221, "Wonderful Jesus", whose
bass answers `(so long,)` under the soprano's held note and then hands the row
back for `But the soul…`):

```toml
[parts.Alto]
choral_type = "alto"
clef = "treble"
staff_number = 1
splice_lyrics_into = "soprano"
notes = """..."""

[parts.Alto.lyrics.1]
text = "... And so I'll do the best I can, (the best I can)."
```

**Behavior:** for each verse, the alto's surviving syllables are grouped into
runs and each run is moved into the soprano's verse row at the point it belongs,
instead of being printed as the alto's own lyric rows. In the LilyPond/PDF
output a run is emitted behind a `\set associatedVoice = "Alto"` handoff and
switched back afterwards, so the echo words sit under the alto's notes while
remaining part of the numbered verse row, and the soprano's row picks up again
where it left off. The alto's own row for that verse is suppressed. A verse may
carry several echoes; each is handed off and handed back independently.

**Rules:**
- The value is a **choral type** (`"soprano"`, `"bass"`, …), not a part name,
  and is matched case-insensitively.
- **Every echo syllable needs a target syllable before it.** Each surviving
  source syllable is attached behind the last target syllable that starts
  strictly before it. A source syllable with no target syllable before it — an
  echo that opens the line — has nothing to hand off from, and that verse falls
  back to its own lyric row.
- **The two voices may not sing different text at the same moment.** If a
  surviving source syllable lands on the exact tick of a surviving target
  syllable, the texts are simultaneous rather than an echo, and one row cannot
  express them; that verse falls back to its own lyric row.
- **A mid-verse echo needs at least two syllables.** The switch back to the
  target voice is written one syllable early (LilyPond applies an
  `associatedVoice` change starting with the *second* syllable after the
  `\set`), so a one-syllable run that still has target text after it has nowhere
  to put the switch-back and falls back to its own row. A one-syllable echo that
  *closes* the verse is fine, since nothing follows it.
- All of these decisions are per verse, and all-or-nothing within a verse: verse
  1 may splice while verse 2 does not, but a verse never splices some of its
  echoes and prints the rest on a separate row. With
  [`non_breaking_format_resets`](#non-breaking-lyric-row-resets), this rule covers
  only words beginning before the first reset. Later conflicts cannot veto an
  earlier echo; the reset planner places the remaining fragments independently.
- **The echo must be its own phrase for dedup purposes.** A source part whose
  text merely repeats the target's is deduplicated phrase by phrase, and only
  the surviving syllables are spliced. An echo buried inside a phrase that
  otherwise matches the target keeps the whole phrase alive, which then trips
  the same-tick rule above. Put a boundary at the echo's start — usually a
  [`non_breaking_phrase_breaks`](#phrase-breaks) entry, as song 221 does with
  `"5:16"` — so the tag forms a phrase of its own.
- The splice only applies when the target choral type is among the exported
  voices. Export the alto alone and it prints its full text on its own row.
- Verses hidden by [Verse Suppression](#verse-suppression) on either part, or
  with no surviving syllables on either side after phrase/verse deduplication,
  are left alone.
- Splicing changes only *where* syllables print. The source part still needs one
  syllable per lyric slot of its own notes, so the echo text is authored as
  ordinary [per-part lyrics](#per-part-lyrics) covering the whole verse.
- MusicXML export follows the same intent with a simpler rule: secondary voices
  normally drop their lyrics so SATB text isn't duplicated, but a spliced part
  keeps its syllables at every onset where the target voice has no
  lyric-bearing note.
- Presentation/PPTX slides do not implement the splice — the echo prints on its
  own lyric row there (phrases identical across parts are still deduplicated).
  The song page's lyrics tab reads the first lyric-bearing part (normally the
  target voice), so an echo tag that appears only in the source part's text will
  not show up there.

### Note Notation

OpenPsalm uses a LilyPond-inspired notation. Notes are space-separated within a measure; measures are separated by ` | `.

**Pitch**: `{step}{accidental}{octave_marks}{duration}{dots}[*N/D][@count]{flags}`
The multiplier and numeric count currently apply only to breves (`0`).

| Component | Syntax | Examples |
|---|---|---|
| Step | `c d e f g a b` (lowercase) | `c`, `g`, `b` |
| Accidental | `is` = sharp, `es` = flat, `isis` = double sharp, `eses` = double flat | `fis` = F♯, `bes` = B♭, `fisis` = F𝄪, `beses` = B𝄫 |
| Octave marks | `'` raises one octave above base (3), `,` lowers one | `c'` = C4, `c''` = C5, `c,` = C2 |
| Base octave | No marks = octave 3 (C3) | `g` = G3 |
| Duration | `0 1 2 4 8 16 32 64` | `0` = breve (eight quarter beats), `4` = quarter, `8` = eighth |
| Dots | `.` after duration | `2.` = dotted half |
| Flags | `(` slur start, `)` slur end, `-(` dashed slur start, `-)` dashed slur end, `!` fermata, `-.` staccato, `^` accent, `^^` marcato | `d'8-( e'8-)` |

**Double accidentals:** Suffix the step with `isis` (double sharp) or `eses`
(double flat). Unlike LilyPond's shorthand spellings, OpenPsalm does *not* elide
the repeated vowel — write `aeses` and `eeses`, never `asas`/`eses` for A𝄫/E𝄫,
just as single flats are written `aes`/`ees` and never `as`/`es`. An
unrecognized accidental suffix parses as a natural without warning, so a typo
here is silent.

Use a double accidental only where the harmony genuinely calls for it — a
lowered/raised scale degree in an already-flat/sharp key (song 219 is in D♭
major, where the tenor's flat 6 of the flat 6 is `beses`, not `a`). Enharmonic
respelling costs nothing in the score and is easier to sing, but the double
accidental is correct when the voice leading demands that letter name.
Transposing exports (`?key=`) respell every pitch with single accidentals, so
the double accidental only survives at the song's written key.

**Special note types:**

| Token | Meaning |
|---|---|
| `r4`, `r2`, etc. | Rest of the given duration |
| `s4`, `s2`, etc. | Spacer (invisible rest; used for anacrusis padding) |
| `<c' e'>4` | Chord (multiple pitches, one duration) |
| `~` after a note | Tie to next note of same pitch |
| `{3 c'8 d'8 e'8 }` | Tuplet (triplet by default); see below |

**Divisi (Chords):** For parts that split into multiple notes (divisi), use the chord notation `<...>` to group multiple pitches into a single rhythmic event. All pitches inside the brackets share the single duration following the closing bracket:
```
<c' e'>4        ← C4 and E4 played together for a quarter note
<e' g' c''>2.   ← E4, G4, and C5 played together for a dotted half note
```
When lyrics are present, only the *first* note in the chord (the primary voice) will consume a lyric syllable. The exported PDF, presentation, and MusicXML will correctly group these as a simultaneous chord or divisi.

**Anacrusis (pickup measure):** The first measure must sum to the full time signature in ticks. Pad the front with spacers to fill the gap:
```
s2. d'4 |   ← 3-beat spacer + 1-beat pickup in 4/4
s2 d'4  |   ← 2-beat spacer + 1-beat pickup in 3/4
```

**Slurs (melismas):** Mark the first and last note of a slurred group:
```
d'8( e'8)         ← 2-note slur
e'16( f'16 g'8)   ← 3-note slur
```
Slur-continuation notes (all but the slur-start) do not consume a lyric slot.

**Dashed Slurs (Optional Melismas):** Use `-(` and `-)` for a visual slur that does **not** force a lyric skip. This is used in hymns where one verse has a melisma (using `_` in the lyrics) but other verses have separate syllables for the same notes:
```
d'8-( e'8-)       ← Visual slur only
```
Unlike regular slurs, every note in a dashed slur group still consumes a lyric slot by default.

**Tuplets (triplets, quintuplets, etc.):** Wrap a group of notes in `{N ... }` to mark
them as an N-in-the-space-of-M tuplet. `{3 ... }` is the common triplet (3 notes played
in the time of 2 of the same value). Use the explicit `{N:M ... }` form for other ratios
(e.g. `{5:4 ... }` for five in the space of four). When only `N` is given, `M` defaults
to the largest power of two less than `N` (3→2, 5→4, 6→4, 7→4).

```
{3 c'8 d'8 e'8 }          ← eighth-note triplet (3 eighths in the time of 2)
{3 c'4 d'4 e'4 }          ← quarter-note triplet (3 quarters in the time of 2)
{5:4 c'16 d'16 e'16 f'16 g'16 }   ← quintuplet
```

The notated durations inside the braces are the *notated* values; their played length is
scaled by `M/N`. Ties, slurs, beams, and lyrics all work normally inside a tuplet. The
group may not span a bar line.

Exports:
- **MusicXML**: Each note carries `<time-modification>` plus `<notations><tuplet>` start/stop markers.
- **LilyPond (PDF and presentation)**: Emitted as `\tuplet N/M { ... }`.
- **MIDI**: Each note's duration is scaled by `M/N` ticks (e.g. an eighth-note triplet member is 2/3 of a normal eighth).

**Fermatas:** Append `!` to the duration:
```
g'2!   ← half note with fermata
s4!    ← spacer with fermata (silence + fermata)
```

**Staccatos:** Append `-.` to the note (distinct from the dashed-slur markers `-(` / `-)`):
```
c''8-.   ← staccato eighth note
c''4@c-. ← staccato may follow a chorus marker
```
Staccatos are deduplicated per staff exactly like fermatas: a staccato on the same beat in soprano and alto renders once above the top staff; on the same beat in tenor and bass it renders once below the bottom staff (via `\voiceOne`/`\voiceTwo` direction).

**Accents:** Append `^` to the note for an accent (`>` over the notehead — attack the note with extra emphasis):
```
c''4^     ← accented quarter note
c''4@c^   ← accent may follow a chorus marker
c''8-.^   ← accent + staccato on the same note (accented staccato)
```
Accents are deduplicated per staff exactly like fermatas and staccatos: an accent on the same beat in soprano and alto renders once above the top staff; on the same beat in tenor and bass it renders once below the bottom staff. Like fermatas, accents are engraving-only — they do not change MIDI velocity.

**Marcato:** Append `^^` for a marcato (`^` over the notehead — a heavier, more detached emphasis than the plain accent):
```
c''4^^     ← marcato quarter note
c''8-.^^   ← marcato + staccato (marcato-staccato)
```
`^^` is a marcato, not two accents: a note carries either the accent flag or the marcato flag, never both. Marcato dedups per staff on its own flag, so a marcato in the soprano does not suppress a plain accent in the alto — a staff that genuinely carries both still engraves both. Like the accent, it is engraving-only.

Exports:
- **MusicXML**: `<notations><articulations><accent/></articulations></notations>`, or `<strong-accent type="up"/>` for marcato (alongside `<staccato/>` when both are present).
- **LilyPond (PDF and presentation)**: emitted as the `\accent` / `\marcato` post-event.

**Dynamics:** Append `%name` to the duration to attach a dynamic marking above the note. The marking appears above the uppermost staff in the exported score.

| Suffix | Symbol | Meaning |
|---|---|---|
| `%ppp` | 𝆏𝆏𝆏 | pianississimo (very very soft) |
| `%pp` | 𝆏𝆏 | pianissimo (very soft) |
| `%p` | 𝆏 | piano (soft) |
| `%mp` | 𝆐𝆏 | mezzo-piano (moderately soft) |
| `%mf` | 𝆐𝆑 | mezzo-forte (moderately loud) |
| `%f` | 𝆑 | forte (loud) |
| `%ff` | 𝆑𝆑 | fortissimo (very loud) |
| `%fff` | 𝆑𝆑𝆑 | fortississimo (very very loud) |
| `%fp` | 𝆑𝆏 | forte-piano (loud then immediately soft) |
| `%sfz` | sfz | sforzando |

The dynamic applies to all subsequent notes until another dynamic marking overrides it.

```
c''4.%p b'8    ← piano marking above the dotted quarter; b'8 continues at piano
g'2%mf         ← mezzo-forte marking above this half note
```

The `%` suffix may be combined with other flags, but **write it last**. Everything after the `%` is read as the dynamic's name, so a fermata, slur, tie, beam, articulation, `@c`/`@e`, or `/N` written after it is silently lost (`f'8%f(` is a dynamic named `f(` and no slur). The only markers that may follow the dynamic are one tempo mark and one hairpin, with the hairpin outermost:
```
c''4!%p         ← fermata + piano dynamic
f'8(%f          ← slur start + forte dynamic
bes4@c%f        ← chorus start + forte dynamic
c''4%p\rit\<     ← dynamic, then a tempo mark, then a crescendo
```

**Export behavior:**
- **LilyPond**: Emitted as `^\markup { \dynamic name }` (above-staff placement).
- **MusicXML**: Emitted as a `<direction placement="above"><dynamics>` element before the note.
- **MIDI**: Sets the note-on velocity for the marked note and all subsequent notes on that track until a new dynamic appears (ppp=20 … fff=127).

**Hairpins (Crescendo / Diminuendo):** Use `\<`, `\>`, and `\!` to create dynamic hairpins.
- `\<` : Starts a crescendo on the marked note.
- `\>` : Starts a diminuendo on the marked note.
- `\!` : Ends the current hairpin on the marked note.

These flags behave similarly to LilyPond syntax and can be combined with other note flags. The examples here show each marker as the parser sees it. In a `notes = """…"""` string, which is a TOML *basic* string, write every backslash doubled: `\\<`, `\\!`, `\\rit`, `\\allegro`. A single backslash there is a TOML escape, so `\a` or `\<` makes the whole file fail to parse. That stops startup import at that song. A TOML literal string (`'''…'''`) takes the single backslash as written.
```
c''4%p\<   ← piano dynamic + crescendo start
d''4       ← continues crescendo
e''4\!%f   ← hairpin ends, forte dynamic begins
```

<a id="tempo-marks"></a>
**Tempo Marks:** Write these on the arrangement’s lead part only (Soprano in SATB, Tenor1 in TTBB; first voice in role order when absent). They are song-level: the label prints once above the top staff, and one tempo map drives playback for every voice. A note carries at most one starting mark, and may also end the mark before it (`c'2\spanend\andante`).

*Gradual* marks sweep the tempo. The label is italic, with a dashed extender drawn automatically when the span covers more than one note:

| Marker | Meaning |
|---|---|
| `\rit`, `\ritard`, `\rall` | Gradual slowdown (to ~0.6× the tempo in force) |
| `\pocorit` | Slight gradual slowdown, printed "poco rit." (to ~0.8× the tempo in force) |
| `\accel`, `\string` | Gradual speedup (to ~1.4× the tempo in force) |

*Step* marks print a bold tempo word, with no extender, and switch at once to a fixed ratio of `tempo_bpm`, held until `\spanend` or the end of the piece:

| Marker | Printed | Tempo |
|---|---|---|
| `\largo` | Largo | 0.60 × `tempo_bpm` |
| `\lento` | Lento | 0.70 × |
| `\adagio` | Adagio | 0.75 × |
| `\andante` | Andante | 0.85 × |
| `\moderato` | Moderato | 1.00 × |
| `\allegretto` | Allegretto | 1.15 × |
| `\allegro` | Allegro | 1.30 × |
| `\vivace` | Vivace | 1.45 × |
| `\presto` | Presto | 1.60 × |
| `\dottedbeat` | ♩ = ♩. | 1.50 × |

`\dottedbeat` is a metric modulation rather than a tempo word. It prints a beat
equation in note glyphs and keeps the pulse steady when the meter turns
compound: the old quarter becomes the new dotted quarter. Use it on the first
lead note of a 6/8, 9/8 or 12/8 section that follows simple time, including a
chorus pickup. Without it, playback keeps the quarter at `tempo_bpm`, so the
dotted-quarter beat slows to two-thirds. Its ratio is fixed to `tempo_bpm`,
like the other step marks, so it assumes the simple-time section is at the
song tempo.

Ending and restoring:

| Marker | Meaning |
|---|---|
| `\spanend` | Ends the current tempo mark (gradual or step) on the marked note; the tempo returns to `tempo_bpm` after that note |
| `\atempo` | Single-note label ("a tempo") restoring `tempo_bpm` |

```
c''4\rit d''4 e''4 f''4\spanend   ← "rit." spans four notes
c''2.(\pocorit d''4) | c''2~ c''4\spanend r4  ← a gentler slowdown at the ending
g''2\spanend\atempo               ← end the span and restore tempo here
bes4@c%f\allegro                  ← "Allegro" from here to the end
fis'8@c[\dottedbeat               ← 3/4 verse, 12/8 refrain: ♩ = ♩. from the pickup on
```

A mark that is not ended by `\spanend` runs until the next mark begins. A step mark hands its tempo on, so `\allegro … \rit … \spanend` slows down *from* Allegro and then returns to `tempo_bpm`. End a gradual span with `\spanend` before starting another mark, so that its dashed extender is closed. `\spanend` after a step mark prints nothing; add `\atempo` on the following note if the return should be marked in the score.

A verse/refrain tempo contrast is a single step mark on the refrain's first lead note, with no `\spanend`. Playback runs through the score once, so the verses always start at `tempo_bpm`. The dynamics for such a contrast still go on every part (see Dynamics above):

```toml
# Inside """ strings the backslash is doubled (see Hairpins above).
tempo_bpm = 100

[parts.Soprano]   # lead: dynamics and the tempo mark
notes = """
f'2%p f'4 g'4 | … | f'1 |
bes4@c%f\\allegro bes8. bes16 d'4 f'8. f'16 | …
"""

[parts.Alto]      # every other part: dynamics only
notes = """
d'2%p d'4 ees'4 | … | a1 |
bes4@c%f bes8. bes16 d'4 f'8. f'16 | …
"""
```

MIDI/MP3 export interpolates the BPM across each gradual span and jumps at each step mark. Every tempo mark is a ratio of `tempo_bpm`, so a changed tempo (the song page's tempo control, or the `bpm` export parameter) scales the whole tempo map together: at `bpm=50`, the Allegro above plays at 65. A misspelled marker (`\alegro`) is a seed error naming the song, part and measure.

**Deduplication Tick Offset:** Append `/N` (where N is a signed integer, in internal ticks) to shift a note's position **for lyric deduplication only**. This does not affect playback, MIDI timing, LilyPond layout, or MusicXML output — it only adjusts the tick timestamp used when the exporter checks whether two voices are singing identical phrases.

Internal tick values: whole = 192, half = 96, quarter = 48, eighth = 24, sixteenth = 12.

```
a4/+24(   ← quarter A, slur start; dedup tick shifted +24 (one eighth forward)
f8/-48    ← eighth F; dedup tick shifted -48 (one quarter backward)
```

**When to use:** Some voices (typically tenor) sing the same lyrics as soprano/alto/bass but with a slightly different rhythmic subdivision — for example, an eighth-note pickup before the beat where the other voices begin. Without an offset, the dedup fingerprinter sees different cumulative ticks and prints the lyrics again. Adding `/+N` or `/-N` to the pickup note shifts its fingerprint tick to match the other voices, allowing deduplication to correctly suppress the duplicate.

**Combining with other flags:** The `/N` suffix is extracted before beam, slur, tie, fermata, accent/marcato, and dynamic flags, so any order of the remaining suffixes is valid:
```
a4/+24(     ← dedup offset +24, slur start
f8/-24[     ← dedup offset -24, beam start
g'4/+48%mf  ← dedup offset +48, mezzo-forte dynamic
```

**Syntax rules:**
- The dedup `/` follows the duration and any breve multiplier/count, without whitespace: `a4./-24` and `b'0*1/2@7/+24` are valid. A multiplier's denominator slash is separate from the dedup offset.
- N may have an explicit `+` sign or be bare positive: `/24` and `/+24` are equivalent.
- N = 0 is a no-op but valid for documentation purposes.
- Fractional values are not supported; use the nearest integer tick value.

---

### Small (cue-sized) notes

Some plates print an optional run in small noteheads beside a voice's main note,
for those who can sing it. Keep the full-size line in `notes` and add the run to
the **same part** with `small_notes`:

```toml
[parts.Soprano]
choral_type = "soprano"
notes = """
… | e'2.~ e'2 r4 | …
"""
small_notes = { "8:0" = "e'4( fis'4 gis'4 a'4 b'4 d''4)" }
```

- The table it sits in decides the voice. Any part may have runs, and several
  parts may have them in the same bar. Write the line before the next `[...]`
  header, or TOML assigns it to that table.
- The key is `measure:tick`, as in `phrase_breaks` (1-based bar, quarter = 16).
  Several runs go in one table: `{ "8:0" = "…", "16:32" = "…" }`. TOML keeps an
  inline table on one line.
- The value uses the ordinary note syntax: single pitches and rests from `1` to
  `16` with dots, ties, solid slurs and beams. Chords, tuplets, breves, dynamics,
  tempo marks, articulations and `@c`/`@e` are errors.
- A run stays inside one bar. It starts where one of the part's notes starts and
  ends where one ends. It cannot overlap another run of the part, sit over a
  spacer, or cross a chorus or coda start.
- Small notes take no lyric. The main note carries the syllable.
- They print in the score, slides and MusicXML (as cue notes), follow
  transposition, and disappear with their voice. MIDI/MP3 play them together with
  the held main note. Sight-singing, search and the lyrics page use the main line
  only.
- A translation inherits a part's runs, replaces them with its own `small_notes`,
  or clears them with `small_notes = {}`.

### Breves and recitations

`b'0@7` prints a B breve, lasts eight quarter-note beats, and consumes seven
authored lyric syllables at that onset. `b'0*1/2@7` prints the same undotted
breve but lasts four quarter beats. Keep an explicit time signature and complete
measures. The duration is an editorial choice for timed playback; the count
does not prescribe seven equal attacks or a tuplet. `tempo_bpm` always counts
quarter notes, even in 4/2.

To span whole bars, write the breve alone on the downbeat and put `=` alone
in every bar it sustains. In 4/4, `g'0@12 | = | fis'2 g'2` puts the cadence
in bar 3. Every part must cover the same bars in the same effective meter.
Use meters with denominator 1, 2, 4, 8 or 16. Dots and scale must produce
exactly the combined duration. Rests, spacers and mid-bar starts cannot
span. A chord counts as one onset. Meter changes may precede or follow the
span. A pickup may precede it. The hidden barlines still count in authored
coordinates. For this example `1:64` and `2:0` fall inside the held note,
while `2:64` (also `3:0`) puts a break immediately before the cadence.

| Token | Quarter beats | Example meter for this note alone |
|---|---:|---|
| `b'0*1/4@7` | 2 | 2/4 |
| `b'0*1/2@7` | 4 | 4/4 |
| `b'0*3/4@7` | 6 | 3/2 |
| `b'0*7/8@7` | 7 | 7/4 |
| `b'0@7` | 8 | 4/2 |
| `b'0*3/2@7` | 12 | 6/2 |
| `b'0.@7` | 12 | 6/2 (a printed dot) |
| `b'0*2@7` | 16 | 8/2 |

Write dots, then one optional positive `*N[/D]`, then one optional positive
`@count`, then existing flags: `b'0*1/2@7@c!%p`. Defaults are `*1/1` and `@1`.
Operands and count must fit positive signed 32-bit integers; ratios are reduced.
Dots apply before scaling. Effective durations must be whole sixteenth notes:
`0*1/32` and `0.*1/3` work; `0*1/3` and `0*1/64` fail. Overflow, misplaced or
duplicate factors/counts, and these additions on ordinary notes fail explicitly.
`@c`/`@e` keep their section meanings, and lyric `@sN` references are unchanged.

Chords share the duration/count (`<b' d''>0@7`); only the primary pitch consumes
lyrics. Breve rests/spacers (`r0`, `s0*1/2`) can scale but cannot carry a numeric
count. Breves inside explicit tuplets are unsupported. Ordinary `@1` breves
allow ties and articulations. Recitations with count greater than one require
an independent onset: no ties into/out of them, slurs (including dashed), beams,
or `_` placeholders in their consumed text.

Keep source syllabification in TOML. For `b'0@7 b'2 a'2 g'1`, the source
`For all the saints who from their la -- bors rest,` attaches the first seven
syllables as one phrase and leaves `la`, `bors`, `rest,` on the cadence. Internal
syllables join into words; outer word boundaries survive: `Hal -- le` becomes
`Halle --` before `lu -- jah!`, and a group ending `for --` still joins to
`ev -- er`. Punctuation and undertie elisions are preserved.

Each verse/chorus/coda in a part using breves must exactly fill its source
syllable capacities. Per-part lyrics and shared sections resolve before grouping.
Counts apply to every verse; a translation needing different counts must
override that part's `notes`. There are no per-verse counts. Groups stay within
one measure or whole-bar span, one section and one printed system/slide. Put phrase breaks or format
resets at their ends; a coordinate strictly inside a recitation is an error.
Phrase coordinates use effective duration: a four-quarter scaled breve spans
64 ticks, an unscaled breve 128. Divide very long text across separate notes.

LilyPond/PDF/SVG and slides print `\breve` with authored dots and scale, retaining
the meter. Aiken breves add side strokes to the hollow shape; round heads use
the standard breve. Grouped text is left aligned. MusicXML carries type `breve`,
effective duration, and a time modification for scaling (without a tuplet bracket).
A whole-bar span occupies one MusicXML measure. The following measure keeps its
authored number in the export. Some readers renumber it on import or re-export.
Its layout and shape support depend on the reader. MIDI/generated MP3 sustain
one pitch for the chosen time. Web lyrics/search retain the prose. The external
sight-singing handoff receives timed notes and grouped text, but its present
renderer has no breve glyph and does not preserve all meter changes.

The database stores one phrase per onset/verse, with its outer word-join state
and source count. It does not retain the phrase's internal syllable boundaries.
TOML is authoritative: automatic per-syllable vocals and lossless lyric reimport
are unsupported. MusicXML/LilyPond import tools stop on identified grouped lyrics
and ask for manual syllabification/counts. OpenPsalmEditor needs separate support
before editing these tokens safely. Song 839 is the catalog example.

## Lyrics

Numbered verses use `[lyrics.N]` sections; the chorus uses `[lyrics.chorus]`; an optional coda (sung once after the final verse/chorus) uses `[lyrics.coda]`.

```toml
[lyrics.1]
text = "Je -- sus loves me! This I know, For the Bi -- ble tells me so."

[lyrics.chorus]
text = "Yes, Je -- sus loves me! The Bi -- ble tells me so."
```

A coda's first note is marked with `@e` in the note stream (analogous to the `@c` chorus marker); the measures from that point to the end of the song form the coda section, which the `include_coda` export option can strip.

### Lyric Text Format

- Words are separated by spaces.
- Multi-syllable words use ` -- ` (space-dash-dash-space) between syllables.
- Each whitespace token (excluding `--` connectors) is one authored syllable.
- The syllable count must match the sum of onset capacities: ordinary lyric
  onsets consume one syllable; a breve with `@N` consumes N. Rests, spacers,
  chord partners, ties, and solid slur/beam continuations add no lyric onset.

**Syllable slot counting example:**
```
"Je -- sus loves me!"  →  Je | sus | loves | me!  =  4 syllables (4 slots)
"Bi -- ble"            →  Bi | ble              =  2 syllables
```

### Verse/Chorus Layout

Verse syllables normally start at source offset 0; chorus lyrics follow the
verse at `@c`, and coda lyrics start at `@e`. A chorus-first song starts at `@c`
and puts verses after the chorus. Offsets count source syllables, so a grouped
breve consumes N positions while remaining one musical onset. Legacy imports
without new notation retain their existing `max_verse_length` chorus fallback.

### Chorus Pickups (Rests)

If the chorus phrase begins with a pickup (anacrusis) that consists of rests before the first sung note (e.g. `r8 r4 | r8 c8 c8`), you should manually denote the start of the chorus by appending `@c` to the rest that begins the chorus. 

Example: `r8@c r4 | r8 c8 c8`

This guarantees that the exporter correctly ends the verses slide and pushes the leading rests onto the beginning of the chorus slide. If this marker is omitted, the exporter will fall back to using the first *pitched note* that carries a chorus lyric, which might incorrectly leave those rests at the end of the verses slide.

### Per-Part Lyrics

By default, all parts share the same global `[lyrics.N]` sections. When a part needs different lyrics (e.g. a call-and-response chorus where tenor/bass sing on different beats than soprano/alto), define a per-part lyric table. Place it immediately after the matching global section, alongside any other voice overrides, after all part definitions:

```toml
[parts.Tenor]
choral_type = "tenor"
clef = "bass"
staff_number = 2
notes = """..."""

[lyrics.1]
text = "De -- fault verse text for all voic -- es..."

[parts.Tenor.lyrics.1]
text = "Al -- ter -- nate verse text for ten -- or..."

[lyrics.chorus]
text = "De -- fault cho -- rus text for all voic -- es..."

[parts.Tenor.lyrics.chorus]
text = "Al -- ter -- nate cho -- rus text for ten -- or..."
```

**Rules:**
- Per-part lyrics are **merged per key** with the global lyrics for that part. A part-specific key (e.g. `[parts.Tenor.lyrics.chorus]` or `[parts.Tenor.lyrics.2]`) overrides the global key of the same name, but any global key the part does *not* redefine is still used. So a part can override just its chorus while keeping the global verses, or override one verse while inheriting the rest.
- Other parts without per-part lyrics continue to use global `[lyrics.N]` sections.
- The syllable count must match the part's own lyric slots (which may differ from other parts if the note pattern differs).

### Converged Verses (Shared Lyric Sections)

Some hymns have a call-and-response line *inside* the verse that is identical in
every stanza — the engraving prints it **once** rather than stacking the same
words in every numbered row. Author this with a **shared lyric section**: write
the line once in `[lyrics.sN]` and splice it into each verse with a standalone
`@sN` token (song 101, "He Bore It All", is the reference example):

```toml
[lyrics.1]
text = "My pre -- cious Sav -- ior suf -- fered pain and ag -- o -- ny, @s1 ..."

[lyrics.2]
text = "They placed a crown of thorns up -- on my Sav -- ior’s head, @s1 ..."

[lyrics.s1]
text = "He bore it all that I might live;"

[parts.Tenor.lyrics.s1]
text = "Free -- ly bore it all I with Him might live;"
```

**Rules:**
- `@sN` must be a standalone whitespace-delimited token; it expands to the full
  syllable sequence of `[lyrics.sN]` at import time. An unknown reference fails
  the seed with an error. Shared sections may not reference other shared
  sections.
- Shared sections merge per part like any other lyric key: a part can override
  `[parts.Tenor.lyrics.s1]` with its *response* text while inheriting the
  global verse texts untouched — the inherited `@s1` references then expand to
  the tenor's own line. This is the natural encoding for call-and-response:
  T/B need no per-part verse copies at all, only their `sN` overrides (plus a
  per-part chorus if the responses continue there).
- Expansion happens at import, so MusicXML, MIDI, the JSON API, presentation
  slides, and the web lyric display all keep the complete per-verse text.

**Print behavior (LilyPond/PDF only):** using shared sections defaults the
song's `converge_verses` flag on (an explicit `converge_verses = false` still
wins). For each part, every non-suppressed verse row is split into phrases at
the phrase-break boundaries; when *all* of that part's verses sing an identical
phrase (same syllables at the same ticks), it is kept in the lowest-numbered
verse row and replaced by `\skip` in the others. In a system containing only
converged content the lower rows have no syllables, so LilyPond collapses the
stack to a single printed row. The shared line's seams must therefore be phrase
boundaries — poetic line ends usually make them so naturally (use
`non_breaking_phrase_breaks` if a seam shouldn't force a visual break).

**Why opt-in:** many hymns intentionally repeat a tag line in every stanza
(e.g. "and crown Him Lord of all", "Just as I am"). Those must keep printing the
repeat in each verse, so convergence never activates unless the song uses shared
sections or sets `converge_verses = true` (the flag alone also works for songs
whose verses carry verbatim-identical text without shared sections).

Convergence composes with cross-voice deduplication (see [Per-Part Lyrics](#per-part-lyrics)):
verse-specific lines that another voice already sings collapse across voices,
while the shared call/response line collapses across verses, together yielding a
single printed row per shared span.

### Interleaved Verse Lyrics

Call-and-response hymns often print each verse's response directly under that
verse's lead line rather than after all of the lead's verses (song 710,
*Anywhere is 'Home'*). Opt in with a top-level boolean:

```toml
verse_count = 3
interleave_verse_lyrics = true   # top level: before the first [table]
```

| Default (`false`) | `interleave_verse_lyrics = true` |
| --- | --- |
| Soprano verse 1 | Soprano verse 1 |
| Soprano verse 2 | Response verse 1 |
| Soprano verse 3 | Soprano verse 2 |
| Response verse 1 | Response verse 2 |
| Response verse 2 | Soprano verse 3 |
| Response verse 3 | Response verse 3 |

- It only **reorders** the rows that survive — deduplication, suppression,
  convergence and echo splicing run first, exactly as without the flag. It
  removes no repeated text by itself; shared continuations print once only
  where the existing [cross-voice deduplication](#per-part-lyrics) already
  collapses them (same words, same timing, same phrase — add
  `non_breaking_phrase_breaks` to isolate a shared tail from a differing
  opening).
- Each row stays attached to its own voice (`\lyricsto`), so a delayed
  response starts under its own notes.
- Within a verse, rows follow the canonical voice order (S/A/T/B, or
  Tenor1/Tenor2/Baritone/Bass). A voice's chorus/coda stays appended to its
  first printed verse row; a chorus- or coda-only row goes after the numbered
  rows. Rows of a third (divisi) staff interleave in their own block beside
  that staff.
- Use it when each verse has its *own* response line. Use
  [`splice_lyrics_into`](#echo-lyric-splice-splice_lyrics_into) instead when a
  short echo should print inline on the melody's row.
- Scope: the sheet score only (PDF, SVG preview, LilyPond download, social
  card). Presentation slides, MusicXML, MIDI/MP3 and the web lyrics are
  unchanged.
- Translations inherit the base song's value; an overlay may set it either way
  (`interleave_verse_lyrics = false` turns off a base song's `true`).

---

## Phrase Breaks

OpenPsalm has three phrase break fields that control where lines may wrap in different contexts:

| Field | Lyrics page | Sheet music / slides | Lyric dedup |
|---|---|---|---|
| `phrase_breaks` | breaks here | breaks here | phrase boundary |
| `optional_phrase_breaks` | breaks here | breaks here only if the line is long enough ([threshold](#optional-break-threshold)) | phrase boundary |
| `non_breaking_phrase_breaks` | flows through | flows through | phrase boundary |

Use `phrase_breaks` for breaks that must align with the ends of poetic lines (e.g. the end of "A mighty fortress is our God, a bulwark never failing;"). Use `optional_phrase_breaks` for additional break opportunities that the typesetter may use to optimize line spacing — for example, the mid-phrase caesura after "A mighty fortress is our God,"; these also break the printed lyrics on the song page. Use `non_breaking_phrase_breaks` when a phrase boundary is needed only for cross-voice lyric deduplication (splitting the fingerprinted phrases so a call-and-response echo dedups correctly) without allowing a visual break there.

All three fields share the same `"M:T"` string format and all are optional. The sheet music and slide exporters break lines at every `phrase_breaks` entry and at the `optional_phrase_breaks` entries the [threshold](#optional-break-threshold) selects; all three lists together define the phrase boundaries used for lyric deduplication; the lyrics page breaks lines at the first two lists.

### Non-breaking lyric row resets

`non_breaking_format_resets` lets the sheet-score engraver reuse lyric rows
between voices during a chorus or other passage:

```toml
non_breaking_format_resets = ["9:48", "11:48", "11:64"]
```

The first position enables flexible row allocation for the rest of the score.
Later resets, required/optional phrase boundaries, and chorus/coda entries may
change which voice supplies a row. Ordinary `non_breaking_phrase_breaks` remain
deduplication boundaries; they do not themselves release a row for another voice.
A reset can coexist with a phrase break at the same position. Put this top-level
field after `non_breaking_phrase_breaks` and before `optional_break_threshold_ticks`.

Coordinates use the same authored measures and 64th-note ticks as phrase breaks,
including pickup padding. Bar-end aliases such as `11:64` and `12:0` in 4/4 are
equivalent. The importer checks the effective meter, rejects malformed/out-of-range
coordinates, and sorts and deduplicates the list. A translation inherits an
omitted list, replaces it with its own list, or disables resets with `[]`.
Omission and `[]` retain the original engraving behavior.

Whole words and held syllables retain their alignment across a reset. Distinct
simultaneous text still needs separate rows. The lead melody stays on its lead
row; explicit `splice_lyrics_into` allows an answering voice to borrow a safe gap
in that row. Other responses can share available lower rows at reset boundaries.
The engraver conservatively keeps another row when a word or melisma occupies the
candidate space. A system still needs room for its maximum simultaneous row count.

When verses converge on a shared ending, its response may reuse an idle numbered
row from one of those verses. The row keeps its original stanza number; the
shared response prints once. For example, four verse rows can accommodate a
shared call on the first row and its overlapping response on the second, without
adding a fifth row. With only one verse selected, overlapping call and response
still require two rows. Place the first reset at the shared ending's start;
earlier echoes are spliced independently of that ending.

This field affects PDF, SVG, LilyPond downloads, and social-card scores, including
unphrased scores. It does not change line breaks, optional-break thresholds,
notes, playback, MusicXML, presentation/PPTX slides, or the lyrics page. Check the
rendered score with all voices and with the voice/verse subsets you expect to use.

### Format

Each entry is a string `"M:T"` where:
- **M** — 1-based measure number
- **T** — cumulative tick count within that measure, in 64th-note units (1 tick = 1/64 note)

Common tick values:
| Duration | Ticks |
|---|---|
| Whole note | 64 |
| Half note | 32 |
| Quarter note | 16 |
| Eighth note | 8 |
| 16th note | 4 |
| 32nd note | 2 |
| 64th note | 1 |

A 4/4 measure has 64 ticks total. A 3/4 measure has 48 ticks. A 2/4 measure has 32 ticks.

The break fires after the note that brings cumulative ticks in measure M to exactly T.

### How It Works

When "Phrased Notation" is enabled (on by default in the UI):

- **All regular barlines** receive `\noBreak`, preventing LilyPond from breaking at any arbitrary measure boundary.
- **End-of-measure breaks** (`T = measure_ticks`): the barline is left without `\noBreak`, marking it as a permitted break point.
- **Mid-measure breaks** (`T < measure_ticks`): an invisible barline `\bar "" \break` is inserted after the note at tick T, splitting the measure at the phrase boundary.
- LilyPond's optimizer places line breaks only at these marked positions.

With "Phrased Notation" off, none of these breaks are marked and LilyPond wraps lines on its own.

### Optional Break Threshold

Every `phrase_breaks` entry is a line break in the sheet music and slides. An `optional_phrase_breaks` entry is only a *candidate*: walking through the song, OpenPsalm counts the ticks since the last break it actually took, and takes the candidate only if that count is **at least** the threshold. Taking any break (required or optional) resets the count to zero; skipping a candidate does not, so a later candidate can still be taken.

By default the threshold is calculated: it is the median length of the segments between required breaks (counting the stretch before the first one and after the last one), or four measures when the song has no required breaks. Because of this, changing a required break anywhere in the song can change which optional breaks are taken elsewhere. Set the threshold yourself to stop that:

```toml
phrase_breaks = ["3:40", "5:40", "7:40", "9:40", "13:40"]
optional_phrase_breaks = ["11:40", "15:40"]
optional_break_threshold_ticks = 128
```

- **Units** are the same ticks as phrase-break entries (quarter = 16, eighth = 8, 4/4 bar = 64, 6/8 bar = 48). They are not a measure count, MIDI ticks, or seconds. Leading spacer rests before a pickup are not counted.
- **Equality takes the break.** With `128`, a candidate 127 ticks after the last break is skipped; one at 128 or more is taken.
- **One value for the whole song.** It applies to every candidate; there is no per-section threshold. It measures musical time, not printed width, so it is not a check that a line fits on the page.
- **Must be a positive integer**, written as a top-level key **before the first `[table]`**. Zero, negative, or decimal values stop the import with an error. If the key is placed after a `[parts.X]` header, TOML reads it as a key of that part, and it is ignored with no error: the song stays on the calculated threshold.
- **Translations** inherit the base song's value; a `song_{lang}.toml` may set its own.
- It has no effect when the song has no `optional_phrase_breaks`, and it never changes the lyrics page or lyric deduplication.

### Computing Phrase Breaks

A break at `"M:T"` means: the phrase ends with the note whose cumulative ticks within measure M equal T, and the next phrase begins with the following note.

**Example** — "Jesus Loves Me" in 4/4, 4 quarter notes per measure (each quarter = 16 ticks, so 4 quarters = 64 ticks = end of measure):
```
Measures 1–4:   Je -- sus loves me! This I know,
Measures 5–8:   For the Bi -- ble tells me so.
Measures 9–12:  Lit -- tle ones to Him be -- long;
Measures 13–16: They are weak, but He is strong.
```
Each phrase ends at the barline (tick 64) of its last measure:

`phrase_breaks = ["4:64", "8:64", "12:64"]`

**Example** — A hymn where each phrase ends after 2 quarter notes (tick 32) in a 4/4 measure, leaving a 2-beat pickup into the next phrase:
```
Phrase 1 ends after tick 32 of measure 4 → "4:32"
Phrase 2 ends after tick 32 of measure 7 → "7:32"
```

`phrase_breaks = ["4:32", "7:32"]`

In this case, the exporter inserts `\bar "" \break` at tick 32 of measures 4 and 7, allowing the pickup notes (ticks 33–64) to appear at the start of the next line.

**Example** — A slurred group of 5 eighth notes (5 × 8 = 40 ticks) followed by a rest in 4/4. Breaking at tick 32 would be mid-slur; tick 48 would be after the rest. Tick 40 breaks cleanly after the slur ends:

`"9:40"`

### Songs with a Chorus

Verse and chorus phrase breaks use the **same `phrase_breaks` field** with a unified list of `"M:T"` strings. There is no separate `chorus_phrase_breaks` field. All measure numbers are absolute (relative to the start of the full score).

**Example** — "Jesus Loves Me" with chorus starting at measure 17 (4/4 time, barline breaks at tick 64):
```
Measures 1–4:   Je -- sus loves me! This I know,       (verse phrase 1)
Measures 5–8:   For the Bi -- ble tells me so.          (verse phrase 2)
Measures 9–12:  Lit -- tle ones to Him be -- long;      (verse phrase 3)
Measures 13–16: They are weak, but He is strong.        (verse phrase 4)
Measures 17–20: Yes, Je -- sus loves me! (×3)           (chorus phrase 1)
Measures 21–24: Yes, Je -- sus loves me!                (chorus phrase 2)
Measures 25–28: Yes, Je -- sus loves me!                (chorus phrase 3)
Measures 29–32: The Bi -- ble tells me so.              (chorus phrase 4)
```

`phrase_breaks = ["4:64", "8:64", "12:64", "20:64", "24:64", "28:64"]`

The verse-to-chorus boundary is handled automatically by the exporter using the `@c` chorus marker — no extra entry is needed in `phrase_breaks` for that transition.

---

## Copyright Format

Copyright lines should follow this standard format:

```toml
copyrights = [
  "Lyrics: Howard B. Grose, 1902 (public domain)",
  "Music: Charlotte Alington Barnard as Claribel, 1864 (public domain)",
  "Obtained from the Open Hymnal Project, [year] (public domain)",   # only if from Open Hymnal
  "Arrangement by OpenPsalm, 2026 and released under the CC-BY 4.0 license",
]
```

Rules:
- Select each person's preferred publishing name, the pen name used for that
  contribution, and the common name of the specific tune according to the
  [song style guide](song-style-guide.md#16-author-names-and-tune-credits).
  Give the composer directly when the tune name appears in the title or
  subtitle, the music was written for these words, the tune label is a
  contributor's name or pen name, or no distinct tune name is established.
  Keep the composer's credited pen name. Omit a tune-only subtitle that merely
  names a contributor.
- No trailing periods on individual lines.
- Keep the year and source on the same line as the author, as in
  `"Lyrics: Henry Francis Lyte, 1847 (public domain)"`.
- For public-domain works, include `(public domain)` inline.
- The OpenPsalm arrangement line is always last.
- Lines may embed links with `[text](url)` markup, e.g.
  `"Courtesy of the [Cyber Hymnal™](http://www.hymntime.com/tch)"`. The song
  detail page, feed HTML, score PDF/LilyPond, and presentation PDF/PPTX preserve
  clickable links. MusicXML, the JSON API, search, structured names, and feed
  plain-text fields retain the label only.
- Link an author's credited name using the same syntax, preserving all dates and
  rights wording, e.g. `"Lyrics: [Robert Robinson](/blog/20260409-robert-robinson), 1758 (public domain)"`.
  Use explicit links in each applicable credit, including translation overlays
  that replace the base credits. Existing commentary is independent.
- Destinations may be absolute HTTP/HTTPS URLs or single-slash site-root paths
  such as `/blog/20260815-lo-sanderson`. Downloaded documents and feeds resolve
  local paths against the application's `BASE_URL`. Bare relative paths,
  protocol-relative URLs, non-web schemes, whitespace, and backslashes are
  rejected. Invalid complete links display their label without an anchor.
- This is a small inline-link syntax, not general Markdown: labels cannot nest
  brackets, and literal URL parentheses must be percent-encoded (`%28`, `%29`).
  Incomplete links remain literal text. Verify local blog targets from the
  combined OpenPsalm checkout with `python3 tools/check_credit_links.py`.

---

## Complete Example

```toml
title = "Jesus Loves Me"
copyrights = [
  "Words: Anna B. Warner, 1860 (public domain)",
  "Music: William B. Bradbury, 1862 (public domain)",
  "Obtained from the Open Hymnal Project, 2006 (public domain)",
  "Arrangement by OpenPsalm, 2026 and released under the CC-BY 4.0 license",
]
key_signature = "Eb"
time_sig_numerator = 4
time_sig_denominator = 4
tempo_bpm = 120
verse_count = 3
phrase_breaks = ["4:64", "8:64", "12:64", "20:64", "24:64", "28:64"]
commentary = "<p>Historical or musical notes about this song, displayed on the song detail page. Accepts HTML.</p>"

[parts.Soprano]
choral_type = "soprano"
clef = "treble"
staff_number = 1
notes = """
bes'4 g'4 g'4 f'4 | g'4 bes'4 bes'2 | c''4 c''4 ees''4 c''4 | c''4 bes'4 bes'2 |
bes'4 g'4 g'4 f'4 | g'4 bes'4 bes'2 | c''4 c''4 bes'4 ees'4 | g'4 f'4 ees'2 |
bes'2 g'4 bes'4 | c''4 ees''2. | bes'2 g'4 ees'4 | g'4 f'2. |
bes'2 g'4 bes'4 | c''4 ees''2 c''4 | bes'4 ees'4 g'4. f'8 | ees'1
"""

[lyrics.1]
text = "Je -- sus loves me! This I know, For the Bi -- ble tells me so. Lit -- tle ones to Him be -- long; They are weak, but He is strong."

[lyrics.2]
text = "Je -- sus loves me! He who died Hea -- ven's gate to op -- en wide; He will wash a -- way my sin, Let His lit -- tle child come in."

[lyrics.3]
text = "Je -- sus take this heart of mine; make it pure and whol -- ly Thine. Thou hast bled and died for me, I will hence -- forth live for Thee."

[lyrics.chorus]
text = "Yes, Je -- sus loves me! Yes, Je -- sus loves me! Yes, Je -- sus loves me! The Bi -- ble tells me so."
```

---

## Translations

A song may carry singing translations. The base `song.toml` is the song; each
translation lives beside it as `song_{lang}.toml`, where `{lang}` is a BCP-47
code:

```
162/song.toml       Face to Face with Christ My Savior   (English — the base)
162/song_es.toml    En presencia estar de Cristo          (Spanish)
```

All versions of a song share its directory number, so they share a page id:
`/songs/162` serves the base version and `/songs/162/es` the Spanish one. The
song page shows a language switcher whenever more than one exists.

The base file's language is `en` unless it says otherwise with a top-level
`language = "es"` — so a Spanish-origin hymn can carry an English translation
in `song_en.toml`.

### Translation files are overlays

A `song_{lang}.toml` states **only what differs**. Everything it leaves out —
the tune, key, tempo, time signature, phrase breaks, verse count, and every
`[parts.*]` — is inherited from `song.toml`. This is what keeps a later fix to
the base notation from silently leaving the translations wrong.

Most translations are lyrics-only and look like this in full:

```toml
title = "En presencia estar de Cristo"
copyrights = [
  "Letra: Carrie E. Breck, 1898 (dominio público)",
  "Traducción: Vicente Mendoza, 1905 (dominio público)",
  "Música: Grant Colfax Tullar, 1898 (dominio público)",
  "Arreglo de OpenPsalm, 2026, publicado bajo la licencia CC-BY 4.0",
]

[lyrics.1]
text = "En pre -- sen -- cia‿es -- tar de Cris -- to, …"

[lyrics.chorus]
text = "¡Ca -- ra‿a ca -- ra‿es -- pe -- ro ver -- le, …"
```

**Write the `copyrights` block in the translation's own language.** The page is
in Spanish, so its credits are too — `Letra:`, `Música:`, `Traducción:`,
`(dominio público)`. Keep personal names and any separately credited tune name
in their established forms. Here ‘Face to Face’ already appears in the base
song's title, so both editions credit Grant Colfax Tullar directly.

| Construct | Rule |
|---|---|
| Top-level scalar/array (`title`, `subtitle`, `headnote`, `key_signature`, `tempo_bpm`, `verse_count`, `default_verses`, `phrase_breaks`, `commentary`, `converge_verses`, `interleave_verse_lyrics`, `active`, …) | Present → **replaces** the inherited value. Absent → inherited. |
| `copyrights` | Replaces the whole list. A translation should always set this: the credits are written in the translation's language, and the translator line belongs beside the original lyricist rather than appended at the end. |
| `[parts.X]` | **Field-wise merge** with the base part `X`, so `notes = """…"""` alone overrides the notation and keeps `clef`, `choral_type`, `staff_number`. |
| `[parts.X]` not in the base | Added as a new part; must be complete. |
| Base part not mentioned | Inherited unchanged. |
| `[parts.X.lyrics]` | Defining **any** entry replaces that part's *entire* lyric map. |
| `[lyrics.*]` | Defining **any** entry replaces the *entire* global lyric map. |
| `[[time_sig_changes]]` | Replaces the whole array. |

Lyric maps replace wholesale rather than merging verse by verse on purpose: a
per-verse merge would let a translation supply verses 1–2 and silently inherit
the base language's verses 3–4, producing a half-translated page.

`active = false` is read per file, so a draft translation can sit beside a
published song.

### Overriding notes

Override a part's `notes` when the translation genuinely does not fit the
original rhythm — a line that needs one more syllable than the tune has notes.
Split the note in the part(s) that carry the syllable and leave the others
alone:

```toml
# The Spanish line has one syllable more than the English at measure 3.
[parts.Soprano]
notes = """
… | c''4. bes'8 a'8 g'8 f'8 g'8 | f'2 f'2 | …
"""
```

The merged result is validated exactly like a base file: every bar must fill
its meter, counting time sustained into an explicit `=` bar, and every verse must fill each lyric onset’s capacity (one normally, N for a breve `@N`) in
every part. A mismatched syllable count is the most common authoring error in a
translation and the seeder rejects it by name.

### Elisions (synalepha)

A single authored syllable token cannot contain whitespace. When
two words are sung on one note, as Spanish synalepha constantly requires, join
them with an **undertie** `‿` (U+203F), the standard engraving mark for an
elision:

```
"En pre -- sen -- cia‿es -- tar de Cris -- to,"
```

`presencia estar` is five syllables of text but four notes: `cia‿es` is one
slot. The score prints the undertie; the lyrics page and the search index
expand it back to a space, so the poem reads "En presencia estar de Cristo" and
a search for "cara a cara" matches.

### Registering a language

A `song_{lang}.toml` whose code is not in the language registry is a hard seed
error, not a skip — so a translation can never sit silently unimported. Add new
codes to `LANGUAGES` in `src/i18n.rs` (OpenPsalm side), appending only: the
`ordinal` values are part of every translation row's database identity and must
never be reused or renumbered.

---

## Alternate Melodies

Some hymns are sung to more than one tune. The base `song.toml` holds the words
with their default melody; each other melody lives beside it as
`tune_{slug}.toml`:

```
66/song.toml                 Behold the Saviour at the Door   (Holley, the default)
66/tune_st-catherine.toml    the same words to St. Catherine
```

`/songs/66` serves the default and `/songs/66/tune/st-catherine` the alternate.
The song page shows a Melody menu whenever more than one exists. The slug is part
of the page address, so do not rename it once published. Use lowercase letters,
digits and single hyphens.

Group songs only when their words are the same. A different selection of verses or
a rewritten text is a separate song.

### A melody file supplies all of its music

A translation inherits the music and replaces the words. A melody does the
reverse: it inherits the **words**, and states everything else itself.

```toml
tune_name = "St. Catherine"
tune_number = 1
subtitle = "St. Catherine"
copyrights = [
  "Lyrics: Joseph Grigg, 1765 (public domain)",
  "Music: Henri F. Hemy, 1864; arr. by James G. Walton, 1874 (public domain)",
  "Arrangement by OpenPsalm, 2026 and released under the CC-BY 4.0 license",
]
key_signature = "Ab"
time_sig_numerator = 3
time_sig_denominator = 4
tempo_bpm = 96
phrase_breaks = ["4:48", "8:48", "12:48", "16:48", "20:48", "24:48"]

[parts.Soprano]
# … every part, complete …

[lyrics.chorus]
text = "O -- pen the door: He'll en -- ter in, And sup with you, and you with Him."
```

| Construct | Rule |
|---|---|
| `tune_name`, `tune_number`, `copyrights`, `time_sig_numerator`, `time_sig_denominator` | Required. |
| `title`, `headnote`, `active` | Inherited unless stated. |
| `[lyrics.*]` | Inherited, and merged **one section at a time**: a section stated here replaces that section only. |
| `verse_count`, `default_verses` | Inherited unless stated. |
| `inherit_lyrics = false` | No lyrics, `verse_count` or `default_verses` are inherited. Use it when the tune divides the words differently, such as three long verses instead of six short ones. |
| `language` | Not allowed. A melody is in its song's language. |
| `[parts.*]`, including their `lyrics` | Never inherited. |
| `subtitle`, `key_signature`, `tempo_bpm`, `[[time_sig_changes]]`, every phrase break and layout setting, `commentary` | Never inherited, so state them or the default applies. |

State a lyric section only where the words or their syllables really differ.
Otherwise a later correction to `song.toml` will not reach this melody.

`tune_number` orders the menu and is part of the melody's database identity.
Number the first alternate `1` and count up; never reuse or change a number. It
is a seed error for two files of one song to share a number, for a required field
to be missing, or for the `song.toml` beside a melody file to have no
`tune_name`.

A melody file cannot carry a translation of its own; translations use the default
melody.

---

## Seeding and Database

Songs are seeded on startup from `songs/{N}/song.toml`, plus any
`songs/{N}/song_{lang}.toml` translations and `songs/{N}/tune_{slug}.toml`
melodies, if that (song directory, language, melody) has not already been imported. To re-seed after changes to a TOML (including `phrase_breaks`, `optional_phrase_breaks`, or `optional_break_threshold_ticks`), clear the songs table and restart:

**SQLite (local dev):**
```bash
rm openpsalm.db && cargo run
```

**PostgreSQL (production):**
```sql
TRUNCATE songs CASCADE;
```
Then restart the service.
