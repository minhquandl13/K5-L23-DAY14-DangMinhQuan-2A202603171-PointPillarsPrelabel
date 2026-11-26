# Day 14 Report — Đặng Minh Quân — 2A202603171

- Student ID (used with `--student`): `171`
- `seed_tag` in `frames_A.txt`: `393590736f`

## 1. Pre-sweep prediction (Step 5b)

- **Parameter expected to yield the greatest reduction in manual correction effort:** Increasing `score_thr` from `0.1` to `0.5`, while keeping `min_points=0`.
- **Rationale:** Observations of the BEV images in Set A indicate a higher number of redundant (false positive) bounding boxes compared to missed (false negative) ones. In frames containing 30, 41, and 16 boxes respectively, approximately half of the `Cyclist` boxes are aligned with reflections from a row of trees rather than actual cyclists. Therefore, raising the `score_thr` should eliminate many false positives, thereby reducing the effort required to delete incorrect labels.

## 2. Set A: Manual correction and tuning

| Configuration | Deletions | Additions | Modifications | Cost |
|---|---:|---:|---:|---:|
| Original (`score_thr=0.1`, `min_points=0`) | 56 | 2 | 7 | 22.3 |
| `best_config.json` (`score_thr=0.5`, `min_points=0`) | 9 | 8 | 5 | 13.2 |

- Parameters adjusted in `best_config.json`: `score_thr` changed from 0.1 to 0.5; `min_points` remains 0 (at a threshold of 0.5, the settings 0, 5, and 10 all result in the same cost of 13.2).
- Leave-one-out results:

```text
s01f05: selected configuration {'score_thr': '0.5', 'min_points': '0'} → 5.3 (best possible: 5.3)
s03f59: selected configuration {'score_thr': '0.5', 'min_points': '0'} → 7.1 (best possible: 7.1)
s04f41: selected configuration {'score_thr': '0.5', 'min_points': '0'} → 0.8 (best possible: 0.8)
```

- Is the configuration stable across individual frames? In all three leave-one-out iterations, the same configuration—`score_thr=0.5`—was selected, achieving the best possible result for the held-out frame. Since the difference between the selected configuration and the oracle is zero for all three frames, the configuration does not overfit to any single frame.

- **Why is `0.5` still chosen, even though the number of boxes to be added increases from 2 to 8?**

Because the cost is calculated based on weights, rather than just the raw number of boxes. The `0.5` configuration reduces the number of boxes to be deleted by 47 (saving 14.1 points) and the number of boxes to be corrected by 2 (saving 1.0 points), despite requiring 6 additional boxes (costing an extra 6.0 points). The total cost decreases from 22.3 to 13.2, representing a net saving of 9.1 points.

## 3. Before/After (Step 8)

![comparison](../../d14_171/compare/s03f59.jpg)

- `scripts/pp_compare.py` indicates a 41% reduction in the effort required for corrections on dataset A (from 22.3 to 13.2; per-frame breakdown: 8.2→5.3, 11.2→7.1, 2.9→0.8).

- **Was the prediction in section 1 correct?**

The prediction was correct. Increasing `score_thr` to 0.5 significantly reduced redundant boxes: the number of boxes requiring deletion dropped from 56 to 9—a reduction of 47 boxes. Conversely, the number of boxes requiring addition increased from 2 to 8 (an increase of 6), while the number of boxes requiring modification decreased from 7 to 5. This trade-off—eliminating 47 boxes at the cost of adding 6—resulted in a 41% reduction in total effort, confirming that prioritizing the removal of False Positives was the right approach.

## 4. Dataset B

Metrics obtained from `scripts/pp_prelabel.py --frames d14_171/frames_B.txt --config d14_171/best_config.json --gt d14_171/ref_B.json` (12 frames; Ground Truth contains 108 boxes within 50m; 146 boxes predicted):

| Deletions | Additions | Modifications | Cost |
|---:|---:|---:|---:|
| 46 | 8 | 11 | 27.3 |

- The type of box requiring the most effort to correct in dataset B is **additions**—the 8 added boxes account for 8.0 out of the 27.3 total cost (approximately 29%), whereas the 46 deleted boxes account for 13.8, and the 11 modified boxes account for 5.5. Adding a bounding box is more than three times as costly as deleting one; consequently, the bulk of the correction effort stems from adding object models that were initially missed.

## 5. Limitations

- Only three frames from dataset A were used for tuning, meaning the `score_thr` value was derived from a very small sample. These frames consist exclusively of busy urban roads; performance on quieter roads or highways remains unverified.
- Since `0.5` was the highest value in the tested range (0.1–0.5), the true optimal configuration might lie outside this grid. The conclusion that "0.5 is the best" holds true only within the scope of the 15 configurations evaluated.
- The model is a PointPillars network pre-trained on the KITTI dataset. As KITTI does not include a "Truck/Bus" class, most of the Truck/Bus bounding boxes in this study were manually relabeled from original "Car" boxes.
- The "cost" metric used here is a weighted formula (0.3 for deletion, 1.0 for addition, 0.5 for modification) rather than the actual time spent on corrections. In practice, adding a single bounding box could take tens of seconds, rather than the 1.0 unit assigned by the formula.
