# AuraSpace — Live Demo Voiceover Script & Frame-Verified Timeline

- **Video file:** `report/AuraSpace_Demo_Video.mp4`
- **Verified total duration:** **10:20** (`619.63 seconds`, `1440×900`, `30 fps`, H.264)
- **Speaking pace:** ~125–135 words per minute (natural conversational student tone)
- **Every timestamp below was verified directly against sampled 2-second frames of the final `AuraSpace_Demo_Video.mp4`.**
- **Optional 3-speaker team split:**
  - **00:00 – 03:08 (Part 1 — Studio Workspace & Core 3D/2D ICG):** Arpit Kumar Singh (`CS23I1022`)
  - **03:08 – 07:30 (Part 2 — Domain Fixtures, Exports & Photo-to-3D CV):** Faraz Nezami (`CS23I1031`)
  - **07:30 – 10:20 (Part 3 — Analysis Lab: IP, Big-LaMa, CV & Graphics):** Abdur Rahim (`CS23I1019`)

---

## Chapter Overview

| Exact Video Time | Section | Course Pillar |
| :--- | :--- | :--- |
| **00:00 – 03:08** | Studio Landing, `Sunday living` 3D Orbit Cutaway, Inside Walk, 2D Plan, Tray, Custom Object, SAT Overlap & Undo | **Interactive Computer Graphics (ICG)** |
| **03:08 – 05:07** | `Everyday Indian bedroom` (Wall Split AC & Ceiling Fan), Hinged Doors/Windows, Room Settings, Snapshots & Exports | **ICG Scene Graph & Architecture** |
| **05:07 – 07:30** | Real Hostel Photos (`Hostel Room A-146`), Mask R-CNN + Depth V2, Mark Study Desk, RANSAC Evidence, Calibration & Build | **Computer Vision (CV)** |
| **07:30 – 10:20** | Analysis Lab: Filters, Split-Wipe Sliders, Brush Mask + Big-LaMa Inpainting, CV Extract & Bresenham Grid | **Image Processing + CV + ICG** |

---

## Detailed Frame-Aligned Script

### Part 1 — Studio Workspace & Interactive Computer Graphics (`00:00 – 03:08`)

#### `[00:00 – 00:10]` Welcome & Studio Overview *(CTA buttons highlighted)*
> "Hi everyone, welcome to our demo of **AuraSpace**, our course project for Interactive Computer Graphics. AuraSpace lets anyone bring a real room photo into the browser, inspect image processing and computer vision outputs directly, and edit the space interactively in 3D, first-person, and 2D floor plan modes."

#### `[00:10 – 00:28]` Search, Favorites Filter & Sorting *(Typing `"Indian"`, toggling favorite, `Name A-Z`)*
> "On the Studio home page, every room is saved locally on the device using IndexedDB. Typing `'Indian'` in the search bar filters rooms instantly. We can star **Everyday Indian bedroom**, switch to the **Favorites** view, come back to **All rooms**, and sort by name or last edited."

#### `[00:28 – 00:38]` Studio Settings Modal *(Modal open at `00:30`)*
> "Opening **Studio settings** lets the user configure global workspace defaults — toggling 10-centimeter grid snapping, floor grid visibility, and reduced motion — alongside the local-storage privacy note."

#### `[00:38 – 01:02]` Opening `Sunday living` & 3D Wall Cutaway *(Orbits `00:42`–`01:01`)*
> "Let's open the **Sunday living** sample room to walk through the core 3D engine. Here is a 5.2 by 4.2 meter living room rendered procedurally in Three.js with real-time shadows. As we orbit around all sides, watch the front and right walls automatically drop to a 7.5-centimeter cutaway curb whenever they would block our view inside."

#### `[01:02 – 01:26]` First-Person `Inside` Walkthrough *(Eye view & floor clicks `01:02`–`01:25`)*
> "Switching to **Inside** places the camera at human eye height — 1.6 meters — with a 68-degree field of view. Dragging looks smoothly around the room, and clicking open spots on the floor walks us forward smoothly via linear interpolation."

