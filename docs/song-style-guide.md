# OpenPsalm Song Style Guide

This is the **prescriptive standard** for writing and importing songs. It defines which notation construct to use in each situation so the catalog stays consistent going forward. For the *syntax* of each construct, see [song-toml-format.md](song-toml-format.md); this document is about *choosing correctly* between them.

The rules below are not arbitrary engraving taste — most markings in OpenPsalm carry semantics beyond their printed appearance. Keep this table in mind; the rest of the guide follows from it.

| Marking | Printed effect | Lyric-slot effect | Playback effect |
|---|---|---|---|
| Slur `(` `)` | curved line | notes after the slur start share its syllable | none |
| Beam `[` `]` | joined flags | **same as a slur** — the group takes one syllable | none |
| Dashed slur `-(` `-)` | dashed curve | **none** — every note keeps its own slot | none |
| Tie `~` | tie arc | continuation note takes no syllable | one sustained note |
| Fermata `!` | fermata sign (deduped per staff) | none | none |
| Dynamic `%f` … | marking above top staff (deduped in voice order) | none | sets velocity **for that part's track only** |
| Hairpin `\<` `\>` `\!` | hairpin (deduped in voice order) | none | velocity ramp **for that part's track only** |
| Dedup offset `/±N` | none | none (affects dedup fingerprint only) | none |

---

## 1. Melismas (several notes, one syllable)

A melisma is any group of consecutive notes sung on a single syllable. Every melisma must be marked — an unmarked group will greedily consume one syllable per note and desynchronize the lyrics.

**Rules:**

1. **Melisma of only eighth notes or shorter → beam it**, first note `[`, last note `]`. No slur is needed; under `\autoBeamOff` the beam itself is the melisma sign, as in traditional vocal engraving.
   ```
   d'8[ e'8]            ← two-note melisma, beamed
   e'16[ f'16 g'16]     ← three-note melisma, beamed
   ```
2. **Melisma containing a quarter note or longer → slur it**, first note `(`, last note `)`.
   ```
   d'4( e'4)            ← quarter-note melisma, slurred
   ```
3. **Mixed values → slur the whole melisma, and additionally beam any run of eighths/sixteenths inside it.**
   ```
   g'4( a'8[ g'8])      ← slur spans all three; the eighths are also beamed
   ```
4. **A melisma never crosses a barline with a beam.** If it must continue into the next measure, carry it with the slur (or a tie if the pitch repeats).

**Never:**

- **Never beam notes that carry different syllables.** Instrumental-style "beam by beat" is prohibited: in OpenPsalm a beam *is* a melisma, so beat-beaming two syllables together silently drops one. This is the single most important rule in this guide — when in doubt, don't bar.
- Never slur two notes of the *same pitch* meant as one continuous sound — that is a tie (§3).
- Never mark a single note with both `(` and `)` pointlessly; a one-note group is not a melisma.

## 2. Dashed slurs (verse-dependent melismas)

When the verses *disagree* — one verse sings two syllables on a note pair where another verse melismas through — use a **dashed slur** `-(` `-)` and give every note its own lyric slot. Verses that melisma fill the extra slot with the placeholder syllable `_`:

```
notes  = "... d'8-( e'8-) ..."

[lyrics.1]
text = "... ev -- ery ..."     ← two syllables, one per note
[lyrics.2]
text = "... all _ ..."         ← melisma: second slot is a placeholder
```

**Rules:**

1. Dashed slurs are **only** for genuine verse conflicts. If *every* verse melismas the same notes, use a regular slur or beam (§1) — never a dashed slur with `_` in all verses.
2. The `_` placeholder must sit in exactly the slot the melisma passes through, so every verse has the same syllable count.
3. Do not beam a dashed-slur group; the dashed slur must remain the only marking so each note keeps its slot.

## 3. Ties

