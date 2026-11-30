# AuraSpace — Complete Technical Study Guide & Counter-Question Defense (IP → CV → ICG)

> **Purpose of this document:** Give you complete command over *how the whole AuraSpace application works*, *how Image Processing feeds Computer Vision*, *why every single model and algorithm was chosen*, *exact verified results and numbers*, *honest limitations*, and *how to defend every design choice against Sir's counter-questions*.

---

## 1. End-to-End Application Flow (Step-by-Step)

Think of AuraSpace as a **three-layer pipeline** where every layer has a strict contract with the next:

### Layer 1: Client Browser Studio (`Next.js 14 / React 18 / TypeScript / Three.js`)
1. **Photo Ingestion (`src/components/editor/panels/PhotoUploadDialog.tsx`):**
   - User uploads **1–5 photos** (`JPG / PNG / WebP`, each $\le 8\text{ MB}$ and $\le 20\text{ MP}$).
   - **Original Preservation:** Raw file bytes are stored untouched in **IndexedDB** (`storeOriginal` in `studio-storage.ts`) so the user can always download the original.
   - **Working Raster Normalization:** Browser draws the image onto an HTML5 `<canvas>` capped at **1280 px** on the longer side (`quality = 0.80` JPEG). **All CV coordinates (boxes, polygons, floor evidence, calibration points) belong to this oriented working coordinate space.**
2. **Browser-Side IP & Mask Editor (`src/services/vision-core.ts`, `AnalysisInspector.tsx`, `RemovalMaskEditor.tsx`):**
   - Runs instant client-side operations (**BT.601 Grayscale**, **Contrast Stretching**, **3×3 Sobel Edges**, **Bresenham Line Widget**) on pixel `Uint8ClampedArray` without any network latency.
   - Hosts the **Brush Mask Editor** (`paint` / `erase` strokes up to 300 strokes) over Mask R-CNN polygons and composites final removal results bit-exactly outside the mask (`compositeRemovalPixels`).
3. **Offline Fallback Detection (`src/services/vision.web.ts`):**
   - If the Python backend is unreachable (`VISION_SERVICE_URL` down/unconfigured), `analyzeRoomScene` automatically falls back to **TensorFlow.js `COCO-SSD` (`lite_mobilenet_v2`)** in the browser for furniture boxes, using a disclosed photo-composition layout guess (explicitly warning the user that server depth was unavailable).

### Layer 2: Next.js API Proxy & Validation Layer (`app/api/vision/*` → `src/server/vision-proxy.ts`)
- Acts as a secure gatekeeper between browser and Python:
  - Enforces **3.6 MB** (`3,600,000` bytes) body limit (`HTTP 413` if exceeded).
  - Validates every JSON payload with strict **Zod schemas** (`analyze`, `process`, `inpaint`, `reconstruct`) — rejecting malformed coordinates, invalid dimensions, or empty selections (`HTTP 400`).
  - Attaches private `VISION_API_TOKEN` server-side so credentials never leak to browser JS.
  - Enforces a **180-second** request timeout (`AbortSignal.timeout(180_000)`).

### Layer 3: Python FastAPI Vision & IP Service (`services/vision/app/`)
- **`POST /process` (`preprocessing.py`):** Heavy classical OpenCV operations (`CLAHE`, `Canny`, `contours`, `256-bin RGB histograms`, `morphology`).
- **`POST /inpaint` (`masks.py`, `lama.py`, `inpainting.py`):** Rasterizes reviewed polygon + brush masks, runs **Big-LaMa TorchScript** (or falls back to **OpenCV Telea / Navier-Stokes**), and performs exact NumPy pixel copy outside the mask.
- **`POST /analyze` (`routes.py`, `inference.py`, `depth.py`, `room_reconstruction.py`, `furniture_layout.py`):**
  1. `decode_base64_image` → **Pillow `ImageOps.exif_transpose`** → BGR NumPy array.
  2. Checks `CompactAnalysisCache` (32 MiB RAM LRU cache, 90 s TTL, keyed by SHA-256 of decoded pixels; caches detections + metric depth only, *never* geometry so refits always rerun!).
  3. Runs **Mask R-CNN** (`detect_furniture`) → furniture boxes, cleaned polygons, hex colors.
  4. Runs **Depth Anything V2 Metric Indoor** (`estimate_depth_result`) → optical-axis depth $Z$ in metres.
  5. Runs **Bounded RANSAC Floor & Wall Fitting** (`reconstruct_room`) → floor plane, up to 3 vertical walls, Manhattan axes, `imageToFloor` homography $\mathbf{H}$, `floorSupport` evidence grid, `observed-wall` vs `view-limit` edge tags.
  6. Runs **Furniture Surface-to-Floor Projection** (`populate_room_proposal`) → projects each object's mask ROI onto the fitted floor axes using 2D SVD.
  7. Optionally computes **Hough lines + Vanishing Points** (`room_analysis.py`) as diagnostics.
- **`POST /reconstruct` (`multi_view.py`):** Runs the same compact single-view pipeline sequentially across 1–5 photos (ordered sharpest/brightest first, **125 s** scheduling budget), elects the strongest view as **Anchor**, aligns overlapping views using **RootSIFT + `USAC_MAGSAC` + Kabsch-Umeyama $\mathrm{Sim}(3)$ RANSAC**, merges onto the anchor's common floor, and downgrades unsupported views to **Reference**.

### Back to Client: Human-in-the-Loop Review → 3D/2D Scene (`RoomReconstructionReview.tsx`, `photo-layout.ts`)
- Displays numbered boxes, confidence warnings, duplicate bed/table filtering, **Review floor and walls** (green RANSAC floor cells, optional 4-corner floor patch refit, optional calibrated $(f_x, f_y, c_x, c_y)$ inputs), **Mark missing item**, and **2-Point Floor Scale Calibration**.
- Clicking **Build my room** invokes `buildPhotoLayout()` → validates room/furniture, clamps/packs only where needed (or preserves aligned poses), and commits everything as **one undoable Zustand action** into the Three.js scene graph.

---

## 2. How Image Processing (IP) Helps Computer Vision (CV)

Sir will very likely ask: *"Faraz just explained Image Processing, and you are explaining Computer Vision. What exact inputs is CV taking from IP? Why couldn't CV run directly on raw phone files?"*

