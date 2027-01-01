# TorchIO v2.0.0 preflight

**Draft, 30/12/26.** Checked against `main` at `9b1be95`.

**Summary:** what would v2.0.0 need before a stable release?

This covers possible bugs already on `main`. For the open pull requests, see [Madhvansh's triage](https://github.com/Madhvansh/torchio/blob/triage/TRIAGE.md).

These are proposals for discussion. What blocks a release is for the maintainers to decide.

## In short

- **11 faults are possible release blockers.** Most give a wrong result with no error.
- **6 more** are worth fixing before a release candidate.
- **Nothing has been tested on a GPU yet.** I plan to test on Colab next.
- **3 decisions** would unblock most of the rest.

## Decisions that unblock the rest

1. Does the batch redesign ([#1501](https://github.com/TorchIO-project/torchio/pull/1501) to [#1504](https://github.com/TorchIO-project/torchio/pull/1504)) go in before 2.0.0, after it, or not at all? Five of the faults below are in files it changes.
2. Does v2 keep Python 3.10?
3. How can the reporter of [#1552](https://github.com/TorchIO-project/torchio/issues/1552) send the details privately?

## Possible blockers

AI agents reproduced each fault on a CPU. Most still need a second check. "Redesign" means that #1501 to #1504 change the same file.

| # | Fault | What happens | Redesign | Status |
|---|---|---|---|---|
| 1 | `ScalarImage(sitk_image)` | Axes are swapped and world coordinates are wrong | yes | [#1586](https://github.com/TorchIO-project/torchio/issues/1586), fix in #1587 |
| 2 | `image.to(torch.int16)` | The affine is rounded too: 0.7 mm spacing becomes 0 | no | next |
| 3 | Undoing `RemapLabels` after merging labels | `[1, 2, 3]` comes back as `[3, 3, 3]` | yes | Done: #1588, fix in #1589 by @SID-6921 (not merged yet) |
| 4 | `Compose(p=...)` | `p` is ignored, so `p=0` still applies the transforms | yes | to report |
| 5 | `BiasField` on a batch of integer images | Values are cut to integers, and undoing it doesn't restore the image | no | to report |
| 6 | `HistogramStandardization` on integer images | Fractions are cut off | no | to report |
| 7 | `Contour` | Draws false edges at the volume border and misses one side of touching labels | yes | to report |
| 8 | `Ghosting` with default `restore` | The centre of k-space isn't restored, so the image gets darker ([#1196](https://github.com/TorchIO-project/torchio/issues/1196) again) | no | to report |
| 9 | `GridSampler` with padding, then `PatchAggregator` | The original shape can't be rebuilt, and an error is raised | no | to report |
| 10 | `Queue` in a `DataLoader` with several workers | Every patch comes out once per worker, with no warning | no | to report |
| 11 | `WeightedSampler` and `LabelSampler` | Fail above 2²⁴ voxels, for example 256 × 256 × 257 | no | Done: fix in #1591 by @aarav-agarwal331 (not merged yet) |

## Before a release candidate

| # | Fault | What happens |
|---|---|---|
| 12 | `Resample` to the spacing an image already has | Can lose a slice through rounding: 7 voxels at 1.3 mm become 6. v1 has a similar calculation |
| 13 | `Queue` and `max_length` | The buffer can grow past the limit |
| 14 | `Queue` memory | Full images stay loaded after their patches are used |
| 15 | `torchio convert` to `.nii.zarr` | Fails, although `image.save()` works |
| 16 | Hydra export | Ranges can't be loaded again, and `OneOf` loses its weights |
| 17 | Migration guide | Some v2 examples don't run |

## GPU checks, not run yet

These come from reading the code. Some may turn out to be fine.

- [ ] Common transforms give the same result on CPU and GPU, alone and in a batch
- [ ] `CropOrPad` on a lazy image with a CUDA affine
- [ ] Saving a CUDA image as `.nii.zarr`
- [ ] A transform when the images of one subject are on different devices
- [ ] Speed of the `"otsu"` fill value, `Noise` and `HistogramStandardization`, which do some work on the CPU

## Ready for 2.0.0 when

- [ ] The blockers are fixed or knowingly deferred, each with a test
- [ ] The faults in the triage are fixed, and its ready pull requests are merged
- [ ] The three decisions above are made
- [ ] The GPU checks are done
- [ ] Integer images are covered by tests
- [ ] The minimum torch and numpy versions are set and tested
- [ ] The migration guide works on real v1 code
- [ ] Publishing to PyPI waits for the tests (today it waits only for the build)
- [ ] A second person can publish to PyPI
- [ ] A release candidate has been out long enough for people to try it on their own pipelines

## What I'm doing

1. Now: the fix for #1586, then fault 2.
2. Next: GPU checks, with results added here.
3. After that: one report at a time, each with a short script and, where I can, a fix.

Want to take one of these? Say so in [#1567](https://github.com/TorchIO-project/torchio/issues/1567) first, so nobody does the same work twice.

## How this was checked

 The environment was Python 3.13.5 and PyTorch 2.14.0 on Linux. Not covered: macOS, Windows, most of plotting, and the security report in #1552.

If something here is intended behaviour, please tell me and I'll correct it.

Claude have helped in some of this work .