Use a tie `~` when the **same pitch** is sustained across a notation boundary (a barline, or where a single longer value can't be written, e.g. dotted figures across beats):

```
g'2~ | g'4 ...      ← one sound held across the barline
```

**Rules:**

1. Tie only identical pitches. Different pitches on one syllable are a melisma (§1), never a tie.
2. Repeated same-pitch notes that are *re-articulated* (each with its own syllable) get neither tie nor slur.
3. The tied-to note takes no lyric slot — do not put a syllable on it.
4. A rest breaks a tie chain; never write a tie into a rest.
5. Prefer a single dotted value inside a measure over a tie where the meter allows it (`g'4.` not `g'4~ g'8`); use ties only where the value or the barline forces them.

## 4. Barlines and measures

1. Every measure is explicit, separated by ` | `, and must sum **exactly** to the time signature's tick count (64ths: quarter = 16). Count time sustained into each explicit `=` bar of a whole-bar breve (§15).
2. **Anacrusis (pickup):** pad the front of measure 1 with spacers so it is full: `s2. d'4 |` in 4/4. Never write a short pickup measure.
3. **Repeats are unrolled.** There is no repeat syntax; write the music out in full and let verse lyrics carry the repetition.
4. Mid-song meter changes use `time_sig_changes`; never fake them with over/under-full measures.
5. All parts must have the same measure count and the same per-measure tick totals.

## 5. Dynamics, hairpins, and tempo

1. **Dynamics and hairpins go on *every* part**, at the same musical moment with the same value. Playback velocity is computed per track, so a `%f` written only on the soprano leaves alto/tenor/bass at default volume. The print exporters dedup automatically (SATB: soprano > alto > tenor > bass; TTBB: tenor1 > tenor2 > baritone > bass), so the marking is engraved once.
2. Every hairpin `\<` or `\>` must be terminated with `\!` (or superseded by an explicit dynamic) — on every part that opened one.
3. **Tempo marks (`\rit`, `\accel`, `\allegro`, `\atempo`, …) go on the arrangement’s lead part only (Soprano in SATB, Tenor1 in TTBB, first surviving role when absent)**. End a gradual span with `\spanend` on the last covered note. They are song-level, not per-voice.
4. **A verse/refrain tempo contrast is one step mark** (`\allegro`, `\andante`, …) on the refrain's first lead note, with no `\spanend`. Write the matching dynamics on every part as usual. Use a step mark only where the source prints a tempo word or the maintainer asks for one; do not infer tempo changes.
5. **Write each dynamic after the note's other suffixes** (`f'8(%f`, `bes4@c%f`, `c''4!%p`). Anything after the `%` except one tempo mark and one hairpin becomes part of the dynamic's name, and that marker is lost.

## 6. Fermatas, staccatos, and accents

1. Mark a held/detached/accented moment on **every voice** that sounds at that moment (`g'2!` in all four parts; likewise `-.`, `^`, and `^^`). Use the same mark on every voice — do not write `^` in one part and `^^` in another for the same moment; they dedup separately and both will engrave. Per-staff dedup engraves it once above the top staff and once below the bottom staff.
2. Fermatas, accents, and marcatos are engraving-only — they do not lengthen MIDI playback or change velocity. Do not compensate with longer note values or a stray `%f`; write the notation as sung from the page.

## 7. Parts, chords, and divisi

1. SATB uses soprano, alto, tenor, bass: S+A on staff 1 (treble), T+B on staff 2 (bass). TTBB uses tenor1, tenor2, baritone, bass: T1+T2 on staff 1 (`treble_8`: read as treble, sung an octave lower; the page's "Use tenor clef" option switches it to the C clef), Baritone+Bass on staff 2 (bass). Song 369 is the TTBB example. Roles come from `choral_type`, never inferred pitch height. Store absolute sounding pitches (`c` = C3); no clef-triggered octave shift is applied. See the format reference for exact filters and supported clefs.
2. Use chord notation `<c' e'>4` only for true divisi *within* one part. Never encode two independent voices as a chord stream — give them separate parts.
3. In a chord, the first pitch is the primary voice and carries the lyric.
4. **Extra voices get extra parts, not chords.** When an arrangement has more than one voice of a type (e.g. a second bass line answering the choir), add a numbered part (`[parts.Bass2]`) with the same `choral_type` so export filters treat the voices together. Put it on its own staff (`staff_number = 3`) when it is rhythmically independent, or share a staff when it pairs with another voice. A part that only sings some sections fills the rest with spacers (`s1.`), never rests, and marks its first sung event with `@c`/`@e` as usual — song 103 ("Pray All The Time") is the reference example.

5. **Small notes are optional, so they are never the main line.** When a plate prints a run in small noteheads beside a full-size note, write the full-size note in `notes` and the run in that part's `small_notes` (see the format reference). Slur the run when it is sung on one syllable, even if the plate leaves the slur out. Song 1283 bar 8 is the reference example.

## 8. Lyric-slot bookkeeping

1. Every verse (and the chorus/coda) of a part must fill its lyric capacities: one syllable per ordinary onset, N syllables for a reciting breve with `@N` (§15). Balance verse-dependent melismas with `_` placeholders (§2); placeholders cannot occur inside a recitation.
2. When a voice sings the *same words* as another voice but rhythmically offset (e.g. a tenor eighth-note pickup), add a dedup tick offset (`f8/-24`) so the phrase dedups against the other voices. Never use `/±N` to paper over an actually-wrong rhythm.
3. Use per-part `[parts.X.lyrics.N]` only when a part truly sings different words/timing (call-and-response); otherwise share the global `[lyrics.N]`.

## 9. Phrase breaks

1. `phrase_breaks` — **required** at the end of every poetic line. These define both the printed line breaks and the lyrics-page line breaks.
2. `optional_phrase_breaks` — at mid-line caesuras where the typesetter *may* break if a line runs long. Prefer adding these generously on long lines rather than forcing awkward required breaks.
3. `non_breaking_phrase_breaks` — only to split dedup fingerprints (call-and-response echoes) where no visual break is ever acceptable.
4. `non_breaking_format_resets` — opt in to reusing printed lyric rows between
   voices after the first marker. Use it for choruses with alternating responses
   when fingerprint boundaries alone leave unnecessary rows. It never creates a
   line break; retain every poetic line end in `phrase_breaks`. Keep whole words
   and held syllables readable, verify voice subsets, and remove redundant dedup
   seams only after comparing renders. Translations may use `[]` to clear an
   inherited list. This applies to PDF/SVG/LilyPond/social scores, not slides or
   prose lyrics. See [the format reference](song-toml-format.md#non-breaking-lyric-row-resets).
4. Never place any break inside a melisma; prefer the tick just after a slur/beam group ends.

## 10. Chorus and coda

1. Mark the chorus start with `@c` on its **first event — including a leading rest** (`r8@c r4 | …`), so pickup rests land on the chorus slide, not the verse slide.
2. Chorus text goes in `[lyrics.chorus]`; it must not be duplicated into the numbered verses.
3. A coda (sung once, after the last verse/chorus) starts at `@e` with text in `[lyrics.coda]`.

## 11. Lyric text style

1. Syllables within a word are separated by ` -- ` (space, two hyphens, space); words by single spaces.
2. Punctuation attaches to the syllable it follows (`know,` `so.`); keep the source hymnal's punctuation and capitalization (capital at each poetic line start), except as required by rule 3.
3. **Nouns and pronouns referring to Deity are capitalized**, even where the source prints them lowercase. This covers names and titles (`God`, `Lord`, `Jesus`, `Christ`, `Savior`, `Redeemer`, `Father`, `Son`, `Holy Spirit`, `Lamb`, `King`, `Almighty`) and every pronoun standing for Him (`He`, `Him`, `His`, `Himself`, `Thee`, `Thou`, `Thy`, `Thine`, `Who` when its antecedent is Deity). Capitalize the syllable that carries the letter: a word split across slots is written `Sav -- ior`, `Je -- sus`, `Al -- might -- y`. The same applies to translations (`Dios`, `Señor`, `Él`, `Su`). Words that merely describe rather than name Him stay lowercase (`the love of God`, `a lamb led to slaughter`), as do pronouns whose antecedent is the singer or the church.
4. Do not encode line breaks in the text — line structure comes from `phrase_breaks` (§9).

## 12. Converged call-and-response verses

Some gospel songs converge mid-verse: certain poetic lines are **identical in
every stanza** and the engraving prints them once (the shared text continues on
the verse-1 row; rows 2/3 simply end), often with tenor/bass answering on
different words. Song 101 ("He Bore It All") is the reference example — lines
1/3 of each verse are verse-specific, lines 2/4 are a shared call (S/A) against
a shared response (T/B). Recipe:

1. **Never paste the shared line into each `[lyrics.N]`.** Write it once as a
   shared section `[lyrics.sN]` and splice it with `@sN` (see
   [song-toml-format.md](song-toml-format.md#converged-verses-shared-lyric-sections)).
   The verbatim repetition the print collapse keys off is generated at import,
   so a typo can never silently break the convergence.
2. **T/B response lines are `sN` overrides, not per-part verse copies.** Define
   only `[parts.Tenor.lyrics.sN]` / `[parts.Bass.lyrics.sN]` (and the per-part
   chorus): the parts inherit the global verse texts, and the inherited `@sN`
   references expand to the response. The response must consume exactly as many
   lyric slots as the part has notes in that span.
3. **Make the shared line's seams phrase boundaries** (§9) — usually they are
   poetic line ends and belong in `phrase_breaks` anyway. Without a boundary at
   the seam, the verse-specific text and the shared text land in one phrase,
   which differs per verse and never converges.
4. **Echo rhythms that carry the same words need `/±N`** (§8.2): when the bass
   answers on the beat where the tenor echoes off it, offset the bass notes'
   dedup fingerprints (e.g. `e4/+24`) so the single printed response row serves
   both voices.
5. **Do not use `suppress_verses`** for this pattern — suppression hides whole
   rows per part and would also hide the verse-specific lines. Convergence,
   not suppression, produces the print-once behavior.
6. **Verify the layout matrix:** full SATB (one call stack + one response row),
   S+A only (response disappears with its staff), T+B only (verse text and
   response both print), presentation slides (every verse slide shows the
   shared lines in full — convergence is PDF-only), and the web poem (all
   lines in every verse).

### Interleaved verse/response rows

When every verse has its own answering line (lead holds while the other
voices reply with different words per verse), set
`interleave_verse_lyrics = true` so each response prints directly under its
own verse — see song 710. Keep each part's lyrics complete (the words that
voice actually sings); the flag only reorders printed rows. Export a few voice
subsets (soprano alone, tenor/bass, bass alone) to confirm the responses stay
complete when the lead is absent.

## 13. Engraving defaults

These are renderer defaults, not per-song choices; every example or score image published for OpenPsalm (blog figures included) must follow them:

1. **Time signatures are always printed numerically** — `4/4` and `2/2` as numbers, never the common-time `C` or cut-time `¢` symbols.
2. **Aiken shape noteheads are the default.** Every score renders with shape notes unless the user explicitly opts out (`shape_notes=false` on the export endpoints). Round-notehead output is the exception, not the house style.

## 14. TOML organization

Follow the [canonical file organization](song-toml-format.md#canonical-file-organization)
in the format reference, including its exact field order:

1. Put all song-level fields before any table: title and optional metadata
   (subtitle, then headnote), copyrights, musical settings, verse settings, the three adjacent phrase-break
   fields, optional break threshold, commentary, and verse convergence. Omit an
   empty `subtitle` or `headnote`. A dedication, inscription, source line or
   epigraph printed with the title goes in `headnote`, verbatim, never in
   `commentary`.
2. Put `[[time_sig_changes]]` entries next, followed by **all** `[parts.Name]`
   definitions in voice order (SATB or TTBB as appropriate). Put each part's
   role, clef, staff, and lyric-control fields before its `notes`.
3. Group lyrics **by section**, after the part definitions. Write the default
   `[lyrics.KEY]`, then that section's `[parts.Name.lyrics.KEY]` overrides in
   voice order, then move to the next section. Use numbered verses in numeric
   order, then chorus, coda, and shared `sN` sections in numeric order. An
   override with no global default still goes in its section's position.
4. Keep one blank line between tables. Use OpenPsalmEditor's
   **Source ▸ Standardize TOML** to apply this order to an existing file,
   review the result, and Save. Ordinary saves preserve authored order;
   standardization preserves comments and value formatting while removing
   empty subtitles. Apply the same organization to translation overlays without
   copying inherited fields into them.
5. When a hymn is already in the catalog with the same words and another tune, add
   the tune as `tune_{slug}.toml` in that song's directory instead of as a new
   song (see [Alternate Melodies](song-toml-format.md#alternate-melodies)). The
   default in `song.toml` is the melody most often sung today. Name melodies by
   their hymnal tune name, or by the composer when the tune has none. Do not link
   the versions to each other in `commentary`; the Melody menu does that.

---

## 15. Reciting breves

Use `b'0@7` for a printed breve carrying seven source syllables. Use
`b'0*1/2@7` to keep the glyph but give it four quarter-note beats. Choose the
timing editorially, keep the printed meter, and fill every measure using scaled
time. Do not expand a recitation into repeated ordinary notes just to attach
words. The count describes text allocation; playback sustains one pitch.

Keep ` -- ` syllabification in the source lyrics. Grouping joins words once at
import and preserves joins into the cadence (`for -- ev -- er`, `Hal -- le --
lu -- jah`). This is distinct from a melisma (one syllable across notes), a tie
(sustaining a syllable), and an undertie elision (one source token). All verses
share the same counts. Translations may override a part's notes/counts.

Recitations with N > 1 must have independent onsets, without ties, slurs,
dashed slurs, beams, or consumed `_` placeholders. Keep the whole group on one
system/slide and in one section. A breve can fill one measure or span whole bars. Break at its end, never inside it;
split overlong text into additional reciting notes. Phrase coordinates use
scaled time: unscaled breve = 128 ticks, half-scaled breve = 64 ticks.

Check [the full syntax and precision limits](song-toml-format.md#breves-and-recitations)
before authoring factors. Review the Aiken hollow shapes with their breve side
strokes, grouped-text spacing, both staves, and cadence alignment in PDF and
slides. In song 894 the plate's whole-note reciting tone is timed editorially
as one eight-beat breve, `g'0@12 | =`, across two 4/4 bars. Song 839 rebars
its first three 4/2 recitations in 4/4. Run `audit_style.py`, `check_measures.py`,
and `debug_lyrics.py`, then import into an isolated database and check all exports.
The sibling OpenPsalmEditor and external sight-singing notation need their own
support; do not assume they preserve the new source notation.

## 16. Author names and tune credits

Use one **preferred name per person** in every lyric, music, translation,
adaptation, and arrangement credit, including translation overlays. Prefer the
personal byline that occurs most often across independent hymnals and editions
of that person's work. A familiar given name or initials can be the best choice, as
with **Fanny J. Crosby** and **L. O. Sanderson**. When no distinctive
publishing form is established, use the person's documented full name.
Keep initials spaced and punctuated. Retain diacritics and identifying
suffixes, and use the same spelling in every role.

Check the byline for the particular text or tune, then compare other hymnals,
a biographical reference, and credits already in the catalog. When two forms
are equally well attested, keep the established catalog form. Use dates and
publication history to distinguish people who share initials or a surname.
Treat ordinary initials, nicknames, and maiden or married forms as variants
once the identity is established. Preserve a significant source spelling in a
TOML comment. If only initials or an unidentified pen name are documented,
credit them as printed. Preserve any uncertainty expressed in the source.

When someone **published this contribution under a documented pseudonym**,
write `Preferred Name as Pseudonym`. Use the established spelling of the pen
name wherever it occurs. Check words and music separately, even when one
person wrote both. For a linked biography, link the preferred name and put
`as Pseudonym` after the link. Song 864 credits the lyrics to Daniel Webster
Whittle as El Nathan. Song 876 shows how the bylines can differ in one hymn.

```toml
  "Lyrics: Edmund Simon Lorenz as E. D. Mund, 1883 (public domain)",
  "Music: Edmund Simon Lorenz, 1883 (public domain)",
```

Start the music credit with the musician's preferred name. Add `as Pseudonym`
when the musician signed this setting under a pen name, then give the date
and rights. For a distinct, independently established melody used for these
words, write `Music: 'Tune Name' by Preferred Name`. When its composer signed
under a pen name, write `Music: 'Tune Name' by Preferred Name as Pseudonym`.

Give the musician directly when any of the following applies.

- The tune name is the song title or subtitle, or is already contained in
  either one. Allow for spelling, punctuation, and capitalization. Keep the
  printed song title and any alternate title for the words. In song 132,
  ‘Buried with Christ’ is the subtitle of ‘A New Creature’, so the music
  credit begins with L. O. Sanderson.
- The composer wrote the music expressly for this text. This applies even
  when a tune index gives the setting a distinctive name or later hymnals
  use it for other words. ‘Silent Night’ (1631) credits Franz X. Gruber
  directly. ‘The Wanderer No More Will Roam’ (112) credits ‘Stille Nacht’
  by Gruber because it sets different words to that existing melody.
- The tune label names someone who contributed words or music to the setting.
  This includes a surname such as ‘Sanderson’, a pen name such as ‘Leoni’,
  or a description such as ‘Troyte’s Chant No. 1’. Omit a subtitle that
  serves only as this tune label. Keep an identifying chant number or a printed
  tune direction in a source comment when it helps identify the score.
  When a catalog adds the composer's name in parentheses to distinguish
  tunes with the same title, use the documented title on its own, as in
  `Music: 'Love Divine' by George F. Le Jeune` (348).

Check a score, tune index, or documented use of the same melody to establish
the tune's common name and its relationship to the text. A bracketed first
line in an index alone cannot establish a tune name. If the evidence does
not establish a distinct tune to credit, give the musician directly. Record
a historically useful tune name or source detail in a TOML comment. Apply
the same decision to translations of the hymn.

| Evidence | Credit as it appears in the song |
|---|---|
| Composer's surname used as the tune label (88) | `Music: [L. O. Sanderson](/blog/20260815-lo-sanderson), 1935, renewed 1963` |
| Composer's surname used as the tune label, music signed as Claribel (352) | `Music: Charlotte Alington Barnard as Claribel, 1864 (public domain)` |
| Tune named in the subtitle (132) | `Music: [L. O. Sanderson](/blog/20260815-lo-sanderson), 1935` |
| Music composed for the words (864) | `Music: James McGranahan, 1883 (public domain)` |
| Same pen name for words and music, ‘Whispering Hope’ in the subtitle (962) | `Lyrics and Music: Septimus Winner as Alice Hawthorne, 1868 (public domain)` |
| Traditional melody indexed under the transcriber's stage name (975) | `Music: Hebrew melody, transcribed by Meyer Lyon as Leoni, 1770 (public domain)` |

‘List to the Voice’ in *Precious Hymns* sets new words to the melody of
‘Whispering Hope’. Its music credit would read
`Music: 'Whispering Hope' by Septimus Winner as Alice Hawthorne, 1868 (public domain)`.
The hymnal credits B. B. McKinney separately for the arrangement.
[1938 hymnal entry](https://hymnary.org/hymn/PH1938/140) and [original sheet music record](https://manuscripts.truman.edu/repositories/2/archival_objects/58955).

Use separate lyric and music lines when giving a tune name, or when the
bylines, dates, or rights differ. A combined `Lyrics and Music` line works
when both credits are identical and the quoted tune name is omitted. For a
traditional tune or a tune known only from a collection, credit the tradition
or collection and identify any documented arranger in that role. Translate
the role labels and connecting words in overlays (Spanish `Música`, `de`,
`como`), and keep the same personal names, tune names, and link destinations.

## Import checklist

- For recitations, verify every verse against the authored `@N` capacities,
  exact scaled measure sums, joins into the cadence, and all four voice pitches
  in the scan. Check the time signature, breve bars, and phrase text in the
  rendered score and slides. Keep source syllabification authoritative.

Before committing a new `song.toml`:

- [ ] Use each person's preferred name and the pen name documented for each role. Check the tune label against the song headings, contributors' names, and origin of the setting (§16).
- [ ] Fields and sections follow canonical order (§14); each default lyric section is followed by its voice overrides; no empty subtitle
- [ ] Roles and clefs match the source; shared staves agree on clef; TTBB is not labeled SATB
- [ ] Every measure in every part sums to the time signature (parser will rebar/reject otherwise)
- [ ] Pickup padded with spacers; repeats unrolled
- [ ] Every melisma beamed (all short values) or slurred (contains quarter+); no beat-beaming anywhere
- [ ] Verse-conflicting melismas use dashed slurs + `_` placeholders
- [ ] Same-pitch sustains tied, not slurred; no syllable on tied-to notes
- [ ] Syllable count per verse = lyric slots per part, for every part
- [ ] Dynamics/hairpins duplicated on all parts, each dynamic written after the note's other suffixes; tempo marks on the arrangement’s lead only
- [ ] Fermatas/staccatos/accents on every sounding voice
- [ ] `@c` on the chorus's first event (rest included); `@e` for a coda
- [ ] `phrase_breaks` at every poetic line end; optional breaks at caesuras
- [ ] Nouns and pronouns referring to Deity capitalized in every verse and every translation (§11.3)
- [ ] Lines identical in every verse written once as `[lyrics.sN]` shared sections (§12), never pasted per verse
- [ ] Render the PDF and play the MIDI: lyrics aligned, no swallowed syllables, all voices audible at intended volume
