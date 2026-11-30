# AuraSpace — PPT-Aligned Study Guide & Counter-Question Defense

> **How to read this doc:** Everything here is aligned directly with **Slides 1–13 of the AuraSpace PPT** — written cleanly around concepts, pipeline flow, IP → CV connections, model choices, PPT numbers, limitations, and the exact counter-questions Sir is likely to ask. (No internal code-file clutter.)

---

## 1. Overall Flow of the Application (Slides 1–3)

Think of AuraSpace as a **3-layer full-stack pipeline** that goes from a messy room photograph to an interactive 3D/2D space planner:

1. **Client Layer (Browser Studio — Next.js, React, TypeScript, Three.js):**
   - User uploads **1 to 5 phone photos** (`JPG / PNG / WebP`, up to `8 MB` / `20 MP`).
   - **Original vs. Working Image:** The untouched original bytes are saved safely in browser **IndexedDB** (can be downloaded anytime), while a **1280 px bounded working copy** is created on canvas so every UI click, mask, and vision coordinate stays consistent.
   - Instant lightweight pixel tools (Grayscale, Contrast, Sobel, Bresenham grid), the **Brush Mask Editor**, and an offline **TF.js `COCO-SSD`** detector fallback run directly in the browser.
2. **Next.js API Proxy & Validation Layer (`/api/vision/*`):**
   - Sits between the browser and Python backend.
   - Validates every request using **Zod schemas**, enforces a **3.6 MB payload limit**, and hides backend URLs/tokens from the client.
3. **Python FastAPI Vision & Image Processing Service (OpenCV, PyTorch, Transformers):**
   - **`/process`:** Classical OpenCV IP operations (CLAHE, Canny, Contours, 256-bin RGB Histograms).
   - **`/inpaint`:** Reviewed mask rasterization + **Big-LaMa** neural inpainting (or OpenCV Telea/Navier-Stokes fallback).
   - **`/analyze`:** **Mask R-CNN** detection + **Depth Anything V2 Metric Indoor** + **Bounded RANSAC** floor/wall fitting + **3D furniture pose projection**.
   - **`/reconstruct`:** Multi-view (**1–5 photos**) sparse registration using **RootSIFT + `USAC_MAGSAC` + Kabsch-Umeyama $\mathrm{Sim}(3)$**.
4. **Human-in-the-Loop Review → 3D/2D Interactive Studio:**
   - Before entering 3D, the user reviews numbered detections, unchecks false duplicates, marks missed furniture, checks green RANSAC floor evidence, optionally calibrates scale with 2 floor points, and clicks **Build my room** → launching the Three.js 3D cutaway, first-person walkthrough, and 2D floor plan.

---

## 2. How Image Processing (IP) Helps Computer Vision (CV)

If Sir asks: *"Faraz covered Image Processing and you are covering Computer Vision — what exact inputs is CV taking from IP, and how does IP help CV?"*

### What IP Supplies Directly to CV
1. **EXIF Orientation Normalization (Pillow EXIF transpose):**
   - Phone cameras store portrait photos (like our `960 × 1280` Hostel Room A-146 doorway photo) sideways with an EXIF rotation flag. IP transposes the pixels *before* CV runs.
   - **Why CV needs this:** Depth Anything V2 expects "up" to be ceiling and "down" to be floor, and our RANSAC floor fitter explicitly checks the lower half of the image and upright floor normals ($n_y \ge 0.67$). A sideways image would completely break floor detection!
2. **Bounded Resolution & Color Space Normalization:**
   - IP caps working images at **1280 px** (and detector pre-processing caps at **1024 px**) so CPU inference stays fast (~6.25 s) without running out of memory, and converts OpenCV `BGR` to `RGB` tensors expected by Mask R-CNN and Depth Anything V2.
