# LeafTrackNet: reproduction and extension

Student: Eeman (582125)

I evaluate LeafTrackNet (Liu et al.) on the CanolaTrack test set using the authors'
released code and weights, then test the effect of image noise and the age threshold.

## Reproduction (clean images, tau_a = 5)

| Metric | Paper | This run |
|---|---|---|
| HOTA | 88.03 | 88.18 |
| DetA | 92.25 | 92.25 |
| AssA | 84.07 | 84.36 |
| MOTA | 93.64 | 93.82 |
| IDF1 | 92.90 | 92.94 |

The paper reports the mean of three runs; this is one run.

## Gaussian noise (tau_a = 5)

| Sigma (0-255 scale) | HOTA | DetA | AssA | ID switches |
|---|---|---|---|---|
| 0 | 88.18 | 92.25 | 84.36 | 226 |
| 10 | 67.46 | 91.83 | 49.68 | 1139 |
| 20 | 45.33 | 92.19 | 22.37 | 2236 |
| 40 | 38.49 | 92.29 | 16.10 | 2883 |

## Age threshold (clean images)

| tau_a | HOTA | AssA | ID switches |
|---|---|---|---|
| 0 | 58.63 | 37.32 | 2989 |
| 2 | 88.51 | 85.05 | 217 |
| 5 | 88.18 | 84.36 | 226 |
| 10 | 88.06 | 84.13 | 235 |

## How to run
Open `leaftracknet_quick_run.ipynb` in Google Colab, select a T4 GPU,
and choose Runtime > Run all.

## Limitations
- No model training; the authors' released weights are used.
- Noise is added after detection (boxes come from clean images), so it affects matching only.
- One noise seed per level.
- In the released tracker, a newly created track is aged in the same frame. With tau_a = 0
  it is removed immediately, which likely contributes to the low score at that setting.


