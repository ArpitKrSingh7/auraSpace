# AuraSpace Presentation Script — Arpit Kumar Singh (`CS23I1022`)

> **Speaker Flow:**
> 1. **Arpit (You):** Slide 1 (Title) → Slide 2 (Problem & Motivation) → Slide 3 (System Architecture) → *Pass mic to Faraz*
> 2. **Faraz:** Slides 4–6 (Pillar I: Image Processing) → *Passes mic back to you*
> 3. **Arpit (You):** Slide 7 (Detection & Metric Depth) → Slide 8 (RANSAC Room Fitting & Pose Projection) → Slide 9 (2-Point Calibration & Multi-View `Sim(3)`) → *Pass mic to Abdur for Pillar III (ICG, Slides 10–13)*

---

## Part 1: Introduction & System Architecture (Slides 1–3)

### Slide 1 — Title Slide (~30–40 seconds)

> **On screen:** Title "AuraSpace: Turning Room Photographs into an Interactive 2D/3D Space Planner", Team names, and the Hostel Room A-146 4-step strip (`Input Photo → Vision Draft → 3D Scene → 2D Plan`).

**Speak:**
"Good morning/afternoon Sir. I am Arpit, and along with my teammates Faraz and Abdur, we built **AuraSpace** — an end-to-end browser-based 2D and 3D space planner that bridges **Image Processing**, **Computer Vision**, and **Interactive Computer Graphics** in one workflow.

In short, AuraSpace lets a user upload one to five ordinary phone photographs of a messy real room, inspect exactly how the computer processes and interprets those pixels, extract an honest, editable 3D floor-and-furniture draft, and rearrange the room in real time before physically moving anything."

*(Click to Slide 2)*

---

### Slide 2 — Problem Statement & Motivation (~60–75 seconds)

> **On screen:** Left column (Hostel Room A-146 story, manual CAD problem, black-box AI scan problem), Middle/Right (3-pillar solution + actual Hostel Room A-146 doorway photo & studio screenshot).

**Speak:**
"The motivation came directly from a real problem we ran into in our own hostel room — **Room A-146**, which is roughly 10 by 10 feet with two steel beds, a study desk, a chair, a cupboard, and an inward-opening door *(point to the Hostel Room A-146 photo on the right)*. Whenever you want to try a new arrangement in a room that tight, hauling steel beds around just to discover afterward that a door won't open properly wastes a lot of effort.

When we looked at existing tools, we saw two flawed extremes:
1. **Manual CAD planners** ask you to measure every wall, desk, and door offset with a measuring tape upfront before you can even start designing — so most users give up early.
2. **Black-box 'one-click AI scan' apps** do the opposite: they take a single photo, hallucinate walls behind the camera, guess dimensions without calibrated camera intrinsics, and lock you into geometry that looks polished on screen but is geometrically wrong.

So we designed AuraSpace around **honest photo-to-3D planning** across three pillars:
- First, **Image Processing** normalizes the phone photo, lets users inspect contrast, edges, contours, and histograms, and erases furniture cleanly using human-reviewed masks.
- Second, **Computer Vision** detects furniture, predicts metric depth, fits a bounded RANSAC floor-and-wall draft, and leaves unseen edges explicitly editable.
- Third, **Interactive Computer Graphics** renders everything in a synchronized 3D cutaway, first-person walkthrough, and 2D floor plan with collision detection.

Before diving into each pillar, let me briefly show how the full system is engineered."

*(Click to Slide 3)*

---

### Slide 3 — System Architecture & The Three Pillars (~60–75 seconds)

> **On screen:** 3-layer full-stack architecture diagram (`fig_system_architecture.png`: Client Layer → Next.js API Proxy & Validation Layer → Python Vision & IP Service).

**Speak:**
"Rather than keeping disconnected Python notebooks, we built AuraSpace as a complete **three-layer full-stack application**:

- **At the top is the Client Layer** *(point to top green box)* — built with Next.js 14, React, TypeScript, and Three.js / React Three Fiber. When a user uploads 1 to 5 photos, the browser stores the **untouched original file** byte-for-byte in IndexedDB, while creating a **normalized 1280-pixel working preview** so every UI click, mask, and vision coordinate stays aligned. It also hosts browser-side pixel tools, a brush mask editor, and even an offline TensorFlow.js `COCO-SSD` fallback.
- **In the middle is our Next.js API Proxy & Validation Layer** *(point to middle blue box)* — exposing `/api/vision/process`, `/analyze`, `/reconstruct`, and `/inpaint`. Every request goes through strict **Zod schema validation** and a **3.6 MB payload guard**, keeping backend URLs and service tokens hidden from the browser.
- **At the bottom is our Python FastAPI Vision & IP Service** *(point to bottom orange box)* — running OpenCV, PyTorch, Torchvision, and Transformers. It hosts classical image processing on `/process`, Mask R-CNN + Depth Anything V2 + bounded RANSAC on `/analyze`, multi-view registration on `/reconstruct`, and Big-LaMa generative inpainting on `/inpaint`.

With the overall architecture in place, let me hand over to **Faraz**, who will walk through **Pillar I — Image Processing**, and show what clean rasters and reviewed masks it prepares for the rest of the pipeline."

> **Handoff to Faraz:** *(Faraz presents Slides 4, 5, 6: EXIF orientation, BT.601 grayscale, CIE $L^*a^*b^*$ CLAHE, Sobel vs Canny, contours, 256-bin RGB histograms, brush removal masks, and Big-LaMa vs Telea inpainting.)*

---

## Part 2: Pickup from Faraz → Computer Vision Deep Dive (Slides 7–9)

*(Faraz finishes Slide 6 on Big-LaMa & exact pixel compositing and passes the mic back to you.)*

*(Click to Slide 7)*

### Slide 7 — Pillar II: Mask R-CNN Detection & Metric Depth Estimation (~90 seconds)

> **On screen:** Slide 7 (`PILLAR II: COMPUTER VISION — Mask R-CNN Detection & Metric Depth Estimation`: left = Furniture Detection & Filtering; right = Metric Depth Contract + `fig_cv_pipeline_real.png` / detection & depth visuals).

**Speak:**
"Thank you, Faraz. So picking up directly from what Image Processing just gave us:
Notice **two crucial rules** at the boundary between Image Processing and Computer Vision:
1. First, Computer Vision takes Faraz's **EXIF-corrected, orientation-normalized BGR/RGB raster** (bounded to 1280 px from upload and 1024 px inside the detector) along with **morphologically cleaned contours** and **brightness/sharpness quality scores**.
2. Second — and equally important — CV intentionally runs on the **original normalized photograph**, *never* on the Big-LaMa inpainted preview or CLAHE-altered image, because inpainted pixels are synthesized guesses rather than real geometric evidence.

Now let's see what happens inside `/analyze` on the Python server, starting with **two neural models** on Slide 7:

1. **First is Semantic Detection & Instance Segmentation via Mask R-CNN (ResNet50-FPN v2, pretrained on COCO):**
   Instead of training an unstable detector from scratch on a small dataset, we use transfer learning and filter COCO's 80 classes down to the **6 indoor furniture classes** our planner maps directly (`chair`, `couch`, `potted plant`, `bed`, `dining table`, and `refrigerator`).
   We intentionally set a lower score threshold of **0.20** with batched **Non-Maximum Suppression (IoU 0.40)** so harder objects like a cluttered study desk aren't silently dropped.
   On our real **Hostel Room A-146** doorway photo, Mask R-CNN detects:
   - the foreground chair at **99.65%**,
   - the two beds at **99.34%** and **84.31%**,
   - and the laptop study desk at **28.30%**.
   *(Point to detection visual / duplicate note)* Interestingly, a messy bedsheet on the near bed also triggered an overlapping `dining table` prediction at **61.64%**. Instead of letting that create duplicate furniture, our `duplicate_mask` check compares mask overlap between competing `bed` and `table` boxes and automatically unchecks the lower-confidence duplicate by default — while still keeping it visible in the review checklist. For each accepted mask, we run a small $3\times 3$ morphological closing, extract its simplified contour polygon via `approxPolyDP`, and sample its **median RGB hex color** so the 3D beds and black chair automatically match the real room colors. If the Python server is offline, the browser automatically falls back to TensorFlow.js `COCO-SSD`.

