# Road and Track Understanding (Stage 02)

Perception for an autonomous vehicle project at IIT-BHU: classical and learned lane detection, road segmentation in a bird's-eye view (BEV), Formula Student cone detection, and a first integration that publishes candidate corridors with flags.

The full write-up is in **`Stage02_Report.pdf`** (5 pages). This file is a short guide to the code.

## Notebooks

| Notebook | Part | What it does |
| --- | --- | --- |
| `Autonomy2.1.ipynb` | 2.1 Classical lane detection | Canny, region of interest and Hough lines, BEV homography, degree-2 polynomial lane fit |
| `Autonomy2_2.ipynb` | 2.2 Learned lane detection | LR-ASPP lane segmentation and a PolyLaneNet-style direct curve model, both trained on TuSimple; comparison with the classical method on campus video |
| `Autonomy2_3.ipynb` | 2.3 Road segmentation | Cityscapes SegFormer (B0, B2) vs a colour baseline; road mask projected into BEV |
| `Autonomy2_4.ipynb` | 2.4 Cone detection | HSV and contour baseline vs fine-tuned YOLOv8n on the open "Formula Student Cones" dataset; exports colour, location and confidence |
| `Autonomy2_5.ipynb` | 2.5 Integration | Combines lanes, road masks and cones into candidate corridors with flags |

## Results at a glance

| Part | Headline result |
| --- | --- |
| 2.1 | Both lanes measured in 70.7% of frames on video v1 (53.3% on v2) |
| 2.2 | TuSimple simplified point accuracy: 0.70 (segmentation), 0.881 (direct curves). On campus roads the direct-curve model fails |
| 2.3 | 36 of 48 sampled frames judged good (75%) |
| 2.4 | YOLOv8n on the test split: precision 0.87, recall 0.81 (HSV baseline recall 0.01 to 0.20) |
| 2.5 | Corridor published for 100% of 382 frames, mean confidence 0.49 |

Campus videos have no ground truth, so campus numbers are counts by eye on sampled frames. TuSimple scores use a simplified accuracy function, not the official script. See the report for limitations.

## How to run

1. Open the notebooks in Google Colab and run them in order, 2.1 to 2.5.
2. Mount Google Drive and create this layout:

   ```
   cv_project/
     videos/    your .mp4 recordings
     outputs/   written by the notebooks
   ```

3. 2.2 and 2.4 need a GPU runtime. 2.3 runs on CPU.
4. 2.2 downloads TuSimple from Kaggle (about 22 GB) and needs your own `kaggle.json`.
5. 2.4 downloads the dataset from Roboflow and needs your own API key. Paste it into the `api_key="..."` line and do not commit it.
6. 2.5 reads the saved outputs of 2.2 to 2.4 for the same video, so run those first.

Libraries: PyTorch, torchvision, transformers, ultralytics, roboflow, OpenCV, NumPy, Matplotlib.

## Not in this repository

- **Campus videos:** they show people.
- **Datasets:** TuSimple (Kaggle, copyright-authors terms) and the Roboflow "Formula Student Cones" dataset (MIT licence). Download them yourself.
- **Trained weights:** `lane_seg_best.pt`, `lane_poly_best.pt` and the YOLO `best.pt` are saved on Drive. Re-train with the notebooks, or ask the author.

## Known limitations

- PolyLaneNet is a reimplementation of the idea, not the authors' code; UFLD v2 was not attempted.
- Road segmentation uses pretrained SegFormer without fine-tuning on campus roads.
- The cone detector was never tested on real campus cone footage; the cone mode in 2.5 was tested only with synthetic cones.
- The BEV assumes flat ground and a steady camera and has no metric scale.
- Models mostly fail on the night videos.
