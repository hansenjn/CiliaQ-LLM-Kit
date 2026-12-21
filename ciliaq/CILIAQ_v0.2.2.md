# CiliaQ v0.2.2

**Kit version:** 0.0.3 · **Last updated:** December 2026
**Verified against:** git tag v0.2.2 of https://github.com/hansenjn/CiliaQ (`CiliaQMain.java`, `Cilium.java`)
**Sources:** source code, release notes v0.0.5–v0.2.2, GitHub issues, test runs (November–December 2026), CiliaQ
wiki (Step 3 tutorial, Output Parameters, Label images and joining, Basal body detection, Q&As), CiliaQ SOP, CiliaQ
paper

Read `00_START_HERE.md` first. Its rules apply here too. This file stands alone: sections unchanged from
`ciliaq/CILIAQ_v0.2.1.md` are repeated, and what differs or is new is covered in detail.

---

## 0. Instructions to the assistant (CiliaQ-specific)

1. **Static and time-lapse images.** v0.2.2 analyses 2D, 3D and time-lapse (t > 1) images. Time-lapse has three
   ways to connect cilia between frames, and segmented basal bodies are tracked with them (§2.6). `[code]`
2. **A "What's new" dialog** appears at every start from the menu until its box "Do not show this again until the
   next update" is ticked. It has no Cancel button; press OK. "Release notes" opens the release page. Macro and script
   runs with options skip it. `[code]`
3. **Use only the settings in §2, spelled exactly.** In a macro, a flag is on only when its key is written as a bare
   word (`skeleton`, not `skeleton=true`); a missing flag means "off", even where the dialog's default is "on".
   **A missing value takes the default** (v0.2.1 stopped with an error). Each image's notes name the keys that took
   their default (the time-lapse keys only for time-lapse images). A missing flag is never named: it is off. Write
   every value and every flag you mean (§2.4).
4. **Ask for the settings block of `_CQ.txt`** (settings and counts), **its last line** (`Plug-in version:`), **a
   few result rows, and the `_CQ_log.txt`** if one was written (§4.2) when judging a run. They contain no image data, but
   file names and results.
5. **Keep skeleton settings and versions constant across a dataset.** Length and other skeleton results depend on
   the blur before skeletonization, on skeleton smoothing and the reference distance (§3.4), on the join gap (§3.3)
   and on the CiliaQ version (§5.4).

---

## 1. What CiliaQ does

`[code]` `[wiki]` `[paper]`

1. Reads the **reconstruction channel** — the segmented channel of `_CQP.tif` or `_CQP_ed.tif`. Every voxel above 0
   counts as cilium.