Here are the **6 direct IP → CV handoffs** in our codebase, plus **1 critical separation rule**:

| # | IP Operation (Where) | Exact Output Passed to CV | Why CV Needs It |
| :--- | :--- | :--- | :--- |
| **1** | **EXIF Transpose (`ImageOps.exif_transpose` in `preprocessing.py`) & Canvas Draw (`PhotoUploadDialog.tsx`)** | Upright, orientation-normalized `H × W × 3` pixel matrix (`960 × 1280` for Hostel Room A-146) | Phone sensors save portrait photos sideways with an EXIF rotation tag. Without EXIF transpose *before* CV, Depth Anything V2's learned indoor prior fails, and `room_reconstruction.py`'s upright floor constraint (`normal[1] >= 0.67`) and lower-image floor assumption (`v >= 0.52 * H`) break completely. |
| **2** | **Bounded Working Resize & Color Space Conversion (`BGR ↔ RGB` + `ToTensor()`)** | `<= 1280 px` normalized JPEG/BGR raster; detector scales to `<= 1024 px` (`MAX_IMAGE_DIM`) and converts `BGR → RGB` | Prevents OOM / timeouts on 12–20 MP phone photos, guarantees pixel-exact coordinate alignment across UI clicks, boxes, masks, and depth, and matches PyTorch/Transformers RGB input expectations. |
| **3** | **Morphological Mask Closing (`cv2.MORPH_CLOSE`, $3\times 3$, `masks.py`)** | Cleaned binary mask (`cleaned_mask`), centroid (`cv2.moments`), RGBA cutout, median RGB hex color | Raw Mask R-CNN masks (`> 0.5`) have tiny interior pinholes. A gentle $3\times 3$ closing fills pinholes without merging adjacent beds/chairs, ensuring clean color sampling and hole-free 3D surface extraction. |
| **4** | **Contour Tracing & Douglas-Peucker Simplification (`cv2.findContours` + `cv2.approxPolyDP` in `inference.py`)** | Lightweight vertex list `mask_polygon` (`epsilon = 2% * arcLength`) | `furniture_layout.py` rasterizes `mask_polygon` (`cv2.fillPoly`) over the depth map to select **only pixels on that piece of furniture's surface** for 3D pose projection. Without polygon contours, rectangular bounding boxes include huge chunks of background floor/wall depth! |
| **5** | **Quality / Exposure Metrics (`BGR2GRAY` luminance + `cv2.Laplacian` sharpness variance in `multi_view.py` & `/validate`)** | Scalar quality score `min(sharpness, 300)/300 + min(light, 110)/110` + advisory warnings | Multi-view `/reconstruct` sorts photos by this IP quality score so the sharpest, best-lit photo is always analyzed first within the 125 s budget and gets priority as Anchor. |
| **6** | **Gaussian Blur + Canny Edges + Probabilistic Hough Lines (`_line_candidates`, `room_analysis.py`)** | Filtered structural line segments (furniture boxes masked out) & clustered vanishing points | Provides structural edge diagnostics when metric depth is insufficient (`method = "image-lines-only"`) and visualizes room perspective structure. |

### The Crucial IP vs CV Separation Rule (Say This to Impress Sir!)
- **CV intentionally does NOT feed CLAHE, Sobel, Magma depth maps, or Big-LaMa inpainted images into geometry fitting!**
  - **Why not CLAHE into Mask R-CNN / Depth Anything V2?** Both neural networks were pretrained on natural RGB image statistics; artificial tile-equalization shifts local contrast outside training distributions. (CLAHE is exposed in the Analysis Lab so *humans* can inspect dark under-desk shadows.)
  - **Why not Big-LaMa inpainted photos into `room_reconstruction.py`?** Big-LaMa *synthesizes/guesses* hidden floor tiles behind furniture. Feeding hallucinated pixels into RANSAC or Depth V2 would turn generative guesses into fake measurements. Our code explicitly warns: *"Hidden surfaces are synthesized. Preserve the original as the geometry evidence."*

---

## 3. Detailed Role of Every Computer Vision Module in AuraSpace

### Module 1: Furniture Detection & Instance Segmentation (`services/vision/app/inference.py`)
- **Model:** `torchvision.models.detection.maskrcnn_resnet50_fpn_v2` (`COCO_V1` weights, SHA-256 pinned in `model-manifest.json`).
- **Role:** Detects furniture instances, produces bounding boxes + per-pixel binary masks + confidence scores.
- **Key Mechanics:**
  - Filters 91-index COCO classes down to **6 furniture IDs**: `62: chair`, `63: couch`, `64: potted plant`, `65: bed`, `67: dining table`, `82: refrigerator`.
  - Uses low threshold **`DETECTION_SCORE_THRESHOLD = 0.20`** so partially occluded/cluttered objects (like our `28.3%` laptop study desk) still appear for human review.
  - Applies **`batched_nms(..., iou_threshold=0.40)`** capped at `MAX_DETECTIONS = 25`.
  - Runs **`duplicate_mask()`** on $128\times 128$ resized masks: rejects same-label duplicates (`IoU > 0.75`) and suppresses lower-confidence `dining table` predictions overlapping `bed` masks (`overlap/area > 0.80` when `bed_score - table_score > 0.15`), while frontend `distinctPhotoDetections` (`IoU > 0.72` between bed/table with score gap `> 0.15`) unchecks duplicates by default instead of deleting user agency.
  - **Offline Browser Fallback (`vision.web.ts`):** `@tensorflow-models/coco-ssd` (`lite_mobilenet_v2`) when Python service is offline.

### Module 2: Monocular Metric Depth Estimation (`services/vision/app/depth.py`)
- **Model:** `depth-anything/Depth-Anything-V2-Metric-Indoor-Small-hf` (pinned HuggingFace revision `8078d68a...`, safetensors SHA-256 verified).
- **Role:** Predicts dense per-pixel **optical-axis depth $Z$ in metres** (interpolated bicubically back to oriented image `H × W`).
- **Strict Contract:**
  - Only `units == "meters"` is accepted by `reconstruct_room`.
  - If `METRIC_DEPTH_MODEL_PATH` is absent, `_gradient_depth` outputs `"heuristic"` depth (40% blurred Sobel + 60% vertical image ramp) strictly for visualization — `reconstruct_room` rejects it cleanly!
  - Lossless HTTP transport uses `encode_metric_depth()` (**16-bit PNG in millimetres**, clipped to `65.535 m`), separate from 8-bit `COLORMAP_MAGMA` (2nd–98th percentile contrast stretch) used strictly for display.