2. **Second is Monocular Metric Depth Estimation via Depth Anything V2 Metric Indoor (Small, Hypersim):**
   Early on, we noticed a critical trap: standard relative depth models (like basic MiDaS) or colorful heatmaps cannot distinguish a 3-meter hostel room from a 10-meter hall because they lack metric scale. So we enforce a **strict metric depth contract**: our geometric fitter *only* accepts optical-axis depth $Z$ in **metres** from Depth Anything V2 Metric Indoor. Heuristic gradient depth and Magma colorized previews are explicitly tagged non-metric and blocked from driving 3D dimensions. When raw depth is sent over HTTP, we encode it losslessly as a **16-bit PNG in millimetres**. On our doorway photo, predicted depth ranges cleanly from **0.36 m** on the foreground door edge up to **8.13 m** through the window glass."

*(Click to Slide 8)*

---

### Slide 8 — Bounded RANSAC Room Fitting & Furniture Pose Projection (~90–105 seconds)

> **On screen:** Slide 8 (`PILLAR II: COMPUTER VISION — Bounded RANSAC Room Fitting & Furniture Projection`: Floor/wall reconstruction on top/left, Surface-to-floor furniture pose projection on bottom/right, green floor support evidence).

**Speak:**
"Now that we have per-pixel metric depth $Z$ and furniture masks, Slide 8 shows how `room_reconstruction.py` and `furniture_layout.py` convert a flat 2D depth map into a 3D room shell and furniture poses — purely deterministically, without any black-box layout network.

First, for the **Room Floor & Walls**:
1. **Furniture Exclusion & Pinhole Backprojection:** We mask out all dilated furniture bounding boxes so beds, pillows, and chairs can *never* vote as floor points. From the remaining pixels, we sample up to **8,000 points** and backproject each $(u, v, Z)$ pixel into 3D camera coordinates using either user-provided camera intrinsics $(f_x, f_y, c_x, c_y)$ or an explicitly disclosed **60-degree horizontal FOV** pinhole assumption.
2. **Bounded Floor RANSAC + SVD:** Over **180 RANSAC trials** on the lower image (or inside a user-marked 4-corner floor patch), we sample 3 points to propose a plane, immediately rejecting any plane tilted more than $\sim 48^\circ$ from horizontal ($n_y < 0.67$) or outside plausible camera height ($0.25\text{ to }3.5\text{ m}$). We filter out unstable grazing rays near the horizon and refine the inlier plane twice using **Singular Value Decomposition (SVD)**. On our Hostel Room A-146 photo, RANSAC recovered **1,587 floor inliers** out of 4,903 valid depth samples with a median plane residual of just **6.9 millimetres** *(point to green floor support grid)*.
3. **Vertical Walls & Honest Boundary Tagging:** Points above the floor feed up to **3 sequential vertical-plane RANSAC loops** constrained perpendicular to the floor normal, establishing our Manhattan X/Z axes. Crucially, `_limits` checks whether a fitted wall actually bounds 96% of the floor support: if yes, that edge is tagged **`observed-wall`**; if the floor ends merely because of occlusion or camera crop, it stays tagged **`view-limit`** so we never pretend an unseen edge is a measured wall.

Second, for **3D Furniture Pose Projection (`furniture_layout.py`)**: *(point to bottom half of Slide 8)*
A naive shortcut people try is projecting the 2D bounding box center of a bed onto the floor homography — which fails badly because a bed's center pixel sits on the mattress above the floor, pushing the bed *behind* its true position!
Instead, we rasterize each object's **mask polygon ROI**, backproject its surface pixels to 3D, filter points between **0.06 m and 3.0 m** above the floor, project them **orthogonally straight down onto the fitted floor XZ plane**, and extract its 3%–97% bounding extents and yaw orientation using **2D SVD**."

*(Click to Slide 9)*

---

### Slide 9 — Two-Point Floor Calibration & Multi-View `RootSIFT + Sim(3)` (~75–90 seconds)

> **On screen:** Slide 9 (`PILLAR II: COMPUTER VISION — Two-Point Floor Calibration & Multi-View RootSIFT + Sim(3)`: Left = 2-Point Scale Anchor + real finding `4.59×5.70 m` vs `3.05×3.05 m`; Right = Multi-View pipeline + `1,056 -> 1,055` synthetic vs `9 -> 0` real hostel pair).

