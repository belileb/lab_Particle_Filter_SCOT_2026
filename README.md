# Particle Filter for Visual Object Tracking

A small computer vision lab demonstrating **single-object visual tracking under uncertainty** using a stochastic particle filter, implemented in Python with OpenCV and NumPy.

Developed for the **Soft Computing Optimization Techniques (SCOT)** course, Applied Artificial Intelligence programme, Singidunum University, 2025/2026.

## Demonstration

![Selected frames showing the estimated bounding box and particle cloud](images/tracking_keyframes.png)

The blue rectangle is the estimated object bounding box; green dots represent the particle cloud. The object is initialized manually in the first frame (yellow rectangle).

- [Original input video](red.mp4)
- [Annotated tracking video](red_tracked_particle_filter_HS.mp4)
- [Implementation notebook](particle_filter_HS.ipynb)
- [Companion essay (PDF)](docs/essay.pdf)

## Approach

1. **Initialize:** manually select a region of interest using OpenCV. Store a normalized 2D Hue–Saturation histogram as the fixed reference appearance.
2. **Predict:** propagate 400 particles using a noisy, damped constant-velocity model. Vary bounding-box dimensions to allow moderate scale changes.
3. **Update:** compare each candidate patch's HSV histogram with the reference using the Bhattacharyya coefficient, combined with a motion-consistency term. Normalize weights.
4. **Estimate and resample:** compute the weighted mean of the particle states; sample particles according to their weights and inject exploratory particles to maintain diversity.

Each particle represents a six-dimensional state: `[cx, cy, vx, vy, w, h]` (center, velocity, width and height).

## Results and diagnostics

![Normalized effective sample size and estimated object trajectory](images/tracking_analysis.png)

The demonstration processes a self-recorded indoor video of 280 frames (1920 × 1080 at 30 fps). It follows a red ball during much of the sequence, including moderate motion and partial occlusion. At frame 125, normalized effective sample size reaches its lowest value in the recorded run. During severe occlusion, the estimated box drifts and briefly follows a distractor; the tracker later recovers.

**Important:** normalized effective sample size (ESS) indicates how evenly particle weights are distributed. It is a diagnostic of weight degeneracy, not a calibrated probability that the target is correctly located. No ground-truth annotations, accuracy benchmark, or measured real-time processing speed are claimed.

## Run locally

Install Python and use the same environment as the Jupyter notebook. From a terminal in this repository:

```bash
python -m pip install -r requirements.txt
```

1. Open `particle_filter_HS.ipynb` in VS Code with the Python and Jupyter extensions, or in Jupyter Notebook.
2. Select the Python environment containing the dependencies.
3. Ensure `red.mp4` is next to the notebook.
4. Run the cells in order. When the OpenCV window opens, draw a rectangle around the object and press Enter or Space to confirm.
5. Inspect the annotated frames, diagnostic plots and exported MP4.

The ROI selection uses a local graphical desktop; it will not work unchanged in a headless environment. The notebook loads full-resolution frames into memory, so larger videos may require more RAM. Random sampling means the exact tracking path can differ between runs.

## Key parameters

| Parameter | Default | Purpose |
| --- | ---: | --- |
| Particles | 400 | Number of state hypotheses |
| Histogram bins | 32 × 32 | Hue/Saturation appearance representation |
| Motion noise | 25 px | Standard deviation of position perturbation |
| Velocity noise | 4 px/frame | Velocity perturbation |
| Scale noise | 2.5 px | Bounding-box size perturbation |
| Random injection | 10% | Local and global exploration |
| Motion weight | 0.35 | Strength of motion consistency |

## Limitations and possible extensions

A fixed color histogram can confuse similarly colored distractors and cannot reliably handle every occlusion or appearance change. Possible next steps are adaptive appearance features, adaptive particle counts, ground-truth evaluation and more efficient frame processing.

## Author

Ivan Petrović — academic laboratory project for SCOT, 2025/2026.