### Module 3: Bounded RANSAC Floor & Wall Reconstruction (`services/vision/app/room_reconstruction.py`)
- **Role:** Converts raw optical-Z depth + camera intrinsics into an explicit **partial Manhattan floor-and-wall draft** without inventing unseen geometry.
- **Step-by-Step Pipeline:**
  1. **Camera Intrinsics (`_camera`):** Uses user-supplied $(f_x, f_y, c_x, c_y)$ (with sanity bounds) OR assumes a **$60^\circ$ horizontal FOV** with square pixels: $f_x = f_y = \frac{W}{2\tan(30^\circ)}$, $c_x = \frac{W-1}{2}, c_y = \frac{H-1}{2}$ (explicitly tagged `fov-assumption`, forcing confidence to `"low"`).
  2. **Furniture Exclusion (`_exclusion`):** Dilates every detected furniture box by `margin = max(2, round(0.004 * max(H, W)))` so furniture pixels never vote as structural floor/wall planes.
  3. **Uniform Sampling & Pinhole Backprojection:** Samples up to `_MAX_SAMPLES = 8000` unobstructed pixels with valid depth $Z \in [0.15, 30]\text{ m}$ (also rejects flat depth where $P_{95}(Z) - P_5(Z) < 0.08\text{ m}$), and maps:
     $$\mathbf{p} = \left(\frac{(u - c_x)Z}{f_x},\; \frac{(v - c_y)Z}{f_y},\; Z\right)^T$$
  4. **Bounded Floor RANSAC (`_fit_floor`, 180 trials):** Samples 3 points from the lower image ($v \ge 0.52 H$, or inside the user's 4-corner `floor_region`), computes plane normal $\mathbf{n}$ and offset $d$ ($\mathbf{n}\cdot\mathbf{p} + d = 0$), and **enforces physical sanity**:
     - Upright camera constraint: $n_y \ge 0.67$ (floor normal within $\sim 48^\circ$ of camera Y-down axis).
     - Camera height constraint: $-d \in [0.25, 3.5]\text{ m}$.
     - Adaptive inlier threshold: $\tau = \min(0.085,\; 0.028 + 0.006 \cdot \mathrm{median}(Z))$.
     - Requires $\ge \max(70, 20\%)$ lower-image support, twice refined via **SVD** (`_refine_plane`), and rejects unstable grazing horizon rays ($\hat{\mathbf{r}} \cdot \mathbf{n} \le 0.12$).
  5. **Vertical Wall RANSAC & Manhattan Alignment (`_fit_walls`, `_aligned_axes`):** Takes points strictly above the floor ($h \in [\max(0.13, 2\tau), 3.8]\text{ m}$) and runs up to 3 sequential 2-point RANSAC fits forcing $\mathbf{n}_{\text{wall}} = (\mathbf{b}-\mathbf{a}) \times \mathbf{n}_{\text{floor}}$ (guaranteed perpendicular to floor!), refined via 2D SVD, requiring horizontal span $\ge 0.55\text{ m}$ and vertical span $\ge 0.45\text{ m}$. The strongest wall aligns the floor $(X, Z)$ coordinate frame.
  6. **Honest Edge Classification (`_limits`):** Takes `[1%, 99%]` floor point bounds; replaces a bound with a wall coordinate *only* if the wall is within $12^\circ$ of the Manhattan axis, lies near the floor boundary tolerance, and contains $\ge 96\%$ of floor samples inside it — tagging that edge **`observed-wall`**, otherwise leaving it **`view-limit`**.
  7. **Floor Homography & Evidence Grid:** Computes the $3\times 3$ projective mapping `imageToFloor` (`inv(K @ [x_axis, z_axis, local_origin])`) and returns `floorSupport` (sparse boolean cell indices of verified floor inliers, rendered in green in the UI).

### Module 4: 3D Furniture Pose Projection (`services/vision/app/furniture_layout.py`)
- **Role:** Estimates each detected object's 3D `(centerXZ, widthM, depthM, heightM, rotationDeg)` on the fitted floor.
- **Why Surface-to-Floor Projection instead of Floor Homography?**
  - A bed or table has height above the floor. Mapping the 2D bounding-box center through `imageToFloor` assumes $y_{\text{floor}} = 0$, projecting a tall object *onto the floor behind it*!
  - Instead, `populate_room_proposal` rasterizes each `mask_polygon` ROI on a globally aligned stride lattice (`<= 2000` samples), backprojects those surface points into 3D, filters points with height above floor $h \in (0.06, 3.0)\text{ m}$, projects them orthogonally onto `(axis_x, axis_z)`, runs **2D SVD** around the median to find principal orientation + `[3%, 97%]` extents, and reads height as the 95th percentile above floor.
  - Importantly, `populate_room_proposal` never overwrites an `observed-wall` to enlarge the room — only `view-limit` bounds may grow to enclose foreground furniture.

### Module 5: Two-Point Floor Scale Calibration (`packages/scene-domain/src/calibration.ts`, `src/services/photo-layout.ts`)
- **Role:** Corrects global monocular depth / uncalibrated FOV scale error using one real-world tape measurement without warping furniture shapes relative to each other.
- **How it works:**
  - User clicks 2 distinct points $\mathbf{p}_1, \mathbf{p}_2$ validated to lie inside the green `floorSupport` evidence grid (`>= 8 px` apart) and enters physical distance $L_{\text{measured}}$ (e.g., tile length `1.2 m`).
  - Both pixels map to floor coordinates via the $3\times 3$ homography $\mathbf{H}$ (`mapFloorPoint`).
  - Computes uniform isotropic scale $s = \frac{L_{\text{measured}}}{\|\mathbf{H}\mathbf{p}_2 - \mathbf{H}\mathbf{p}_1\|_2}$ (clamped to sanity `[0.1, 10]`), scaling room extent and furniture poses uniformly while keeping manual wall width/length edits independent!
  - Also includes `floorHomography()` (8-equation **DLT / Gaussian elimination** solver with convexity/non-crossing check) for mapping 4 floor corners to `[0, W] × [0, D]`.

### Module 6: Sparse Multi-View Registration (`services/vision/app/multi_view.py`)
- **Role:** Combines **1–5 photos** into one floor coordinate frame when views genuinely overlap, and safely preserves unrelated views as reference images without corrupting geometry.
- **Pipeline & Safety Gates:**
  1. Extract up to **2,200 SIFT** keypoints (`contrastThreshold = 0.008`, image capped at `1024 px`), convert descriptors to **RootSIFT** ($L_1$-normalize then elementwise $\sqrt{\cdot}$).
  2. Bidirectional **BFMatcher** kNN ($k=2$) with **Lowe's ratio test** ($\tau = 0.80$) + mutual consistency check (requires $\ge 12$ matches).
  3. Epipolar filtering with `cv2.findFundamentalMat(..., cv2.USAC_MAGSAC, 2.5, 0.999)` ($\ge 10$ inliers).
  4. Backproject matched pixels using **$3\times 3$ median depth patches** (mitigates depth-edge artifacts).
  5. Fit 3D similarity transform $\mathrm{Sim}(3)$ ($7\text{ DOF}$: rotation $\mathbf{R}$, uniform scale $s$, translation $\mathbf{t}$) via **Kabsch-Umeyama SVD** inside a **600-trial RANSAC** loop (rejecting collinear triplets via SVD singular-value check).
  6. **Strict Verification Gates** (every gate must pass or the pair is rejected):
     - Inliers $\ge \max(10, 40\% \text{ of matches})$
     - Uniform scale $s \in (0.5, 2.0)$ (and accumulated chain scale relative to anchor also $\in (0.5, 2.0)$!)
     - Median 3D residual $\le 0.09\text{ m}$ (`tolerance = 0.12 m`)
     - 3D spatial spread (`spread[1] >= 0.12`) & 2D image spread ($\ge 12\%$ of image width and height)
     - Agreement with independently fitted floor planes within **$15^\circ$** normal angle and **$0.25\text{ m}$** offset
     - Median 2D pixel reprojection error $\le 10\text{ px}$ with positive depth $Z > 0.15\text{ m}$.
  7. **Post-Alignment Merging (`merge_geometry`):** Projects all aligned views onto the Anchor's floor (so even an aligned view that couldn't fit its own floor recovers furniture!) and deduplicates same-category items across *different* photos within `min(0.55 m, 0.35 * max(W, D))`, keeping at most 1 observation per photo per physical item (capped at 100 poses total).

