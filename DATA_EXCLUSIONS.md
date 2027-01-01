# Data exclusion register (short version)

This page says how many files and recordings were left out of the analysis, and why. The full register names every file and recording with its evidence. It is kept privately, because the recordings are unpublished.

Raw `.sld` files are never deleted or changed. An exclusion only takes a file, series or recording out of the analysis, and it can be undone by editing the run's `movie_exclusions.csv`.

## In short

| | Recordings |
|---|---|
| Processed (run 3) | **97** |
| Excluded | 27 |
| Stopped by the signal check | 3 |
| **Kept** | **67** |
| Kept, each recording counted once | 65 |
| Main set: outlines and tracks both judged good by eye | 50 |

## Why the 27 were excluded

| Reason | Recordings | Decided by |
|---|---|---|
| The cell leaves the image by more than 1 µm in some frame | 20 | the user's rule, measured on the exact cell outline |
| Rejected in the review by eye: poor image quality, too many false objects, or too noisy | 3 | the user |
| The outline holds something other than the cell | 2 | the assistant, after a check (one on a condition set by the user) |
| Copy of another recording under a different name | 2 | identical results, then the lab's export logs |

- **Why the edge rule:** mitochondria in the part that is out of view are not seen. That cuts tracks and makes counts too low.
- **Why 1 µm:** the outline is slightly larger than the cell, so a smaller overlap is mostly that margin.
- Images that show several cells were not split into single cells. That was out of scope.

## Why 3 were stopped
The mitochondria channel must stand out from the background by at least 10 σ (`stage3_preprocessing.raw_signal_qc.min_contrast_sigma`). Below that, Stage 3 stops with exit code 3. The first run used 3 σ. The limit was raised on 2026-12-07, because two recordings just above it were mostly noise.

## Before the recordings: files and series
Counts for the files whose names said that they show mitochondria (first full run, 2026-12-02). "Review" are files that the name filter could not decide.

| Level | Reason | Count |
|---|---|---|
| File | Empty slide: settings only, no images | 5 (and 22 in review) |
| File | Image records damaged at the source | 2 (and 2 in review) |
| File | Other read error | 0 (and 1 in review) |
| Series | Static 3D stack, not a time-lapse | 1,935 |
| Series | Single plane, projection or fewer than 15 slices, no time-lapse | 1,624 |
| Series | Time-lapse with fewer than 15 slices | 182 |
| Series | Only 2 or 3 frames | 11 |
| Series | No frame interval stored | 6 |
| Series | Copy with the same name, shape and frame interval | 32 |

That left 86 recordings. The user then sorted the files marked for review by hand and added 11, which makes 97.

## The review by eye
The user looked at all 73 recordings that run 2 had completed.

| Question | Verdicts |
|---|---|
| Are the outlines right? | 56 good, 15 too many objects, 2 too few |
| Are the tracks right? | 63 good, 10 bad |
| Are the detected fissions and fusions real? | 19 real, 21 not real, 33 unsure |
| Keep the recording? | 70 yes, 3 no |

**Limits:** one reviewer and one pass, with file names visible, on still images and not on the full movies.

**Fission and fusion are out of scope** because of this review: the images do not show enough detail to tell most events by eye, so no detector can be checked against them. Event counts are not reported.