3. **Morphological Closing & Simplified Polygon Contours:**
   - Raw neural segmentation masks contain small holes and thousands of jagged boundary pixels. IP applies a **$3\times 3$ morphological closing**, extracts the boundary with `findContours`, simplifies it via **Douglas-Peucker (`approxPolyDP`)**, and computes **median RGB hex color**.
   - **Why CV needs this:** The 3D Furniture Pose Projector uses that simplified polygon mask to sample *only pixels lying on that object's surface* (rather than taking a rectangular box that includes walls/floor behind it), and the median hex color automatically colors the 3D furniture (e.g., black chair, purple/tan beds).
4. **Image Quality Scores & Classical Line Diagnostics:**
   - Grayscale luminance + Laplacian variance sharpness sort multi-view photos so the sharpest, brightest view is analyzed first and prioritized as Anchor.
   - Gaussian blur + Canny edges + Probabilistic Hough lines act as structural fallback/diagnostics when depth floor fitting fails.

### What CV Intentionally Does **NOT** Take from IP (Crucial Distinction!)
- **CV never feeds Big-LaMa inpainted images into reconstruction or depth estimation:** Inpainting *synthesizes* plausible floor tiles behind erased furniture; using synthesized pixels for 3D fitting would turn visual guesses into fake measurements.
- **CV never feeds CLAHE-equalized or Sobel-filtered images into Mask R-CNN or Depth Anything V2:** Both pretrained neural networks expect natural RGB lighting statistics; CLAHE is strictly for *human* inspection in the Analysis Lab (e.g., seeing under-desk shadows).

---

## 3. Role of Every Computer Vision Component (Slides 7, 8, 9)

### Slide 7 — Detection & Metric Depth
1. **Mask R-CNN (ResNet50-FPN v2, pretrained on COCO):**
   - Gives **both** object labels/bounding boxes *and* per-pixel instance masks.
   - Filters COCO's 80 classes down to **6 furniture categories** (`chair`, `couch`, `potted plant`, `bed`, `dining table`, `refrigerator`).
   - Uses a lower confidence threshold (**0.20**) + Non-Maximum Suppression (**IoU 0.40**) so harder items like our cluttered study desk (`28.3%`) aren't missed.
   - **Overlap Safeguard:** Compares mask IoU between overlapping `bed` and `dining table` boxes to auto-uncheck false duplicates caused by messy bedsheets (`61.6%` table over `84.3%` bed).
   - **Offline Fallback:** Uses **TensorFlow.js `COCO-SSD`** inside the browser when the Python backend is unavailable.
2. **Depth Anything V2 Metric Indoor:**
   - Predicts per-pixel **optical-axis depth $Z$ directly in metres** (e.g., `0.36 m` foreground door to `8.13 m` outside window on Room A-146).
   - **Strict Metric Contract:** Only true metric depth in metres drives 3D reconstruction; 8-bit Magma colorized heatmaps and heuristic gradient depth are strictly for visualization and cannot generate room dimensions. Over HTTP, raw metric depth is sent losslessly as a **16-bit millimeter PNG**.

### Slide 8 — Bounded RANSAC Room Fitting & Furniture Pose Projection
1. **Furniture Box Exclusion + Pinhole Backprojection:**
   - Dilates all detected furniture boxes so beds/chairs can **never** vote as floor points.
   - Samples up to **8,000** remaining valid depth pixels and converts $(u, v, Z)$ into 3D camera points $(X, Y, Z)$ using either calibrated intrinsics $(f_x, f_y, c_x, c_y)$ or the disclosed **$60^\circ$ horizontal FOV** assumption.
2. **Bounded Floor RANSAC + SVD:**
   - Runs **180 RANSAC trials** in the lower half of the image (or a user-marked 4-corner floor patch).
   - Rejects physically impossible planes: floor normal must be roughly upright ($n_y \ge 0.67$, within $\sim 48^\circ$ of level) and camera height must be between **$0.25\text{ m}$ and $3.5\text{ m}$**.
   - Rejects noisy grazing rays near the horizon and refines the inlier plane using **SVD** (Singular Value Decomposition).