### Module 7: Classical Diagnostics (`services/vision/app/room_analysis.py`)
- Runs `cv2.Canny` + `cv2.HoughLinesP` + pairwise line intersection clustering to estimate up to 3 **Vanishing Points** (2 horizontal wall VPs, 1 vertical VP) and line diagnostics. Intentionally kept as *optional diagnostics* (not used to invent room sizes!).

---

## 4. Glossary of Technical Terms (Read & Understand Everything)

- **EXIF Orientation Tag:** Camera metadata recording whether the phone was held portrait or rotated; ignoring it feeds sideways pixels into neural nets.
- **ITU-R BT.601 Luminance ($Y = 0.299R + 0.587G + 0.114B$):** Standard perceptual grayscale weighting reflecting human eyes' higher sensitivity to green than red or blue.
- **CIE $L^*a^*b^*$ & CLAHE:** Perceptual color space separating lightness ($L^*$) from color channels ($a^*, b^*$). **CLAHE** (Contrast-Limited Adaptive Histogram Equalization) equalizes $L^*$ independently inside $8\times 8$ local tiles capped at `clipLimit = 2.0` so under-desk shadows lighten without washing out walls or shifting colors.
- **Sobel vs. Canny Edge Detection:** Sobel computes raw $3\times 3$ gradient magnitude $\sqrt{G_x^2 + G_y^2}$ (thick, grayscale intensity strength). Canny adds $5\times 5$ Gaussian smoothing, non-maximum suppression (thinning edges to 1 pixel), and dual-threshold hysteresis (connecting weak edges attached to strong edges) using adaptive thresholds ($0.66\tilde{I}, 1.33\tilde{I}$).
- **Morphological Closing (`Dilate → Erode`):** Fills tiny black holes inside white segmentation masks without significantly growing outer boundaries.
- **Douglas-Peucker (`approxPolyDP`):** Simplifies a jagged pixel boundary of thousands of points into a clean polygon within tolerance $\epsilon$.
- **Mask R-CNN + ResNet50-FPN v2:** Two-stage instance segmentation network. ResNet-50 + Feature Pyramid Network (FPN v2) extracts multi-scale features; Region Proposal Network (RPN) proposes candidate boxes; RoIAlign extracts features per box and predicts class + box offset + **per-pixel binary mask** in parallel.
- **Non-Maximum Suppression (NMS) & IoU:** Intersection-over-Union ($\mathrm{Area}(A\cap B)/\mathrm{Area}(A\cup B)$) measures box overlap. Batched NMS keeps the highest-confidence box per class and discards boxes with $\mathrm{IoU} > 0.40$.
- **Monocular Optical-Axis Depth ($Z$) vs. Relative Depth vs. Radial Range:**
  - *Relative depth* has arbitrary scale/shift (cannot measure metres).
  - *Radial range* is Euclidean distance $\|\mathbf{p}\|_2$ from optical center.
  - *Optical-axis depth $Z$* is perpendicular distance along the camera forward Z-axis — which Depth Anything V2 Metric Indoor outputs directly (and our pinhole backprojection formula requires!).