#### `[01:26 – 01:46]` 2D `Floor plan`, Grid & Snap Toggles *(2D orthographic plan & menu `01:26`–`01:45`)*
> "Now let's switch to **Floor plan** — a top-down orthographic camera with a 0.5-meter reference grid. Opening **More room options** lets us toggle the **Floor grid** off and back on, and toggle **Snap to 10 cm** increments for clean alignment."

#### `[01:46 – 02:18]` 19-Category Tray & Placing a Custom Object *(Tray open `01:48` -> Custom Box `01:58` -> Tap floor `02:14`)*
> "Back in **3D view**, opening **Add furniture** reveals 19 furniture categories grouped by **Living**, **Appliances**, and more, plus **Add Custom Object**. Let's use the Box preset to create a `'Showcase Ottoman'` (`0.85 × 0.65 × 0.45 m`), add it to the tray, and watch live raycast placement track our cursor onto the floor."

#### `[02:18 – 02:41]` Inspector Edits & Live SAT Overlap Collision (`⚠ Overlaps Coffee table` at `02:38`)
> "After checking the **Coffee table** position, we open **Details** on **Showcase Ottoman**, resize its width to 1.0 meter, pick a warm terracotta color (`#c96f4b`), and rotate it 45 degrees. Next, moving the ottoman onto the coffee table's exact coordinates triggers our Separating Axis Theorem collision check — turning the footprint red and raising the `'Overlaps Coffee table'` banner until we click **Undo**."

#### `[02:41 – 03:08]` Bottom Rotation Dial, Lock, Return to Tray & Undo/Redo *(Dial `02:46` -> Lock `02:54` -> Tray & Studio `03:00`–`03:08`)*
> "From the floating bottom bar, we can drag the interactive **Rotation** dial smoothly in real time, **Lock** and **Unlock** items against accidental edits, send pieces back with **Return to tray**, and step through **Undo** and **Redo** history before returning to Studio."

---

### Part 2 — Domain Fixtures, Doors/Windows, Snapshots & Exports (`03:08 – 05:07`)

#### `[03:08 – 03:26]` Opening `Everyday Indian bedroom` *(Scene load & full orbit `03:11`–`03:26`)*
> "Next, let's open **Everyday Indian bedroom**. Alongside standard furniture, AuraSpace models practical regional fixtures like a wall-mounted **Split AC**, **Ceiling fan**, wardrobe, bookcase, study desk, and shoe rack, all staying readable as we orbit."

#### `[03:26 – 03:43]` Wall & Ceiling Mounting Surfaces *(Split AC `03:32` showing `Wall` & `2.1 m`, Ceiling fan `03:40` showing `Ceiling`)*
> "Selecting **Split AC** and opening **Details** shows its placement surface pinned to **Wall** with an editable height of 2.1 meters above the floor. Switching to **Ceiling fan** selects the **Ceiling** attachment, mounting it cleanly below the ceiling plane."

#### `[03:43 – 04:01]` Interactive Hinged Doors & Windows *(Slider `128°` at `03:48` -> `Open 90°` at `03:52` -> `Outward`/`Inward` `03:56`)*
> "Opening **Doors and windows** on the bottom bar gives live control over structural openings. Dragging the **Opening angle** slider swings Door 1 smoothly around its hinge edge, and we can snap to **Open 90°** or toggle between **Outward** and **Inward** swing directions."

#### `[04:01 – 04:22]` Room Dimensions, Wall Finish & Adding a Window *(`Your room` modal `04:04`–`04:12` -> cut view `04:16`–`04:20`)*
> "Under **More room options → Room dimensions & colors**, we can edit overall room dimensions, pick a new wall finish tint, switch to the **Doors & windows** tab, and click **+ Add window** to cut a new opening straight into the 3D wall mesh on **Save room**."

#### `[04:22 – 04:55]` Saved Layout Snapshots & Restore *(Rotate chair `04:24` -> Save `"Evening Study Setup"` `04:36` -> Rotate away `04:40` -> Restored `04:52`)*
> "To compare layouts without losing work, let's rotate the lounge chair 45 degrees and save a snapshot named `'Evening Study Setup'`. Now even if we rotate the chair away into an overlap state, opening **Saved layouts** and clicking **Restore** snaps the exact arrangement right back — with Undo still available."

