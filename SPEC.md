# Blind Audio Test File Format Specification (`.batest`)

**Version:** 2.11
**Status:** Stable — non-breaking, additive revision of v2.10

This document is the authoritative specification of the `.batest` file
format, an open, ZIP-based container format for storing reproducible
blind audio comparison tests.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in RFC 2119.

> **v1.0 users:** This document describes v2.11, a non-breaking revision
> of v2.0/v2.1/v2.2/v2.3/v2.4/v2.5/v2.6/v2.7/v2.8/v2.9/v2.10 (`formatVersion` remains `2`; see
> [Top-Level Fields](#top-level-fields), [testTypeConfig](#testtypeconfig),
> [swappedSetup](#swappedsetup), [trackOption](#trackoption),
> [originalTrack](#originaltrack),
> [compressorControls and compressorSettings](#compressorcontrols-and-compressorsettings),
> and [Track Object Schema](#track-object-schema) for what's new/clarified).
> Files produced by a v2.0, v2.1, v2.2, v2.3, v2.4, v2.5, v2.6, v2.7,
> v2.8, v2.9, or v2.10 implementation remain fully valid under v2.11. The v1.0
> specification (single-test `test.json` structure)
> remains available in this repository's git history via the `v1.0`
> tag/release. See [Migration from v1](#migration-from-v1) for a
> summary of what changed since v1.

## Table of Contents

1. [Overview](#overview)
2. [Design Goals](#design-goals)
3. [File Extension and Container Format](#file-extension-and-container-format)
4. [Directory Structure](#directory-structure)
5. [manifest.json](#manifestjson)
6. [testSet.json](#testsetjson)
   1. [Top-Level Fields](#top-level-fields)
   2. [Test Object Schema](#test-object-schema)
   3. [Field Placement and Overrides](#field-placement-and-overrides)
   4. [backingTrack](#backingtrack)
   5. [originalTrack](#originaltrack)
   6. [loudnessMatching](#loudnessmatching)
   7. [trackLengthMode](#tracklengthmode)
   8. [Track Object Schema](#track-object-schema)
   9. [Format Conversion Rule](#format-conversion-rule)
   10. [testTypeConfig](#testtypeconfig)
   11. [swappedSetup](#swappedsetup)
   12. [trackOption](#trackoption)
   13. [compressorControls and compressorSettings](#compressorcontrols-and-compressorsettings)
7. [Assets](#assets)
8. [Resources](#resources)
9. [Test Results](#test-results)
10. [Data Integrity and Security](#data-integrity-and-security)
    1. [File Integrity](#file-integrity)
    2. [Zip-Slip Protection](#zip-slip-protection)
    3. [Canonical Serialization for Hashing](#canonical-serialization-for-hashing)
11. [Schema Hygiene Convention](#schema-hygiene-convention)
12. [Identifier Stability](#identifier-stability)
13. [Versioning and Compatibility](#versioning-and-compatibility)
14. [Migration from v1](#migration-from-v1)
15. [Guiding Principle](#guiding-principle)

## Overview

A `.batest` file is a ZIP container that fully describes one or more
related blind audio comparison tests, grouped into a **test set**: the
audio tracks being compared, the metadata needed to reproduce the
listening experience, and optional supporting material (cover images,
documentation, external references). A conforming `.batest` file is
self-contained and MUST be playable offline, without any network
access, by any implementation that supports the test type(s) it
contains.

This specification describes the format independently of any single
application or implementation. Test *results* (a listener's actual
responses) are explicitly out of scope — see
[Test Results](#test-results).

## Design Goals

- Open file format
- ZIP-based container
- Cross-platform
- Versioned and forward-compatible
- Fully usable offline
- Modular and extensible

## File Extension and Container Format

The format uses the `.batest` file extension. A `.batest` file MUST be
a valid ZIP archive.

## Directory Structure

```text
MyTest.batest
│
├── manifest.json
├── testSet.json
├── required/
│   ├── track1.flac        (converted from WAV)
│   ├── track2.mp3         (lossy source, kept as-is)
│   └── track3.flac
├── assets/
│   ├── cover.jpg
│   ├── setup.jpg
│   ├── room.png
│   ├── measurements.pdf
│   └── intro.mp4
└── resources/
```

- `manifest.json` and `testSet.json` MUST be present at the root of
  the archive.
- `required/` contains every audio file that is necessary to run any
  test in the set (tracks, and, if present, each test's backing
  track and original track). Implementations MUST treat the files in this directory as
  required for playback.
- `assets/` contains optional supporting files (images, video, PDF
  documents) referenced from `testSet.json`. See [Assets](#assets).
- `resources/` is reserved for future use; external references that
  are not embedded in the container are instead listed in
  `testSet.json`'s `resources` array (see [Resources](#resources)).

## manifest.json

`manifest.json` is a lightweight, redundant summary of the test set.
It allows a file browser or import dialog to display key information
without unzipping and parsing `testSet.json`.

```json
{
  "formatVersion": 2,
  "createdWith": "Blind Audio Test 1.0.0",
  "createdAt": "2026-07-10T18:30:00Z",
  "title": "Example Test",
  "comparisonCategory": "microphones",
  "models": [
    { "manufacturer": "Neumann", "model": "U87" },
    { "manufacturer": "AKG", "model": "C414" }
  ]
}
```

All fields listed above are REQUIRED.

- `formatVersion` is the container/schema version. See
  [Versioning and Compatibility](#versioning-and-compatibility).
- `createdWith` identifies the application and version that produced
  the file.
- `createdAt` is the creation timestamp, in ISO 8601 format.
- `title` is the test set's display title.
- `comparisonCategory` MUST be the resolved, human-readable value: if
  the author selected a free-text "Others" category, the free-text
  value is substituted in directly here. This differs from
  `testSet.json`, where `comparisonCategory` stays the raw category
  value and the free text lives in its own `comparisonCategoryOther`
  field (see [Top-Level Fields](#top-level-fields)) — `manifest.json`'s
  `comparisonCategory` is a display-only derivative, not a copy, of
  `testSet.json`'s.
- `models` lists the distinct manufacturer/model combinations used
  across all tracks in all of the test set's `test[]` objects,
  deduplicated. If a track used a free-text "Others" manufacturer/
  model, that free-text value is used here as well. `models` MUST be
  an empty array if the test set has no manufacturer/model data (e.g.
  a Mixes/Masters or Codecs comparison).

> **v2 change:** `manifest.json` no longer has a `testType` field. A
> test set can now contain multiple `test[]` objects, each with its
> own `testType`, so a single top-level value could no longer
> represent the test set. Determining the test type(s) in a test set
> now requires parsing `testSet.json`'s `test[]` array.

## testSet.json

`testSet.json` is the primary, authoritative description of the test
set.

```json
{
  "testSetId": "UUIDv7",
  "creatorUuid": null,
  "title": "Example Test",
  "description": "...",
  "comparisonCategory": "microphones",
  "content": {
    "type": "vocals",
    "genres": ["indie-pop"],
    "tags": ["soft", "breathy"]
  },
  "test": [
    {
      "testId": 0,
      "testType": "abx",
      "tracks": [],
      "backingTrack": {
        "file": "required/background.flac",
        "gainDb": -12
      },
      "loudnessMatching": {
        "mode": "integrated-lufs",
        "reference": "loudest",
        "version": 1
      },
      "trackLengthMode": "shortest",
      "testTypeConfig": {
        "abx": { "testRounds": 8 }
      }
    }
  ]
}
```

`description` and `assets` are omitted from the example above; see
[Schema Hygiene Convention](#schema-hygiene-convention) and
[Assets](#assets) for when each is present versus omitted.

### Top-Level Fields

- `testSetId` is the test set's unique identifier (a UUIDv7). REQUIRED.
  See [Identifier Stability](#identifier-stability) for normative
  requirements on this field.
- `creatorUuid` is an OPTIONAL identifier for the person or account
  that created the test set (e.g. for attribution once publishing/
  sharing is supported). This field MUST always be present in
  `testSet.json`; it is `null` when not set (e.g. an anonymous local
  export). Unlike most other optional fields in this format,
  `creatorUuid` is represented by an explicit `null`, not by omitting
  the key — see [Schema Hygiene Convention](#schema-hygiene-convention).
- `title` is the test set's display title. REQUIRED.
- `description` is an OPTIONAL free-text description of the whole test
  set. The key is omitted entirely when no description was set.
- `comparisonCategory` is the raw category value chosen when creating
  the test set (e.g. `"microphones"` or `"others"`). REQUIRED.
- `comparisonCategoryOther` holds the free-text specification when
  `"others"` was selected for `comparisonCategory`. Omitted otherwise.
- `comparisonSubcategory` is only relevant for categories that define
  subcategories (currently only `"effects"`). Omitted for all other
  categories, and also omitted when the category defines subcategories
  but none was selected.
- `comparisonSubcategoryOther` holds the free-text specification when
  `"others"` was selected for `comparisonSubcategory`. Omitted
  otherwise.
- `content` — OPTIONAL, test-set-wide content description. See
  [Field Placement and Overrides](#field-placement-and-overrides).
- `test` — the array of test objects that make up the test set.
  REQUIRED. MUST contain at least one item. See
  [Test Object Schema](#test-object-schema).
- `playback` and `randomization` are open objects reserved for future
  fields; this specification does not yet define any fields for them.
  Both are OPTIONAL and omitted entirely when they hold no content.
- `assets` — OPTIONAL, test-set-wide assets. See
  [Assets](#assets) and [Field Placement and Overrides](#field-placement-and-overrides).
- `poolAbxAcrossTests` — OPTIONAL. When `true`, all A/B/X test
  procedures within this test set (every test object whose
  `testTypeConfig` is `abx`, and the A/B/X phase of every
  `abx-then-ab` test object) are evaluated together as a single
  pooled result, rather than each being evaluated separately. The key
  is omitted entirely when `false`, per the
  [Schema Hygiene Convention](#schema-hygiene-convention) — separate
  per-test evaluation is the default, and was the only behavior
  definable before this field existed, so omitting the key preserves
  that existing behavior for files that predate it. *(New in v2.3 —
  see the note below.)*
- `compressorControls` — OPTIONAL, test-set-wide configuration of the
  compressor/limiter controls (attack, release, ratio) that the tracks'
  `compressorSettings` refer to. The key is omitted entirely when no
  control is variable. See
  [compressorControls and compressorSettings](#compressorcontrols-and-compressorsettings).
  *(New in v2.11.)*
- `resources` — see [Resources](#resources).

`recording` is **not** a valid field at the `testSet.json` root level
in v2 — it is only meaningful at the test-object and track-object
level. See [Field Placement and Overrides](#field-placement-and-overrides).

> **v2.3 change:** `testSet.json` gained a new OPTIONAL root-level
> field, `poolAbxAcrossTests`, allowing a test set's A/B/X test
> procedures to be evaluated together instead of separately. This is a
> non-breaking, additive change — `formatVersion` stays `2`. The field
> is deliberately OPTIONAL rather than required, and its key is
> omitted entirely (never written as an explicit `false`) whenever
> pooling is not enabled, so that files written by a v2.0–v2.2
> implementation (which omit this field) remain fully valid under
> v2.3 and are correctly interpreted as using separate, per-test
> evaluation — the only behavior that existed before this field was
> introduced. This is the first plain boolean field in this
> specification; unlike `loudnessMatching` (an object whose mere
> *presence* signals "enabled"), `poolAbxAcrossTests` carries its
> boolean value directly, but follows the same underlying convention:
> the default (`false`) is represented by omission, and only the
> non-default value (`true`) is ever written explicitly.

### Test Object Schema

Each entry in `testSet.json`'s `test` array describes one runnable
test within the test set (for example, a test set could bundle an
A/B/X test followed by a separate Rating test over the same source
material).

```json
{
  "testId": 0,
  "testType": "abx",
  "title": "Preamp A vs. Preamp B",
  "content": {},
  "recording": {},
  "soundSource": "vocals",
  "tracks": [],
  "backingTrack": null,
  "loudnessMatching": {
    "mode": "integrated-lufs",
    "reference": "loudest",
    "version": 1
  },
  "trackLengthMode": "shortest",
  "assets": {},
  "testTypeConfig": {
    "abx": { "testRounds": 8 }
  }
}
```

`content`, `recording`, and `assets` are shown above only to indicate
where they are positioned in the object; each is OPTIONAL and omitted
entirely when empty, per the
[Schema Hygiene Convention](#schema-hygiene-convention) — see
[Field Placement and Overrides](#field-placement-and-overrides).

- `testId` — the test object's zero-based integer index within the
  `test` array. REQUIRED. `testId` MUST correspond to the object's
  position in `test` (the first test object has `testId: 0`, the
  second `testId: 1`, and so on, incrementing sequentially), and MUST
  be unique within the test set.
- `testType` — identifies this test object's test type. REQUIRED.
  MUST be one of the values defined in [testTypeConfig](#testtypeconfig)
  (`"ab"`, `"abx"`, `"abx-then-ab"`, `"ranking"`, `"rating"`), and MUST
  match `testTypeConfig`'s single key on the same test object.
- `title` — an OPTIONAL display title for this individual test, distinct
  from `testSet.json`'s root-level `title` (which names the whole test
  set). The key is omitted entirely when not set; implementations MAY
  fall back to a generated label (e.g. `"Test 1"`, based on `testId`)
  for display when it is absent. *(New in v2.1 — see the note below.)*
- `content` — OPTIONAL. See
  [Field Placement and Overrides](#field-placement-and-overrides).
- `recording` — OPTIONAL. See
  [Field Placement and Overrides](#field-placement-and-overrides).
- `soundSource` — an OPTIONAL raw sound-source-category value for this
  individual test (e.g. `"vocals"`, `"acoustic-guitar"`, `"other"`),
  identifying what kind of source material this specific test's tracks
  are drawn from. Unlike `comparisonCategory`, which applies to the
  whole test set, `soundSource` is scoped to a single test object,
  since different tests within the same test set can compare different
  kinds of source material (e.g. a mixed test set with one vocal test
  and one instrumental test). The key is omitted entirely when not set.
  *(New in v2.2 — see the note below.)*
- `soundSourceOther` — holds the free-text specification when the
  sentinel value `"other"` was selected for `soundSource`. Omitted
  otherwise. **Note the sentinel here is exactly `"other"`, singular —
  not `"others"` as used by `comparisonCategory`/`comparisonCategoryOther`
  at the `testSet.json` root.** This is an intentional but easy-to-miss
  inconsistency between the two fields; do not assume the same sentinel
  string applies to both. *(New in v2.2.)*
- `soundSourceSubtype` — an OPTIONAL, more specific classification
  within `soundSource` (e.g. a `soundSource` of `"vocals"` might have a
  `soundSourceSubtype` of `"lead-vocal"` or `"backing-vocal"`). Not
  every `soundSource` value defines subtypes; the key is omitted
  entirely both when the chosen `soundSource` has no subtypes and when
  it does but none was selected. Independent sentinel from
  `soundSource`'s. *(New in v2.2.)*
- `soundSourceSubtypeOther` — holds the free-text specification when
  the sentinel value `"other"` was selected for `soundSourceSubtype`,
  independently of whatever was selected (or not) for `soundSource`
  itself. Omitted otherwise. *(New in v2.2.)*
- `tracks` — the array of track objects being compared in this test.
  REQUIRED. See [Track Object Schema](#track-object-schema).
- `backingTrack` — see [backingTrack](#backingtrack). REQUIRED (always
  present; `null` when unused).
- `originalTrack` — OPTIONAL. The unprocessed source signal of this
  test, which listeners can switch or blend to. The key is omitted
  entirely when the test has no original (never `null`, unlike
  `backingTrack`). See [originalTrack](#originaltrack). *(New in v2.9.)*
- `loudnessMatching` — see [loudnessMatching](#loudnessmatching).
- `trackLengthMode` — see [trackLengthMode](#tracklengthmode).
- `assets` — OPTIONAL, test-specific assets. See
  [Assets](#assets) and [Field Placement and Overrides](#field-placement-and-overrides).
- `swappedSetup` — OPTIONAL. See [swappedSetup](#swappedsetup). Only
  valid when `testType` is `"ab"` or `"abx-then-ab"`.
- `trackOption` — OPTIONAL. Names which track-level metadata category
  (`"distance"`, `"highPass"`, `"polarPattern"`, or
  `"compressorSettings"`) varies between this test's tracks. The key is
  omitted entirely when no track option applies. See
  [trackOption](#trackoption). *(New in v2.7; `"compressorSettings"`
  added in v2.11.)*
- `testTypeConfig` — see [testTypeConfig](#testtypeconfig). REQUIRED.

> **v2.1 change:** each test object gained a new OPTIONAL `title`
> field, letting an individual test within a test set have its own
> display title, independent of the test set's root-level `title`.
> This is a non-breaking, additive change — `formatVersion` stays `2`
> — and files written by a v2.0 implementation (which omit this field)
> remain fully valid; implementations reading such a file fall back to
> a generated per-test label as before.

> **v2.2 change:** each test object gained four new OPTIONAL fields —
> `soundSource`, `soundSourceOther`, `soundSourceSubtype`, and
> `soundSourceSubtypeOther` — identifying the kind of source material
> that individual test's tracks are drawn from, following the same
> raw-value-plus-free-text-fallback pattern already used by
> `comparisonCategory`/`comparisonCategoryOther` at the `testSet.json`
> root, but scoped per test object rather than per test set (see above
> for why). This is a non-breaking, additive change — `formatVersion`
> stays `2`. Although the reference `Blind Audio Test` application
> currently always sets `soundSource` when creating a test, this
> specification deliberately keeps all four fields OPTIONAL (rather
> than adding `soundSource` to the test object's required fields):
> making a newly introduced field required at the schema level would
> retroactively invalidate every `.batest` file already produced under
> v2.0/v2.1, which is exactly what "non-breaking, additive" rules out.
> Files written by a v2.0 or v2.1 implementation (which omit all four
> fields) remain fully valid under v2.2, and implementations reading a
> test object without `soundSource` MUST treat it as "not specified"
> rather than erroring.

> **v2.5 change:** each test object gained a new OPTIONAL
> `swappedSetup` field, letting an `"ab"` or `"abx-then-ab"` test object
> declare a second, position-swapped physical setup for its A/B
> comparison, to reduce the influence of position-dependent bias (e.g.
> swapped microphone assignment). See [swappedSetup](#swappedsetup) for
> the full field description. This is a non-breaking, additive change —
> `formatVersion` stays `2`. Files written by a v2.0–v2.4 implementation
> (which omit this field) remain fully valid under v2.5; implementations
> reading a test object without `swappedSetup` MUST treat it as "no
> swapped setup recorded", the only state representable before this
> field existed.

> **v2.7 change:** each test object gained a new OPTIONAL `trackOption`
> field, naming which track-level metadata category (recording distance,
> high-pass filter, or polar pattern) varies between that test's tracks,
> so that one test can compare several recording variants of the same
> item under comparison (e.g. KM 184 @ 8 cm, KM 184 @ 16 cm, CC8 @ 8 cm,
> CC8 @ 16 cm). The variant values themselves live only on the track
> objects; see [trackOption](#trackoption) and
> [Track Object Schema](#track-object-schema). This is a non-breaking,
> additive change — `formatVersion` stays `2`. Files written by a
> v2.0–v2.6 implementation (which omit this field) remain fully valid
> under v2.7; implementations reading a test object without
> `trackOption` MUST treat it as "no track option".

> **v2.9 change:** each test object gained a new OPTIONAL
> `originalTrack` field, a sibling of `backingTrack`, carrying the
> unprocessed source signal of the test, so that listeners can switch
> between the original and the processed (compared) track, or blend
> between them. `loudnessMatching.reference` gained the value
> `"original"` for use with it. See [originalTrack](#originaltrack) and
> [loudnessMatching](#loudnessmatching). This is a non-breaking,
> additive change — `formatVersion` stays `2`. Files written by a
> v2.0–v2.8 implementation (which omit this field) remain fully valid
> under v2.9; implementations reading a test object without
> `originalTrack` MUST treat it as "no original available".

### Field Placement and Overrides

v2 introduces multiple valid nesting levels for `content`, `recording`,
and `assets`. This is new relative to v1, where `content` and
`recording` existed only at the (single) test level and the track
level. Each field's valid levels are:

| Field       | testSet.json root | test object | track object |
|-------------|:------------------:|:-----------:|:-------------:|
| `content`   | ✅                  | ✅           | ✅             |
| `recording` | ❌                  | ✅           | ✅             |
| `assets`    | ✅                  | ✅           | ❌             |
| `itemIndex`, `distanceMm`, `highPass`, `polarPattern` | ❌ | ❌ | ✅ (track only, no override) |
| `stereoTechnique` | ❌ | ✅ (inside `originalTrack` only, no override) | ✅ (no override) |
| `originalTrack` | ❌ | ✅ (test only, no override) | ❌ |
| `compressorControls` | ✅ (root only, no override) | ❌ | ❌ |
| `compressorSettings` | ❌ | ❌ (not on `originalTrack`) | ✅ (track only, no override) |

`originalTrack` (new in v2.9) exists **only** on test objects. It is
not a track object and has no `content` or `recording` of its own; it
takes part in no override or merge rule (the `content`/`recording`
override rule below resolves onto track objects only). See
[originalTrack](#originaltrack).

`itemIndex`, `distanceMm`, `highPass`, and `polarPattern` (new in v2.7)
exist **only** on track objects (including `swappedSetup.tracks[]`) and
are deliberately **not** part of `recording`: they take part in no
override or merge rule, there is no test-level default for them, and a
track that omits one of them simply has no value for it — it never
inherits a value from its test object. See
[Track Object Schema](#track-object-schema).

`stereoTechnique` (new in v2.11) follows the same rules on track
objects (including `swappedSetup.tracks[]`). In addition, it is
allowed inside `originalTrack`, where it is the only recording
metadata field. The value on `originalTrack` describes the original
only: it is not a test-level default for the compared tracks, and the
original never inherits a value from them. See
[originalTrack](#originaltrack).

`compressorSettings` (new in v2.11) follows the same rules as
`distanceMm` on track objects (including `swappedSetup.tracks[]`). It
is not allowed on `originalTrack`. Its counterpart
`compressorControls` exists **only** at the `testSet.json` root. It is
not a default for the tracks' values: it defines which controls exist
and which values are valid for them. See
[compressorControls and compressorSettings](#compressorcontrols-and-compressorsettings).

All occurrences are OPTIONAL and, per the
[Schema Hygiene Convention](#schema-hygiene-convention), the key is
omitted entirely at any level where there is nothing to add — never
written as `null` or an empty object.

**`content` and `recording` override rule:** where the same field is
present at more than one applicable level for a given track, the more
specific level MUST take precedence over the less specific one,
**per field**, not per object. For `content`, precedence from least to
most specific is: `testSet.json` root → test object → track object.
For `recording`, precedence is: test object → track object (there is
no root-level `recording`). A consuming application MUST merge values
field-by-field, with the most specific level's value winning when
present, falling back to the next-less-specific level otherwise.
Array-typed sub-fields (e.g. `content.tags`, `content.genres`,
`recording.signalChain`) are NOT merged element-by-element: if a more
specific level provides its own array for a given sub-field, that
array replaces the less specific level's array for that sub-field
entirely, rather than being concatenated with it.

*Example.* A microphone comparison test set with these fragments:

```json
// testSet.json root
"content": { "type": "vocals", "tags": ["soft"] }
```

```json
// test object (test[0])
"content": { "tags": ["breathy"] },
"recording": {
  "environment": "studio",
  "signalChain": [
    { "type": "preamp", "manufacturer": "Millennia", "model": "HV-3C" }
  ]
}
```

```json
// track object (test[0].tracks[0])
"recording": {
  "signalChain": [
    { "type": "microphone", "manufacturer": "Neumann", "model": "U 87 Ai" }
  ]
}
```

For this track, the effective merged values are:

- `content.type` = `"vocals"` (only set at root, so root's value
  applies).
- `content.tags` = `["breathy"]` (set at test level, which is more
  specific than root; there is no track-level `content.tags` to
  override it further).
- `recording.environment` = `"studio"` (only set at test level; there
  is no root-level `recording` at all).
- `recording.signalChain` = `[{ "type": "microphone", "manufacturer":
  "Neumann", "model": "U 87 Ai" }]` (the track-level array replaces the
  test-level array entirely, rather than appending to it — the
  test-level preamp entry is not part of the effective chain for
  display purposes at track level; it remains available to
  implementations that want to reconstruct the full chain by reading
  both levels directly).

**`assets`:** unlike `content` and `recording`, this specification
does not define an override or merge rule between `testSet.json`
root-level `assets` and test-object-level `assets` — both, where
present, are simply the assets relevant to that scope (test-set-wide
documentation vs. test-specific documentation). How an implementation
presents assets from both levels together is application-specific.

### backingTrack

`backingTrack` is an OPTIONAL, single audio track that plays
continuously in the background throughout a test (e.g. a full music
production over which the individually compared elements — instrument
takes, effects, etc. — are layered). It is not part of the blind
comparison itself: it plays unchanged, in parallel, for every track
being evaluated in that test.

This field MUST always be present on a test object; it is `null` when
that test does not use a backing track (see
[Schema Hygiene Convention](#schema-hygiene-convention)).

```json
"backingTrack": {
  "file": "required/background.flac",
  "gainDb": -12
}
```

- `file` — path to the backing track's audio file inside `required/`
  in the container, following the same convention as the regular track
  files referenced by `tracks[].filename`.
- `gainDb` — a gain offset in decibels applied to the backing track on
  playback, relative to its own original loudness.

### originalTrack

`originalTrack` is an OPTIONAL field on a test object *(new in v2.9)*,
a sibling of `backingTrack`. It carries the unprocessed source signal
of the test — the signal before the processing that the compared
tracks differ in. During the test, listeners can switch between the
original and the processed signal, or blend continuously between the
two, to hear what the processing does. The field is intended for
comparisons of signal processing (e.g. effects). This specification
does not tie it to a `comparisonCategory`; the format stays
category-agnostic.

The key is omitted entirely when the test has no original. Unlike
`backingTrack`, it is never written as `null` (see
[Schema Hygiene Convention](#schema-hygiene-convention)).

```json
"originalTrack": {
  "filename": "original1.flac",
  "originalFilename": "Drums_dry.wav",
  "originalFormat": "wav",
  "storedFormat": "flac",
  "originalSampleRate": 48000,
  "originalBitDepth": 24,
  "durationSeconds": 32.0,
  "integratedLufs": -19.5,
  "notes": "Drum bus before compression, no EQ",
  "mode": "blend",
  "defaultBlendPercent": 70
}
```

The audio fields have the same meaning as on a regular track object
(see [Track Object Schema](#track-object-schema)):

- `filename` — the technical name the original's audio file is stored
  under in `required/`. REQUIRED. Same semantics as `tracks[].filename`.
- `originalFilename` — the name of the file as originally uploaded,
  for display only. REQUIRED.
- `originalFormat` / `storedFormat` — REQUIRED. The
  [Format Conversion Rule](#format-conversion-rule) applies.
- `originalSampleRate` — REQUIRED, in Hz.
- `originalBitDepth` — REQUIRED, `null` for lossy-compressed formats.
- `durationSeconds` — the original's duration, in seconds. REQUIRED.
  See the playback rules below for how it relates to the compared
  tracks.
- `integratedLufs` — OPTIONAL; omitted entirely when loudness matching
  was not run for this test (the test object's `loudnessMatching`
  block is absent), as for regular tracks.
- `notes` — an OPTIONAL free-text note about the original, with the
  same shape and hygiene rule as `tracks[].notes`: a string, and the
  key is omitted entirely when no note was set (never `null` or `""`).
  It is descriptive only and has no effect on playback, switching, or
  blending. *(New in v2.10.)*
- `stereoTechnique` — OPTIONAL. The stereo microphone technique used
  to record the original, with the same values and rules as
  `tracks[].stereoTechnique` (see
  [Track Object Schema](#track-object-schema)). This includes the
  mono rules: writers MUST NOT write it when the original's audio is
  mono, and readers SHOULD ignore it there rather than reject the
  file. It also includes the storage and playback rule: the field
  describes only the microphone technique, this specification does not
  define whether a `"m-s"` original is stored as Mid/Side or already
  decoded to Left/Right, and it says nothing about how a `"binaural"`
  original should be reproduced. The key is omitted entirely when not specified. It is
  the **only** recording metadata field allowed on `originalTrack`.
  It is descriptive only and has no effect on playback, switching, or
  blending. *(New in v2.11.)*

`originalTrack` is **not** a track object. It MUST NOT carry
`trackId`, `manufacturer`, `model`, `manufacturerOther`, `modelOther`,
`itemIndex`, `label`, `content`, `recording`, `distanceMm`,
`highPass`, `polarPattern`, or `compressorSettings` (the original is
the unprocessed signal, so it has no compressor settings). It does not
contribute to
`manifest.json`'s `models` array; `manifest.json` is unchanged by this
field.

Two fields define how the listener uses the original:

- `mode` — REQUIRED. One of:
  - `"switch"` — the listener toggles between the original and the
    processed signal. Playback MUST start in the processed state.
  - `"blend"` — the listener crossfades continuously between the
    original and the processed signal, starting at
    `defaultBlendPercent`.
- `defaultBlendPercent` — an integer from `0` to `100`: the share of
  the **processed** signal in the initial mix (`0` = original only,
  `100` = processed only). REQUIRED when `mode` is `"blend"`; MUST NOT
  be present when `mode` is `"switch"`. Both rules are enforced by the
  JSON Schema.

**Blend curve (normative).** A blend percentage is defined by an
equal-power curve. With `p = defaultBlendPercent / 100`, the linear
amplitude gains are:

```text
gOriginal  = cos(p · π / 2)
gProcessed = sin(p · π / 2)
```

So `0` plays the original at full level and the processed signal
silent, `100` the reverse, and `50` plays both at about −3 dB.
Implementations MUST interpret `defaultBlendPercent` according to this
curve. The gains are applied in addition to any loudness-matching gain
of the respective signal.

The following rules govern `originalTrack`:

- **All test types.** `originalTrack` is valid for every `testType`,
  including `"rating"`. It can be combined with `swappedSetup`, with
  track variants (`trackOption`), and with `backingTrack`.
- **One original per test.** The original applies to every compared
  track of the test object — every entry of `tracks[]` and, if
  present, of `swappedSetup.tracks[]`. In both modes, "processed"
  means the compared track currently being played. A `backingTrack`,
  if present, keeps playing unchanged; switching or blending never
  affects it.
- **Independent of the compared tracks.** The original does not change
  the compared tracks or their behavior. Its `durationSeconds` MUST
  NOT be taken into account for `trackLengthMode`, nor when deciding
  whether the compared tracks have different durations (see
  [trackLengthMode](#tracklengthmode)). `trackLengthMode` applies only
  to the compared tracks.
- **Playback alignment.** The original SHOULD play position-synchronous
  with the compared tracks and follow their playback length: if the
  original is shorter, it SHOULD be padded with silence; if it is
  longer, it SHOULD be cut off at the end of the compared tracks'
  playback.
- **Shared files.** Several test objects MAY reference the same audio
  file in `required/` through their `originalTrack.filename`.

Implementations that do not support `originalTrack` ignore it, as for
any unknown field (see
[Versioning and Compatibility](#versioning-and-compatibility)). A file
that uses `originalTrack` does not validate against the v2.8 JSON
Schema, whose test object does not allow additional properties.

> **v2.10 change:** `originalTrack` gained a new OPTIONAL `notes`
> field, a free-text note about the original, following the same
> convention as `tracks[].notes` (string, key omitted when no note was
> set). Before v2.10, `notes` was listed among the fields
> `originalTrack` MUST NOT carry; that prohibition is lifted for
> `notes` only, and every other field on that list stays forbidden.
> `label` in particular stays forbidden: the original has no display
> name of its own. This is a non-breaking, additive change —
> `formatVersion` stays `2`. Files written by a v2.9 implementation
> (which never write `originalTrack.notes`) remain fully valid under
> v2.10; implementations reading an `originalTrack` without `notes`
> MUST treat it as "no note". Implementations that predate v2.10 ignore
> the field, as for any unknown field. A file that uses
> `originalTrack.notes` does not validate against the v2.9 JSON Schema,
> whose `originalTrack` does not allow additional properties.

### loudnessMatching

`loudnessMatching` describes the loudness-matching behavior used for a
test. The key is OPTIONAL and is omitted entirely when loudness
matching was not enabled for that test — there is no `enabled: false`
representation; the block's mere presence on the test object means it
was enabled.

```json
"loudnessMatching": {
  "mode": "integrated-lufs",
  "reference": "loudest",
  "version": 1
}
```

- `mode` — the loudness-measurement method used. Currently, the only
  defined value is `"integrated-lufs"`.
- `reference` — which signal the compared tracks are loudness-matched
  to. Defined values:
  - `"loudest"` — the loudest of the compared tracks.
  - `"original"` — the test object's `originalTrack` *(new in v2.9)*.
    The compared tracks are matched to the original's loudness.

  The following rules apply, and both are enforced by the JSON Schema:
  - When a test object has both `originalTrack` and `loudnessMatching`,
    `reference` MUST be `"original"`.
  - `reference` MUST NOT be `"original"` on a test object without
    `originalTrack`.

  Implementations that encounter a `reference` value they do not
  recognize SHOULD treat it like `"loudest"` and SHOULD warn the user.
  This also covers an implementation that predates v2.9 and reads
  `"original"`.
- `version` — the calculation version of `mode` at the time the test
  was exported. This is tracked independently of `formatVersion` and
  is incremented whenever that mode's calculation logic changes, so
  that a `.batest` file exported under an older calculation method
  remains distinguishable from one exported after a change, even
  though `mode`'s name stays the same. Implementations SHOULD treat
  `version` as informational metadata about how a track's
  `integratedLufs` was derived, not as something to validate or
  reject. Adding `"original"` to `reference` in v2.9 did not change
  `version`.

Implementations MUST accept files that predate this convention and may
still contain a legacy `enabled` and/or `target` field inside the
block; both MUST be ignored on import, since the block's presence
already conveys "enabled", and no known implementation ever wrote a
`target` value other than matching relative to `reference`.

### trackLengthMode

`trackLengthMode` determines how tracks with different durations are
handled during playback of a test:

- `"shortest"` — playback ends when the shortest compared track
  finishes.
- `"longest"` — playback continues until the longest compared track
  finishes, with shorter tracks going silent once they end.

This field is OPTIONAL and is only meaningful — and only ever written
— when that test's tracks actually have different durations; it is
omitted entirely when all of the test's tracks have the same length
(or there is only one track). Implementations MUST assume `"shortest"`
when the key is absent but the tracks do have different lengths.

Only the compared tracks count here. A test object's `originalTrack`
(new in v2.9) is not a compared track: its duration is ignored both
for this field and for deciding whether the tracks have different
lengths. See [originalTrack](#originaltrack).

`trackLengthMode` does not apply to a test object whose `testType` is
`rating` (`testTypeConfig.rating`): a Rating test presents one track at
a time rather than playing multiple tracks in sync, so this field is
never written for that test type, regardless of whether the tracks
have different durations. Implementations MUST ignore this key if
present on a Rating test object (e.g. from a file exported by an older
implementation).

### Track Object Schema

Each entry in a test object's `tracks[]` follows this schema,
independent of test type, so the same schema is used for A/B, A/B/X,
and multitrack Ranking tests alike.

```json
{
  "trackId": 0,
  "filename": "track1.flac",
  "originalFilename": "Vocal.wav",
  "manufacturer": "Neumann",
  "model": "U87",
  "label": null,
  "recording": {
    "signalChain": [
      { "type": "microphone", "manufacturer": "Neumann", "model": "U 87 Ai" }
    ]
  },
  "originalFormat": "wav",
  "storedFormat": "flac",
  "originalSampleRate": 48000,
  "originalBitDepth": 24,
  "durationSeconds": 187.4,
  "integratedLufs": -18.7
}
```

- `trackId` — the track's zero-based integer index within its parent
  test object's `tracks` array. REQUIRED. `trackId` MUST correspond to
  the track's position in that `tracks` array (the first track has
  `trackId: 0`, the second `trackId: 1`, and so on, incrementing
  sequentially), and MUST be unique within that test object's `tracks`
  array (per [Identifier Stability](#identifier-stability), scoped to
  the parent test object rather than globally).
- `filename` — the technical, sequentially generated name the file is
  actually stored under in `required/` (e.g. `"track1.flac"`).
  REQUIRED. This is authoritative for locating the track's audio file
  inside the container.
- `originalFilename` — the name of the file as originally uploaded by
  the user (e.g. `"Vocal.wav"`), kept purely for display purposes
  (e.g. showing the listener/creator their original file name after
  re-importing a test). It has no effect on playback, randomization,
  or file resolution inside the container. REQUIRED.
- `manufacturer` / `model` — OPTIONAL, omitted entirely for
  categories where they stay optional and have no value (e.g.
  Mixes/Masters, Codecs). For a known (non-free-text) selection, each
  MUST be the stable, human-readable name of the item under comparison
  (e.g. `"Neumann"` / `"U87"`) — **never** a database ID, internal
  slug, or other instance-dependent identifier that would not remain
  meaningful outside the application/database instance that produced
  the file; unlike `comparisonCategory`, there is no separate
  "raw value in `testSet.json`, resolved copy in `manifest.json`" split
  needed here — the resolved name is written directly into
  `testSet.json` itself. The one exception is the free-text "Others"
  case (see `manufacturerOther`/`modelOther` below and the example
  further down), where `manufacturer`/`model` instead carry the raw
  sentinel value `"others"`, mirroring `comparisonCategory`'s own
  raw/other split.
- `manufacturerOther` / `modelOther` — hold the free-text value when
  the sentinel value `"others"` was selected for manufacturer or model
  respectively (mirroring `comparisonCategory`/`comparisonCategoryOther`'s
  pattern — note this sentinel is `"others"`, plural, like
  `comparisonCategory`'s and unlike `soundSource`'s singular `"other"`).
  Omitted otherwise. See the example below.
- `label` — an OPTIONAL, freely chosen display name for the track
  (e.g. `"Take 1 - close mic"`), independent of its automatic
  `trackId`/ordering. This field MUST always be present; it is `null`
  when not set.
- `notes` — an OPTIONAL free-text note about the track. The key is
  omitted entirely when no note was set.
- `content` / `recording` — OPTIONAL track-level delta objects; see
  [Field Placement and Overrides](#field-placement-and-overrides).
  Omitted entirely when there is nothing track-specific to add.
- `itemIndex` — an OPTIONAL, structural grouping key (integer, `>= 0`)
  identifying *which item under comparison* this track belongs to,
  scoped to the **whole test set**, not to the parent test object:
  every track carrying the same `itemIndex` — in any test object, and
  in any `swappedSetup.tracks[]` — refers to the same item. This allows
  several tracks of the same item within one test (e.g. the same
  microphone recorded at two distances), and distinguishes items that
  happen to share a name (e.g. two units of the same model, or two
  items without any `manufacturer`/`model`). The key is omitted
  entirely when not used. *(New in v2.7.)* The following rules apply:
  - Values MUST be assigned densely starting at `0`: the set of
    `itemIndex` values used in a test set is exactly `0 … n-1`.
  - Either every track in the test set (including every
    `swappedSetup.tracks[]` entry) carries `itemIndex`, or none does.
  - All tracks with the same `itemIndex` MUST carry identical
    `manufacturer`, `model`, `manufacturerOther`, and `modelOther`
    values (including identical absence).
  - `itemIndex` is unrelated to `trackId` and is not a position in any
    array.
  - When `itemIndex` is absent (as in every file written before v2.7),
    how tracks map to items under comparison remains
    implementation-defined, as before.
- `distanceMm` — the OPTIONAL recording distance of this track, as an
  integer number of **millimetres**, `>= 1` (e.g. `80` for 8 cm).
  Omitted entirely when not specified. *(New in v2.7.)*
- `highPass` — OPTIONAL. Describes a high-pass filter applied in the
  recording chain of this track, with exactly three states:
  - key omitted — not specified (nothing is known about a high-pass
    filter; this MUST NOT be interpreted as "off");
  - `{ "enabled": false }` — explicitly off;
  - `{ "enabled": true, "frequencyHz": 80 }` — on, with its cutoff
    frequency as an integer number of Hz, `>= 1`. `frequencyHz` is
    REQUIRED when `enabled` is `true` and MUST NOT be present when
    `enabled` is `false`.

  No other properties are allowed in the object. A legacy explicit
  `null` (see [Schema Hygiene Convention](#schema-hygiene-convention))
  MUST be read as "not specified", never as "off". *(New in v2.7.)*
- `polarPattern` — the OPTIONAL polar pattern used for this track. One
  of `"cardioid"`, `"omni"`, `"figure-8"`, `"supercardioid"`,
  `"hypercardioid"`, `"wide-cardioid"`. Omitted entirely when not
  specified. *(New in v2.7; `"wide-cardioid"` added in v2.8.)*
- `stereoTechnique` — the OPTIONAL stereo microphone technique used to
  record this track. One of the following values, grouped by principle
  (the grouping is descriptive only and not part of the data):

  *Coincident (intensity stereo):*
  - `"x-y"` — coincident pair (X/Y) of two directional capsules;
  - `"blumlein"` — Blumlein pair (two crossed figure-8 capsules at
    90°);
  - `"m-s"` — Mid/Side.

  *Near-coincident and mixed (equivalence stereo):*
  - `"ortf"` — ORTF pair (cardioids, 17 cm, 110°);
  - `"ebu"` — EBU pair (cardioids, 17.5 cm, 100°);
  - `"din"` — DIN pair (cardioids, 20 cm, 90°);
  - `"nos"` — NOS pair (cardioids, 30 cm, 90°);
  - `"faulkner"` — Faulkner array (two parallel figure-8 capsules
    facing the source, about 20 cm apart);
  - `"jecklin"` — Jecklin disc / OSS (two omnis separated by a
    baffle disc).

  *Spaced (time-of-arrival stereo):*
  - `"a-b"` — spaced pair (A/B);
  - `"decca-tree"` — Decca Tree (three microphones in a T-shaped
    array). The value describes the microphone technique of a
    recording that has been mixed down to two channels; the mono rule
    below applies unchanged, since this format only distinguishes
    mono and stereo audio.

  *Other:*
  - `"binaural"` — binaural recording with a dummy head or in-ear
    microphones.

  The angles and distances given above are the usual textbook setups,
  for orientation only.

  Omitted entirely when not specified. An absent key means "not
  specified"; it does not mean "no stereo technique". The field is
  defined only for two-channel (stereo) audio:
  - Writers MUST NOT write `stereoTechnique` on a track whose audio
    file is mono (one channel).
  - Readers SHOULD ignore `stereoTechnique` on a track whose audio
    turns out to be mono, and SHOULD NOT reject the file because of
    it. The channel count is only known after decoding the audio file,
    so the JSON Schema cannot check this rule.

  The field describes only the microphone technique used for the
  recording, not how the audio is stored or played back, and it has
  no effect on playback. In particular, this specification does not
  define whether a `"m-s"` track is stored as Mid/Side or already
  decoded to Left/Right, and it says nothing about how a `"binaural"`
  track should be reproduced (e.g. on headphones). The same field, with the
  same values and rules, is also allowed on `originalTrack` (see
  [originalTrack](#originaltrack)). *(New in v2.11.)*
- `compressorSettings` — the OPTIONAL compressor/limiter settings
  used for this track: an object with `attack`, `release`, `ratio`, and
  `gainReduction`, interpreted against the test set's
  `compressorControls`. Omitted entirely when no compressor settings
  were recorded for this track. Not allowed on `originalTrack`. See
  [compressorControls and compressorSettings](#compressorcontrols-and-compressorsettings)
  for the values and rules. *(New in v2.11.)*
- `originalFormat` — the format of the file as originally uploaded.
  REQUIRED.
- `storedFormat` — the format actually present in `required/` inside
  the container. REQUIRED. See
  [Format Conversion Rule](#format-conversion-rule).
- `originalSampleRate` — the sample rate, in Hz, of the originally
  uploaded file. REQUIRED.
- `originalBitDepth` — the bit depth of the originally uploaded file.
  REQUIRED, but `null` for lossy-compressed formats (MP3, AAC, OGG
  Vorbis), which have no fixed-bit-depth PCM concept.
- `durationSeconds` — the track's duration, in seconds. REQUIRED.
- `integratedLufs` — the track's measured integrated loudness, in
  LUFS. OPTIONAL; omitted entirely when loudness matching was not run
  for this test (i.e. the test object's `loudnessMatching` block is
  absent), since no measurement is available in that case.

*Example — a track with a free-text "Others" manufacturer/model:*

```json
{
  "trackId": 0,
  "filename": "track1.flac",
  "originalFilename": "Vocal.wav",
  "manufacturer": "others",
  "model": "others",
  "manufacturerOther": "Acme Custom Mic Co.",
  "modelOther": "Prototype X1"
}
```

A consuming implementation that wants a single display string for this
track falls back to `manufacturerOther`/`modelOther` whenever
`manufacturer`/`model` equal `"others"` — the same pattern already used
for `comparisonCategory` when producing `manifest.json`'s resolved
`comparisonCategory` value (and how this track's data ends up
represented, already resolved, in `manifest.json`'s `models` array).

*Example — two tracks of the same item under comparison, recorded at
different distances (v2.7):*

```json
[
  {
    "trackId": 0,
    "filename": "track1.flac",
    "originalFilename": "KM184_8cm.wav",
    "manufacturer": "Neumann",
    "model": "KM 184",
    "label": null,
    "itemIndex": 0,
    "distanceMm": 80,
    "highPass": { "enabled": false },
    "polarPattern": "cardioid",
    "originalFormat": "wav",
    "storedFormat": "flac",
    "originalSampleRate": 48000,
    "originalBitDepth": 24,
    "durationSeconds": 30.0
  },
  {
    "trackId": 1,
    "filename": "track2.flac",
    "originalFilename": "KM184_16cm.wav",
    "manufacturer": "Neumann",
    "model": "KM 184",
    "label": null,
    "itemIndex": 0,
    "distanceMm": 160,
    "highPass": { "enabled": true, "frequencyHz": 80 },
    "originalFormat": "wav",
    "storedFormat": "flac",
    "originalSampleRate": 48000,
    "originalBitDepth": 24,
    "durationSeconds": 30.0
  }
]
```

The second track has no `polarPattern`. That means the value is not
specified for that track; it is not inherited from the first track or
from the test object.

> **v2.6 change:** clarified that a track object's `manufacturer` /
> `model` fields MUST hold the stable, human-readable name of the item
> under comparison rather than a database ID, internal slug, or other
> instance-dependent identifier, and added `minLength: 1` to both
> fields in `schema/testSet.schema.json`. This is a non-breaking
> clarification of existing, previously underspecified behavior —
> `formatVersion` stays `2`, and no field was added, removed, or
> changed in shape. Files already correctly writing human-readable
> names for these fields are unaffected. Files from an implementation
> that (incorrectly, per this clarification) wrote a raw ID into these
> fields remain structurally valid `.batest` files under this
> specification's schema either way — the affected consuming
> application handles any resulting display fallback on its own; no
> migration or backfill of previously written `.batest` files is
> defined or required by this specification.

> **v2.7 change:** each track object gained four new OPTIONAL fields:
> `itemIndex` (a test-set-wide grouping key for the item under
> comparison, allowing several tracks of the same item per test),
> `distanceMm`, `highPass` (three states), and `polarPattern`. All four
> are track-only, outside `recording`, with no override or merge rule.
> This is a non-breaking, additive change — `formatVersion` stays `2`.
> Files written by a v2.0–v2.6 implementation (which omit all four
> fields) remain fully valid under v2.7; implementations MUST treat an
> absent field as "not specified".

> **v2.8 change:** `polarPattern` gained a new value, `"wide-cardioid"`
> (a pattern between omni and cardioid). This is a non-breaking,
> additive change. `formatVersion` stays `2`, and no existing value
> was removed or changed in meaning. Files written by a v2.0–v2.7
> implementation remain fully valid under v2.8. A file that uses
> `"wide-cardioid"` does not validate against the v2.7 JSON Schema,
> whose `polarPattern` enum is closed, so implementations built against
> v2.7 may report it as an unknown value.

> **v2.11 change:** each track object and `originalTrack` gained a new
> OPTIONAL field, `stereoTechnique`, naming the stereo microphone
> technique of two-channel audio, with twelve values (`"x-y"`,
> `"blumlein"`, `"m-s"`, `"ortf"`, `"ebu"`, `"din"`, `"nos"`,
> `"faulkner"`, `"jecklin"`, `"a-b"`, `"decca-tree"`, `"binaural"`).
> It describes the microphone technique only and has no effect on
> playback. On track objects (including
> `swappedSetup.tracks[]`) it behaves like `distanceMm`, `highPass`,
> and `polarPattern`: outside `recording`, with no override or merge
> rule. On `originalTrack` it is the only recording metadata field
> allowed; `distanceMm`, `highPass`, and `polarPattern` stay forbidden
> there. It is not a `trackOption` value. In both places, writers MUST
> NOT write it for mono audio, and readers SHOULD ignore it there.
> This is a non-breaking, additive change — `formatVersion` stays `2`.
> Files written by a v2.0–v2.10 implementation (which never write this
> field) remain fully valid under v2.11; implementations MUST treat an
> absent field as "not specified". A file that uses `stereoTechnique`
> does not validate against the v2.10 JSON Schema, whose track object
> and `originalTrack` do not allow additional properties.

### Format Conversion Rule

- Only **WAV and AIFF** sources are converted to **FLAC** on export
  (lossless to lossless, with size reduction).
- All other formats (MP3, AAC/M4A, OGG Vorbis, and FLAC itself) MUST
  be kept as-is in `required/`: re-encoding an already-lossy source
  would only reduce quality further without a meaningful size benefit.
- `originalFormat` always reflects the format of the file the user
  originally uploaded. `storedFormat` reflects the format actually
  present in `required/` inside the container. For lossy sources,
  `originalFormat` and `storedFormat` are identical.

### testTypeConfig

Test-type-specific data lives in a namespaced object, keyed by test
type, so the fields shared across the format (`tracks`,
`loudnessMatching`, `playback`, `randomization`, `assets`,
`resources`) remain identical across all test types, and new test
types can be added without breaking older parsers — unknown
`testTypeConfig` keys MUST be ignored by implementations that do not
support them. The object's single key MUST match the test object's own
`testType` field (see [Test Object Schema](#test-object-schema)).

This specification defines the following test types: A/B, A/B/X,
A/B/X→A/B, Ranking, and Rating.

**A/B**:

```json
"testType": "ab",
"testTypeConfig": {
  "ab": {
    "testRounds": 2
  }
}
```

**A/B/X**:

```json
"testType": "abx",
"testTypeConfig": {
  "abx": {
    "testRounds": 8
  }
}
```

**A/B/X→A/B**:

This combined procedure runs two phases back to back, each with its
own independent round count, so it uses two fields instead of a single
`testRounds`:

```json
"testType": "abx-then-ab",
"testTypeConfig": {
  "abx-then-ab": {
    "abxRounds": 8,
    "abRounds": 2,
    "requiresSuccessfulAbx": true
  }
}
```

`requiresSuccessfulAbx` is an OPTIONAL boolean, scoped to this
`abx-then-ab` procedure. When `true`, the A/B phase only runs after the
listener completed the preceding A/B/X phase successfully; when
`false`, the A/B phase always runs, regardless of the A/B/X outcome —
this was the only behavior available before this field existed. The
key is omitted entirely when `false`, per the
[Schema Hygiene Convention](#schema-hygiene-convention); files written
by a v2.0–v2.3 implementation (which omit this field) remain fully
valid under v2.4 and are correctly interpreted as "always run".
*(New in v2.4 — see the note below.)*

**Ranking**:

```json
"testType": "ranking",
"testTypeConfig": {
  "ranking": {
    "testRounds": 3
  }
}
```

For `ab`, `abx`, and `ranking`, `testRounds` is the number of rounds
the listener completes. For `abx-then-ab`, `abxRounds` and `abRounds`
are the round counts for the A/B/X phase and the following A/B phase,
respectively. All fields shown above are REQUIRED for their respective
test type.

**Rating**:

```json
"testType": "rating",
"testTypeConfig": {
  "rating": {
    "ratingMode": "identified",
    "ratingCategories": [
      {
        "id": 0,
        "label": "Brightness",
        "scaleType": "numeric",
        "scaleMin": 1,
        "scaleMax": 5,
        "scaleMinLabel": "Dull",
        "scaleMaxLabel": "Bright"
      },
      {
        "id": 1,
        "label": "Low-End",
        "scaleType": "bipolar",
        "scaleRadius": 5,
        "centerLabel": "Just right",
        "negativeLabel": "Too little",
        "positiveLabel": "Too much"
      }
    ]
  }
}
```

- `ratingMode` determines how tracks are presented during the test.
  REQUIRED.
  - `"identified"` shows tracks in their original order under their
    real names (`label`, or `originalFilename` if no label was set).
  - `"blind"` shows tracks in a randomized order under anonymized
    session labels (`A`, `B`, ...), hiding which track is which.
- `ratingCategories` defines the user-defined evaluation categories.
  REQUIRED. Each track in the test object's `tracks[]` is rated once
  per category during the test; the categories themselves are
  test-wide (not per-track), so every track is judged against the same
  set of categories.
  - `id` — a sequential integer starting at `0`, matching the
    category's position among `ratingCategories`. Used to reference
    the category internally (e.g. in result data). This `id` is
    unrelated to `trackId`/`testId`; it is scoped to `ratingCategories`.
  - `label` — the user-facing name shown during the test.
  - `scaleType` — `"numeric"` or `"bipolar"`. Determines which of the
    two scale shapes below applies, and which additional fields on the
    category object are relevant.

  **`scaleType: "numeric"`** — a continuous scale between two bounds:

  - `scaleMin` / `scaleMax` — the numeric bounds of the scale.
    REQUIRED.
  - `scaleMinLabel` / `scaleMaxLabel` — OPTIONAL text labels shown at
    the ends of the rating scale (e.g. "Dull" / "Bright"). This field
    MUST always be present on a `numeric` category; it is `null` when
    not set, in which case implementations fall back to showing only
    the numeric scale.

  **`scaleType: "bipolar"`** — a scale centered on a neutral midpoint,
  for judging whether an attribute is under-, correctly, or
  over-represented relative to a target (e.g. "Low-End: too little ↔
  just right ↔ too much"), rather than rating it on an open, unipolar
  range:

  - `scaleRadius` — how far the scale extends in each direction from
    the center. The resulting scale runs from `-scaleRadius` to
    `+scaleRadius`, with `0` as the fixed, always-present midpoint
    (e.g. `scaleRadius: 5` produces a scale from -5 to +5, 11
    positions total including 0). REQUIRED.
  - `centerLabel` — the label shown at the midpoint (`0`), e.g.
    `"Just right"`. REQUIRED.
  - `negativeLabel` — the label shown at the negative end
    (`-scaleRadius`), e.g. `"Too little"`. REQUIRED.
  - `positiveLabel` — the label shown at the positive end
    (`+scaleRadius`), e.g. `"Too much"`. REQUIRED.
  - `scaleMin`, `scaleMax`, `scaleMinLabel`, and `scaleMaxLabel` are
    not used for this scale type and MUST be omitted.
  - A response to a `bipolar` category is recorded as a single signed
    integer in the range `[-scaleRadius, +scaleRadius]` (e.g. `-3` =
    leaning toward `negativeLabel`, `0` = `centerLabel`, `+2` =
    leaning toward `positiveLabel`).

> **v2.4 change:** `testTypeConfig`'s `abx-then-ab` object gained a new
> OPTIONAL field, `requiresSuccessfulAbx`, letting an A/B/X→A/B
> procedure be configured so the A/B phase is gated on a successful
> preceding A/B/X phase, instead of always running unconditionally.
> This is a non-breaking, additive change — `formatVersion` stays `2`.
> The field's key is omitted entirely (never written as an explicit
> `false`) whenever it is not enabled, so that files written by a
> v2.0–v2.3 implementation (which omit this field) remain fully valid
> under v2.4 and are correctly interpreted as "always run" — the only
> behavior that existed before this field was introduced.

> Additional test types, such as MUSHRA, are under consideration for a
> future version of this specification but are not yet defined. See
> the project [README](README.md#roadmap) for status.

### swappedSetup

`swappedSetup` is an OPTIONAL field on a test object, describing a
second, position-swapped physical recording/reproduction setup for that
test's A/B comparison, used to reduce the influence of a
position-dependent bias that has nothing to do with the actual items
being compared. A common example is a microphone shootout where two
microphones each feed a different preamp: if Mic 1 always feeds Preamp
A and Mic 2 always feeds Preamp B, a listener's judgment of "Preamp A
vs. Preamp B" is confounded with "Mic 1 vs. Mic 2" and, more generally,
with the microphones' physical positions in the room. Recording a
second pass with the microphones' positions swapped (Mic 2 → Preamp A,
Mic 1 → Preamp B) and presenting both passes lets a listener's judgment
be checked for consistency independent of which physical position fed
which compared item.

```json
{
  "testId": 0,
  "testType": "ab",
  "tracks": [
    { "trackId": 0, "filename": "track1.flac", "...": "Preamp A, Mic 1" },
    { "trackId": 1, "filename": "track2.flac", "...": "Preamp B, Mic 2" }
  ],
  "swappedSetup": {
    "tracks": [
      { "trackId": 0, "filename": "track1b.flac", "...": "Preamp A, Mic 2" },
      { "trackId": 1, "filename": "track2b.flac", "...": "Preamp B, Mic 1" }
    ]
  }
}
```

- `tracks` — an array of track objects, following the same
  [Track Object Schema](#track-object-schema) as the sibling `tracks[]`
  array on the same test object. REQUIRED (`swappedSetup`, if present
  at all, MUST contain a non-empty `tracks` array — there is no
  "present but empty" state; the whole `swappedSetup` key is omitted
  instead, per the [Schema Hygiene Convention](#schema-hygiene-convention)).

The following rules govern `swappedSetup`:

- `swappedSetup` MUST only be present on a test object whose `testType`
  is `"ab"` or `"abx-then-ab"`. It MUST NOT be present for `"abx"`,
  `"ranking"`, or `"rating"` test objects, since the concept of a single
  paired A/B position swap does not apply to those test types as
  specified.
- On an `"abx-then-ab"` test object, `swappedSetup` applies **only** to
  that procedure's A/B phase. The preceding A/B/X identification phase
  MUST use only the test object's regular `tracks[]` array, unswapped,
  exactly as it would if `swappedSetup` were absent. Implementations
  MUST NOT substitute or mix in `swappedSetup.tracks[]` during the A/B/X
  phase.
- `swappedSetup.tracks[]` MUST contain exactly as many track objects as
  the sibling `tracks[]` array on the same test object — a 1:1 coupling
  by array position, not by a separate ID reference. The track at
  `swappedSetup.tracks[i]` is the position-swapped counterpart of the
  track at `tracks[i]`, for every valid index `i`. This mirrors the
  existing positional convention already used for `trackId` (see
  [Identifier Stability](#identifier-stability)) rather than introducing
  a new cross-referencing identifier scheme.
- For every index `i`, if `tracks[i]` has a `manufacturer`/`model` (or
  `manufacturerOther`/`modelOther`) pair identifying the item under
  comparison (e.g. the preamp in the example above), then
  `swappedSetup.tracks[i]` MUST carry the same `manufacturer`/`model`
  (or `manufacturerOther`/`modelOther`) pair — the swap changes the
  supporting/position setup (e.g. which microphone feeds it), not
  *which* item is being compared at that position. Fields that describe
  the swapped, position-dependent part of the setup (e.g.
  `recording.signalChain`) are expected to legitimately differ between
  `tracks[i]` and `swappedSetup.tracks[i]`; that is the entire point of
  the feature.
- `swappedSetup.tracks[].trackId` follows the same rule as any other
  `tracks[]` array per the [Track Object Schema](#track-object-schema):
  zero-based, positional within `swappedSetup.tracks`, and unique within
  that array. It is a separate numbering scope from the sibling
  `tracks[]` array's `trackId`s (both arrays independently start at
  `0`).
- Playback/randomization semantics for how `swappedSetup.tracks[]` is
  presented to the listener during the A/B phase (e.g. as an additional
  round, or interleaved with the unswapped round) are
  implementation-defined; this specification only defines the data
  shape and the identity/1:1-coupling rules above.

- *(New in v2.7.)* If the tracks carry `itemIndex`, then
  `swappedSetup.tracks[i]` MUST carry the same `itemIndex` as
  `tracks[i]`. If the test object has a `trackOption`, then
  `swappedSetup.tracks[i]` MUST carry the same value as `tracks[i]` in
  the field named by `trackOption` (see [trackOption](#trackoption)).
  The swap changes the physical position, not the recording variant.

This specification deliberately does not define a mechanically
validated (JSON Schema) enforcement of the 1:1 track-count coupling or
the `manufacturer`/`model`, `itemIndex`, and variant matching rules
above — all are normative prose requirements only, consistent with how
this specification already treats the positional `trackId`/`testId`
rules elsewhere (see [Identifier Stability](#identifier-stability)).

### trackOption

`trackOption` is an OPTIONAL string field on a test object *(new in
v2.7)*. It names the one track-level metadata category that varies
between the recording variants compared in this test. It only selects
the category; the values themselves live exclusively on the track
objects — there is no separate list of option values on the test
object.

| `trackOption`    | Track field read for each track |
|------------------|---------------------------------|
| `"distance"`     | `distanceMm`                    |
| `"highPass"`     | `highPass`                      |
| `"polarPattern"` | `polarPattern`                  |
| `"compressorSettings"` | `compressorSettings` (the whole object) *(new in v2.11)* |

The key is omitted entirely when no track option applies. When it is
present, the following rules apply to each track slot:

- Every track in the test object's `tracks[]`, and every track in its
  `swappedSetup.tracks[]` (if present), MUST carry the field named by
  `trackOption`. This rule is enforced by the JSON Schema.
- Within one test object's `tracks[]`, tracks with the same `itemIndex`
  MUST have pairwise distinct values in that field: two tracks of the
  same item in the same test must differ in the selected variant.
  Values are compared structurally. For `highPass`,
  `{ "enabled": false }` and `{ "enabled": true, "frequencyHz": 80 }`
  are distinct values, as are two different `frequencyHz` values. For
  `compressorSettings`, the whole object is the value: two tracks
  differ when at least one of `attack`, `release`, `ratio`, and
  `gainReduction` differs. Any structurally different value counts,
  including `"unspecified"` or `"notApplicable"` against a concrete
  value. Two tracks whose keys are all equal are duplicates and invalid.
  The same rule applies independently within `swappedSetup.tracks[]`.
- For `swappedSetup`, the coupling rule in
  [swappedSetup](#swappedsetup) applies.
- There is **no** rectangular-grid requirement. Different items may
  have different variants, or a different number of variants, within
  the same test (e.g. KM 184 at 80 mm and 160 mm, CC8 at 80 mm only).
- Track-level metadata fields not named by `trackOption` MAY also be
  present on the same tracks; they are informational only for this
  test.

How the tracks of a test with variants are paired, ordered, or
presented to the listener is implementation-defined, as with
`swappedSetup`. This matters in particular for `"ab"`, `"abx"`, and
`"abx-then-ab"`, which compare pairs. This specification only defines
the data shape and the rules above. Apart from the "field is present"
rule, these rules are normative prose only and are not mechanically
validated by the JSON Schema.

### compressorControls and compressorSettings

*(New in v2.11.)* These two fields describe the settings of a
compressor or limiter for each track. They work together:

- `compressorControls`, at the `testSet.json` root, configures the
  controls once for the whole test set. It says which controls are
  variable and which values they can take.
- `compressorSettings`, on each track object (including
  `swappedSetup.tracks[]`), records the setting used for that track.

`compressorSettings` can be used as a [trackOption](#trackoption)
(`"compressorSettings"`), so that one test compares several settings of
the same item. The whole settings object is the variant.

The format does not tie these fields to a `comparisonCategory`.
*Non-normative note:* they are intended for compressor/limiter
comparisons. The reference application offers them for
`comparisonCategory: "effects"` with `comparisonSubcategory:
"compressors_limiters"`, in place of the microphone fields
(`distanceMm`, `highPass`, `polarPattern`). The format still allows
both kinds of fields on the same tracks.

```json
"compressorControls": {
  "attack":  { "steps": 3, "direction": "slow-to-fast" },
  "release": { "steps": 7, "direction": "slow-to-fast" },
  "ratio":   { "from": 4, "to": 20, "step": 4, "specialLabel": "All-In" }
}
```

```json
"compressorSettings": {
  "attack": 3,
  "release": 5,
  "ratio": 4,
  "gainReduction": "3-6"
}
```

With the configuration above, this track uses attack "Fast", release
position 5 of 7, ratio 4:1, and 3–6 dB of gain reduction.

#### compressorControls (testSet.json root)

An object with up to three OPTIONAL sub-keys: `attack`, `release`, and
`ratio`. A sub-key is present exactly when that control is variable in
this test set. A control that is not variable is omitted. When no
control is variable, `compressorControls` is omitted entirely; it is
never written as `null` or `{}`. Gain reduction has no configuration
(see below).

`attack` and `release` each have this shape:

- `steps` — the number of positions of the control, including both end
  points. REQUIRED. One of `2`, `3`, `5`, `7`, `9`.
- `direction` — the turning direction of the control. REQUIRED. One of:
  - `"slow-to-fast"` — position `1` is Slow, position `steps` is Fast;
  - `"fast-to-slow"` — position `1` is Fast, position `steps` is Slow.

  Positions are always counted from `1` in the turning direction of the
  control, so the stored number matches the position on the device.
  For example, with `steps: 5` and `"fast-to-slow"`, position `1` is
  Fast and position `5` is Slow. Implementations SHOULD display the
  first and last position as "Slow" or "Fast" according to
  `direction`, and the positions in between by their number.

`ratio` has this shape:

- `from`, `to` — the lowest and highest ratio on the grid. A value `x`
  means `x:1`. REQUIRED. Numbers `>= 1`.
- `step` — the distance between two grid values. REQUIRED. A number
  `>= 0.1`.
- `specialLabel` — OPTIONAL display name of one special value beyond
  the grid (e.g. `"All-In"` or `"∞"`). Omitted entirely when there is
  no special value.

The grid is `from`, `from + step`, `from + 2·step`, … up to and
including `to`. For example, `from: 4, to: 20, step: 4` gives 4:1,
8:1, 12:1, 16:1, 20:1; with `specialLabel: "All-In"` the list is
followed by All-In. The following rules apply:

- `from`, `to`, and `step` MUST have at most one decimal place.
- `to` MUST be greater than or equal to `from`.
- `to` MUST lie on the grid: `to − from` MUST be an integer multiple of
  `step`. If it is not, the file is invalid.
- The grid MUST have at most 20 values, not counting the special value.
- Implementations MUST list the special value after all grid values.

Implementations SHOULD check these rules on integer tenths
(`round(x · 10)`) rather than on floating-point values, because
decimal fractions such as `0.1` or `4.3` have no exact binary
representation. For the same reason, the JSON Schema does not use
`multipleOf: 0.1`, which would reject valid values such as `4.3`. The
rules in this list are normative prose only.

#### compressorSettings (track object)

An object with up to four keys. It is omitted entirely when no
compressor settings were recorded for the track. It MUST NOT appear on
`originalTrack`.

- `attack`, `release` — present exactly when the matching sub-key of
  `compressorControls` is present (see below). The value is one of:
  - an integer position from `1` to the configured `steps`, counted as
    described above;
  - `"unspecified"` — the device has this control, but its position is
    not known;
  - `"notApplicable"` — the device used for this track has no such
    control (e.g. an LA-2A, which has no attack control, in a test set
    where attack is variable).
- `ratio` — present exactly when `compressorControls.ratio` is present.
  The value is one of:
  - a number `x` meaning `x:1`, which MUST be one of the grid values of
    `compressorControls.ratio`;
  - `"special"` — the special value named by
    `compressorControls.ratio.specialLabel`. Only allowed when
    `specialLabel` is set;
  - `"unspecified"` or `"notApplicable"`, with the same meaning as
    above.
- `gainReduction` — REQUIRED whenever `compressorSettings` is present.
  The gain reduction range in dB. One of `"1-3"`, `"3-6"`, `"6-9"`,
  `"9-12"`, `"12+"`, `"unspecified"`, `"notApplicable"`. The ranges
  share their boundaries on purpose: they are a coarse classification,
  not exact measurements, so a value at a boundary (e.g. 3 dB) may be
  described by either neighbouring range. There is no range below
  1 dB. `"notApplicable"` exists for consistency with the other keys,
  e.g. for a track where the device was bypassed.

The three non-value states have different meanings and MUST NOT be
confused:

| State | Meaning |
|-------|---------|
| key omitted | The control is not variable in this test set (its sub-key is absent from `compressorControls`). Not used for `gainReduction`. |
| `"notApplicable"` | The device used for this track does not have this control. |
| `"unspecified"` | The device has this control, but the setting is not known. |

When the whole `compressorSettings` object is omitted, nothing is known
about the track's compressor settings.

The following rules apply:

- **Key presence.** For each of `attack`, `release`, and `ratio`, the
  key MUST be present in every `compressorSettings` object of the test
  set exactly when the matching sub-key is present in
  `compressorControls`. Without `compressorControls`, a
  `compressorSettings` object can only carry `gainReduction`.
- **Value range.** A position MUST NOT exceed the configured `steps`. A
  ratio number MUST lie on the configured grid.
- **No inheritance.** `compressorControls` is not a default for the
  tracks, and a track never inherits a value from another track.
- **Variants.** With `trackOption: "compressorSettings"`, the
  [trackOption](#trackoption) rules apply: every track carries
  `compressorSettings`, and tracks of the same item in the same test
  differ in at least one key. If the test object also has a
  `swappedSetup`, `swappedSetup.tracks[i]` MUST then carry the same
  `compressorSettings` as `tracks[i]`, compared structurally (see
  [swappedSetup](#swappedsetup)).

The JSON Schema enforces the key-presence rule, the upper bound of
positions, the `"special"`-requires-`specialLabel` rule, the
requiredness of `gainReduction`, and the prohibition on
`originalTrack`. The ratio grid rules, the one-decimal rule, the
distinctness of variants, and the `swappedSetup` coupling are normative
prose only.

> **v2.11 change:** `testSet.json` gained a new OPTIONAL root-level
> field, `compressorControls`, and each track object gained a new
> OPTIONAL field, `compressorSettings`. `trackOption` gained the value
> `"compressorSettings"`. This is a non-breaking, additive change —
> `formatVersion` stays `2`. Files written by a v2.0–v2.10
> implementation (which never write these fields) remain fully valid
> under v2.11; implementations MUST treat an absent `compressorSettings`
> as "not specified". A file that uses these fields does not validate
> against the v2.10 JSON Schema, whose root, track object, and
> `trackOption` enum are closed, so implementations built against v2.10
> may report them as unknown.

## Assets

Assets are optional local files that help explain or document the
test set but never change the listening test itself.

Supported asset types: Images (JPG, PNG, WebP), Videos (MP4
recommended), PDF documents.

`testSet.json` references assets as follows, at both the root level
and, optionally, at the level of an individual test object (see
[Field Placement and Overrides](#field-placement-and-overrides)):

```json
"assets": {
  "cover": "assets/cover.jpg",
  "items": [
    { "type": "image", "file": "assets/setup.jpg", "label": "Microphone setup" },
    { "type": "video", "file": "assets/intro.mp4", "label": "Introduction" },
    { "type": "pdf", "file": "assets/measurements.pdf", "label": "Measurement report" }
  ]
}
```

- `cover` — a single OPTIONAL path, used as the test set's preview
  image. Omitted when no cover image is set.
- `items` — an open list of additional assets. Omitted when empty (an
  empty `items: []` is not written).

The `assets` key itself is OPTIONAL and is omitted entirely from
wherever it would otherwise appear in `testSet.json` when neither
`cover` nor `items` has actual content. When `assets` is present, it
MUST contain only the sub-field(s) that actually have content —
`cover` alone, `items` alone, or both — never an empty placeholder for
the field that has no content. For example, a test set with only a
cover image but no additional assets exports as:

```json
"assets": {
  "cover": "assets/cover.jpg"
}
```

Missing assets MUST NOT prevent the test from running.

## Resources

`resources` is an OPTIONAL array of external references that are
**not** embedded in the container (e.g. YouTube videos, manufacturer
pages, whitepapers, AES papers, Git repositories). The key is omitted
entirely when empty.

```json
"resources": [
  { "type": "link", "title": "Manufacturer page", "url": "https://..." },
  { "type": "paper", "title": "AES Convention Paper 12345", "url": "https://..." }
]
```

## Test Results

Results are never stored inside `.batest`. A test's results are linked
to the test set by its `testSetId` (see
[Identifier Stability](#identifier-stability)) in whatever backend or
storage system an implementation uses; this specification does not
define a results format.

## Data Integrity and Security

### File Integrity

File integrity is covered by the ZIP container's own built-in
per-entry CRC32 checksum, which detects corruption during storage or
transfer. Implementations SHOULD rely on this mechanism, together with
standard ZIP validation, when reading a `.batest` file.

### Zip-Slip Protection

When extracting a `.batest` container, implementers **MUST** validate
every entry path before writing it to disk. Entries containing `../`,
absolute paths, or that otherwise resolve outside the intended
extraction directory MUST be rejected. This is a standard ZIP
extraction vulnerability known as "Zip Slip", and applies regardless of
file extension.

### Canonical Serialization for Hashing

Implementers who need to compute a hash over the content of
`testSet.json` or `manifest.json` — for example, to detect whether the
payload has changed, for caching, or for synchronization between
systems — SHOULD compute that hash over the **canonical serialization**
of the JSON content, as defined by [RFC 8785, the JSON Canonicalization
Scheme (JCS)](https://www.rfc-editor.org/rfc/rfc8785), rather than over
the raw file bytes.

Different JSON serializers can produce different key ordering,
whitespace, or number formatting for otherwise identical data. Hashing
raw bytes would therefore cause semantically identical content to
produce different hashes depending on which tool or library wrote the
file. Canonicalizing first removes this variation. JCS implementations
already exist for most common languages, including JavaScript/
TypeScript, Python, and Rust, so implementers do not need to write
their own canonicalizer.

This recommendation applies to any tooling built around the format
(validators, sync tools, caches, etc.); it is not a requirement for
the container format itself, and does not affect how `testSet.json` or
`manifest.json` are written to disk inside a `.batest` file.

## Schema Hygiene Convention

Optional fields in `manifest.json` and `testSet.json` follow a
consistent convention: **when an optional field has no meaningful
value, its key is omitted from the JSON entirely — it is never written
as `null`, an empty object `{}`, or an empty array `[]`.** What counts
as "empty" depends on the field's type: for object-typed fields it
means an empty object or no meaningful sub-fields set; for array-typed
fields it means an empty array; for string-typed fields it means no
value present; for number-typed fields it means no measurement or
value available; for boolean-typed fields it means the field's
documented default value (so far, always `false`) — only the
non-default value is ever written explicitly, and the key is omitted
rather than writing the default out.

Implementations MUST accept both the omitted-key form and an explicit
`null` (or empty `{}`/`[]`) for these fields, since files exported by
older implementations may still contain the legacy representation.

This convention applies to (among others): `description`, `assets`
(and its `cover` and `items` sub-fields, at whichever level `assets`
appears), `playback`, `randomization`, `resources`, `content`,
`recording` (at whichever level each appears — testSet root, test
object, or track object, per
[Field Placement and Overrides](#field-placement-and-overrides)),
`comparisonCategoryOther`, `comparisonSubcategory`,
`comparisonSubcategoryOther`, `loudnessMatching`, `trackLengthMode`,
each test object's `title` (new in v2.1), each test object's
`soundSource`, `soundSourceOther`, `soundSourceSubtype`, and
`soundSourceSubtypeOther` (new in v2.2), `poolAbxAcrossTests`
(testSet.json root, new in v2.3), `requiresSuccessfulAbx`
(`testTypeConfig.abx-then-ab`, new in v2.4), `swappedSetup` (each test
object, new in v2.5), `trackOption` (each test object, new in v2.7),
`originalTrack` (each test object, new in v2.9) and its
`integratedLufs` sub-field, `notes` sub-field (new in v2.10), and
`stereoTechnique` sub-field (new in v2.11), `compressorControls`
(testSet.json root, new in v2.11) and each of its `attack`, `release`,
and `ratio` sub-keys and `ratio.specialLabel`, and,
on each track object, `manufacturer`, `model`,
`manufacturerOther`, `modelOther`, `notes`, `integratedLufs`, and
`itemIndex`, `distanceMm`, `highPass`, `polarPattern` (new in v2.7),
and `stereoTechnique` and `compressorSettings` (new in v2.11).

`compressorSettings` needs the same care as `highPass`. Inside it,
`"unspecified"` and `"notApplicable"` are meaningful values, not empty
ones, and MUST be written as such. An omitted `attack`, `release`, or
`ratio` key means only "this control is not variable in the test set",
and is governed by `compressorControls`, not by this convention. See
[compressorControls and compressorSettings](#compressorcontrols-and-compressorsettings).

`highPass` needs particular care. `{ "enabled": false }` is a
meaningful value ("explicitly off"), not an empty object, and MUST be
written whenever the filter is known to be off; it is not a default to
be omitted. Only "not specified" is represented by omitting the key. A
legacy explicit `null` for `highPass` MUST likewise be read as "not
specified", never as "off".

A small number of fields are exceptions and are instead always present
with an explicit `null` value when unset, rather than being omitted:
`creatorUuid` (testSet.json root), `backingTrack` (on each test
object), `label` (on each track object), and
`scaleMinLabel`/`scaleMaxLabel` (on `numeric` rating categories).
`originalBitDepth` (on each track object) is likewise always present,
but is `null` for a different reason: not because the value is unset,
but because the concept of bit depth does not apply to lossy-compressed
formats. The same applies to `originalTrack.originalBitDepth` (new in
v2.9).

`originalTrack` and `backingTrack` are siblings but follow different
rules: `backingTrack` is always present and `null` when unused, while
`originalTrack` is omitted entirely when unused and MUST NOT be
written as `null`. `originalTrack.defaultBlendPercent` is not an
optional field in this sense: it is required for `mode: "blend"` and
forbidden for `mode: "switch"` (see [originalTrack](#originaltrack)).

## Identifier Stability

`testSet.json`'s top-level `testSetId` field is the test set's unique,
permanent identifier (a UUIDv7). This identifier **MUST** be treated as
stable and immutable: once assigned to a test set, it MUST NOT change,
even across subsequent edits to any other field in `testSet.json`.
Systems that reference a test set externally (e.g. to associate
results with it, per [Test Results](#test-results)) rely on
`testSetId` remaining constant for the lifetime of the test set.

This is unrelated to the per-test `testId` and per-track `trackId`
fields described above, both of which are positional indices scoped to
their containing array (`test` and a given test object's `tracks`,
respectively) rather than standalone stable identifiers — they
renumber if their containing array is reordered, unlike `testSetId`.

## Versioning and Compatibility

- `formatVersion` (in `manifest.json`) tracks the container/schema
  version, starting at `1`.
- Adding new optional fields, new test type values, or new
  `testTypeConfig` namespaces is considered a **non-breaking** change
  and does not require a `formatVersion` bump. Implementations MUST
  ignore unknown fields and unknown `testTypeConfig` keys rather than
  fail.
- Removing or repurposing existing fields, or changing the meaning of
  an existing field, is a **breaking** change and requires
  incrementing `formatVersion`. Implementations MUST detect an
  unsupported (higher) `formatVersion` on import and reject the file
  with a clear error message, rather than attempting to interpret it
  incorrectly.

## Migration from v1

v2 (`formatVersion: 2`) is a breaking revision of v1
(`formatVersion: 1`). A v1 `test.json` file is **not** structurally
compatible with v2's `testSet.json` and requires conversion; this is a
conceptual summary of what changed, not a full migration guide:

- The container file itself is renamed: `test.json` → `testSet.json`
  (and its schema, `schema/test.schema.json` → `schema/testSet.schema.json`).
- The document's shape changed from describing a single test to
  describing a **test set**: a new required `test` array holds one or
  more test objects. A v1 `test.json` maps to a `test` array with
  exactly one object (`testId: 0`).
- `test.json`'s top-level `id` is renamed to `testSetId`.
- `tracks`, `loudnessMatching`, `trackLengthMode`, `backingTrack`, and
  `testTypeConfig` move from the document root into each test object.
- Each test object requires a new `testId` (its position in `test`)
  and a new `testType` field (previously implicit in
  `testTypeConfig`'s single key).
- Each track object's `id` is renamed to `trackId`, and its uniqueness
  is now scoped to its parent test object's `tracks` array rather than
  to the whole document (which, for a v1-derived single-test-object
  file, is equivalent).
- `content` gains a new valid level: it can now also be set on a test
  object, in addition to the document root and track object, with
  track overriding test overriding root. `recording` is no longer
  valid at the document root at all (test object and track object
  only). `assets` gains a new valid level: it can now also be set on a
  test object, in addition to the document root. See
  [Field Placement and Overrides](#field-placement-and-overrides).
- `manifest.json`'s `testType` field is removed (a test set may now
  contain test objects of different types, so a single top-level value
  no longer applies).

No automatic v1-to-v2 conversion tool is defined by this specification.

## Guiding Principle

A `.batest` file represents one or more fully reproducible listening
tests. Required assets make the test set executable. Optional assets
(including embedded videos) provide additional context. External
resources complement the package without increasing its size
unnecessarily.