- **Pinhole Camera Model & Intrinsics ($K$):** Maps 3D camera point $(X, Y, Z)$ to pixel $(u, v)$ via focal lengths $(f_x, f_y)$ and optical principal center $(c_x, c_y)$: $u = f_x \frac{X}{Z} + c_x,\; v = f_y \frac{Y}{Z} + c_y$. Backprojection reverses this using known $Z$.
- **RANSAC (Random Sample Consensus):** Robust fitting algorithm that repeatedly picks minimal random subsets (3 points for a plane, 2 points for a vertical wall given floor normal, 3 3D pairs for $\mathrm{Sim}(3)$), counts how many points agree within a threshold (inliers), and keeps the model with maximum consensus — ignoring outliers like noise, mirrors, or clutter.
- **SVD (Singular Value Decomposition):** Used in two places: (1) **3D Plane Refinement** — the singular vector with the smallest singular value of centered inliers gives the least-squares plane normal; (2) **2D PCA Orientation** — singular vectors of 2D projected furniture points give the object's main length/width axes and yaw angle.
- **Manhattan Prior:** Assumption that indoor walls meet floors at $90^\circ$ and align with two orthogonal horizontal axes ($X, Z$).
- **Homography ($\mathbf{H}$, $3\times 3$ matrix):** Exact projective transformation mapping 2D image coordinates $[u, v, 1]^T$ onto a 2D planar surface (the floor $[x, z, w]^T$, normalized by dividing by $w$). **DLT (Direct Linear Transform)** solves $\mathbf{H}$ from 4 point pairs via 8 linear equations.
- **RootSIFT:** Upgrading classic 128-D SIFT descriptors by $L_1$-normalizing and taking the elementwise square root — equivalent to comparing histograms with the Hellinger kernel instead of Euclidean distance, significantly boosting matching accuracy on indoor textures.
- **Fundamental Matrix & `USAC_MAGSAC`:** Enforces epipolar geometry ($\mathbf{x}_2^T \mathbf{F} \mathbf{x}_1 = 0$) across two camera views; `USAC_MAGSAC` is OpenCV's state-of-the-art marginalizing RANSAC variant that avoids needing a brittle fixed epipolar threshold.
- **Kabsch-Umeyama $\mathrm{Sim}(3)$:** Closed-form SVD solver computing the optimal 3D rotation $\mathbf{R}$ ($\det \mathbf{R} = +1$), uniform scale $s$, and translation $\mathbf{t}$ aligning two 3D point sets.
- **Big-LaMa & Fast Fourier Convolutions (FFCs):** Large Mask inpainting architecture whose FFC blocks process global frequency components, giving an image-wide receptive field on the very first layer — letting it continue repeating floor tiles and straight desk edges across large holes.
- **SAT (Separating Axis Theorem):** Convex polygons do not overlap if *any* normal to an edge of either polygon separates their 1D projections (checked alongside vertical elevation intervals so a ceiling fan above a desk doesn't trigger a false collision).

---

## 5. Why THIS Model / Why THIS Approach Only? (Design Justification)

| Choice in AuraSpace | Alternative Sir Might Suggest | Why We Chose Ours Instead |
| :--- | :--- | :--- |
| **Mask R-CNN ResNet50-FPN v2 (COCO)** | **YOLOv8 / DETR / SAM** | 1) We needed **both** semantic furniture labels *and* **instance segmentation masks** in one single pretrained PyTorch/Torchvision checkpoint (no extra SAM model weight download or multi-model chaining).<br>2) Standard YOLO detection boxes alone include large floor/wall margins inside rectangular boxes, which breaks 3D surface depth projection and inpainting.<br>3) COCO already includes our core indoor classes (`chair, couch, bed, dining table, potted plant, refrigerator`) so zero custom training was needed.<br>4) Browser offline fallback uses lightweight **TF.js COCO-SSD** (~5 MB) when Python is off. |
| **Depth Anything V2 Metric Indoor Small (Hypersim)** | **MiDaS Small / Relative Depth / Heuristic** | 1) Notice `config.py` even still has an old env default string `MiDaS_small` from early prototyping — we deliberately replaced it! Relative depth (like MiDaS) has arbitrary affine scale/shift (`a*d + b`) and **cannot measure room metres** or fit a physical plane without distortion.<br>2) Depth Anything V2 Metric Indoor outputs **optical-axis depth $Z$ directly in metres**, and the **Small** ViT variant runs in ~6–7 s on CPU without needing a dedicated GPU server. |
| **Bounded RANSAC + SVD Manhattan Shell** | **End-to-End Neural Layout Estimator (e.g. HorizonNet / LayoutNet)** | 1) Neural layout estimators hallucinate full closed room boxes even behind the camera and break on cropped doorway views.<br>2) Bounded RANSAC + SVD on metric depth gives **interpretable residuals (e.g. 6.9 mm)**, exposes exact green **floor support cells** for user verification, enforces physical constraints ($n_y \ge 0.67$, camera height $0.25\text{–}3.5\text{ m}$), and honestly separates **`observed-wall`** from **`view-limit`**. |
| **Mask Surface Backprojection + 2D SVD (`furniture_layout.py`)** | **Direct 2D Box Center → Floor Homography (`mapFloorPoint`)** | Mapping a bed's 2D bounding-box center onto the floor plane treats the mattress surface as $y_{\text{floor}} = 0$, projecting the bed **behind** its real position! Backprojecting the segmented surface in 3D and dropping vertically onto the floor plane respects object height and gives orientation via 2D SVD. |
| **2-Point Floor Anchor Calibration (`s = L / d`)** | **Rescaling via Room Width/Length Inputs** | A single photo only sees a **partial** floor patch (not necessarily wall-to-wall). Dividing entered room width by visible proposal width previously stretched furniture by 2× when a patch was half a room! Keeping room wall dimensions independent and using 2 points on observed floor tiles fixes global scale honestly without deforming furniture. |
| **Sparse RootSIFT + `USAC_MAGSAC` + Kabsch-Umeyama `Sim(3)`** | **COLMAP / NeRF / 3D Gaussian Splatting / ORB** | 1) Full SfM/COLMAP or NeRF/3DGS needs 20–100+ dense views and heavy GPU optimization — users only upload **1–5 casual photos**.<br>2) ORB binary descriptors are less invariant to scale and indoor lighting shifts than RootSIFT.<br>3) Our strict 6-gate $\mathrm{Sim}(3)$ check succeeds cleanly on moderate overlap (`1,056 → 1,055`) while safely falling back to **Anchor + Reference** on wide $90^\circ$ turns (`9 → 0`) instead of corrupting the layout. |
| **Big-LaMa TorchScript (+ OpenCV Telea/NS fallback)** | **OpenCV Telea alone or Stable Diffusion Inpainting** | 1) Telea/NS are local PDE interpolators — on medium/large objects like a chair or bed they visibly smear boundaries (`fig_ip_inpainting_compare.png`).<br>2) Diffusion models are slow on CPU and hallucinate random new furniture into empty spots.<br>3) Big-LaMa's Fast Fourier Convolutions run quickly at $\le 1024\text{ px}$ on CPU, continue tile grout lines cleanly, and never need text prompts. |

