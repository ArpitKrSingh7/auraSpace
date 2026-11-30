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
"Good morning/afternoon Sir. I am Arpit, and along with my teammates Faraz and Abdur, we built **AuraSpace** — an interactive 2D and 3D space planner that brings **Image Processing**, **Computer Vision**, and **Interactive Computer Graphics** together in a single browser application.

In simple words, AuraSpace lets anyone take one to five ordinary phone photos of a room, inspect how the computer processes and understands those photos, generate an honest, editable 3D draft of the room and its furniture, and rearrange everything interactively before actually moving any heavy furniture."

*(Click to Slide 2)*

---

### Slide 2 — Problem Statement & Motivation (~60–75 seconds)

> **On screen:** Left column (Hostel Room A-146 story, manual CAD problem, black-box AI scan problem), Right column (3-pillar solution + Hostel Room A-146 doorway photo & studio screenshot).

**Speak:**
"The idea came directly from a real problem we faced in our own hostel room — **Room A-146**, which is roughly 10 by 10 feet with two steel beds, a study desk, a chair, and a cupboard *(point to the Hostel Room A-146 doorway photo on the right)*. Whenever you want to rearrange a room that compact, physically dragging beds and desks around just to realize afterward that the door won't open properly wastes a lot of effort.

When we looked at existing tools, we found two extremes:
1. **Manual CAD planners** ask you to take a measuring tape and measure every wall, door offset, and desk size upfront — so most people give up before even starting.
2. **Black-box 'one-click AI scan' apps** do the opposite: they take a single photograph, hallucinate walls behind the camera, invent dimensions without knowing the phone's camera calibration, and lock you into a 3D model that looks neat on screen but is geometrically misleading.

So our solution is **Honest Photo-to-3D Planning** built on three pillars:
- **Pillar 1 — Image Processing:** Normalize the phone photo, inspect edges, contours, and histograms, and erase existing furniture cleanly with human-reviewed masks.
- **Pillar 2 — Computer Vision:** Detect furniture with Mask R-CNN, predict metric depth with Depth Anything V2, and fit a floor-and-wall draft using bounded RANSAC without fabricating unseen walls.
- **Pillar 3 — Interactive Computer Graphics:** Edit the entire room in real-time 3D, first-person walkthrough, and 2D floor plan views with 19 procedural furniture models, raycasting, and collision checking.

Before we go into each pillar, let me explain the overall system architecture on the next slide."

*(Click to Slide 3)*

---

### Slide 3 — System Architecture & The Three Pillars (~60–75 seconds)

> **On screen:** 3-layer full-stack architecture diagram (Client Layer → Next.js API Proxy & Validation Layer → Python Vision & IP Service).

**Speak:**
"We built AuraSpace as a complete **three-layer full-stack pipeline** rather than separate offline scripts:

- **First, at the top is the Client Layer** *(point to the top green block)* — running in the browser using Next.js, React, and Three.js. When a user uploads 1 to 5 photos, the browser saves the **untouched original file** safely in IndexedDB, while creating a **normalized 1280-pixel working preview** so every UI click, mask, and vision prediction stays in the exact same coordinate space. Lightweight pixel tools, the brush mask editor, and an offline TensorFlow.js detector fallback also run right inside the browser.
- **Second, in the middle is our API Proxy & Validation Layer** *(point to the middle blue block)* — which validates every image payload with strict schema checks and a 3.6 MB size guard before forwarding requests to the backend, keeping server URLs and credentials hidden from the browser.
- **Third, at the bottom is our Python FastAPI Vision & Image Processing Service** *(point to the bottom orange block)* — running OpenCV, PyTorch, and Transformers. It executes heavy classical Image Processing (`/process`), Mask R-CNN + Depth Anything V2 + 3D RANSAC fitting (`/analyze`), multi-view alignment (`/reconstruct`), and Big-LaMa neural furniture removal (`/inpaint`).

Now I will hand over the mic to **Faraz**, who will explain **Pillar I — Image Processing**, and show what clean inputs and masks it prepares for the rest of our pipeline."

> **Handoff to Faraz:** *(Faraz presents Slides 4, 5, 6: EXIF orientation, 1280 px normalization, BT.601 grayscale, CIE $L^*a^*b^*$ CLAHE, Sobel & Canny edges, contours, 256-bin RGB histograms, brush removal mask editor, and Big-LaMa vs Telea inpainting.)*

---

## Part 2: Pickup from Faraz → Computer Vision Deep Dive (Slides 7–9)

*(Faraz finishes Slide 6 and passes the mic back to you.)*

*(Click to Slide 7)*