**Speak:**
"Finally, Slide 9 addresses two major real-world CV problems we discovered while testing on Hostel Room A-146: **monocular scale drift** and **multi-photo registration**.

First, **Independent Scale Calibration**:
When we ran single-view reconstruction on our actual **3.05 m × 3.05 m** (10 × 10 ft) hostel room without camera calibration, the assumed 60° FOV stretched the uncalibrated draft to **4.59 m × 5.70 m**. Why? Smartphone lenses typically have a wider field of view than 60°, and monocular metric depth priors carry global scale drift.
Instead of falling into the trap of stretching furniture whenever someone edits a wall length, we separate the two operations cleanly:
- Editing **room width or length** moves the walls independently without distorting furniture dimensions.
- To fix scale globally, our **2-Point Floor Anchor** lets the user click two points directly on the green RANSAC floor evidence and enter one tape-measured distance. Those two pixels project through our $3\times 3$ **DLT floor homography $\mathbf{H}$**, computing a single uniform scale factor $s = L_{\text{measured}} / \|\mathbf{H}\mathbf{p}_2 - \mathbf{H}\mathbf{p}_1\|_2$ that scales the room and furniture together cleanly.

Second, **Multi-View Registration (`multi_view.py`)**:
AuraSpace accepts **1 to 5 photos** and attempts sparse registration using **2,200 RootSIFT features** per image (L1-normalized, square-root SIFT), bidirectional Lowe ratio matching (`0.80`), epipolar filtering with **`USAC_MAGSAC`**, and a 600-trial **Kabsch-Umeyama $\mathrm{Sim}(3)$ RANSAC** fit backed by four strict verification gates: scale bounds `(0.5, 2.0)`, median 3D residual $\le 9\text{ cm}$, agreement within $15^\circ$ and $25\text{ cm}$ with independently fitted floor planes, median pixel reprojection error $\le 10\text{ px}$, and at least 12% spatial spread.

On controlled overlapping synthetic views *(point to multi-view verification)*, we get **1,056 matches and 1,055 inliers**, fusing the views into one shared floor frame. However, when we tested two real hostel photos separated by a **wide ~90-degree turn** across plain painted walls, only **9 mutual RootSIFT matches** and **0 epipolar pairs** survived. Instead of forcing a broken merge, our safety gates cleanly promote the doorway shot as the **Anchor** draft and preserve the corner shot as a clickable **Reference** view.

That brings our Computer Vision draft into the browser review screen — and once the user clicks **Build my room**, all of that geometry flows into **Pillar III: Interactive Computer Graphics**, which **Abdur** will present next."

> **Handoff to Abdur:** *(Abdur presents Slides 10–13: Three.js scene graph, 3 cameras, 19 procedural models, raycasting, hinged openings, SAT collision detection, Bresenham rasterizer, SVG/JSON/PNG export, and final verification summary.)*

---

## Quick 30-Second Condensed Backup (If Sir Says "Keep It Brief")

- **Slides 1–3:** *"AuraSpace turns 1–5 real room photos into an editable 2D/3D space planner across 3 layers: a Next.js + Three.js browser studio, a Zod-validated API proxy, and a Python FastAPI vision backend. Unlike black-box AI apps, every uncertain dimension or hidden wall stays explicitly editable. Faraz will cover Image Processing first."*
- **Slides 7–9:** *"Using the EXIF-normalized, bounded rasters from IP, our CV pipeline runs Mask R-CNN (filtering 80 COCO classes down to 6 furniture categories) and Depth Anything V2 Metric Indoor to get optical-axis depth in metres. We exclude furniture boxes, backproject up to 8,000 pixels, fit the floor and up to 3 vertical walls via bounded RANSAC + SVD (1,587 floor inliers, 6.9 mm median residual on Room A-146), and project furniture mask surfaces vertically onto the floor using 2D SVD. Finally, a 2-point DLT floor homography anchor corrects uncalibrated FOV scale drift, and a gated RootSIFT + USAC_MAGSAC + Kabsch-Umeyama Sim(3) pipeline aligns overlapping multi-views while safely falling back on wide ~90° turns."*