---

## 6. Verified Metrics, Results & Honest Numbers

Only state numbers directly observed in our repo (`AuraSpace_Project_Report.tex`, `AUDIT.md`, `evaluation_report.json`, `model-smoke.json`, `depth-smoke.json`):

### A. Real Case Study — Hostel Room A-146 (`10 ft × 10 ft = 3.05 m × 3.05 m`, `960 × 1280` doorway photo)
- **CPU Processing Latency:**
  - Full single-view `/analyze`: **6,251.8 ms** (~6.25 s) end-to-end (Mask R-CNN + Depth Anything V2 + RANSAC floor/wall fit + furniture projection + Hough/VP diagnostics).
  - Two-photo `/reconstruct`: **5,945 ms** (~5.95 s, compact inference skipping thumbnails/masks/diagnostics).
  - Subsequent geometry refits (e.g., user marks a custom floor patch or enters intrinsics on identical pixels): instant model cache hit via `CompactAnalysisCache` (32 MiB, 90 s TTL).
- **Mask R-CNN Detections:**
  - `chair`: **99.65%** | `bed` (far): **99.34%** | `bed` (near): **84.31%** | `dining table` (overlapping cluttered near bed): **61.64%** (auto-unchecked by duplicate filter!) | `dining table` (laptop study desk): **28.30%**.
- **Depth Anything V2 Metric Indoor:**
  - Range on doorway view: **0.36 m** (foreground door leaf) to **8.13 m** (through exterior window glass).
  - Isolated `depth-smoke.json` (`480×640`): **7.40 s** (`7.398 s`) CPU, `1.16 m – 1.82 m` (`accuracy: "not_evaluated"`).
- **Bounded Floor & Wall RANSAC:**
  - **1,587 floor inliers** out of **4,903 valid depth samples** (sampled from 8,000 grid excluding furniture boxes).
  - Lower-image floor inlier ratio: **0.60** (`60%`).
  - Median floor plane residual: **6.94 mm** (`~6.9 mm` — measures agreement with predicted depth plane, *not* physical tape truth!).
  - **3 vertical wall planes** fitted; far right wall classified **`observed-wall`**, remaining crop/occlusion bounds classified **`view-limit`**.
  - Uncalibrated draft (60° FOV assumption): **`4.59 m × 5.70 m`** (`4.98 × 5.81 m` with foreground items; estimated camera height **`2.66 m`**) vs true `3.05 × 3.05 m` → directly motivating the 2-Point Floor Scale Anchor!
- **Multi-View Registration:**
  - Overlapping synthetic textured pair (`multi_view_fixture.py`): **1,056** mutual RootSIFT matches → **1,055** `USAC_MAGSAC` epipolar inliers → clean `Sim(3)` alignment.
  - Wide `~90°` real hostel room pair (doorway + corner): **9** mutual RootSIFT matches → **0** epipolar pairs → safely keeps doorway as **Anchor** and corner as **Reference**.

### B. Automated Verification & Micro-Benchmarks
- **`pnpm typecheck`:** **0 errors** across web app & workspace packages.
- **`pnpm test`:** **134 / 134** passed (SAT collision, Three.js raycasting, Zustand store, schema, calibration, photo-layout, multi-photo).
- **Python `unittest`:** **87 / 87** passed in **3.17 s** (IP filters, ML schemas/contracts, pinhole RANSAC fixtures, `Sim(3)` recovery, Big-LaMa outside-mask exact copy).
- **`pnpm verify:reconstruction`:** Passed Python → TypeScript cross-language integration (`5.20 × 4.39 m` calibrated extent from analytic pinhole fixture; camera height `1.5 m`; missing height `2.8 m` preserved).
- **Playwright WebGL Checks (`1440 px` & `390 px`):** **0 WebGL errors** (Chromium SwiftShader), verifying pixel preservation (`283,200` unselected pixels bit-exact, `24,000` selected pixels updated on `640×480` mask fixture).
- **Isolated Micro-Benchmarks (`AUDIT.md`):**
  - ROI Furniture Projection (`1280×960`, 12 instances): median `11.41 ms → 3.70 ms`, traced peak memory `2,549,000 → 232,148 bytes` (matched to `1e-10`).
  - Mask Alpha Copy (`1280×960`, 25% mask): median `18.18 ms → 6.90 ms` (~2.6× faster), peak allocation `54,101,608 → 4,915,656 bytes` (91% reduction).
- **Formal Dataset Benchmark (`services/vision/reports/evaluation_report.json`):**
  - Explicitly states `"status": "not_evaluated"` — during our code audit (`AUDIT.md`), we stripped out earlier unmeasured placeholder numbers and made `evaluate.py` require real COCO ground-truth annotations + saved model predictions.

---

## 7. Honest Drawbacks & Limitations (Know These Cold!)

1. **Uncalibrated Camera FOV & Lens Distortion:** Without calibrated $(f_x, f_y, c_x, c_y)$, we assume a `60°` horizontal FOV and zero radial distortion. Ultra-wide lenses (`0.5×`) or digital crops bias room proportions (as seen on Room A-146: `4.59×5.70 m` instead of `3.05×3.05 m`). *Mitigation:* 2-point floor calibration + optional camera intrinsics input in `FloorEvidenceReview`.
2. **Partial Single-View Visibility & Manhattan Rectangular Shell:** A single camera cannot see walls behind the photographer or behind tall almirahs, and the fitter assumes an upright camera, level floor, and rectangular room (no L-shaped alcoves, stairs, or sloped ceilings). *Mitigation:* `observed-wall` vs `view-limit` tagging + editable room boundaries in UI.
3. **Only 6 Auto-Detected Categories vs. 19 Procedural Library Models:** Pretrained COCO only auto-detects `chair, couch, potted plant, bed, dining table, refrigerator` — missing Indian fixtures like `Split AC`, `Ceiling fan`, `Wardrobe`, `Study desk`, `Shoe rack`. Furthermore, messy sheets can trigger duplicate table detections on beds (`61.64%`), and symmetric/partially occluded items make 2D SVD yaw noisy. *Mitigation:* Duplicate bed/table filter + dropdown relabeling across all 19 types + **Mark missing item** two-corner box tool + editable category dimensions & rotation.
4. **No Automatic Door, Window, or Ceiling Height Recovery:** Doors, windows, and room height are not inferred from photos (`reconstruct_room` intentionally omits `heightM` and `openings` rather than guessing). *Mitigation:* Added/edited interactively in 3D/2D `OpeningControls`.
5. **Sparse Multi-View Needs Texture & Moderate Baseline:** Plain painted hostel walls and $90^\circ$ camera jumps give too few RootSIFT matches (`9` matches → `0` epipolar inliers), and we have no dense MVS meshing or global bundle adjustment. *Mitigation:* Strict verification gates cleanly retain the best **Anchor** and keep unmatched photos as **Reference** views.
6. **Inpainting Synthesizes Plausible Pixels, Not Ground Truth:** Big-LaMa invents hidden surfaces and can blur fine textures if masks are huge; brush strokes also only persist for the current review session (saving the PNG preview, not editable stroke history across reloads). *Mitigation:* Bit-exact outside-mask compositing + persistent warnings separating synthesized previews from geometric evidence.
7. **Unmeasured Real-Room Accuracy Benchmark:** We have synthetic pinhole ground-truth tests (`87/87` Python, `134/134` JS) and our live Hostel Room A-146 case study, but not yet a multi-room laser-measured dataset benchmark (`evaluation_report.json` is `not_evaluated`).