3. **Vertical Wall Fitting & Honest Boundary Tags:**
   - Fits up to **3 vertical wall planes** constrained perpendicular to the fitted floor normal, aligning the room to a rectangular **Manhattan coordinate frame**.
   - Checks whether each fitted wall actually bounds the floor support: if yes → tagged **`observed-wall`**; if the edge is just a photo crop or furniture occlusion → tagged **`view-limit`** (never pretending an unseen edge was measured).
4. **3D Furniture Surface-to-Floor Projection:**
   - Instead of mapping a bed's 2D box center onto the floor homography (which assumes $y=0$ and pushes tall beds *behind* their real position), we backproject each furniture **mask ROI** into 3D, filter points **$0.06\text{–}3.0\text{ m}$** above the floor, project them **vertically straight down** onto the floor XZ plane, and compute footprint size + yaw orientation via **2D SVD**.
5. **Floor Evidence UI:**
   - Displays the green RANSAC floor support samples so the user can visually verify where the floor was detected or mark a 4-corner convex patch to refit.

### Slide 9 — Two-Point Floor Calibration & Multi-View Registration
1. **Independent 2-Point Floor Scale Calibration:**
   - Uncalibrated 60° FOV stretched our `3.05 × 3.05 m` hostel room to `4.59 × 5.70 m`.
   - Clicking **2 points on the green floor evidence** + entering one tape distance projects both points through the **$3\times 3$ DLT floor homography** and computes a single uniform scale factor ($s = L_{\text{measured}} / d_{\text{homography}}$) across the draft.
   - Editing room width/length manually moves the walls independently without distorting furniture sizes.
2. **Multi-View Sparse Registration (1–5 Photos):**
   - Extracts up to **2,200 RootSIFT** keypoints per view → bidirectional matching → **`USAC_MAGSAC`** epipolar filtering → **Kabsch-Umeyama $\mathrm{Sim}(3)$ RANSAC** (rotation + uniform scale + translation).
   - Enforces strict verification gates (scale bounds, 3D residual, floor-plane agreement, pixel reprojection error, spatial spread). If a viewpoint jump is too wide or walls are blank (like our ~90° hostel pair), it safely elects the strongest view as **Anchor** and keeps the other as a clickable **Reference** view without corrupting the layout.

---

## 4. Plain-English Explanation of Every Term in the PPT

### Image Processing Terms (Slides 4–6)
- **EXIF Transpose:** Reading the phone camera's hidden rotation tag and rotating the pixel matrix upright before any processing.
- **BT.601 Grayscale ($Y = 0.299R + 0.587G + 0.114B$):** Perceptual conversion from color to brightness using green-heavy weights matching human eyes.
- **CIE $L^*a^*b^*$ CLAHE ($8\times 8$ tiles, `clip = 2.0`):** Converts color into lightness ($L^*$) + color channels ($a^*, b^*$), then boosts local contrast *only* on $L^*$ inside $8\times 8$ grid tiles capped by a clip limit — revealing shadows under beds/desks without distorting wall/fabric colors or blowing out bright areas.
- **Sobel vs. Canny Edges:** Sobel applies $3\times 3$ horizontal and vertical derivative filters to show edge strength ($\sqrt{G_x^2 + G_y^2}$). Canny adds Gaussian smoothing, thins edges to 1 pixel (non-maximum suppression), and uses two thresholds (hysteresis) to keep clean connected structural edges.
- **Contours & Douglas-Peucker (`approxPolyDP`):** Dilates Canny edges slightly to close tiny 1 px gaps, traces closed outlines (`findContours`), and simplifies jagged pixel chains into clean polygons (`approxPolyDP`).
- **256-Bin RGB Histogram:** Counts how many pixels fall into brightness levels `0–255` for Red, Green, and Blue — showing dark furniture/shadow peaks (`bins 15–35`) vs bright cream floor/wall peaks (`bins 165–195`).
- **Big-LaMa (Fast Fourier Convolutions) vs. OpenCV Telea:** Telea fills holes locally from the boundary inward, which blurs medium/large objects. Big-LaMa uses Fast Fourier Convolutions (FFCs) whose receptive field sees the whole image at once — allowing it to continue straight desk edges and tile grout lines cleanly behind removed furniture.
- **Bit-Exact Outside-Mask Composition:** Copying generated pixels *only* inside the user-reviewed mask (`mask > 0`) so every pixel outside the mask remains 100% identical to the input image.

