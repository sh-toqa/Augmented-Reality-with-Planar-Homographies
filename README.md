# 📖 Augmented Reality with Planar Homographies

This project plays a video on top of a book in another video. In every frame it finds the book cover, estimates the homography between the reference cover and the frame, and warps the source video onto the book.

The core geometry is **implemented from scratch** in NumPy: the normalised Direct Linear Transform (DLT), RANSAC, and inverse warping. OpenCV is used only for SIFT features, video I/O, and as a reference to check the results.

<p align="center">
  <img src="assets/demo.gif" width="480" alt="AR demo">
</p>

## How it works

```
reference cover ──► SIFT ─┐
                          ├─► ratio-test matches ─► DLT + RANSAC ─► H ─► inverse warp ─► composited frame
book video frame ─► SIFT ─┘                                                    ▲
                                                     source video frame ───────┘
                                                     (letterbox removed, cropped to cover aspect)
```

1. **Feature matching:** SIFT keypoints on the cover (computed once) and on each frame, filtered with Lowe's ratio test.
2. **Homography (from scratch):**
   - Each correspondence adds two rows to a linear system $A\mathbf{h} = 0$. The solution is the right singular vector of $A$ with the smallest singular value.
   - Points are normalised (centred, mean distance $\sqrt{2}$) first, so the system is well conditioned.
   - **RANSAC** fits $H$ to random 4-point samples, keeps the model with the most inliers, and refits on all of them.
3. **Validation:** the from-scratch $H$ is compared with `cv2.findHomography` by projecting the cover's corners into the frame.
4. **Source preparation:** the letterbox bars are detected and removed, then each frame is centre-cropped to the cover's aspect ratio so the overlay isn't stretched.
5. **Inverse warping:** every pixel inside the projected cover region is mapped back through $H^{-1}$ to sample the source frame. This is vectorised with NumPy and leaves no holes, unlike forward warping.
6. **Video assembly:** composited frames are written to `output.mp4` at the original frame rate.

## Project structure

```
.
├── ar.ipynb          # Full pipeline, step by step with visualisations
├── output.mp4        # Resulting AR video
├── assets/demo.gif   # Preview for this README
├── requirements.txt
└── data/             # Input files (not included, see below)
```

## Getting started

```bash
git clone https://github.com/sh-toqa/Augmented-Reality-with-Planar-Homographies.git
cd Augmented-Reality-with-Planar-Homographies
pip install -r requirements.txt
```

Put the input files in `data/`:

| File | Description |
|---|---|
| `cv_cover.jpg` | Reference image of the book cover |
| `book.mov` | Video of the book being moved around |
| `ar_source.mov` | Video to project onto the book |

Then open `ar.ipynb` and run all cells. To use OpenCV's homography instead of the from-scratch one, call `create_ar_video(..., use_opencv=True)`.

## Key parameters

| Parameter | Default | Meaning |
|---|---|---|
| `RATIO_THRESHOLD` | 0.26 | Lowe's ratio test; lower is stricter |
| `MAX_MATCHES` | 50 | Best matches kept per frame |
| `RANSAC_ITERATIONS` | 1000 | Random 4-point samples per frame |
| `RANSAC_THRESHOLD` | 5.0 px | Reprojection error for a match to count as an inlier |

## Possible improvements

- Bilinear instead of nearest-neighbour sampling
- Temporal smoothing of $H$ to reduce frame-to-frame jitter
- Tracking features with optical flow instead of re-detecting SIFT every frame
- Occlusion handling (e.g. a hand in front of the book)

## Acknowledgements

Built for the Computer Vision course (Computer and Communications Engineering), Faculty of Engineering, Alexandria University. The input videos and cover image were provided as course materials.