---

## 8. Sir's Likely Counter-Questions & Strong Answers

### Q1. "Why did `4.59 × 5.70 m` appear when your actual hostel room is `3.05 × 3.05 m` (`10 × 10 ft`)? Doesn't that mean your depth model failed?"
**Answer:** "Sir, that's actually the difference between *depth estimation* and *camera intrinsics*. Depth Anything V2 only outputs $Z$ along the optical axis, while horizontal room width is computed by pinhole backprojection $X = \frac{(u - c_x) Z}{f_x}$. Without EXIF focal length or checkerboard calibration, our code explicitly defaults to a **60° horizontal FOV** ($f_x \approx 0.866 W$). Because our phone camera has a wider FOV than 60°, $f_x$ is overestimated or underestimated relative to depth scale, stretching the projected width/depth — and our camera height became `2.66 m` as well. That is *exactly* why we expose the **2-Point Floor Scale Anchor** using a DLT homography on the verified green floor pixels, plus optional calibrated $(f_x, f_y, c_x, c_y)$ fields, rather than silently pretending the uncalibrated draft is exact."

### Q2. "Why didn't you extract focal length automatically from the photo's EXIF metadata?"
**Answer:** "Good question, Sir. Two reasons documented in `AUDIT.md`: first, EXIF `FocalLengthIn35mmFilm` is frequently stripped by messaging/browser uploads or distorted by digital cropping, video stabilization, and ultra-wide modes — so EXIF focal length alone without sensor crop/distortion parameters is *not* true camera calibration. Second, our `PhotoUploadDialog` deliberately strips/keeps raw EXIF in the IndexedDB original blob while keeping working CV coordinates strictly in the normalized `1280 px` canvas, and lets calibrated users enter exact pixel $(f_x, f_y, c_x, c_y)$ directly for that working resolution."

### Q3. "Why not run Mask R-CNN and Depth Estimation *after* Big-LaMa removes the furniture, so you get an empty room?"
**Answer:** "Because **inpainted pixels are synthesized guesses, not physical measurements**, Sir. If we ran Depth Anything V2 or RANSAC on a Big-LaMa output, any hallucinated floor tile shading or warped wall baseboard created by the neural generator would bias the 3D plane fit. Instead, we run CV on the **original normalized photograph** (using Mask R-CNN boxes to *exclude* furniture so only real visible floor pixels vote in RANSAC), and reserve Big-LaMa strictly for visual empty-room previewing in the Analysis Lab."

### Q4. "Why not run CLAHE contrast enhancement before feeding the image into Mask R-CNN?"
**Answer:** "Mask R-CNN ResNet50-FPN v2 and Depth Anything V2 were trained on natural RGB lighting distributions. Applying local histogram equalization (CLAHE) shifts contrast statistics and can amplify sensor noise in dark corners into false edges. So we keep CLAHE in the Analysis Lab (`POST /process`) for human inspection of shadows (like under the desk), while feeding natural EXIF-normalized RGB directly to the pretrained neural networks."

### Q5. "If you already have a floor homography `imageToFloor`, why did you write a separate 3D surface-projection pipeline in `furniture_layout.py` instead of just mapping bounding boxes through the homography?"
**Answer:** "Because a floor homography assumes every pixel lies at height $y = 0$ on the floor! For a bed or tall table, the 2D bounding-box center sits high above the floor on the mattress or tabletop. Passing that pixel through `imageToFloor` intersects the floor ray *far behind* the bed, placing the bed outside the room or against the wrong wall. By rasterizing the **instance mask polygon**, backprojecting its 3D surface points $(X, Y, Z)$, filtering points between $0.06\text{ m}$ and $3.0\text{ m}$ above the floor, and dropping them **orthogonally straight down** onto the floor XZ plane, the furniture lands at its actual footprint."

### Q6. "Your `evaluation_report.json` says `'status': 'not_evaluated'`. Have you not tested your models?"
**Answer:** "We *have* tested the entire pipeline both on our live Hostel Room A-146 photographs and via 221+ automated tests (`134/134` JS, `87/87` Python, `verify:reconstruction`, `model-smoke.json`, `depth-smoke.json`, and Playwright Chromium WebGL checks). However, during our strict engineering audit (`AUDIT.md`), we removed hardcoded placeholder accuracy claims because we haven't yet built a multi-room laser-measured ground-truth benchmark across diverse rooms. Rather than faking a '75% accuracy' number, `evaluation_report.json` honestly reports `not_evaluated` until real COCO annotations and measured room ground truth are supplied to `evaluate.py`."

### Q7. "Wait — your RANSAC floor fit says `6.94 mm` median residual on Room A-146! Does that mean your room reconstruction is accurate to 6.9 mm?"
**Answer:** *(Catch this trap immediately!)* "No, Sir — very important distinction! `6.94 mm` is the **median point-to-plane residual against the predicted metric depth map**, meaning the Depth Anything V2 floor pixels are internally planar to within `6.9 mm`. It does *not* mean physical tape-measure accuracy is `6.9 mm`, because global scale drift from the assumed 60° FOV can still scale the whole plane."