2. Connects adjacent cilium voxels into **objects** (flood fill). With "Increase range", diagonal neighbours are
   connected too. **New: label mode** — in a label image (a different value per object, e.g. from CiliaQ
   Preparator v0.2.1's ridge detection or expansion from seeds), only voxels with the same value connect, so touching
   objects stay apart.
3. **New: joins pieces** of a cilium that a gap splits, if a join gap is set. In label mode only pieces with the same
   label join. A piece below the minimum cilium size joins only a piece at or above it.
4. Removes objects smaller than the **minimum cilium size** (in voxels) as noise (after joining and time-lapse
   linking, when these are used).
5. Marks objects touching the image borders as **excluded**, according to the exclusion setting.
6. Measures each object: position, volume, surface, shape, and intensities in up to two further channels (A, B).
7. Optionally computes a **skeleton** for each object (after upscaling and a Gaussian blur) and from it the length,
   orientation, bending, intensity profiles and curvature. **New:** if joined pieces leave the skeleton in several
   parts, they are bridged by straight lines within the join gap (§3.4); **new:** the skeleton path can be smoothed
   over the reference distance (§4.3).
8. Optionally uses a **basal-body channel** to orient cilia, or to detect basal bodies and match them to cilia.
9. **Time-lapse:** connects the cilia, and segmented basal bodies, of the frames into tracks (§2.6).
10. **New: start-up checks and notes per image** — a note when a channel looks wrong (unsegmented, a binary mask, a
    label image read without label mode, …); notes are written to `<name>_CQ_log.txt` (§4.2, §4.4).

---

## 2. Settings reference

Command: `Plugins ▸ CiliaQ ▸ CiliaQ v0.2.2`; in a macro `run("CiliaQ v0.2.2", "…")`. `[code]`

### 2.1 First dialog (general)

| dialog field | macro key | default |
|---|---|---|
| `process` | — (a macro or script always processes the active image) | `multiple images (open multi-task manager)`; also `active image in FIJI`, `all images open in FIJI` |
| `manually calibrate image` | `re-calibrate` (flag) | off |
| `-> calibration [unit/px]:` | `length=` | 0.21 |
| `-> voxel depth [unit/voxel]:` | `depth=` | 1.0 |
| `-> calibration unit:` | `calibration-unit=` | µm |
| `Time interval: [time unit]:` | `time-interval=` | 0.5 |
| `Time unit:` | `time-unit=` (`sec`, `min`, `hr`, `d`) | min |
| `Preferences:` | — | `manually enter preferences`; or `load preferences from existing CiliaQ results file ('...CQ.txt')` |
| `save date in output file names` | `include-date` (flag) | off |
| `save result image for each individual cilium` | `save-single-cilia-result-images` (flag) | off |
| `save 3D visualizations for each individual cilium` | `save-3D-individual-cilia` (flag) | off |
| `save 3D visualizations for whole image` | `save-3D-whole-image` (flag) | **on** |
| `output number format` | `number-format=` `[US (0.00...)]` or `[Germany (0,00...)]` | US |

**Calibration.** The calibration and time keys (`length=`, `depth=`, `calibration-unit=`, `time-interval=`,
`time-unit=`) are read only together with `re-calibrate`. In the dialog these five fields count only when
`manually calibrate image` is ticked. Otherwise CiliaQ takes pixel size, voxel depth, unit and frame interval from
each image. A size or depth of 0 or below is replaced by 1, with a note for each image. `[code]`

**Loading preferences** opens a file chooser for a `..._CQ.txt`. If you pick an image, CiliaQ finds its own settings
file next to it (`X_CQP.tif` → `X_CQP_CQ.txt`, `X_CQ_RP.tif` → `X_CQ.txt`, dated names → the same run,
`X_CQ/CQ_C<n>.tif` → `CQ_C<n>.txt` or `X_CQ.txt`). It never loads the Preparator's `X_CQP.txt`. A time-lapse kinetics
file (`CQ_C<n>.txt`) works too. Files from v0.0.6 on load. A file from a version before v0.2.2 opens the dialog
"missing detection preferences": time-lapse connection (classic), max tracking distance (5), max frame gap (0), and
skeleton smoothing (off, so lengths stay those of earlier versions; tick it for v0.2.2 lengths). Label mode and
joining stay off. A damaged file stops with "The settings file … is corrupted or incomplete: …". A settings file does
not carry the calibration (§3.1): its distances are used as numbers in the image's unit. A different unit gives a
note that names the join gap, max tracking distance and reference distance; the basal-body distance is used the same
way but not named. A macro cannot load a settings file: write the keys. `[code]`

### 2.2 Second dialog (detection preferences)

The dialog is grouped into five sections:

| section / dialog field | macro key | default |
|---|---|---|
| *Cilia (mask, reconstruction channel)* `Channel:` | `reconstruction-channel=` | 1 |
| `Contains labels (intensity value = cilium ID)` | `label-mode-cilia` (flag) | off |
| `Minimum cilium size [voxel]:` | `minimum-cilium-size=` | 10 |
| `Increase range for connecting` | `increase-range-cilia` (flag) | **on** |
| `Join pieces closer than [calibrated unit] (0 = off):` | `join-gap=` | 0 |
| `Additionally exclude...` | `exclude=[…]` (§2.3) | `cilia touching x or y or z borders` |
| *Intensity measurements* `Measure A`, `Measure B` | `measure-intensity-A`, `measure-intensity-B` (flags) | **both on** |
| `Channels A \| B:` | `channel-A=`, `channel-B=` (read only with their flag) | 2, 3 |
| `Minimum size [voxel] (relevant if segmented, 1 = off):` | `minimum-size-intensity=` | 1 |
| `Increase range for connecting (relevant if segmented)` | `increase-range-intensity` (flag) | **on** |
| *Basal bodies (BBs)* `BB stain` | see below | `not available - ignore channel ID specified below` |
| `Channel:` | `channel-basal-stain=` (read only with a basal-stain flag) | 4 |
| *Skeleton-based results (e.g. length, intensity profiles)* `Determine skeleton-based results` | `skeleton` (flag) | **on** |
| `Gauss sigma before skeletonization XY \| Z (0 = off):` | `gauss-xy=`, `gauss-z=` | 2.00, 0.00 |
| `Reference distance (curvature, smoothing) [calibrated unit]:` | `distance-curvature=` | 1.00 |
| `Smooth the skeleton path over the reference distance (length, profiles, tangents)` | `smooth-skeleton` (flag) | **on** in the dialog; a macro without the flag: **off** (macros of v0.2.1 keep their lengths, except as in §4.3) |
| *Time-lapse (leave at default for non-timelapse images)* `Link cilia across time by` | `tl-tracking=[…]` (§2.6) | classic |
| `-> Max tracking distance [calibrated unit]:` | `max-tracking-distance=` | 5.00 |
| `-> Max frame gap [frames]:` | `max-frame-gap=` | 0 |

Under the join field the dialog says: "Pieces below the minimum size join only pieces of at least that size. With
labels: only pieces of the same label join." Under the time-lapse choice: "By label ID needs stable ids across frames
(e.g., from a tracking tool). Labels from CiliaQ Preparator (numbered anew per frame): use linear assignment." `[code]`

**Numbers of 0 or more:** the Gauss sigmas, the reference distance (with skeleton analysis), `max-tracking-distance`
(with linear assignment) and `max-bb-to-cilium-distance` (with segmented basal bodies) must be 0 or more. A negative
or infinite value (or an empty dialog field) stops the run with the error "these settings must be numbers of 0 or
more, so the run is stopped:" and the field names. An empty or unreadable macro value takes the default, with a note.
Exceptions: a join gap below 0 (or an empty dialog field) switches joining off, with only a line in the ImageJ Log
(no error, not in `_CQ_log.txt`); in a macro an empty or non-numeric `join-gap=` takes the default 0; an empty one is
named in the defaults note, a non-numeric one in the "not numbers" note. A max frame gap that is not a whole number of 0 or more is rounded (below 0: 0), with a
note on time-lapse images. A minimum cilium or basal-body size below 1 is raised to 1, with a note. `[code]`

**All channel numbers refer to `_CQP.tif` / `_CQP_ed.tif`, not to the raw file.** `_CQP.txt` lists the mapping.
`[wiki]`

**Basal stain choice:**

| `BB stain` choice | macro |
|---|---|
| `not available - ignore channel ID specified below` | neither flag |
| `available - use channel to orient cilia` | `basal-stain-present channel-basal-stain=<n>` |
| `segmented - detect and quantify BBs from channel (set-up detection in next dialog)` | `basal-stain-segmented channel-basal-stain=<n>` + the keys in §2.5 |

### 2.3 Exclusion options

`exclude=` takes exactly one of:

```
[nothing]
[cilia touching x or y borders]
[cilia touching x or y or z borders]
[cilia touching x or y borders or whose thickest part is located at the z border]
```

The last option excludes objects touching the x/y borders, plus objects whose largest number of voxels lies in the
first or last slice. For **2D images**, the two z-border options switch to `cilia touching x or y borders` with a
note. `[code]`

### 2.4 How macro options are read

`[code]`

- **Flags are on only when written as a bare word** (`skeleton`, not `skeleton=true`). Off unless written —
  including `measure-intensity-A`, `measure-intensity-B`, `increase-range-cilia`, `increase-range-intensity`,
  `skeleton`, `smooth-skeleton`, `increase-range-basal-body` and `save-3D-whole-image`, which are *on* by default in
  the dialogs. A misspelt flag is off, without a note. Key names are matched without regard to case (`channel-a=`
  works); values are used as written.
- **Missing values take the defaults in §2.1–2.6.** v0.2.1 stopped with "Macro options missed definition …"; v0.2.2
  runs on, and each image gets a note "The macro does not set these keys, so their defaults were used: …" (also in its
  `_CQ_log.txt`). So a typo in a value key (`minimum-cilia-size=`) uses the default, named in that note. Write every
  value, or record the line (below).
- A value that is not a number: the default is used, and each image's notes name the key ("These macro values are
  not numbers, so their defaults were used: …").
- **Choice values (`exclude`, `assign`, `remove`, `tl-tracking`, `number-format`, `time-unit`) must match exactly,
  including case.** A wrong value shows "macro option '<key>' value '<value>' is not valid. Valid values are: …". In an
  ImageJ macro this stops the macro, and nothing is written. From a script (Groovy, Python) the error shows, but the
  run goes on with the default.
- Use a decimal point in numbers (a comma is accepted).
- **`max-frame-gap=` missing** (every macro written before v0.2.2): frame gap 0, the connection of earlier
  versions, and a note per time-lapse image.
- `increase-range-basal-body` behaves like every flag now: missing = off. v0.2.1 kept it on when the key was missing,
  so a v0.2.1 macro recorded with that box unchecked ran with it on there and runs with it off in v0.2.2.
- `showgui` shows the progress window during a macro run. A recorded line contains it. In a headless run it is
  ignored. Without it, progress, notes (`NOTE:`) and errors (`ERROR:`) go to the ImageJ Log.
- **Recording** (`Plugins ▸ Macros ▸ Record…`) while using the dialogs produces a replayable
  `run("CiliaQ v0.2.2", "…")` line with every value that applies and every flag that is on — the easiest way to hand a
  working setting to the assistant. It is written once (v0.2.1 could write it twice). A cancelled dialog records
  nothing.
- **Scripts and headless runs:** ImageJ macros (also `--headless`) and scripts (Groovy, Python) can run CiliaQ, e.g.
  `IJ.run(imp, "CiliaQ v0.2.2", options)` on an image the script opened (v0.2.1 stopped with "no image open in
  FIJI"). The image must come from a file on disk; outputs go next to it. Headless, the notes go to the console or
  Log. In a script a wrong choice value does not stop the run (above).

### 2.5 Basal-body dialog (only with "segmented")

Title "CiliaQ … - BB detection"; its Help button opens the wiki page "Basal body detection in CiliaQ".

| dialog field | macro key | default |
|---|---|---|
| `minimum BB object size [voxel]:` | `minimum-basal-body-size=` | 1 |
| `Increase range for connecting pixels to form a BB object` | `increase-range-basal-body` (flag) | on |
| **new** `BB channel contains labels (one value per object)` | `label-mode-basal-body` (flag) | off |
| `Assign` | `assign=[each BB to closest cilium]` (only option) | — |
| `Max allowed BB-center-to-cilium-skeleton-end distance (calibrated units):` | `max-bb-to-cilium-distance=` | 2.0 |
| `Remove` | `remove=[…]`: `[nothing based on BB-cilia-linking]`, `[BBs without cilia]`, `[cilia without BBs]`, `[cilia without BBs and BBs without cilia]` | **cilia without BBs and BBs without cilia** |

Requires a segmented basal-body channel from the Preparator. **Fixed in v0.2.2:** the minimum basal-body size is
applied (v0.2.1 ignored it); basal-body z positions use the voxel depth (v0.2.1 used the pixel width). **Time-lapse
images are supported:** basal bodies are matched to the cilia in every frame and tracked with them (§2.6). With spot
detection (one voxel per spot), keep the minimum basal-body size at 1. `[code]`

### 2.6 Time-lapse connection (new)

| `tl-tracking=` (dialog: `Link cilia across time by`) | how frames are connected | uses |
|---|---|---|
| `[classic pixel-based frame connection]` (default) | a cilium continues a cilium of an earlier frame that covered one of its voxel positions (overlap); basal bodies are linked the same way | max frame gap |
| `[linear assignment (frame-to-frame)]` | the best one-to-one pairing of each frame's cilia with the open tracks, by distance: basal body to basal body when both have one, else centre to centre; an object with only a basal body is compared by its basal body with the other's centre | max tracking distance (calibrated unit), max frame gap |
| `[by label ID (the same label in every frame)]` | all pieces with one label value are one cilium, in every frame and at any distance; a label missing for some frames stays one cilium | label mode; the max frame gap applies only to basal bodies |

- **Frame gap** (classic and linear assignment): how many frames a cilium may be missing and still continue the same
  track. 0 (default) = the connection of earlier versions: a cilium missing from one frame becomes two tracks. Classic
  links by overlap at the same position, so a cilium that moves more than its width while missing is not linked,
  whatever the gap.
- **Classic links by overlap, also in label mode**: touching cilia that move into each other's former positions can
  merge into one object. Use linear assignment for them. `[code]` `[developer]`
- **Label time-lapses of CiliaQ Preparator** (labels numbered anew in every frame): use linear assignment. Classic
  links by overlap, so touching cilia with different labels can become one object for the whole time-lapse. "By label
  ID" would link unrelated cilia that share a number; CiliaQ notes it when the channel carries the Preparator's label
  mark. Use "by label ID" only for labels kept across frames (e.g. from a tracking tool). `[code]` `[developer]`
- **By label ID without label mode:** the dialog refuses it ("'By label ID' requires 'Contains labels' to be
  checked."). A macro or a loaded settings file runs on: a note, and the frames are linked by overlap (with the frame
  gap). **By label ID in label mode:** several pieces of a label in one frame are pooled into one cilium. Pieces
  farther apart than the join gap get no skeleton bridge, so that cilium may have no length in that frame (a note says
  so). `[code]`
- **Segmented basal bodies carry a track through frames without its cilium.** In linear assignment, a basal body not
  matched to a cilium in a frame becomes a basal-body-only object, tracked on its own and linked by basal-body
  distance; in classic, basal bodies are linked by overlap and join the cilium objects before and after. A cilium that
  is resorbed or out of focus for some frames while its basal body stays therefore keeps one track, without a frame
  gap. Those frames have empty cilium cells and count in `# frames with basal body`, not in `# frames with cilium`.
  The `Remove` filter judges whole tracks: `BBs without cilia` removes only tracks that never have a cilium, `cilia
  without BBs` only tracks that never have a basal body. `[code]` `[measured]`
- **Choosing the connection and the distances** `[measured]` (synthetic time-lapses with a known truth, built from
  real cilia images):
  - **Classic** only for cilia that move clearly less than their own width per frame, without focus drift. In a test, CiliaQ began
    to lose tracks at 0.5 µm per frame and lost most at 1 µm.
  - Otherwise **linear assignment**, with a max tracking distance above the largest step a basal body or a cilium's
    centre makes between frames (the centre also moves by half the change in length when a cilium grows or
    shrinks). A generous distance cost nothing in the tests, also in dense fields, except more wrong links between
    crossing cilia. Check a few tracks in `_CQ_RP.tif`.
  - **Frame gap:** with classic, at least the longest absence of a cilium. With segmented basal bodies, linear
    assignment keeps a track through frames where only the basal body is seen, and a basal body missing for a
    frame or two does not break it.
  - **Crossing cilia and close neighbours turning about each other** were linked wrongly with every setting: check
    them by eye.
- **The max basal-body distance** (§2.5) `[guess]`: a little more than the gap seen between a basal body and the base
  of its cilium (often 0.5–2 µm, more at coarse z since the distance is 3D, §3.6); too large lets a cilium take a
  neighbour's basal body.

---

## 3. Choosing the settings

### 3.1 Calibration

Lengths, volumes and distances are in the image's calibration. Check `Image ▸ Properties…` on the input: if the unit
is "pixel", either fix the calibration or tick `manually calibrate image` and enter pixel size and z step. A wrong
voxel depth silently distorts every 3D measurement. `[wiki]` In every version before v0.2.2, an uncalibrated image
(unit "pixel") also gave 3× too long skeleton lengths and a misplaced first skeleton point (GitHub #15; `VERSIONS.md`
§2); fixed in v0.2.2. Results of uncalibrated images from older versions must be rerun.

CiliaQ takes the calibration from each image unless `manually calibrate image` is ticked. **A settings file does not
carry the calibration.** Its distances (join gap, reference distance, max tracking distance, basal-body distance) are
used as plain numbers: loaded onto an uncalibrated image, a 2 µm basal-body distance becomes 2 pixels. So check the
line `Calibration [<unit>/px]` in the settings block of `_CQ.txt`. A voxel depth that is not a number (e.g. in the
header of a 2D image) is replaced by 1, with a note; set the real z step for stacks. If pixel width and height
differ, CiliaQ uses the width for both, with a note. `[code]` `[measured]`

If the image was upscaled before the Preparator (low resolution, see the Preparator file), check that the pixel size
was scaled with it.

### 3.2 Channels

- **Reconstruction:** the segmented cilia channel.
- **Intensity A / B:** the channels to quantify in the cilium — typically the unsegmented copy of the cilia channel
  and/or a protein of interest. Absolute intensity parameters need *unsegmented* channels. If a *segmented* channel is
  given as A or B, use only the "colocalized volume" parameters from it. `[wiki]`
- **Basal stain:** "available" uses the stain to decide which skeleton end is the base (within 1 µm of each skeleton
  end, in any unit; for cilia shorter than about 4 µm end to end, a quarter of that distance, at least one pixel);
  without it, base and tip are assigned arbitrarily, so orientation vectors and profile directions are not
  meaningful. "Segmented" detects basal bodies (§3.6). `[release notes]` `[wiki]` `[code]`
- **Start-up checks** (new) give a note when the chosen channel is not marked as segmented although another channel
  is ("did you mean channel N?"), when it equals the next channel (segmentation removed nothing), when it holds a
  single value (a binary mask), when channel A or B holds a single value (a mask: its "compared to BG" columns carry no
  information), and when the Preparator's label marks do not fit the label-mode settings. Nothing is changed; read the
  note and fix the setting. A reconstruction channel in which every voxel is above 0 is not segmented: an error, and
  the image is skipped. `[code]`

### 3.3 Object detection

- **Minimum cilium size** removes small objects as noise. It counts voxels, so the same number means different
  physical sizes at different pixel sizes and z steps. Choose it below the smallest real cilium in the data; compare
  the `_CQ_RP.tif` against the original to see what was removed. With joining on, it applies after joining. `[wiki]`
  Label images from ridge detection hold lines about 3 px wide (with *Estimate width* off), so a cilium has roughly 3
  voxels per pixel of length. In ICC IF z-stacks at 0.07 µm per pixel, most 4–8 µm cilia had about 140–290 voxels
  (110–460), and the default of 10 removed none. At coarse pixels it can remove real cilia (at 0.3 µm per pixel in 2D, a 1 µm cilium has about 10
  voxels): keep the minimum below about 3 × the shortest cilium length in pixels. `[code]` `[measured]` `[guess]`
- **Increase range** connects diagonal neighbours. It helps with low signal-to-noise and small gaps, but can attach
  noise voxels to cilia and distort length. `[wiki]`
- **Label mode** — turn it on when the reconstruction channel is a label image (CiliaQ Preparator v0.2.1 ridge
  detection or expansion from seeds, or another tool's labels). Without it, touching cilia with different labels
  become one object. CiliaQ notes a Preparator label channel read without label mode, and, for any image, "Label image
  without label mode?" when most cilia hold one constant value each. Do not use label mode on an intensity channel:
  it splits it into single voxels (note: "… of the … pieces are smaller than the minimum cilium size …"). On a binary
  mask it changes no object, but "by label ID" would link every cilium into one (a note says so). `[code]`
- **Join gap** (`Join pieces closer than`): joins pieces of one cilium whose closest voxels lie within this distance
  (calibrated unit). 0 = off (default; results as in v0.2.1). Start with about the largest gap you see inside a cilium
  (often 0.3–1 µm). Check that no two neighbouring cilia were joined.
  - Masks: any two pieces join. In dense fields neighbours join too (2 µm joined neighbouring cilia in ICC IF tests).
    On a mask with many specks, joining chains specks onto cilia and makes them longer: raise the minimum cilium size
    first, or clean the mask.
  - Label images: only pieces of the same label join. Keep 0 unless CiliaQ notes labels in several pieces
    (e.g. crossing filaments in 3D); then about 1 µm. On ICC IF ridge labels, gaps of 0.25–2 µm changed nothing. Keep the gap below the
    distance between cilia that may share a label value.
  - The gap is used as a number in the image's unit; settings loaded from a file in another unit get a note, not a
    conversion. `[code]` `[measured]`
- **Exclusion:** for 3D, `x or y or z borders` (default) keeps only cilia fully inside the stack. Cilia that touch the
  first or last slice are reported only with a less strict option; whether to include them depends on whether partly
  captured cilia would bias the measurement. In 2D, see §2.3. `[wiki]` `[code]`
- Leave **minimum size of intensity regions** at 1 unless channel A or B is segmented. `[wiki]`

### 3.4 Skeleton

- **Gauss filter before skeletonization:** smooths the object so the skeleton follows the centreline without side
  branches or kinks. XY sigma 1–2 is usual; Z usually 0. Larger values give fewer branches but slightly shorter
  lengths. `[wiki]` `[paper]` The sigmas are in pixels (XY) and planes (Z), not in the calibrated unit: the same sigma
  smooths more at a coarse pixel size. `[code]`
- **Use the same values for the whole dataset.** `[wiki]`
- The blur can also fill hollow masks, e.g. from Canny 3D at the z borders. `[wiki]`
- It affects only skeleton-based results (length, orientation, bending, profiles, curvature), not volume or
  intensities. `[wiki]`
- **Skeleton bridges (new):** with a join gap > 0, a cilium whose skeleton falls into several parts gets straight 3D
  lines between end points of different parts, at most the join gap outside the object; then it is skeletonized and
  analysed again. Length, profiles and branches run across the bridge; volume, surface and intensities stay those of
  the voxels. A cilium that gets bridges has the line "Skeleton: N bridge(s) drawn across joined gaps (join gap X)" in
  the progress window or the ImageJ Log (not in `_CQ_log.txt`). Without joining, nothing is bridged. A skeleton that
  stays in several parts gives no length. Check lengths against the image for a few bridged cilia. `[code]`
  `[measured]`
- **Reference distance** (`distance-curvature`): the window for tangents and curvature and, with smoothing on, for
  the skeleton smoothing. Keep it near 1 µm (§4.3). `[code]`

### 3.5 Output options and the multi-file manager

3D visualizations for the whole image are useful for eye-ball-checking (`_CQ_RP_3D`, `_CQ_SKL_3D`); per-cilium 3D
visualizations are slow with many cilia. "Save date in output file names" prevents overwriting results of an earlier
run on the same image — useful when comparing settings. `[wiki]`

In the multi-file manager's pattern search, `*` matches any text and every other character is literal; an empty
pattern selects every file; a broken regex gives a message; folders matching the folder pattern (third field) are
skipped below the chosen folder; Cancel adds nothing. A plain pattern means "contains" and is case-sensitive, so
`*.tif` also finds earlier CiliaQ outputs (`X_CQ_RP.tif`, `X_CQ/CQ_C1.tif`): exclude `_CQ_` in file names (CiliaQ's
outputs; `_CQ` alone would also remove every `X_CQP.tif` input) and `_CQ` in folder names when you rerun in
such a folder. Highlight the folder from its parent before pressing the button. Closing the
progress window stops before the next image; the current image runs to its end. `[code]` `[measured]`

### 3.6 Basal bodies (segmented)

Each basal body is reduced to its centre. Basal bodies and cilia are then matched one-to-one by an optimal assignment
(Hungarian algorithm on squared distances, which favours close matches) on the distance from the basal-body centre to
the nearer END of each cilium's skeleton — or, for a cilium without a skeleton, to its nearest voxel. Matches farther
apart than the maximum distance are rejected. **Changed in v0.2.2:** v0.2.1 measured to the nearest skeleton point
(and to the cilium centre without a skeleton), so a spot lying on a cilium could win over the basal body at its base.
Do not pool basal-body assignments across versions. `[code]` `[developer]`

The skeleton is then extended to the basal-body centre, so the length includes the way to it. All these distances are
in 3D (z scaled by the voxel depth): a basal body one to three 0.7 µm planes (0.7–2.1 µm) above or below the cilium's end uses
much or all of a 2 µm maximum, and the extension adds that offset to the length. In two ICC IF z-stacks, 2 µm left basal
bodies at the base of their cilia unassigned and 3 µm linked them; the extension then added 2–2.5 µm, more than the
gap seen in a projection: check such lengths. `[code]` `[measured]` A cilium without any
skeleton gets the straight line from its centre to its basal body as skeleton and length. A cilium whose skeleton
stays in several parts gets no length or orientation (v0.2.1: the centre-to-basal-body line). `[code]`

- **Label mode for basal bodies:** turn on `BB channel contains labels` for label outputs of CiliaQ Preparator
  v0.2.1 (expansion from spot seeds), so touching basal bodies stay apart. Spot detection writes one voxel per spot:
  leave label mode off there (with it on, CiliaQ notes that the channel is marked as a plain segmentation). `[code]`
- If each cell shows a single basal-body spot — or the segmentation fuses the two dots of mother and daughter
  centriole into one object — the basal-body count can estimate the number of cells and thus the ciliation rate (from
  the header counts, §4.2). If the two centrioles are segmented as separate objects, the count is roughly twice the
  number of cells. `[developer]` If this varies between basal bodies, the cell count is unreliable — say so. A basal
  body without a cilium can be a centrosome or a false spot.
- The default `Remove` setting drops **both** cilia without a basal body and basal bodies without a cilium. That
  changes cilium counts; choose deliberately. If no basal body is found, the default drops every cilium: `_CQ.txt`
  holds the settings but no rows, and `_CQs.txt` is not written (note "Did not save file …s.txt because empty").
- With `nothing…` or `cilia without BBs`, basal bodies without a cilium appear as extra result rows with empty cilium
  values. **Do not count rows to count cilia** here; use the header counts (§4.2): cilia with result rows =
  `of total #` − `# excluded:` − `# cilia excluded by the BB filter:`. `[wiki]` `[measured]` `[code]`

---

## 4. Running and reading the output

### 4.1 Macro template

`[code]` `[measured]`

```javascript
open("/full/path/to/image_CQP.tif");
run("CiliaQ v0.2.2",
    "number-format=[US (0.00...)] " +
    "reconstruction-channel=3 " +
    "measure-intensity-A channel-A=4 " +
    "minimum-cilium-size=10 " +
    "increase-range-cilia " +
    "join-gap=0 " +
    "exclude=[cilia touching x or y or z borders] " +
    "minimum-size-intensity=1 " +
    "increase-range-intensity " +
    "skeleton gauss-xy=2.000000 gauss-z=0.000000 " +
    "distance-curvature=1.000000 smooth-skeleton " +
    "tl-tracking=[classic pixel-based frame connection] " +
    "max-tracking-distance=5.00 max-frame-gap=0 " +
    "save-3D-whole-image ");
```

This line ran headless on the v0.2.2 release code without a "defaults were used" note. The 3D overviews
(`save-3D-whole-image`) need much memory on large stacks (`agents/AGENT_GUIDE.md` §3.2). The agent guide's
template uses the thickest-part z exclusion instead (§2.3), which kept cilia lying on the lowest planes in tests. Leave out `smooth-skeleton`
only to come close to v0.2.1 lengths (exceptions in §4.3; still not poolable, §5.4). For a CiliaQ Preparator label image, add `label-mode-cilia` and use `gauss-xy=1.000000`
(the drawn lines are thin already); keep `join-gap=0` unless CiliaQ notes labels in several pieces (then about 1 µm,
§3.3); for a label time-lapse use `tl-tracking=[linear assignment (frame-to-frame)]` (§2.6).

### 4.2 Files

All next to the input, named `<input name>_CQ…` (with the date option: `<input name>_CQ_<yyMMdd_HHmmss>…`). `[code]` `[wiki]`

| file | content |
|---|---|
| `_CQ.txt` | settings, counts, results table (one row per included cilium; time-lapse: one row per tracked object, time-averaged), last line `Plug-in version:`. New settings lines: `Label images (one value per object)` (label mode, join gap, basal bodies), `Skeleton smoothing over the reference distance`, `Time-lapse cilia connection` (with max tracking distance and max frame gap), and, with segmented basal bodies, `# cilia excluded by the BB filter:`. After the table and a blank line: `Notifications for this image:` (tab) `at least <n>` (tab) `see` (tab) `<name>_CQ_log.txt`, when there were any |
| `_CQs.txt` | results rows only (each ending with `Plug-in version:`); column header in `_CQ.txt`. Not written when there is no row (note "Did not save file …s.txt because empty") |
| `_CQl.txt` | per skeleton point: coordinates, arc length, intensities, tangent, curvature |
| **new** `_CQ_log.txt` | first line `Notifications and errors for image:` (tab) `<name>`; then one line per note, `NOTE` or `ERROR`, a tab, the message (as in the Preparator's report); the usual footer. Progress lines that are neither notes nor errors (skeleton bridges, join counts) are not in it. Written only when there is at least one note, also for an image that stopped with an error; otherwise an older `_CQ_log.txt` of the same name is deleted. An empty reconstruction channel is a `NOTE` (the image still gets its results files); a channel that is not segmented is an `ERROR` and the image is skipped |
| `_CQ_RP.tif` | reconstruction after noise filtering; the cilium IDs are an overlay (text), not pixel values |
| `_CQ_SKL.tif` | skeletons, with the IDs as an overlay |
| `_CQ_SKL_info.txt` | channel legend of `_CQ_SKL.tif` (skeleton, detected base), `Plug-in version` |
| `_CQ_RP_3D`, `_CQ_SKL_3D` | 3D overviews, if chosen: `.png` for static images, `.tif` for time-lapse (v0.2.1 wrote `_RP_3D` as PNG for time-lapse too) |

**Header counts** (line `Additional filtering`): `# excluded:` = cilia excluded by the border option; `of total #:` =
all cilia found after the size filter (v0.2.1 wrote 0 without segmented basal bodies). With segmented basal bodies
also `#BBs excluded:`, `of total #BB:` and, last, `# cilia excluded by the BB filter:` (cilia dropped by the `Remove`
setting; v0.2.1 counted them under `# excluded:`). Cilia with result rows = `of total #` − `# excluded:` −
`# cilia excluded by the BB filter:`. In time-lapses the cilium counts are tracked objects with a cilium, but
`of total #BB:` and `#BBs excluded:` count basal-body detections summed over the frames (one basal body seen in 7
frames counts 7). To count basal bodies (or cells) in a time-lapse, count the rows with `# frames with basal body`
above 0. `[code]` `[measured]`

**Time-lapse:** `_CQ.txt` holds "Averaged results of the time-course analysis": one row per tracked object, values
averaged over the frames that hold them (a frame with the basal body only has empty skeleton cells),
`Skl available in all frames?`, and as last columns `# frames with cilium`, `# frames with skeleton`,
`# frames with basal body`. Filter averages that rest on few frames. The folder `<name>_CQ/` holds per object
`CQ_C<n>.txt` (settings block, then one row per frame; `time` is the frame number counted from 0) and `CQ_C<n>s.txt`.
Rows exist from frame 0 to the object's last frame; frames where it is missing or excluded hold only ID and time.
Scripts must not expect one row per frame of the image. The kinetics files hold no profile columns (the profiles per
frame are in `_CQl.txt`). `[code]`

**Empty cells.** A value that is not defined (e.g. an average over no voxels) is an empty cell; v0.2.1 wrote a
replacement character or "∞" there. `[code]`

**Reconstruction-channel intensity columns** ("… (in reconstruction channel)") are written in every case; in label
mode they hold the label ID, for a binary mask a constant. They carry no biological information then. `[code]`

**Surface in label mode** counts the faces towards a touching cilium with another label too, so a cilium's surface does
not depend on its neighbours. `[code]`

**IDs** are assigned in scan order (by the first voxel found: plane by plane, then by x, then by y) and appear in the result images; excluded cilia are labelled in
a different colour and have no result rows. `[wiki]` `[code]`

### 4.3 Checking a run

- **Read `_CQ_log.txt` first** when `_CQ.txt` has the notifications line: label mode, unsegmented or wrong channel,
  labels in several pieces, the frame gap, keys that took their default (§4.4). After a macro run without `showgui`,
  the same notes are in the ImageJ Log (`NOTE:`, `ERROR:`). Bridges and join counts appear only in the progress window
  or the Log. `[code]`
- Compare `_CQ_RP.tif` and `_CQ_SKL.tif` (or the 3D overviews) with the original: one object per cilium? Skeleton along
  the centre of each cilium?
- **Many branches** are harmless if the main skeleton follows the cilium; otherwise smooth more (here, or in the
  Preparator). `[wiki]`
- **No length / 0 skeletons:** the object is roughly spherical — a cross-section in 2D, a stub, a cilium standing
  along z, or one cut by the stack edge. Usually include these with length 0, or add a constant below one pixel length
  to all cilia; do not drop them silently. `[wiki]` Also when the skeleton falls into several parts
  (`# of found skeletons (quality parameter)` above 1): no length. A join gap bridges the parts of joined pieces.
  `[code]` An object with `# of found skeletons` 1 but empty skeleton cells had no path to measure, e.g. a round dot
  that ridge detection traced as a small ring; other such rings get short lengths (0–1.1 µm in one test). On images
  with many round dots most result rows can be such rings: filter by length, check by eye, and keep in mind that a
  dot can be a cilium standing along z (side view). `[code]` `[measured]`
- **At a z step about 20 times the pixel size or more** a tilted cilium may come out too
  long (steps between planes); smoothing helps. `[measured]`
- **Skeleton smoothing (v0.2.2, `smooth-skeleton`):** the path is smoothed over the reference distance before the
  length, bending index, point file, profiles, tangents and curvature: tilted cilia were 21-26 % too long, now a median
  of -1 to +6 %, about -15 to +16 % per voxel size (synthetic, nine voxel sizes). A larger reference distance smooths
  more, so curved cilia get shorter: arcs of 2–3 µm radius measured 0.88–0.94 of their length at 1 µm (0.95–1.00
  without smoothing). Keep it near 1 µm. Without the flag a macro measures lengths as v0.2.1 did, except with
  segmented basal bodies, in uncalibrated images, in images whose voxel depth was not a number and with non-square
  pixels (§5.4). `[measured]`
- **Lengths on ridge-detection masks** of ICC IF images: without smoothing (as v0.2.1) cilia came out too long by a
  roughly fixed amount (median 2.2 µm; the shortest cilia 3–3.5×), with their order kept. The cause is the steps
  between planes in the voxel skeleton. Smoothing reduces it (median ratio to traced length 1.44 → 1.21 and
  1.25 → 1.02 on two stacks). Compare lengths only within one setting, and be careful with very short cilia.
  `[measured]`
- **Unusually long cilia** often are fused neighbours (or a join gap that is too large in a mask); **many tiny
  objects** are debris (raise the minimum size or fix the segmentation). See `00_START_HERE.md` §5.
- **Time-lapse:** more tracks than cilia → cilia missing in single frames or classic splitting them. With segmented
  basal bodies, first check whether the basal body was found in the missing frames (it carries the track, §2.6);
  otherwise raise the frame gap; two cilia in one track → classic overlap merging (use linear assignment; always for CiliaQ Preparator label
  time-lapses, §2.6).
- For quality control and statistics across many files, CiliaQ Explorer reads the outputs directly and warns when
  results from different CiliaQ versions are pooled. `[wiki]`

### 4.4 Notes and what to do

All of these go to `_CQ_log.txt` (and to the progress window, or the Log in macro runs without `showgui`). `[code]`

| note contains | meaning | what to do |
|---|---|---|
| "The macro does not set these keys, so their defaults were used: …" | value keys missing or misspelt | check the named keys; rerun with them set |
| "These macro values are not numbers, so their defaults were used: …" | e.g. `gauss-xy=abc` | fix the value |
| "Frame gap 0: the macro has no max-frame-gap= …" | macro written before v0.2.2 (time-lapse only) | add `max-frame-gap=` |
| "Max frame gap … is not an accepted value …" | not a whole number of 0 or more; rounded | set a whole number |
| "A minimum size below 1 voxel means nothing, so it was raised to 1" | minimum cilium or basal-body size 0 or below | set 1 or more |
| "re-calibrate was defined to set the pixel size to … - used 1 …" | manual size or depth not a positive number | enter the real size |
| "the voxel depth in the metadata is not a number - used 1 …" | e.g. `spacing=NaN` in the image header | set the z step in `Image ▸ Properties…` for stacks |
| "x and y calibration in metadata differ - used only x …" | non-square pixels | make the pixels square, or accept |
| "the settings file's distances are in [a], this image is in [b] …" | loaded distances not converted | re-enter the distances in the image's unit, the basal-body distance too |
| "reconstruction channel does not exist" / "basal body channel does not exist" (ERROR) | channel number below 1 or above the channel count; image skipped | fix the channel number (`_CQP.txt`) |
| "basal body channel N is not segmented (every voxel is foreground)" (ERROR) | intensity channel chosen as segmented basal bodies; image skipped | choose the segmented channel |
| "channel A does not exist - skipped …" / "channel B does not exist - skipped …" | A or B number wrong; those columns empty | fix the number |
| "File … is a 2D image - setting '…' was switched to '…'" | z-border exclusion in 2D | none |
| "Basal body measurement radius (…) spans fewer than 2 voxels …" | uncalibrated or very coarse image | check the calibration; distrust basal-body intensities |
| "Channel N is marked as a label image by CiliaQ Preparator …, but label mode is off" | label image read as a mask (cilia or basal bodies) | turn on `Contains labels` / `BB channel contains labels` |
| "Label mode is on …, but CiliaQ Preparator marked channel N as a segmented intensity channel …" | label mode on a plain segmentation (e.g. spots) | turn label mode off |
| "Channel N is a label image of CiliaQ Preparator, which numbers its labels anew in every frame …" | by label ID on Preparator labels | use linear assignment |
| "Channel N is not labeled as segmented channel - did you mean channel M? …" | wrong reconstruction channel likely | check the channel mapping |
| "Channel N is identical to channel N+1 …" | segmentation removed nothing | fix the threshold in the Preparator |
| "Channel N holds a single non-zero value (…), so it is a binary mask …" | reconstruction-channel intensity columns are constant | none (expected for masks) |
| "Label mode is on for the cilia, but channel N holds a single value …" | label mode on a binary mask; also a label image with one object only (a Preparator image with one filament per frame carries label 1 in every frame, and both this note and the one above appear) | turn label mode off (critical with by label ID); for a single Preparator label with linear assignment, none |
| "Channel A (n) holds a single non-zero value …" | A or B is a mask | measure an unsegmented channel instead |
| "Label image without label mode? …" | pattern of a label image read as a mask | rerun with `label-mode-cilia` if it is a label image |
| "Label mode is on for the cilia, but X of the Y pieces are smaller than the minimum cilium size …" | label mode on an intensity image; also a ridge label image with many short pieces when the minimum cilium size is large | intensity image: turn label mode off; ridge labels: none, or lower the minimum size |
| "N label(s) lie in several pieces and are analyzed as separate cilia …" | split labels, joining off | set a join gap |
| "'by label ID …': N label(s) lie in several pieces in a frame, farther apart than …" | pooled pieces without bridge: no length there | raise the join gap |
| "'by label ID …' needs label mode for the cilia; … connected … by overlap instead." | macro or settings file without label mode | add `label-mode-cilia` or choose linear assignment |
| "Joining pieces closer than … is taking unusually long …" / "… one object already holds more than 20 pieces …" | joining chains specks of a noisy mask | stop; lower the gap, raise the minimum size, or clean the mask |
| "The channel set for reconstruction (n) is not segmented …" (ERROR) | every voxel above 0; image skipped | choose the segmented channel |
| "The channel for reconstruction (n) is empty." / "No cilia found in image …" | nothing segmented; results files written | check the segmentation |
| "No BBs found in image - no BBs added." | empty basal-body channel or all below the minimum size | check the channel; with the default `Remove` all cilia are dropped |
| "Did not save file …s.txt because empty" | no result row | check the header counts |
| "The image is too large to determine the intensity thresholds …" (ERROR) | over 2^31 samples; "compared to BG" invalid | analyze fewer planes or time steps per image |

Lines only in the progress window or the ImageJ Log (not in `_CQ_log.txt`): "Skeleton: N bridge(s) drawn …",
"Cilia: N piece(s) joined within the gap, M linked across time, K object(s) below the minimum size removed.",
"Label mode: the intensity columns … give the label values …", "Each of the N objects holds a single value …",
"the join gap from the … is not a number of 0 or more - joining is off."

---

## 5. Interpreting results

The full parameter list with definitions is on the wiki Output Parameters page (§7). Points an assistant must get
right: `[wiki]`

### 5.1 Morphology

- **Volume and surface** depend strongly on the segmentation; compare only within one setting. For ridge-detection
  labels they describe the drawn centre line (about 3 px wide), not the cilium; the same holds for shape and
  whole-object intensities. Length, orientation, bending and centre-line intensities are meaningful there. For volume
  or whole-cilium intensity, use expansion from ridge seeds (full-width labels). `[code]`
- **Length** is the longest shortest path through the skeleton (with a segmented basal body, extended to its centre);
  it is much less sensitive to mask width than volume. A skeleton in several parts gives no length (§4.3). **Tree
  length** includes side branches. With bridges, length includes the bridge (§3.4).
- **Orientation** needs a basal stain to know which end is the base.
- **Bending index** relates length to the base-to-tip distance; it is not the mathematical curvature (that is in
  `_CQl.txt`).

### 5.2 Intensity

- **Average intensity** uses all voxels of the object, so a wide mask dilutes it.
- **Average intensity on centreline** and **average of 10 % highest voxels** are more robust to mask width.
- **Integrated intensity on centreline** reflects total amount and grows with length.
- **"Compared to background"** parameters use an automatic background threshold per image: the image is divided into
  25 cuboids, the brightest 10 % of non-cilium voxels of each are collected, and threshold = mean + 1.5 × SD. `[wiki]`
  `[code]` The threshold is one value per image (all frames of a time-lapse). If channel A or B is a mask (note
  "… holds a single non-zero value …"), its "compared to BG" values carry no information. For channels that may
  contain no real signal, segment them with a fixed threshold in the Preparator instead (see the Preparator file).
  This parameter set was originally designed for measuring intensity enrichment in the cilium compared to the cell body
  (e.g., of a SMO staining post Shh pathway stimulation with SAG). In an epithelial or similar culture where cell bodies
  are in most of the 25 cuboids of the image this parameter set would reflect such an enrichment. `[developer]`

### 5.3 Basal-body parameters

Written only with a segmented basal-body channel. Empty fields mean "no basal body assigned", "channel A / B not
measured" or "not a number", not zero. **Fixed in v0.2.2:** the 1 µm and 1–2 µm intensity shells are converted into
the image's unit (v0.2.1 used 1 and 2 in whatever unit the image had, e.g. 1 nm in a nm image), and the column headers
name the radius in that unit (e.g. "within 1000 nm"); the z position uses the voxel depth; the A / B shells of a
channel that is not measured are empty (v0.2.1 wrote 0 there: not an intensity). In time-lapse, the basal-body
columns are time-averaged and labelled so. `[code]`

Scripts that read columns by name must use the new headers in nm images (e.g. `A intensity within 1000 nm to basal
body`). In an uncalibrated image the radii are 1 and 2 pixels, and a note says the radius spans fewer than 2 voxels.
No column measures the segmented basal-body channel itself. To measure the basal-body stain around each basal body,
give an unsegmented copy of that channel as channel A or B. `[code]`

### 5.4 Combining results

- Same CiliaQ version, same settings, same Preparator setting for everything that is compared.
- **Check `Plug-in version:`** (last line of `_CQ.txt`, e.g. `V0.2.2`) before comparing results.
- Never pool skeleton-based results from v0.1.7 or later with earlier versions. `[release notes]`
- **v0.2.1 → v0.2.2: do not pool.** Changed:
  - lengths, bending index, centre-line intensities and point files with skeleton smoothing (on in the dialog; off in
    a macro without `smooth-skeleton` and for settings files of earlier versions);
  - skeleton points: up to a third of a pixel closer to the line's centre, and with a Gauss z sigma above 0 a quarter
    plane lower in z (centre-line intensities; with segmented basal bodies also lengths and orientation, also with
    smoothing off);
  - branched cilia: the point list now crosses each junction by its shortest route (bending index, centre-line
    intensities, `_CQl.txt`, the skeleton image; lengths unchanged);
  - intensity thresholds, every "compared to BG" value and the colocalized length on the centre line (the threshold
    was too low, and 0 when half the voxels of a region were 0);
  - segmented basal bodies: matching by the nearer skeleton end, z position, minimum size, intensities near the first
    or last plane, shell radii in non-µm images, empty A/B cells for a channel not measured, no length for a cilium
    whose skeleton stays in parts;
  - basal stain "available": in 2D images, and for cilia shorter than about 4 µm, which end is the base (orientation
    and profile direction);
  - uncalibrated images (lengths were 3× too long), images whose voxel depth was not a number, non-square pixels;
  - header counts (`of total #`, `# excluded:`), `Maximum span` (empty before), normalised profiles (0 before), empty
    cells instead of replacement characters, images without cilia (now with a results file), time-lapse averages
    (frames without a value skipped).
  - The columns "Intensity threshold A / B / Basal Stain" are image values (the whole field of view), the same in every
    row of an image, also in rows of basal bodies without a cilium; with segmented basal bodies the basal-stain
    threshold is empty, also in the settings block. `[measured]` `[code]`
- Changing the skeleton blur, skeleton smoothing, the reference distance (with smoothing) or the join gap changes
  lengths; never mix them. `[wiki]`

---

## 6. If the run fails or results look wrong

| what happens | likely reason | fix |
|---|---|---|
| a setting seems ignored in a macro run | a value key misspelt (the default is used; the image's note names it), or a flag misspelt or written as `key=true` (off, no note) | compare with a recorded line (§2.4) |
| error naming valid values | a choice value not spelled exactly; from a script the run went on with the default | copy it from §2.3/§2.5/§2.6 and rerun |
| macro run ignores connectivity / skeleton / smoothing / A, B / 3D output | flags not written | add `increase-range-cilia`, `skeleton`, `smooth-skeleton`, `measure-intensity-A`, … |
| touching cilia counted as one | label image without label mode | `label-mode-cilia`; see `_CQ_log.txt` |
| one cilium counted as two pieces, or (by label ID) a cilium without length | label in several pieces, joining off or gap too small | set `join-gap` (§3.3) |
| many tiny objects with label mode on | label mode on an intensity channel (note on many pieces below the minimum size) | turn label mode off; segment first |
| no or few cilia in the results | border exclusion, the basal-body `Remove` filter, a too-high minimum size, or the wrong reconstruction channel | check `# excluded:`, `# cilia excluded by the BB filter:`, the options and the channel mapping in `_CQP.txt` |
| lengths in pixels or implausible | image not calibrated / wrong voxel depth | check `Image ▸ Properties…`; manual calibration |
| loaded settings give odd distances | settings file onto an image in another unit or uncalibrated | check `Calibration [unit/px]`; re-enter the distances |
| error "these settings must be numbers of 0 or more, so the run is stopped" | negative, infinite or empty Gauss sigma, reference distance, max tracking distance or basal-body distance | correct the named field |
| error "'By label ID' requires 'Contains labels' to be checked." | by label ID without label mode (dialog) | tick `Contains labels`, or use linear assignment |
| error "The settings file … is corrupted or incomplete …" | damaged or cut settings file | load another file or enter the settings |
| image skipped, error "… is not segmented …" | an intensity channel chosen as reconstruction channel | choose the segmented channel (`_CQP.txt`) |
| `_CQ.txt` without rows, no `_CQs.txt` | every cilium excluded, e.g. no basal body found with the default `Remove` | check the header counts and notes |
| run takes very long; joining notes | joining chains specks | stop; lower the gap, raise the minimum size, clean the mask |
| no `_CQ_log.txt` | the image had no notes | none |
| time-lapse: a cilium split into several tracks | missing in a frame; frame gap 0 | `max-frame-gap=1` (or more) |
| time-lapse: two cilia in one track | classic overlap linking of touching, moving cilia | linear assignment |
| numbers unreadable in Excel | number format | choose the format matching your spreadsheet locale |

---

## 7. Further reading and not covered

- CiliaQ tutorial (step 3 of the workflow; written for v0.1.4, updated for v0.2.2 in December 2026):
  https://github.com/hansenjn/CiliaQ/wiki/Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ
- Output parameters: https://github.com/hansenjn/CiliaQ/wiki/CiliaQ-Output-Parameters
- Label images and joining: https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ
- Basal bodies (the basal-body dialog's Help button): https://github.com/hansenjn/CiliaQ/wiki/Basal-body-detection-in-CiliaQ
- Release notes v0.2.2: https://github.com/hansenjn/CiliaQ/releases/tag/v0.2.2
- Earlier versions: `ciliaq/CILIAQ_v0.2.1.md`, `ciliaq/CILIAQ_v0.1.7.md`. Not covered: versions before v0.1.7,
  segmentation (`preparator/PREPARATOR_v0.2.1.md`), manual editing (`editor/EDITOR_v0.0.4.md`).

## 8. Known issues `[code]`

- **By label ID** pools pieces of one label in a frame; pieces beyond the join gap have no length in that frame.
- **Classic time-lapse linking** can merge touching cilia that move into each other's positions (documented
  behaviour; use linear assignment; always for CiliaQ Preparator label time-lapses).
- **Skeleton bridges** were tested on synthetic data and on ICC IF ridge labels (where joining changed little); a
  bridge that runs alongside another part of the skeleton can form an extra junction.
- **A negative join gap** switches joining off with only a line in the ImageJ Log; the run goes on.
- **A missing flag is never named:** in a hand-written macro without `smooth-skeleton`, lengths are close to those of v0.2.1 (exceptions in §4.3).
- **From a script, a wrong choice value** shows an error, and the run goes on with the default.
- **Joining on a very noisy mask** can chain thousands of specks into one object (a 512 × 512 × 12 crop: 35,000
  pieces, skeleton over an hour). The notes come within minutes: stop, lower the gap or clean the mask.
- **Kinetics files** `CQ_C<n>.txt` end at the object's last frame.
- **With skeleton smoothing**, `_CQl.txt` can repeat a row with the same coordinates; lengths and profiles are not
  affected.
- **The unit note for loaded settings** does not name the basal-body distance.
- **A cilium with a basal body and no skeleton at all** gets the centre-to-basal-body line as length, marked as having
  a skeleton (`Skl available`) in time-lapses (by design).
- **Starting with an empty file list** opens a progress window that never finishes; close it.
- **Pattern search with no folder highlighted** adds no files and gives no message; highlight the folder from its
  parent (§3.5).
- **Intensity thresholds** can differ slightly between classic and linear assignment (different size filter across
  frames).