### Computer Vision Terms (Slides 7–9)
- **Mask R-CNN (ResNet50-FPN v2):** Two-stage neural network: ResNet50 + Feature Pyramid Network extracts multi-scale image features; a proposal network suggests object regions; RoIAlign predicts class label, bounding box, and a per-pixel segmentation mask simultaneously.
- **Transfer Learning:** Reusing weights pretrained on 80-class COCO instead of training from scratch, then filtering down to our 6 indoor furniture classes.
- **Non-Maximum Suppression (NMS) & IoU:** Intersection-over-Union ($\frac{\text{Overlap}}{\text{Union}}$) measures box/mask overlap. NMS keeps the highest-confidence detection and removes duplicate overlapping boxes above `0.40` IoU.
- **Optical-Axis Depth ($Z$):** True perpendicular distance in metres along the camera's forward viewing axis (as opposed to *relative depth* which has unknown scale, or *Magma heatmaps* which are just 0–255 color maps for display).
- **16-Bit Millimeter PNG:** Stores integer millimetres (`0` to `65,535 mm` = `65.535 m`) losslessly without 8-bit quantization banding.
- **Pinhole Camera Intrinsics ($f_x, f_y, c_x, c_y$):** Focal lengths and image optical center used to turn 2D pixel $(u, v)$ + depth $Z$ back into 3D point $(X, Y, Z)$: $X = \frac{(u-c_x)Z}{f_x},\; Y = \frac{(v-c_y)Z}{f_y}$.
- **RANSAC (Random Sample Consensus):** Repeatedly picks minimal random point triplets (e.g., 3 points to define a plane over 180 trials), counts how many points lie close to that plane (inliers), and selects the best plane — ignoring noise and clutter outliers.
- **SVD (Singular Value Decomposition):** Used twice: (1) on 3D floor inliers to refine the exact best-fit plane normal; (2) on 2D projected furniture points to find the object's major length/width axes and rotation angle (2D PCA).
- **Manhattan Room Prior:** Assumption that room walls meet the floor at $90^\circ$ along two orthogonal axes.
- **`observed-wall` vs. `view-limit`:** Honest edge labels distinguishing a real wall observed in depth vs an unconfirmed boundary caused by photo cropping or furniture blocking the view.
- **DLT Floor Homography:** A $3\times 3$ projective matrix solved via Direct Linear Transform mapping 2D floor pixels to 2D floor-plan coordinates.
- **RootSIFT:** $L_1$-normalized and square-rooted SIFT descriptors (comparing via Hellinger similarity instead of Euclidean distance), much stronger for matching indoor textures across views.
- **`USAC_MAGSAC`:** Modern robust epipolar outlier filter (Fundamental Matrix) that doesn't depend on one brittle fixed pixel threshold.
- **Kabsch-Umeyama $\mathrm{Sim}(3)$:** Closed-form SVD solver computing optimal 3D rotation, uniform scale, and translation aligning two 3D camera views.