### Q8. "Why did `Study desk` only get `28.3%` confidence and get labeled `dining table`, and why did a `dining table` (`61.64%`) appear on top of your bed?"
**Answer:** "Mask R-CNN is pretrained on the 80-class COCO dataset, which does not have a `study desk` category — COCO groups desks and tables under `dining table` (`class_id 67`), which we intentionally lower our threshold to `0.20` to catch. Because the hostel bed had messy blankets and pillows, the detector also emitted a `61.64%` `dining table` box overlapping the `84.31%` `bed`. Our `duplicate_mask` / `distinctPhotoDetections` logic detects high IoU overlap (`> 0.72` with score gap `> 0.15`) between `bed` and `table` and auto-unchecks the duplicate, while the dropdown lets the user relabel `dining table` to `Study desk` or mark missed items manually."

### Q9. "Why did your multi-view alignment fail on your two hostel photos (`9 matches -> 0 epipolar pairs`)?"
**Answer:** "Because our two real hostel photos had nearly a **$90^\circ$ camera viewpoint change** across **low-texture, plain painted hostel walls** — one from the doorway and one tightly zoomed into the opposite corner. Even RootSIFT cannot reliably match SIFT descriptors across $90^\circ$ perspective foreshortening on blank walls. Instead of lowering thresholds and fusing a hallucinated overlap, our strict verification gates (`>= 12` mutual matches, `USAC_MAGSAC`, `Sim(3)` 3D residual $\le 9\text{ cm}$, floor-plane agreement within $15^\circ$, reprojection $\le 10\text{ px}$) deliberately reject weak pairs, elect the doorway photo as the **Anchor**, and keep the corner photo as a **Reference** view. When views genuinely overlap (`multi_view_fixture.py`), it achieves **1,056 matches → 1,055 epipolar inliers**."

### Q10. "What if the user clicks two floor calibration points on top of a bed or carpet?"
**Answer:** "`buildPhotoLayout()` validates both points against the **`floorSupport` evidence grid** returned by RANSAC (`support.cells`). Because furniture bounding boxes were excluded from RANSAC, clicking inside a furniture region or outside the green floor evidence immediately throws a validation error asking the user to pick points inside the highlighted green floor samples (at least 8 pixels apart). That said, a completely flat rug on the floor can still appear as green floor support, so semantic point verification remains the user's responsibility."

### Q11. "What if the image has *no* visible floor at all (e.g., someone takes a close-up of a desk or wall)?"
**Answer:** "`reconstruct_room` requires at least `180` unobstructed valid depth samples overall, `100` in the lower half, `>= max(70, 20%)` floor RANSAC inliers with `normal[1] >= 0.67`, camera height in `[0.25, 3.5] m`, and sufficient non-grazing spatial spread. If any gate fails, it cleanly returns `status: "insufficient-evidence"` (or `image-lines-only` Hough diagnostics) and **refuses to emit fake room dimensions** — falling back to an editable manual/photo-composition draft."

### Q12. "Why didn't you use YOLO for faster real-time inference or SAM for cleaner masks?"
**Answer:** "AuraSpace processes static uploaded room photos, not 30 fps live video, so Mask R-CNN's **~3.3 s** CPU inference (total **6.25 s** with depth + RANSAC) is well within interactive photo-upload tolerances, and our 90-second `CompactAnalysisCache` makes geometry refits instantaneous. Using Mask R-CNN gave us semantic labels + instance masks in **one single checkpoint**, whereas SAM alone is class-agnostic (doesn't know a bed from a sofa) and standard YOLO boxes lack per-pixel masks."

### Q13. "Why does your `furniture_layout.py` use 2D SVD for object orientation, and when can it fail?"
**Answer:** "After projecting a mask's 3D surface points vertically onto the floor plane, 2D SVD computes the eigenvectors of the centered XZ point cloud — giving the principal elongation axis (width/depth and yaw rotation). It works well for elongated beds and rectangular desks, and we map the longer axis to `depth` for beds and `width` for tables/sofas. **Limitation:** For nearly square objects (like a square chair or coffee table) or heavily perspective-truncated objects, the two singular values are close, making the 2D SVD yaw unstable — which is why single-view mode optionally snaps angles within $30^\circ$ of $90^\circ$ room axes and leaves yaw freely rotatable in the 3D/2D editor."

### Q14. "Why use `RootSIFT` and `USAC_MAGSAC` instead of `ORB` + standard `RANSAC`?"
**Answer:** "ORB uses fast binary BRIEF descriptors that degrade noticeably under indoor lighting changes and moderate scale differences. **RootSIFT** (L1-normalized, square-root SIFT) converts Euclidean distance into a Hellinger similarity metric, giving significantly better match precision on indoor wall/floor textures without needing a GPU. Similarly, **`USAC_MAGSAC`** marginalizes over the inlier noise scale rather than relying on one rigid pixel threshold for the Fundamental Matrix."

### Q15. "Why did you limit browser uploads to `1280 px` and `3.6 MB` JSON payloads?"
**Answer:** "Phone photos can be 12–48 MP (~8–15 MB raw, ~20 MB base64). Sending raw 20 MP payloads through serverless/Next.js API proxies causes `HTTP 413` errors and spikes Python CPU RAM/latency during Mask R-CNN and Big-LaMa FFC inference. Bounding working rasters to `1280 px` (and `1024 px` inside Mask R-CNN / Big-LaMa) keeps single-view CPU latency at ~6.25 s while preserving full-resolution originals safely in browser IndexedDB."

### Q16. "How do you guarantee Big-LaMa or OpenCV inpainting doesn't subtly blur or re-compress the rest of the room?"
**Answer:** "Two safeguards: first, Python's `composite_result` uses `np.copyto(composited, result, where=selected[:, :, None])` to copy generated pixels strictly inside `mask > 0` and outputs lossless PNG. Second, even if network JPEG conversion altered pixels along the way, the browser (`vision.web.ts` → `compositeRemovalPixels`) re-composites the returned image back over the client's exact source canvas pixels using the returned mask and user-reviewed brush mask, exporting as PNG — verified bit-exact on all `283,200` unselected pixels in our `640×480` Chromium fixture."