### Slide 7 — Pillar II: Mask R-CNN Detection & Metric Depth Estimation (~90 seconds)

> **On screen:** Slide 7 (`Mask R-CNN Detection & Metric Depth Estimation`: left = Furniture Detection & Filtering; right = Metric Depth Contract + Room A-146 visual results).

**Speak:**
"Thank you, Faraz. Picking up directly from what Faraz just showed in Image Processing, let's see what Computer Vision takes from IP and how it turns pixels into 3D room geometry:

First, **two very clear things pass from IP into CV**:
1. CV receives the **EXIF-oriented, bounded working image** (capped at 1280 px on upload and 1024 px during detection) — which ensures portrait photos aren't sideways when predicting depth or assuming the floor is at the bottom — along with **morphologically cleaned contours** and **image quality scores**.
2. Equally important, CV always runs on the **original normalized photo**, *never* on the Big-LaMa inpainted image or CLAHE-altered image, because inpainted pixels are synthesized guesses rather than physical measurements.

Now on **Slide 7**, our CV pipeline starts with **two deep learning models**:

1. **First is Furniture Detection & Instance Segmentation using Mask R-CNN (ResNet50-FPN v2, pretrained on COCO):**
   Instead of training a model from scratch on a tiny room dataset, we use transfer learning and filter COCO's 80 categories down to the **6 indoor furniture classes** we support (`chair`, `couch`, `potted plant`, `bed`, `dining table`, and `refrigerator`).
   We use a lower score threshold of **0.20** with Non-Maximum Suppression so partially hidden furniture like a cluttered study desk isn't missed.
   On our real **Hostel Room A-146** doorway photo, Mask R-CNN detects the chair at **99.6%**, the two beds at **99.3%** and **84.3%**, and the laptop study desk at **28.3%**.
   *(Point to the overlap safeguard)* Notice that messy bedsheets on the near bed caused an overlapping `dining table` box at **61.6%**. Our mask IoU deduplication catches competing bed-versus-table hypotheses and automatically unchecks the lower-confidence duplicate by default, while keeping it visible in the review list. For every accepted mask, we extract its simplified contour polygon and sample its **median hex color** so the 3D furniture automatically picks up the real room colors. And if the Python server is offline, the browser seamlessly falls back to TensorFlow.js **COCO-SSD**.

2. **Second is Metric Depth Estimation using Depth Anything V2 Metric Indoor:**
   Standard relative depth maps or colorful heatmaps cannot tell a 3-meter hostel room from a 10-meter hall because they lack real-world scale. So we enforce a **strict metric depth contract**: our 3D geometry builder *only* accepts optical-axis depth $Z$ in **metres** from Depth Anything V2 Metric Indoor (serialized losslessly as a 16-bit millimeter PNG when sent over the network). Colorized Magma previews and gradient heuristics are strictly blocked from driving room dimensions. On our doorway shot, metric depth spans from **0.36 m** at the foreground door up to **8.13 m** through the window."

*(Click to Slide 8)*

### Slide 8 — Bounded RANSAC Room Fitting & Furniture Pose Projection (~90–105 seconds)

> **On screen:** Slide 8 (`Bounded RANSAC Room Fitting & Furniture Projection`: top = Geometric Floor & Wall Reconstruction; bottom = 3D Object Pose Projection & Floor Evidence UI).

**Speak:**
"Once we have furniture masks and per-pixel metric depth in metres, **Slide 8** shows how we reconstruct the room's floor, walls, and furniture positions geometrically.

First, for the **Room Floor & Walls**:
1. **Furniture Exclusion & Pinhole Backprojection:** We take the dilated furniture bounding boxes from Mask R-CNN and **exclude** all those pixels so beds and chairs can never vote as floor points. Up to 8,000 remaining pixels are backprojected into 3D camera coordinates using either user-provided camera intrinsics or a disclosed **60-degree horizontal field-of-view** assumption.
2. **Bounded Floor RANSAC + SVD:** Over **180 RANSAC trials** in the lower half of the image, we fit candidate floor planes and reject anything tilted more than ~48° from horizontal or outside realistic camera heights (0.25 to 3.5 m). After rejecting unstable grazing rays near the horizon, we refine the winning plane using **Singular Value Decomposition (SVD)**. On Hostel Room A-146, this recovered **1,587 floor inliers** (shown as the green floor support grid) with a **6.9 mm** median plane residual.
3. **Vertical Walls & Honest Boundary Tagging:** Points above the floor feed up to 3 vertical-plane RANSAC loops perpendicular to the floor to align our Manhattan room axes. Crucially, if a detected wall actually bounds the floor support, we label that edge **`observed-wall`**; if an edge simply marks where the photo crops off or furniture blocks the view, we honestly label it **`view-limit`** instead of pretending we measured a hidden wall.