### Interactive Computer Graphics Terms (Slides 10–12 — Quick Context)
- **Unified Scene Graph:** One shared Three.js 3D hierarchy driving all 3 views (3D Cutaway Perspective `38°`, Inside Walkthrough `68°`, and 2D Orthographic Floor Plan) so edits sync automatically.
- **Demand-Driven Rendering:** Re-renders the WebGL canvas only when camera or state changes, saving GPU/battery.
- **Procedural Geometry & NDC Raycasting:** 19 furniture models built mathematically from primitives so resizing doesn't stretch textures; screen clicks convert to Normalized Device Coordinates (`-1..+1`) and shoot a 3D ray intersecting floor, wall, or ceiling planes.
- **Separating Axis Theorem (SAT) + Elevation Intervals:** Projects rotated 2D rectangles onto their 4 edge normals to catch angled collisions (turning colliding items terracotta red `#b45339`), while vertical height checks prevent false alarms between a desk and a ceiling fan above it.
- **Bresenham Integer Line Algorithm:** Classical integer-only line rasterization demonstrated interactively on a `24×14` grid in the Analysis Lab.

---

## 5. "Why THIS Model / Why THIS Technique Only?"

| What We Used | Alternative Sir Might Ask About | Clear Reason Why We Chose Ours |
| :--- | :--- | :--- |
| **Mask R-CNN ResNet50-FPN v2** | **YOLO / SAM** | Gives **both** class labels *and* per-pixel masks in 1 pretrained model. Standard YOLO gives only boxes (which include floor/wall background and ruin 3D pose projection/inpainting); SAM gives masks without semantic labels. Browser offline fallback uses lightweight **TF.js COCO-SSD**. |
| **Depth Anything V2 Metric Indoor** | **MiDaS / Relative Depth** | Relative depth (like basic MiDaS) has arbitrary unknown scale/shift and **cannot measure metres**. Depth Anything V2 Metric Indoor predicts optical-axis depth directly in metres and runs fast enough on CPU (~6–7 s total). |
| **Bounded RANSAC + SVD** | **End-to-End Neural Layout Network** | Neural layout nets hallucinate closed rooms behind the camera. Bounded RANSAC + SVD gives transparent residuals (`6.9 mm`), green floor evidence cells, physical sanity bounds, and honest `observed-wall` vs `view-limit` tags. |
| **Surface-to-Floor Projection (2D SVD)** | **Projecting 2D Box Center via Homography** | Box centers sit high on mattresses/tabletops ($y > 0$); projecting them through the floor homography ($y = 0$) puts furniture *behind* its real location. Dropping 3D mask points straight down to the floor gives accurate placement and orientation. |
| **2-Point Floor Anchor Calibration** | **Stretching via Room Width/Length Inputs** | One photo only sees a partial floor patch, not necessarily wall-to-wall. Changing room width/length should move walls without deforming furniture; 2 known points on the green floor evidence calibrate scale uniformly. |
| **RootSIFT + `USAC_MAGSAC` + `Sim(3)`** | **COLMAP / NeRF / ORB** | COLMAP/NeRF need 20–100+ dense photos and heavy GPU optimization, whereas users only upload 1–5 casual shots. RootSIFT beats ORB under indoor lighting shifts, and strict verification gates safely fall back on wide `~90°` turns. |
| **Big-LaMa (FFCs)** | **OpenCV Telea alone / Diffusion** | Telea blurs medium/large holes; Diffusion is too slow on CPU and hallucinates unwanted objects. Big-LaMa's Fast Fourier Convolutions preserve tile grout and straight edges quickly on CPU. |

---

## 6. Metrics, Results & Honest Numbers (From PPT Slides)

- **Live Case Study — Hostel Room A-146 (`10 × 10 ft = 3.05 × 3.05 m`, `960 × 1280` doorway photo):**
  - **Total CPU Analysis Time:** **6.25 s** (including Mask R-CNN, Depth Anything V2, RANSAC floor/walls, and furniture projection).
  - **Mask R-CNN Detections:** `chair` **99.6%**, `bed` **99.3%**, `bed` **84.3%**, `study desk (dining table)` **28.3%**, plus overlapping `dining table` (`61.6%`) caught by deduplication.
  - **Depth Anything V2 Range:** **0.36 m** (foreground door) to **8.13 m** (through exterior window).
  - **RANSAC Floor Fit:** **1,587 floor inliers**, **6.9 mm** median plane residual *(note: residual against predicted depth plane, not tape-measure truth!)*.
  - **Scale Calibration Finding:** Uncalibrated `60°` FOV stretched the `3.05 × 3.05 m` room to **`4.59 × 5.70 m`**, fixed cleanly using the 2-Point Floor Anchor.
  - **Multi-View Verification:** Synthetic overlapping pair = **1,056** RootSIFT matches → **1,055** `USAC_MAGSAC` inliers; Wide `~90°` hostel pair = **9** matches → safely kept as **Anchor + Reference**.
