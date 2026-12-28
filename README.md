# abrsm-rcm-violin-scale-tempos

A small open-source JSON and CSV dataset comparing ABRSM (Initial Grade to Grade 8) and RCM (Preparatory to Level 8) violin scale and arpeggio exam requirements. Each entry lists representative keys, octave ranges, bowing patterns, and minimum tempo guidelines.

## Milestone Preview

The tempos below are approximate quarter-note (q) guidelines for scales unless noted otherwise. Check the `notes` field in the dataset for details.

| Stage | ABRSM | RCM |
| :--- | :--- | :--- |
| Entry | **Initial Grade**: 1 oct (D, A major; E minor), approx. q = 54 | **Preparatory**: 1 oct (D, A major), approx. q = 60 |
| Early | **Grade 1**: 1-2 oct (adds 2-oct G major), approx. q = 60 | **Level 1**: 1-2 oct (adds 2-oct G major), approx. q = 69 |
| Lower Intermediate | **Grade 3**: 2 oct with shifting, approx. q = 72 | **Level 3**: 2 oct (major, harmonic/melodic minor), approx. q = 80 |
| Intermediate | **Grade 5**: introduces 3 oct (G, A major/minor), approx. q = 84 | **Level 5**: introduces 3 oct (G major), approx. q = 76 |
| Advanced | **Grade 8**: 3 oct (Ab/G#, C, Db/C#, Eb, E), approx. q = 112 | **Level 8**: 2-3 oct (D, Eb 3 oct; F, F# 2 oct), approx. q = 100-112 |

## Files and Fields

### `data/abrsm_rcm_violin_scales.json`

Contains a top-level `metadata` object (syllabus reference year `2026`, board summaries, tempo note, and disclaimer) and a `requirements` array. Each entry includes:

- `board`: Exam board (`ABRSM` or `RCM`).
- `grade_level`: Grade or level label (e.g. `Initial Grade`, `Grade 1`, `Preparatory`, `Level 1`).
- `type`: `scale` or `arpeggio`.
- `keys_major`: Representative major keys for that entry.
- `keys_minor`: Representative minor keys for that entry.
- `octaves`: Octave span (`1`, `2`, or `3`).
- `min_tempo_bpm`: Minimum tempo guideline in beats per minute.
- `beat_unit`: Metronome pulse unit (`quarter` or `eighth`).
- `bowing`: Basic bowing and rhythm pattern (e.g. `separate bows, even notes` or `slurred 2 per bow`).
- `notes`: Exam notes, minor-form guidance, and `approx.` tags where tempos are estimates rather than printed syllabus markings.

### `data/abrsm_rcm_violin_scales.csv`

Flattened version of the same dataset, one row per key:

`board,grade_level,type,key,octaves,min_tempo_bpm,beat_unit,bowing,notes`

The `key` column combines tonic and mode (e.g. `D major`, `E minor`). All other columns match the JSON fields above.

## Disclaimer

Verify final exam requirements against the official ABRSM and RCM syllabus booklets.

## Related Practice Tools

Free tools on Hatsing for working through these scales and tempos:

- [ABRSM vs. RCM Violin Exams Comparison](https://hatsing.com/guides/abrsm-vs-rcm-exam-guide/)
- [Interactive Violin Scales & Arpeggios Library](https://hatsing.com/violin-scales/)
- [Free Online Violin Metronome](https://hatsing.com/metronome/)

## License

Released under the [MIT License](LICENSE).