#### `[04:55 – 05:07]` Triple Export Pipeline (`.json`, `.svg`, `.png`) *(Export modal `04:56`–`05:02` -> Studio `05:07`)*
> "Clicking **Export** opens all three export formats: a full **Project File (.json)** backup with photos, a **dimensioned 2D plan (.svg)** with labels, and a **current 3D view (.png)** image straight from the WebGL buffer."

---

### Part 3 — Real Hostel Room Reconstruction via Computer Vision (`05:07 – 07:30`)

#### `[05:07 – 05:21]` Starting From Real Hostel Photos *(`Start with a photo` `05:08` -> `"Hostel Room A-146"` -> `Bring your room in` `05:16`)*
> "Now let's test the Computer Vision reconstruction pipeline using our actual hostel room photographs. We click **Start with a photo**, name it `'Hostel Room A-146'`, continue to **Bring your room in**, and check the scan guidelines."

#### `[05:21 – 05:30]` Live Mask R-CNN + Depth Anything V2 + RANSAC (`"Finding furniture across 2 photos..."` at `05:22`)
> "We upload both real phone images together — the doorway view and the corner view — to our Python FastAPI backend. Live on screen, **Mask R-CNN** runs object detection and masks, **Depth Anything V2** estimates metric depth, and **RANSAC** fits the floor plane."

#### `[05:30 – 05:46]` Anchor vs Reference View Review *(Photo 1 `05:30` -> Photo 2 Reference `05:36`–`05:40` -> Photo 1 `05:42`)*
> "After about 9 seconds, **Review your room** opens with **Photo 1 (the doorway view)** automatically promoted to Starting Anchor because of clear floor and wall visibility, while **Photo 2** stays attached as a Reference view because the wide ~90-degree turn between plain walls isn't forced into a brittle alignment."

#### `[05:46 – 05:54]` Human-in-the-Loop Missing Item Marking (`Study desk` added over right desk `05:48`–`05:54`)
> "Notice the laptop study desk on the right wasn't auto-detected. Rather than trusting detection blindly, we pick **Study desk**, click **Mark missing item**, and mark two opposite corners directly over our real desk to add it cleanly to the layout."

#### `[05:54 – 06:05]` Floor Support Evidence & Pinhole Camera Intrinsics *(RANSAC green patches `05:54` -> `fx, fy, cx, cy` `06:00`)*
> "Expanding **Review floor and walls** shows the green RANSAC depth samples confirming navigable floor tiles plus wall coverage, while **Calibrated camera values** exposes estimated focal lengths `fx, fy` and principal center `cx, cy`."

#### `[06:05 – 06:23]` Units Toggle & 2-Point Metric Scale Calibration *(Feet/Metres `06:06` -> 2 points + `1.2 m` -> `8.42 × 10.29 m` draft `06:20`)*
> "We can switch units smoothly between **Feet** and **Metres**, then open **Calibrate furniture scale**, select two floor tile reference points in the starting photo, and enter their measured distance — **1.2 meters** — to calibrate room scale cleanly."

#### `[06:23 – 06:34]` Building Reconstructed 3D `Hostel Room A-146` *(`Build my room` -> 3D room visible by `06:28`)*
> "Checking our live **3. Your starting layout** preview below (`8.42 × 10.29 m`), we click **Build my room** — immediately generating our editable 3D **Hostel Room A-146**."

#### `[06:34 – 07:11]` Exploring Reconstructed Room in 3D, Inside & 2D Floor Plan *(3D orbit `06:36`–`06:48`, Inside `06:50`–`07:02`, 2D Plan `07:04`)*
> "As we orbit around, both beds pick up color tones sampled from the real bedsheets alongside the black chair and our marked study desk. We can step **Inside** to walk across the reconstructed room floor, and check the top-down orthographic **Floor plan** view (`07:04`)."