- **Automated Verification Suite (Slide 13):**
  - **TypeScript Strict Check:** **0 errors** across web & packages.
  - **JavaScript & Scene Tests:** **134 / 134 passed** (SAT, raycasting, store, schema).
  - **Python Vision Tests:** **87 / 87 passed in 3.17 s** (IP, RANSAC, `Sim(3)`, Big-LaMa).
  - **Cross-Language & Live UI:** Reconstruction integration check passed; **0 Playwright WebGL errors**.

---

## 7. Honest Drawbacks & Limitations (Slide 13 + Defense)

1. **Hidden Walls (`view-limit`) & Rectangular Manhattan Prior:** A single photo cannot see behind the camera or behind tall cupboards; non-rectangular L-shaped alcoves need manual adjustment.
2. **Uncalibrated FOV & Radial Lens Distortion:** Without user-entered camera intrinsics, the `60°` FOV assumption scales wide-angle shots (`4.59×5.70 m` vs `3.05×3.05 m`), mitigated by 2-point floor calibration.
3. **Only 6 Auto-Detected Categories vs. 19 Library Models:** COCO misses Indian items like `Split AC`, `Ceiling fan`, `Wardrobe`, and `Shoe rack`; messy bedding can trigger duplicate table boxes (fixed in 1 click via review checkboxes or **Mark missing item**).
4. **No Auto Opening or Ceiling Height Detection:** Doors, windows, and room heights are added and animated manually in the 3D/2D editor.
5. **Wide-Baseline / Plain-Wall Multi-View Limits:** `~90°` turns across blank painted walls don't yield enough SIFT matches for `Sim(3)` fusion — safely falling back to Anchor + Reference.
6. **No Large-Scale Laser-Measured Room Benchmark Yet:** Verified extensively on synthetic geometric fixtures, automated tests, and Hostel Room A-146, while a multi-room physical ground-truth dataset benchmark remains future work.

---

## 8. Sir's Likely Counter-Questions & Ready Answers (PPT-Focused)

### Q1. "Your room is `3.05 × 3.05 m`, yet your uncalibrated output gave `4.59 × 5.70 m`. Why did it stretch so much?"
**Answer:** "Sir, Depth Anything V2 only predicts forward distance $Z$, while horizontal width comes from pinhole backprojection $X = \frac{(u-c_x)Z}{f_x}$. Without camera calibration, we explicitly assume a **60-degree horizontal FOV**. Because our phone lens has a wider FOV than 60° and monocular depth carries global scale drift, the uncalibrated floor stretched to `4.59 × 5.70 m`. That exact finding is why we built the **2-Point Floor Scale Anchor** using a DLT homography on the green floor evidence — one real tape measurement scales everything back cleanly."

### Q2. "Wait — Slide 8 says `6.9 mm` median residual! Does that mean your 3D room is accurate to 6.9 mm?"
**Answer:** "No, Sir — that is an important distinction. `6.9 mm` is how tightly the Depth Anything V2 floor points fit a flat plane (internal planarity), *not* physical tape-measure error, because uncalibrated FOV can still scale the whole plane uniformly."

