# Does quarter-tone detail help Arabic maqam recognition?

Compares 12, 24 and 53-bin pitch-histogram fingerprints with a k-NN
classifier on the ORD-CC32 dataset (1932 Cairo Congress recordings).

## Data
Not included. Download ORD-CC32 from https://zenodo.org/records/15682346
(Bozkurt, 2025) and set DATA_DIR in the notebook.

## How to run
pip install numpy pandas scikit-learn matplotlib notebook
jupyter notebook

## Method
Pitch (pYIN, from the dataset) -> cents -> octave folding -> histogram
(12/24/53 bins) -> distance with circular shifts (no tonic labels needed)
-> k-NN vote. Evaluation is leave-one-artist-out, so a track is never
compared with other tracks by the same artist.

## Experiment 1: all 10 maqams (147 tracks)
No bin setting beat the majority-class baseline (20.4%). Several maqams come
from one region and only 1-2 artists, so leave-one-artist-out left too few
examples to learn from.

## Experiment 2: Egypt only, 5 maqams (74 tracks)
Chosen after seeing Experiment 1, to remove the region shortcut.

| Bins | k=1 | k=3 | k=5 |
|------|-----|-----|-----|
| 12   | 23.0% | 23.0% | 24.3% |
| 24   | 50.0% | 43.2% | 47.3% |
| 53   | 41.9% | 33.8% | 41.9% |

Majority baseline: 36.5%. Random guess: 20%.
With 74 tracks, each accuracy has a margin of roughly +/- 11 points.

![accuracy](graph4_egypt_accuracy.png)
![confusion](graph5_egypt_confusion.png)

### Smoothing the histograms (k=3)
| Bins | none | width 1 | width 2 |
|------|------|---------|---------|
| 24   | 43.2% | 39.2% | 41.9% |
| 53   | 33.8% | 39.2% | 39.2% |

### Why leave-one-artist-out matters (demonstration only)
Letting the classifier see the same artist's other tracks inflates accuracy:

| Bins | fair | leaky |
|------|------|-------|
| 12   | 23.0% | 47.3% |
| 24   | 43.2% | 64.9% |
| 53   | 33.8% | 66.2% |

The leaky numbers are NOT results. They suggest that fine histograms capture
performer and recording details, not just the maqam.

### Artist concentration (Egypt, 5 maqams)
| Maqam | tracks | artists | top artist share |
|-------|--------|---------|------------------|
| bayati | 27 | 7 | 0.44 |
| hijaz | 11 | 3 | 0.73 |
| nahawand | 10 | 5 | 0.30 |
| rast | 15 | 6 | 0.27 |
| saba | 11 | 4 | 0.36 |

## Takeaways
- 12 bins (piano-sized) performed close to random guessing.
- 24 bins (quarter-tone sized) was clearly better than 12 bins and above the
  majority baseline at every k tested, though the margin over the baseline
  is small relative to the uncertainty.
- 53 bins was not better than 24 bins; smoothing narrowed the gap, but
  differences between 24 and 53 bins are within noise.
- Saba was recognised best (8/11). Hijaz was never recognised (0/11): eight
  of its eleven tracks are by one artist, so very few examples remained under
  leave-one-artist-out. This is a limitation of the data, not evidence that
  hijaz has no recognisable pitch signature.
- Many settings were tried on a small dataset, so the single best number
  (50%) should not be read as the true accuracy.

## Limitations
Small dataset, noisy 1932 recordings, no tonic labels for most tracks, some
maqams recorded by very few artists, and k-NN is a very simple model.
