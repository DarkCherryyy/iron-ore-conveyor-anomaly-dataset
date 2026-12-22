# Iron ore conveyor anomaly detection · 2,250 frames

This dataset supports frame-level anomaly detection on a laboratory conveyor. Training and validation use only iron ore. The test set contains both normal frames and frames with foreign objects. Each image has one frame-level label.

[Frame manifest](dataset_manifest.csv) · [Original dataset](https://data.mendeley.com/datasets/s25x2bnshz/1) · [Source article](https://doi.org/10.1016/j.dib.2025.111537)

## Experimental split

| Directory | Frames | Purpose |
| --- | ---: | --- |
| **train/normal/** | 1,496 | Fit the model |
| **val/normal/** | 251 | Calibrate anomaly score thresholds |
| **test/normal/** | 251 | Measure false positives |
| **test/anomaly/** | 252 | Measure true positives and missed anomalies |

The test set contains 503 frames. All 252 anomalous frames are stored directly in **test/anomaly/**. Each image appears once in the manifest.

## How the frames were selected

We reviewed sequences from the original **Image-files** directory (six normal videos and thirteen videos containing anomalies). We marked intervals according to whether a foreign object was visible. Ore-only frames remained normal even when the same video contained anomalies elsewhere. We excluded some stationary-belt frames to reduce repetition.

Manual screening yielded 14,560 normal and 5,185 anomalous frames, compared with 16,284 and 2,991 in the original publication. The manifest documents the final sampled subset only. It does not contain all interval boundaries or labels for excluded frames.

| Belt speed | Normal frames | Anomalous frames |
| --- | --- | --- |
| **Slow** | Every 11th | Every 30th |
| **Medium** | Every 6th | Every 20th |
| **Fast** | Every 5th | Every 15th |

All normal frames from each video belong to one split. Some test anomalies come from videos that also supplied normal training or validation frames. The splits therefore share source videos.

## Reproducing the split

Use **dataset_manifest.csv** as the file list. To rebuild the subset from Mendeley Data, match each filename in the original **Image-files** directory and copy it to its listed relative path. Preserve the split assignments.

| Field | Description |
| --- | --- |
| **path** | File path relative to the repository root |
| **split** | Dataset split (**train**, **val** or **test**) |
| **label** | Frame label (**normal** or **anomaly**) |
| **source_video** | Identifier of the original video |
| **frame_id** | Frame number within the source video |
| **bytes** | Expected file size in bytes |

Each filename follows the pattern **&lt;frame_id&gt;-&lt;source_video&gt;.jpeg**. Use **source_video** and **frame_id** together to identify a frame.

## Source and attribution

Frederico Martins Sousa, Thiago Eustaquio Alves de Oliveira, Bruno Nazário Coelho and Saul Emanuel Delabrida Silva (2025). *In-lab Image Dataset of Foreign Objects and Anomalies in Iron Ore Conveyor Belts*. Mendeley Data, V1. [DOI 10.17632/s25x2bnshz.1](https://doi.org/10.17632/s25x2bnshz.1).

The original images are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). This subset changes frame selection, frame-level labels and directory organization. Please credit the original authors and identify the split used when reporting results.