Second, for **3D Furniture Pose Projection** *(point to bottom half of Slide 8)*:
Why don't we just project a bed's 2D bounding-box center through the floor homography? Because a bed's box center sits on top of the mattress above the floor — projecting it straight onto the floor plane throws the bed *behind* its real location!
Instead, we take each object's **mask polygon**, backproject its 3D surface pixels, keep points between **0.06 m and 3.0 m** above the floor, drop them **vertically straight down onto the floor XZ plane**, and use **2D SVD** to find the object's footprint size and rotation angle. Users can also inspect the green floor samples or mark a 4-corner floor patch to refit the floor."

*(Click to Slide 9)*

### Slide 9 — Two-Point Floor Calibration & Multi-View `RootSIFT + Sim(3)` (~75–90 seconds)

> **On screen:** Slide 9 (`Two-Point Floor Calibration & Multi-View RootSIFT + Sim(3)`: left = Independent Scale Calibration & `4.59×5.70 m` vs `3.05×3.05 m`; right = Multi-View Registration Gates & Verification).

**Speak:**
"Finally, **Slide 9** solves two practical challenges we ran into when testing on our actual hostel room: **scale calibration** and **multi-photo alignment**.

First, **Independent Scale Calibration**:
Our Hostel Room A-146 is physically **3.05 × 3.05 m** (10 × 10 ft). When we reconstructed it without camera calibration, the assumed 60° FOV stretched the uncalibrated draft to **4.59 × 5.70 m** — because real phone lenses have a wider FOV and monocular depth has global scale drift.
Instead of letting wall edits distort furniture, we keep them completely separate:
- Editing **room width or length** manually only moves the room walls without stretching furniture sizes.
- To calibrate scale globally, our **2-Point Floor Anchor** lets the user click any two points on the green floor evidence and enter one tape-measured distance. Using a **DLT floor homography**, the system computes one uniform scale factor across the draft.

Second, **Multi-View Registration Gates**:
When a user uploads 1 to 5 photos, we extract up to **2,200 RootSIFT features** per photo, match them bidirectionally, filter outliers using **`USAC_MAGSAC`** epipolar geometry, and fit a 3D similarity transform (**$\mathrm{Sim}(3)$**) via **Kabsch-Umeyama RANSAC** — guarded by strict checks on scale bounds, 3D residual, floor-plane agreement, pixel reprojection error, and spatial spread.
*(Point to the verification numbers)* On overlapping synthetic views, this finds **1,056 matches with 1,055 inliers** and fuses them onto one shared floor. On our real two-photo hostel upload — where one photo is from the doorway and the other is rotated nearly **90 degrees** facing plain painted walls — only **9 matches** survive. Rather than forcing a broken alignment, our gates cleanly pick the doorway view as the **Anchor** starting draft and keep the second photo safely as a **Reference** view.

Once the user reviews this draft and clicks **Build my room**, everything enters our 3D/2D graphics engine — so I will now hand over to **Abdur** to present **Pillar III: Interactive Computer Graphics** and our final results."

> **Handoff to Abdur:** *(Abdur presents Slides 10–13: Unified scene graph, 3 cameras, 19 procedural models, raycasting, hinged openings, SAT collision detection, Bresenham rasterizer, SVG/JSON/PNG exports, and results/limitations.)*

---

## Quick 30-Second Condensed Backup (If Sir Says "Keep It Brief")

- **Slides 1–3:** *"AuraSpace turns 1–5 real room photos into an editable 2D/3D space planner across 3 layers: a Next.js + Three.js browser studio, a validated API proxy, and a Python FastAPI vision backend. Unlike black-box AI apps, uncertain boundaries stay editable. Faraz will cover Image Processing first."*
- **Slides 7–9:** *"Using the EXIF-normalized rasters from IP, CV runs Mask R-CNN (6 furniture classes) and Depth Anything V2 Metric Indoor for optical-axis depth in metres. We exclude furniture boxes, fit the floor and up to 3 vertical walls via bounded RANSAC + SVD (1,587 floor inliers, 6.9 mm residual on Room A-146), and project furniture mask surfaces vertically onto the floor with 2D SVD. A 2-point DLT floor anchor corrects uncalibrated 60° FOV scale drift, and gated RootSIFT + USAC_MAGSAC + Kabsch-Umeyama Sim(3) aligns overlapping multi-views while safely falling back on wide 90° turns."*
