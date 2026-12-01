# Examples

No complete example `.batest` archives are included yet.

Unpacked examples (JSON documents only, without audio files):

- [`track-variants/`](track-variants/): a test set comparing two
  microphones (KM 184, CC 8), each recorded at 80 mm and 160 mm. It
  uses `itemIndex`, `trackOption: "distance"`, `distanceMm`,
  `highPass`, and `polarPattern` (new in v2.7). Its audio files are
  not included, so it cannot be played.
- [`original-track/`](original-track/): a test set comparing two
  compressors on the same dry drum recording, with the unprocessed
  recording as `originalTrack` (new in v2.9). Test 1 is an A/B test
  with `mode: "blend"` and loudness matching to the original
  (`reference: "original"`). Test 2 is a Rating test with
  `mode: "switch"` that references the same original file. Test 1's
  original carries a `notes` value (new in v2.10); test 2's original
  has no note and omits the key. The dry recording is an ORTF drum
  overhead pair: both originals carry `stereoTechnique: "ortf"` (new
  in v2.11), as do test 1's compared tracks; test 2's tracks omit the
  key, since they do not inherit it from the original. Its audio files
  are not included, so it cannot be played.
- [`stereo-technique/`](stereo-technique/): a test set of stereo
  piano recordings using `stereoTechnique` (new in v2.11). Test 1 is
  an A/B test of two ORTF pairs (`"ortf"`) with a `swappedSetup` in
  which the pairs swap positions; the swapped tracks carry the field
  too. Test 2 ranks four recordings made with `"ortf"`, `"x-y"`,
  `"blumlein"`, and `"jecklin"`. Its audio files are not included, so it cannot be
  played.
- [`compressor-settings/`](compressor-settings/): a test set comparing
  compressor settings on the same dry vocal, using `compressorControls`
  and `compressorSettings` with `trackOption: "compressorSettings"`
  (new in v2.11). Attack has 3 and release 7 positions (both
  `"slow-to-fast"`); ratio runs from 4:1 to 20:1 in steps of 4, plus
  the special value "All-In". A Ranking test holds three settings of
  the same 1176LN (Fast/Slow/4:1/1–3 dB, Fast/5/4:1/3–6 dB, and
  Fast/`"unspecified"`/All-In/12+ dB) and an LA-2A, whose attack,
  release, and ratio are `"notApplicable"`. Its audio files are not
  included, so it cannot be played.

Example files will be added here to demonstrate the format in
practice — one or more `.batest` archives covering the different test
types defined in [SPEC.md](../SPEC.md) (A/B, A/B/X, A/B/X→A/B,
Ranking, and Rating).

Once example files are added, the CI workflow
([`.github/workflows/validate.yml`](../.github/workflows/validate.yml))
will automatically extract and validate each one's `manifest.json` and
`testSet.json` against the schemas in [`schema/`](../schema/).

Example files in this directory are licensed under the MIT License
(see [`LICENSE-CODE`](../LICENSE-CODE)).