#### `[07:11 – 07:30]` Refining & Exporting the Reconstructed Room *(`"ac"` search `07:14` -> Wall AC `07:20` -> Export `.svg` -> Studio `07:30`)*
> "Let's refine the room by returning to **3D view**, opening **Add furniture**, typing `'ac'` to use bilingual alias search, mounting a **Split AC** onto the back wall, exporting its dimensioned **`.svg` floor plan**, and heading back to Studio."

---

### Part 4 — Analysis Lab: Image Processing, Big-LaMa, CV & Graphics (`07:30 – 10:20`)

#### `[07:30 – 07:43]` Opening `Analysis lab` *(Re-open Hostel Room `07:34` -> More menu -> `Analysis lab` open `07:43`)*
> "For the final section, let's reopen **Hostel Room A-146** and launch **Analysis lab** from **More room options** — opening directly on our uploaded hostel photo without altering the original file."

#### `[07:43 – 08:16]` Spatial Filters, Sobel Edges & CIE $L^*a^*b^*$ CLAHE + Sliders *(`Grayscale` `07:44`, `Contrast` `07:48`, `Sobel` `07:54`–`08:02`, `CLAHE` `08:06`–`08:15`)*
> "Starting in **Image processing**, **Grayscale** applies ITU-R BT.601 luminance weights, **Contrast** stretches intensities linearly, and **Sobel edges** computes orthogonal 3×3 gradient magnitudes — let's sweep the split slider against the original photo. Next, **CLAHE** enhances local contrast in CIE $L^*a^*b^*$ lightness space, revealing hidden under-desk details."

#### `[08:16 – 08:36]` Contours, 256-Bin RGB Histogram & Math Cards *(`Contours` `08:18`, `Histogram` `08:24`–`08:30`, `How these tools work` `08:33`)*
> "**Contours** traces structural silhouettes cleanly, clicking **Histogram** renders live 256-bin red, green, and blue distributions, and **How these tools work** documents the formulas powering every transform."

#### `[08:36 – 08:57]` Interactive Removal Mask Editor *(`chair` checked `08:36`, `Review removal mask` `08:40`, `Paint removal` & `Undo brush` `08:48`–`08:56`)*
> "Now let's test interactive furniture removal: checking **chair** and expanding **Review removal mask**, we test **Keep area**, switch to **Paint removal**, brush directly onto the mask canvas to expand the target region, test **Undo brush**, and collapse the editor."

#### `[08:57 – 09:19]` Live Big-LaMa Neural Inpainting & Before/After Wipe *(`Furniture Removal` `09:00` -> Big-LaMa result & slider sweep `09:08`–`09:18`)*
> "Clicking **Furniture Removal** sends the image and mask to **Big-LaMa TorchScript** on our Python server. Once inpainting completes, sweeping the split slider lets us compare the synthesized background patch over the top-center desk chair area against the original photo."

#### `[09:19 – 09:29]` Computer Vision Tab & `Extract to Tray` *(CV tab open `09:20` -> `Extract to Tray` click `09:26`)*
> "Switching to **Computer vision** logs the exact Big-LaMa model hash alongside all 9 Mask R-CNN bounding boxes — such as Chair at 99.2% and Beds at 98.4% and 88.1% — plus one-click **Extract to Tray** buttons to import detections straight into the 3D workspace."

#### `[09:29 – 09:56]` Computer Graphics Tab & Interactive Bresenham Rasterizer *(Graphics tab `09:32`, Randomize `09:42`, Pixels `(3,2)`, `(18,10)`, `(21,3)` `09:48`–`09:54`)*
> "Switching to the **Graphics** tab walks through the core ICG math powering the editor — Separating Axis Theorem collision checks, ray-plane intersection picking, and dual cameras — followed by an interactive **Bresenham integer line rasterizer**. Clicking **Randomize Endpoints** and clicking discrete pixels on the grid updates the integer-only line walk live."

#### `[09:56 – 10:20]` Final 3D Orbit & Persistent Studio Closing *(Close Inspector `09:56` -> 3D room `10:00` -> Studio `4 rooms` `10:08`–`10:20`)*
> "Closing the inspector returns cleanly to our 3D **Hostel Room A-146** with the wall-mounted AC, and returning to Studio shows all four workspaces persisted offline. That concludes our live walkthrough of AuraSpace — thank you!"