### Q3. "Why not run Mask R-CNN and Depth Estimation *after* Big-LaMa erases the furniture, so you get an empty room directly?"
**Answer:** "Because Big-LaMa *synthesizes* hidden pixels (for example, guessing tile lines behind the chair). If we ran depth or RANSAC on synthesized pixels, we would be measuring hallucinated textures instead of real geometry. So we always run CV on the **original normalized photo** (using Mask R-CNN boxes to exclude furniture from floor voting), and keep Big-LaMa strictly for visual empty-room previews."

### Q4. "Why not apply CLAHE contrast enhancement before feeding the photo into Mask R-CNN?"
**Answer:** "Pretrained Mask R-CNN and Depth Anything V2 expect natural RGB distributions; local tile equalization can alter global contrast cues and amplify dark-corner noise into false edges. So we keep CLAHE in the Analysis Lab for human visual inspection (like seeing under the desk) while feeding natural EXIF-corrected RGB to the neural networks."

### Q5. "Why didn't you just use floor homography for furniture positions too, instead of 3D surface backprojection?"
**Answer:** "A floor homography assumes every pixel lies at height zero on the floor. A bed's 2D bounding-box center lies on top of the mattress above the floor — projecting that pixel onto the floor plane pushes the bed *behind* its true position! Instead, we backproject the segmented mask's 3D surface pixels, drop them **vertically straight down** onto the fitted floor XZ plane, and orient them via 2D SVD."

### Q6. "Why was your study desk detected at only `28.3%` as `dining table`, and why did `61.6%` overlap the bed?"
**Answer:** "COCO doesn't have a `study desk` class — it groups desks under `dining table` — and our desk was cluttered with a laptop and cables, so we keep a low threshold (`0.20`) so it still appears for review. Meanwhile, messy blankets on the bed triggered an overlapping `61.6%` table hypothesis, which our **mask IoU deduplication** catches and unchecks automatically while letting the user relabel or mark missing items in one click."

### Q7. "Why did multi-view registration fail (`9 matches`) on your real hostel photos when it got `1,055 inliers` on synthetic views?"
**Answer:** "Our two real hostel photos had nearly a **90-degree viewpoint change** across **plain, low-texture painted walls** — one from the doorway and one from the far corner. SIFT/RootSIFT needs overlapping textured surfaces to match reliably. Instead of forcing a corrupt merge, our verification gates cleanly promote the doorway shot as the **Anchor** and keep the corner photo as a clickable **Reference** view."

### Q8. "What if the user clicks the 2 calibration points on a bed or sofa instead of the floor?"
**Answer:** "Both calibration points are validated against the green **RANSAC floor support cells** (from which furniture boxes were already excluded). If a user clicks outside the verified floor evidence, the system rejects it and asks them to pick points directly on the green floor area."

### Q9. "What if a photo has no visible floor at all?"
**Answer:** "Our bounded RANSAC checks minimum valid sample count, lower-image support, upright floor normal ($n_y \ge 0.67$), camera height (`0.25–3.5 m`), and horizon spread. If those fail, it refuses to invent a room and safely falls back to an editable manual draft."

### Q10. "Why use Mask R-CNN instead of YOLO or SAM?"
**Answer:** "Static uploaded photos take ~6.25 s end-to-end on CPU, so we don't need 30 fps YOLO — and Mask R-CNN gives **both** semantic furniture classes and per-pixel masks in a single pretrained model, whereas standard YOLO boxes include wall/floor clutter and SAM doesn't predict object categories."

### Q11. "Why Depth Anything V2 Metric Indoor instead of MiDaS?"
**Answer:** "Standard MiDaS outputs relative inverse depth with unknown scale and shift, which cannot recover metric floor dimensions or camera height. Depth Anything V2 Metric Indoor directly outputs optical-axis depth $Z$ in **metres**."

### Q12. "How do you prevent Big-LaMa from blurring or changing the rest of the room?"
**Answer:** "Both backend and browser enforce **bit-exact outside-mask composition** — copying synthesized pixels *only* inside the reviewed mask while keeping every pixel outside the mask 100% identical to the source raster."
