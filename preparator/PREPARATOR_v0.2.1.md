# CiliaQ Preparator v0.2.1

**Kit version:** 0.0.3 · **Last updated:** December 2026
**Verified against:** git tag `v0.2.1` of https://github.com/hansenjn/CiliaQ_Preparator (`CiliaQPrepMain.java`,
`ridge_detection/`, `spot_detection/`, `expansion/`, `fraction_threshold/`, `local_threshold/`, `canny3d_thresholder/`)
**Sources:** source code, release notes, measurements on ICC IF and tissue IF images, CiliaQ wiki tutorials, method
pages and Q&As, CiliaQ SOP, CiliaQ paper

Read `00_START_HERE.md` first. Its rules apply here too.

**Sections of this file.** This file is long (about 1,300 lines); read it to the end before answering. If you cannot, read at
least §0, §4 and the part of §3 for the method in question.

- §0 Instructions to the assistant: the rules for Preparator questions.
- §1 What the Preparator does: masks, output styles, label outputs, channel marks, output files, batches.
- §2 The processing order: median filter, pre-blur, Subtract Background, Divide by Background, additional blur, method.
- §3 Settings reference: every dialog field and macro key, by method (§3.4 hysteresis, §3.5 Canny 3D, §3.6 ridge
  detection, §3.7 spot detection, §3.8 expansion, §3.9 PHANSALKAR and FRACTION), how macros are read, version
  differences, refusals and notes.
- §4 Finding good settings: the workflow in seven steps (ask, look, test preprocessing, choose the method and test
  thresholds, run candidates, inspect, decide).
- §5 Running the plugin: dialog, macro templates, a worked macro for cilia and basal bodies, reuse, failures, stopping.
- §6 Reading the result: `_CQP.txt`, what the threshold tells you, comparing runs (with CiliaQ's cilium count).
- §7 Traps: short warnings about common mistakes (zero background, missing copy key, pixel units, bright particles).
- §8 Further segmented channels: basal bodies, a protein of interest, label channels in CiliaQ.
- §9 Worked cases from the wiki: four tutorials and one stack with every threshold setting varied.
- §10 Not covered here: where to find CiliaQ, the Editor, agents and older versions.

---

## 0. Instructions to the assistant (Preparator-specific)

1. **Use only the settings in §3, spelled exactly as written there.** In a macro, a value that matches nothing
   falls back to a default with a warning (§3.11); it does not stop the run. A value that cannot work (e.g. a ridge
   width of 0, a maximum filament length below the minimum) is refused before the run, and a macro ends there. A
   misspelt key (e.g. `c1-mehtod`) is not recognised and gets no warning: its setting keeps the default.
2. **Check the version.** This file describes v0.2.1. For **v0.2.0** use `preparator/PREPARATOR_v0.2.0.md`: v0.2.0 has none
   of the new methods (ridge, spot, expansion, PHANSALKAR, FRACTION), no median filter, no per-slice stack handling,
   no third segmentation style, no 16-bit histogram option, and reads macros differently (§3.11). Its automatic
   thresholds per slice, of the projection and of 2D images are one histogram bin lower than v0.2.1's on ImageJ 1.54g
   and later (§3.12): do not merge results of the two versions. For older versions, follow the rules in that file.
3. **Choose the segmentation method from what the structures look like and what will be measured (§4, Step 4):**
   separated cilia → start with hysteresis (§5.2; if it finds nothing or only blobs, as on some sparse stacks with a
   zero background, try ridge detection); cilia that touch or cross, or that every threshold breaks into
   pieces → ridge detection (for length, count, orientation, centre-line intensity) or expansion from ridge seeds
   (for volume, whole-cilium intensity); dots → spot detection; uneven background → Subtract Background first, a
   local method only if that fails. Ridge and expansion outputs cannot be edited in the Editor.
4. **Follow the workflow in §4.** Look at the image first, test preprocessing and thresholds live in Fiji where
   possible, and only then run the plugin to compare a few finished candidates.
5. **Give settings in a form the user can apply directly:** a table of dialog field → value, or a macro line (§5),
   or both. In a macro, write every key explicitly, including `c<n>-duplicate` or `c<n>-no-duplicate`.
6. **After every run, ask for the `_CQP.txt` file** (§6). It ends with the image's warnings, notes and errors. An
   image that failed before it was saved has no `_CQP.tif` and no `_CQP.txt`: its ERROR is only in the progress
   window, or in the Log in a macro. The explanations of the warnings shown before the run are in the Log.
7. **Judge by comparing runs on the same image, never by one absolute number** (§6.3).

---

## 1. What the Preparator does

The Preparator decides, for each channel you choose, which voxels belong to the structures of interest (cilia,
basal bodies, …) and writes a new image in which all other voxels of that channel are 0. CiliaQ then builds objects
from that image.

- **The mask is decided on a preprocessed copy; the output keeps the original intensities** (with the default
  "keep intensities" style). Preprocessing changes *which* voxels are kept, not the values written. `[code]`
- **Three output styles** (§3.3): keep intensities; binary (every kept voxel set to the maximum); and, new in
  v0.2.1, binary **"unless 0 after preprocessing"**: a voxel that is 0 (or undefined) after preprocessing stays
  background whatever the threshold. `[code]`
- **In "keep intensities" output, a voxel whose original value is exactly 0 stays 0** even if the mask includes it,
  and CiliaQ treats it as background. For images with a true zero background use a binary style. `[code]` `[wiki]`
- **Label outputs (new in v0.2.1):** ridge detection and expansion from seeds write **one value per object** (a
  label image), so touching objects stay separate. CiliaQ v0.2.2 reads such channels in **label mode**
  (`ciliaq/CILIAQ_v0.2.2.md`). Spot detection writes one voxel per detected spot, at the highest value of the bit
  depth. *Keep intensities* does not apply to these channels (a note says so); other channels keep their style. If
  there are more objects than the bit depth holds (255 in 8-bit, 65,535 in 16-bit), the whole output image is
  converted to the next bit depth, values kept. Labels are numbered anew in every time step. `[code]`
- **Channel marks for CiliaQ:** the slice labels of a segmented channel start with `segm `, those of a label channel
  (ridge detection, expansion) with `segm labels `. New in v0.2.1: the mark is written also without channel copies,
  and label channels get their own mark. CiliaQ v0.2.2 uses these marks to warn when a channel is read the wrong way.
  `[code]`
- **Output layout.** The segmented channel replaces the original channel at the same position. With "Include also
  an unsegmented copy of the channel", the raw copy is inserted directly after it, and all later channels move up by
  one. `_CQP.txt` lists the mapping. `[code]`
- **Files** are written next to the input image: `<name>_CQP.tif` and `<name>_CQP.txt`; with the date:
  `<name>_CQP_<yyMMdd_HHmmss>`. A file with several series gives one output per series, `<name>_s1_CQP`,
  `<name>_s2_CQP`, … (also for open images). If two images of one run would get the same name, the later one is saved
  as `<name>_2_CQP`, with a note. Scripts that collect outputs by name must expect these suffixes. The input image must
  be saved on disk. An old `_CQP.txt` is never left next to a new image: if the new report cannot be written, the run
  says so. `[code]`
- **One image's failure no longer ends a batch** (new in v0.2.1): the image gets an ERROR in the progress window (Log
  in a macro), usually "This image was not processed - no output was written.", and the next image is processed.
  After a batch, check that every image has its `_CQP.tif`. A channel, time step or slice without signal (one value
  everywhere after preprocessing) is not segmented; the image is saved with a note. `[code]`
- Microscopy files with several series are processed series by series (BioFormats). Virtual stacks are copied into
  memory automatically. Refused: RGB images (convert to a multi-channel image), images with unsaved changes, and
  images created or duplicated in Fiji (not saved as a file). `.txt` and `.zip` files in a file list are skipped with
  an ERROR. `[code]`

---

## 2. The processing order is fixed

Each step is optional; the order is not. The dialog numbers the steps in this order. `[code]`

```
copy of the chosen channel
  → 1. Median filter (new in v0.2.1)      removes salt-and-pepper speckles; radius in pixels
  → 2. Gaussian blur ("pre-blur")          2D, per slice; radius = sigma in pixels
  → 3. Subtract Background                 ImageJ rolling ball, per slice; radius in pixels
  → 4. Divide by Background                divides by a Gaussian-blurred copy (radius = sigma in pixels);
                                           result is a 32-bit ratio image
  → 5. Gaussian blur ("additional blur")   2D, per slice; radius = sigma in pixels
  → 6. Segmentation method                 → mask (or labels, or spots) → applied to the ORIGINAL channel
```

- **The median filter (1)** removes isolated bright pixels without blurring edges. Use it for speckle noise, not
  for smoothing. `[code]`
- **Pre-blur (2) acts before background removal, the additional blur (5) after it.** Use 2 when noise disturbs the
  background estimate; use 5 to smooth the image the threshold sees. `[code]`
- **All blurs and the median filter are 2D,** plane by plane. There is no smoothing along z. `[code]`
- **Subtract Background** and **Divide by Background** both use a "radius", but they mean different things: a
  rolling-ball radius versus the sigma of a Gaussian. Do not transfer values between them. `[code]`
- **Ridge and spot detection work on the preprocessed image too**, so the ridge width is measured in the
  preprocessed image (a blur widens lines). The spot diameter only needs to be about right: measure it on the
  original, in a basal body's sharpest plane (§3.7). `[code]` `[measured]`

---

## 3. Settings reference

Values in `[brackets]` are literal strings: copy them exactly, including spaces and punctuation.

### 3.1 First dialog (general)

| dialog field | macro key | values | default |
|---|---|---|---|
| `process` | `process` | `[active image in FIJI]`, `[multiple images (open multi-task manager)]`, `[all images open in FIJI]` | multi-task manager (dialog); active image (macro without the key) |
| `Preferences:` | (route, see §3.11) | `[manually enter preferences]`, `[load preferences from existing CiliaQ Preparator metadata file]` | manually |
| `Output image name:` | `output` | `[save as filename + suffix 'CQP']`, `[save as filename + suffix 'CQP' + date]` | without date |
| `output number format` | `number-format` | `[US (0.00...)]`, `[Germany (0,00...)]` | US |
| `Keep computer awake during processing` | `keep-awake` (flag) | present / absent | off |

**In a macro, `process` is read since v0.2.1** (v0.2.0 always processed the front image): `[active image in FIJI]`
processes the front image; `[all images open in FIJI]` processes every open image (also images opened in batch mode,
tested headless); the multi-task manager needs its dialog, so a macro asking for it gets a warning and processes the
front image. `[code]` `[measured]`

### 3.2 Second dialog (per segmented channel)

In a macro, keys carry the prefix `c1-`, `c2-`, … for the first, second, … channel to segment. **`<n>` counts the
segmented channels; it is not the channel number in the image**: segmenting image channels 2 and 4 means
`channels=2 c1-nr=2 … c2-nr=4 …`. The method dialogs show both numbers at their top, e.g. "Settings for channel 1 with
channel nr 3". The dialog of each further channel starts with the first channel's settings (copy, preprocessing,
method, stack handling): change them for, e.g., a basal-body channel. `[wiki]` `[code]`

| dialog field | macro key | value | default |
|---|---|---|---|
| `Channel Nr (>= 1 & <= nr of channels)` | `c1-nr` | integer, channel number **in the input image** | n, for the n-th segmented channel (dialog and macro) |
| `Include also an unsegmented copy of the channel` | `c1-duplicate` (flag) / `c1-no-duplicate` (flag) | write one of the two | ticked in the dialog; in a macro see below |
| `1. Remove speckles with median filter - radius (px)` | `c1-median` | number, e.g. `1.000` | off; field pre-filled 1.0 |
| `2. Smooth with Gaussian blur - radius` | `c1-preblur` | number, e.g. `2.000` | off; field pre-filled 2.0 |
| `3. Subtract Background before segmentation - radius` | `c1-subtract-bg` | number, e.g. `10.000` | off; field pre-filled 10.0 |
| `4. Divide by Background before segmentation - radius` | `c1-divide-bg` | number, e.g. `3.000` | off; field pre-filled 3.0 |
| `5. Smooth with Gaussian blur - radius` | `c1-blur` | number, e.g. `0.500` | off; field pre-filled 0.5 |
| `6. Segmentation method` | `c1-method` | see §3.3 | `RenyiEntropy` |
| `If 'CUSTOM threshold' was selected, specify threshold here` | `c1-custom-thr` | number | 0 |
| `Stack handling (not used by CANNY, PHANSALKAR, RIDGE, SPOT):` | `c1-stack` | see §3.3 | MIP |
| `Threshold every time step independently` | `c1-separate-timesteps` (flag) | present / absent | off |
| `Automatic threshold from the full 16-bit histogram (advanced, automatic thresholds only)` | `c1-16-bit-histogram` (flag) | present / absent | off (§3.10) |
| `Segment more channels (e.g., basal body channel):` | `channels` | integer; in the dialog the number of **additional** channels, in a macro the **total** | 0 / 1 |
| `Segmentation style:` | `segmentation-style` | see §3.3 | keep intensities |

**In a macro, a preprocessing step is switched on by giving its key** and off by leaving it out. `[code]`

**Threshold every time step independently:** every method follows it: thresholds, the ridge sigma and thresholds,
the spot minimum intensity, the PHANSALKAR normalisation and Canny 3D's thresholds are then found per time step;
without it, from all time steps together. `[code]`

**The unsegmented copy in a macro (v0.2.1):** `c1-duplicate` (or `c1-duplicate=true`) includes it,
`c1-no-duplicate` (or `c1-duplicate=false`) leaves it out. **A macro with neither key gets no copy**, as macros
written for earlier versions expect (adding it would shift the output channels a later CiliaQ macro relies on), and
a warning in the Log and in the report. Both keys at once contradict each other: no copy, with a warning.
`c1-no-duplicate=false` counts as a copy. The recorder always writes one of the two keys. `[code]`

**The pre-filled radii are not recommendations.** They are in pixels, so they only fit images at one particular
pixel size. Choose them with §4.

### 3.3 Allowed values

**Segmentation method** (`c1-method`) — 17 ImageJ auto-threshold algorithms and 9 special methods:

```
Default  IJ_IsoData  Huang  Intermodes  IsoData  Li  MaxEntropy  Mean  MinError  Minimum
Moments  Otsu  Percentile  RenyiEntropy  Shanbhag  Triangle  Yen
CANNY 3D  CUSTOM threshold  HYSTERESIS threshold
RIDGE DETECTION (filaments)  SPOT DETECTION (LoG/DoG)  EXPANSION from seeds (labels)
FRACTION of intensity range  LOCAL FRACTION of intensity range  PHANSALKAR local threshold
```

`[code]`. Write the full name: a part such as `[FRACTION]` matches two methods and falls back to the default, with a
warning.

**Hysteresis low/high methods** (`c1-hyst-low`, `c1-hyst-high`): `CUSTOM threshold` and the 17 algorithms.
**Canny 3D low/high methods** (`c1-canny-low`, `c1-canny-high`): a **different list** — no `Default`, and the custom
option is called `Custom Value`. **Expansion extent and core thresholds** (`c1-exp-low`, `c1-exp-seed-alg`):
`Custom value` and the 17 algorithms. `[code]`

**Stack handling** (`c1-stack`):

```
[apply threshold determined in the stack histogram]
[apply threshold determined in a maximum-intensity-projection]
[apply a separate threshold for each slice]          (new in v0.2.1)
[input image is no stack]
```

Not used by CUSTOM threshold, CANNY 3D (works in 3D), RIDGE, SPOT and PHANSALKAR (always per plane). The projection pools all time
steps unless each time step is thresholded independently. *Input image is no stack* takes the first slice (note on a
stack; on a time-lapse with pooled time steps it applies the first time step's threshold to all, with a note).
*Separate threshold for each slice* cannot apply to hysteresis and expansion, which connect objects through z: they
use the stack histogram instead, with a note. On a single 2D image the choice has no effect (note), except that the
stack histogram has bins of its own and can lie a few bins away. The projection of a 32-bit channel keeps negative
values (new in v0.2.1). `[code]`

**Segmentation style** (`segmentation-style`):

```
[Keep intensities above threshold (creates a background-removed image)]
[Set intensities above thresholds to maximum possible intensity value (creates a binary image)]
[Set intensities above thresholds to max unless 0 after preprocessing (creates a binary image)]   (new in v0.2.1)
```

In a macro, short forms of the old binary style (`binary`, `max`, `creates a binary image`) keep meaning the old
binary style; the third style needs its own words, e.g. `[unless 0]`, or its full name. `[code]` `[measured]`

### 3.4 Hysteresis dialog (only with `HYSTERESIS threshold`)

| dialog field | macro key | default |
|---|---|---|
| `Select method for low threshold` | `c1-hyst-low` | `Triangle` |
| `Low threshold (if 'CUSTOM threshold' is chosen)` | `c1-hyst-low-thr` | 0 |
| `Select method for high threshold` | `c1-hyst-high` | `Otsu` |
| `High threshold (if 'CUSTOM threshold' is chosen)` | `c1-hyst-high-thr` | 0 |

Every region above the **low** threshold is a candidate object; it is kept only if it contains at least one voxel
above the **high** threshold (regions connected in 3D). So **the low threshold sets how wide the objects are, the
high threshold decides which objects are kept** — a kept object is never thinned. Requires the **3D ImageJ Suite**
update site; its version is recorded in the report. Without it, the run is refused before it starts, with the install
steps (*Help › Update…* › *Manage update sites* › "3D ImageJ Suite", restart Fiji). `[code]` `[wiki]`

- **Pairs:** an inclusive method low, a strict one high; Triangle / Otsu (default) and Li / Otsu are common. On a
  tutorial image (ICC IF, 0.07 µm/px): Triangle alone 172 objects (specks), Otsu alone 22 (dim cilia broken),
  hysteresis Triangle / Otsu 15. `[wiki]` `[measured]`
- **Tested pairs** (24 pairs on one stack, against 12 hand-traced cilia): Triangle / Otsu gave good masks most
  often. Yen, MaxEntropy or RenyiEntropy as the high threshold lost dim cilia or dim pieces of cilia (no part reached
  the high threshold). Recommend a pre-blur and Subtract Background; add a median of 1 when the image is grainy, not
  when cilia are only 1–3 px wide. The radii depend on the pixel size (§4, Step 3). `[wiki]` `[measured]`
- **Low too low:** masks wider than the cilia, close objects join; **too high:** cilia thin or broken.
  **High too low:** background specks kept; **too high:** whole dim cilia disappear. `[wiki]`
- **Stack handling applies:** with the MIP (default) the thresholds are higher than with the stack histogram, where
  most voxels are background (tutorial: 985 / 4803 vs 739 / 3571). *Separate threshold for each slice* is replaced by
  the stack histogram, with a note. The segmentation itself is always 3D. `[wiki]` `[code]`
- **Custom values** are applied unchanged to every image; automatic methods adapt to each image's brightness and are
  usually more robust for batches. `[wiki]`
- **Low must be below high:** otherwise a note per image, and the result is no hysteresis but everything above the high
  value (Otsu low / Triangle high: 171 objects, Triangle alone 172; §9, Example 5). The note's wording ("everything
  above the low threshold") is inaccurate. The same method for both
  works like a plain threshold (a warning before the run). On mostly-zero backgrounds the high method can return 0
  and the pair inverts. `[code]` `[wiki]`
- The computed thresholds are in `_CQP.txt` ("Hysteresis threshold(s) for channel …"), for numeric comparison.
- Wiki page: https://github.com/hansenjn/CiliaQ/wiki/Hysteresis-threshold-in-CiliaQ-Preparator

### 3.5 Canny 3D dialog (only with `CANNY 3D`)

| dialog field | macro key | default |
|---|---|---|
| `Sigma for Gaussian blur (pixels)` | `c1-canny-sigma` | 1.0 |
| `Alpha (sensitivity for edge detection)` | `c1-canny-alpha` | 5.0 |
| `Select method for low threshold` | `c1-canny-low` | `Triangle` |
| `Low threshold value (if custom value is chosen)` | `c1-canny-low-thr` | 0 |
| `Select method for high threshold` | `c1-canny-high` | `Otsu` |
| `High threshold value (if custom value is chosen)` | `c1-canny-high-thr` | 0 |

Canny 3D finds objects by their **edges** (where intensity changes steeply), not by brightness: it blurs each plane
in 2D (sigma), computes the edge strength with a 3D Canny-Deriche filter (alpha), applies a low/high hysteresis
threshold **to the edge strength**, and fills the enclosed objects. So a dim cilium with a steep border is found like
a bright one. **Fixed in v0.2.1:** `Custom Value` thresholds are applied, and the recorder records
`canny-low-thr` / `canny-high-thr`. v0.2.0 ignored them (it kept the whole channel), so a v0.2.0 settings file with a
custom CANNY 3D threshold gives another result now; the note for older settings files names such channels. The
thresholds used are in `_CQP.txt` (§6.1). `[code]` `[wiki]`

**Time steps:** without "Threshold every time step independently", the thresholds come from the edges of all time
steps together (one pair, "All timesteps:" in the report); with it, each time step gets its own pair. With both
thresholds custom, nothing is pooled. Pooling keeps the edges of all time steps in memory: an image whose edges do not
fit is refused, with advice (tick the option, or give Fiji more memory). Settings files of v0.2.0 and older load with
the option ticked, which reproduces their per-time-step thresholds. Stack handling and the 16-bit histogram do not
apply. A channel with voxels that are not a number or infinite (e.g. after Divide by Background) is refused. Requires
the 3D ImageJ Suite. `[code]`

- **When:** unevenly labelled cilia that even hysteresis on the intensity breaks into pieces. **Cost:** wider masks,
  mostly in z (tutorial: 1.7× the volume of hysteresis masks), and close cilia join more easily. For evenly stained
  cilia an intensity threshold outlines more precisely. `[wiki]`
- **The threshold pair changes the result most.** Triangle / Otsu (default) is a good start. Pairs that work for
  hysteresis on the intensity need not work on the edge strength: **Li / Otsu fails with Canny 3D** (a quarter of the
  stack became one object in the tutorial). Low too low: background edges kept, large parts become one object; too
  strict: dim cilia lost or broken. `[wiki]`
- **Alpha and sigma mainly change the mask width**, not which objects are found: lower alpha = wider masks (above 5
  little changes; alpha 1 gave 1.75× the volume); higher sigma = wider masks and close objects join. With a pre-blur
  in the main dialog, sigma 0.5 and 1 give nearly the same masks. `[wiki]`
- **Sigma 1 (default) needs preprocessing on noisy images:** on the tutorial stack without any preprocessing, sigma 1
  gave about 63,000 objects (noise), sigma 2 or 3 gave 15–20. With median 1, pre-blur 2 and Subtract Background 15,
  every sigma from 0.5 to 3 kept each cilium as one object. So at sigma 1, preprocess in the main dialog, or raise
  sigma to 2. `[wiki]` `[measured]`
- **Settings that worked in the tests** (that stack, median 1, pre-blur 2, background 15): sigma 2 or 3 with any alpha
  gave the fewest objects; sigma 2 with alpha 10 gave
  CiliaQ lengths closest to hand-tracing. Wider masks (lower alpha, higher sigma) make CiliaQ's lengths and volumes
  larger. One stack only: compare on the user's images. `[wiki]` `[measured]`
- **Fields with few or no cilia:** with automatic thresholds, Canny 3D may outline background structures. On a test
  stack with very few cilia, 2.6 % of the stack became objects, and CiliaQ needed more than half an hour for the image.
  Check such images before running a whole data set. `[wiki]` `[measured]`
- **Large stacks need a lot of memory:** one stack of 2048 × 2048 px, 42 planes, 4 channels can exceed 6 GB. In a
  macro, ImageJ then stops without a Preparator error; in the dialog, the error asks whether the 3D ImageJ Suite is
  installed, although the cause is memory. Give Fiji more memory (*Edit › Options › Memory & Threads*) or process
  crops. `[wiki]` `[measured]`
- **Hollow objects at the first and last plane** are expected; CiliaQ's blur before skeletonization fills them.
- Wiki page: https://github.com/hansenjn/CiliaQ/wiki/Canny-3D-in-CiliaQ-Preparator

### 3.6 Ridge detection (only with `RIDGE DETECTION (filaments)`; new in v0.2.1)

Traces filaments (cilia, flagella) as lines and writes **one label per filament**. CiliaQ's own, deterministic copy
of the Steger line detector (from the Ridge Detection plugin by Thorsten Wagner and Mark Hiner); the same image and
settings always give the same result. Only one Preparator run at a time can work in one Fiji (the detector keeps
shared state); for parallel runs, use a second copy of Fiji. Macro keys carry the prefix `c1-ridge-`. `[code]`

| dialog field | macro key | default | meaning |
|---|---|---|---|
| `Expected filament width in preprocessed image (px)` | `c1-ridge-width` | 2.0 | width of a filament after preprocessing |
| `Contrast sensitivity (higher = stricter = fewer lines)` | `c1-ridge-sensitivity` | 8 | line contrast needed, relative to the image's signal range |
| `Min. filament length (px) - set below shortest real filament` | `c1-ridge-min-length` | 5 | objects shorter than this are dropped. The length is the real length of the finished object in px: the longest path through its xy positions; in in-focus and 3D combined with its z extent (scaled by the voxel size) as the two sides of a right triangle, so a standing cilium counts its height. Close to a length measured in the image. Set it below the shortest cilium you want to count, measured without its end forks: on z-stacks (in-focus, 3D) it judges the object after the fork trim (field 7). One point measures 1 px |
| `Resolve crossings - trace filaments through crossings instead of ending there` | `c1-ridge-no-crossings` (flag = off) | on | used by Classic 2D and single planes; *2D in-focus plane* always resolves crossings, *3D* pairs them itself. Keep it on |
| `Z method` | `c1-ridge-z` = `classic`, `in-focus` or `3D` (case does not matter; dialog: `Classic 2D (all planes)`, `2D in-focus plane`, `3D (in-focus plane and crossing pairing)`) | in-focus | how planes are combined (below). An unknown token keeps the default, with a warning. On a single plane all three give the same result (classic path, no fork trim) |
| `1 Copy rule … brightness ratio \| reach (widths)` | `c1-ridge-copy-rule` (flag), `c1-ridge-copy-ratio`, `c1-ridge-copy-reach` | off, 4.0, 1.5 | remove defocused copies of a filament in other planes (in-focus / 3D): a point is dropped if a point at least *ratio* times brighter lies beside it in another plane, within *reach* line widths |
| `2 Kink rule … min angle` | `c1-ridge-kink-rule` (flag), `c1-ridge-kink-angle` | off, 25° | cut a filament at a sharp bend (two filaments meeting) |
| `3 Branch rule` | `c1-ridge-branch-rule` (flag = on; on for flagella) | off | a filament ending on another's side stays separate |
| `4 Crossing rule` | `c1-ridge-crossing-rule` (flag = on) | off | filaments that cross stay separate; for long filaments such as flagella; leave it off for cilia (it keeps a cilium traced twice as two objects) |
| `5 Parallel rule` | `c1-ridge-parallel-rule` (flag) | off | split filaments running closely side by side |
| `--> Turn release` | `c1-ridge-no-turn-release` (flag = off) | on | keep a folded filament as one (with the parallel rule) |
| `6 Short pieces (<2*width & adjacent)` | `c1-ridge-short-pieces` = `join`, `drop` or `apart` | join | short separate pieces next to a filament |
| `7 Trim forks at filament ends (width; 0 = off; in-focus/3D only)` | `c1-ridge-trim-forks` | 1.5 | z-stacks with in-focus or 3D only (*Classic 2D* and single planes are not trimmed): forks and blobs of short lines at each end of a filament are trimmed. How: (1) the two points farthest apart are the filament's ends; (2) at each end, the end mesh is entered at its first branch point (within this many widths of the end); (3) a straight line runs to the centre of the mesh's own dense part, the rest of the mesh is dropped; (4) an object that is one single mesh becomes its centre point; (5) an object stays untouched only if the trim would leave less than half a width. The line then ends in the middle of the end blob, which matched hand-traced cilium lengths better (+4 instead of +13 px). Raise it for longer forks, but it counts in widths (3 × width 12 = 36 px): at 3, a test lost every clear cilium of one stack and shortened others `[measured]`; 0 = off |
| advanced: `Maximum filament length (px, 0 = unlimited)` | `c1-ridge-max-length` | 0 = unlimited | the same real length; objects longer than this are dropped (whole, not cut into pieces); set it a few px above the longest cilium; a value below the minimum is refused |
| advanced: `Z-profile smoothing (px, 0 = automatic)` | `c1-ridge-z-smoothing` | 0 = automatic | in-focus and 3D: smoothing of each point's brightness profile through z; 0 = the sigma derived from the width |
| advanced: turn release `Angle`, `Tangent`, `Continuity` | `c1-ridge-turn-angle`, `-turn-tangent`, `-turn-continuity` | 25, 2.0, 0.9 | |
| advanced: `Dark line` | `c1-ridge-dark` (flag) | off | dark filaments on a bright background |
| advanced: `Correct position`, `Estimate width`, `Extend line` | `c1-ridge-no-correct-position`, `-no-estimate-width`, `-no-extend-line` (flags) | on | detector switches. *Correct position* works only with *Estimate width* on. The example (below) runs with *Estimate width* off (`c1-ridge-no-estimate-width`) |
| advanced: `Sigma`, `Upper threshold`, `Lower threshold` | `c1-ridge-sigma`, `-upper`, `-lower` | derived | **only all three together**: they replace the derived values. A partial set is ignored with a warning. Values set by hand are checked before the run: sigma at least 0.4, an upper threshold above 0, a lower threshold between 0 and the upper. In the dialog, editing any of the three fixes all three; the pre-filled values assume a 0–255 range. With the three set, the signal/noise warning is skipped |

**How the thresholds are set:** from the contrast sensitivity and the image's **signal range**, measured in tiles
(the whole stack, a 3 × 3 grid and a shifted grid; tiles without signal are left out; the median is used), so one
bright artefact does not move them. Per image, or per time step with "threshold every time step independently".
The report gives the signal range, its tiles and the derived sigma and thresholds. `[code]`

**Reading the ridge lines of `_CQP.txt`** `[code]`: `Signal range` is, per tile, the 99.9th percentile minus the
median of the preprocessed channel (for dark lines: the median minus the 0.1st percentile); the median over the tiles
is used. `High contrast` = contrast sensitivity × signal range: the brightness step a line needs to start a filament.
`Low contrast` = 0.6 × `High contrast`: the step needed to continue one. Sigma and the upper and lower threshold are
derived from these two and the width. "Raw signal range / noise: not measurable" means the raw channel has no
measurable noise (e.g. most voxels exactly 0); the signal/noise check is then skipped. `High contrast` can lie
far above the channel's 99.9th percentile (given in the report) and still find every visible cilium (10–36 times in
three test z-stacks at the sensitivities used there), so comparing the two does not predict the result. If the result is
"found NO filaments", lower the sensitivity (try steps of a factor of 3–10). `[measured]`

**Ridge labels are drawn lines** `[code]`: each traced centre line is drawn about 3 px wide (with *Estimate width*
off, as in the example; with it on, at the locally estimated width). In CiliaQ, length, orientation, bending and
centre-line intensities are meaningful. Volume, surface, shape and whole-object intensities describe the drawn line,
not the cilium; when the user needs those, use expansion from ridge seeds (full-width labels, §3.8).

**Finding settings (as on the wiki)** `[measured]`: there are no settings for every image; derive them from the user's
own image. 1. Measure the width of a typical cilium in pixels (*Straight line* across the bright signal, not the halo).
2. Preprocess lightly: a small median, a pre-blur, *Subtract Background*; each cilium should become one smooth, narrow
ridge. 3. Set the width to the cilium's width **after** the blur (about twice the raw width after a pre-blur of 3), or
try a few widths around it. 4. Set the contrast sensitivity: run, then change it by about a factor of 2 at a time
(higher if background or cell texture is traced, lower if dim cilia are missing or broken). 5. Set the minimum length
just below the shortest real cilium. 6. Switch *Estimate width* off, as in the example (the lines are then drawn about
3 px wide, which the rest of this file assumes); leave the rest at the defaults (*2D in-focus plane*, branch and
crossing rule off, short pieces join, fork trim 1.5). 7. Check two or three typical images, change one setting at a time, then fix
sigma and thresholds for the data set (below).

**Example (one ICC IF z-stack, 14 cilia, 12 of them hand-traced, 0.07 µm per pixel; not a setting for the user's data):** median 1, pre-blur 3,
Subtract Background 15; width 12 (raw cilia about 5 px wide), contrast sensitivity 36, minimum length 10, *Estimate
width* off. Every hand-traced cilium became one object; widths 10–14 at sensitivities 32–40 worked as well, so the
result does not hinge on exact values. On two other ICC IF stacks with few cilia and many round dots, the same
values traced mostly rings and short pieces: raise the minimum length (20 px) or compare with hysteresis. `[measured]` Macro:
`channels=1 c1-nr=3 c1-duplicate c1-median=1 c1-preblur=3 c1-subtract-bg=15 c1-method=[RIDGE DETECTION (filaments)]
c1-ridge-width=12 c1-ridge-sensitivity=36 c1-ridge-min-length=10 c1-ridge-no-estimate-width c1-ridge-z=in-focus`

**Scaling the example to another pixel size.** Every
radius, width, diameter and length is in pixels. As a first guess at another pixel size, multiply each by
0.07 / (the user's pixel size in µm); at 0.1 µm per pixel that gives roughly pre-blur 2, Subtract Background 10,
width 8, minimum length 7 (and a spot diameter of 5–6). Then measure the cilium width in the user's own preprocessed
image and tune the sensitivity (or the spot contrast) by comparing runs on the same image. The microscope, the noise
and the staining change the best values too, so present them as starting points. `[guess]`

**Preprocessing for ridge detection** `[measured]`: without a pre-blur the channel is refused or nothing is found
(single bright pixels set the range): add a pre-blur, a higher sensitivity does not help. In a test of 864 settings on one stack: median 0 lost parts of dim cilia; median 2 traced far more background and
split cilia more often (use 2–3 only where cell texture is traced); a pre-blur of 1 split cilia far more often than
3; the background radius mattered little (10–25).

**Choosing the values** `[measured]` `[developer]`:
- **Width:** measure a sharp filament across (line profile, width at half height) **after** preprocessing. For cilia
  about 5 px wide in the raw image and a pre-blur of 3, widths of 10 to 14 gave one clean line per cilium (12 in the
  example); after a pre-blur the exact value matters little (8, 12 and 16 gave the same cilia). Too small breaks spotty
  cilia and misses faint ones; too large fuses nearby spots and grows spurs. Leave sigma derived: sigma and the two
  thresholds are used only all three together (a sigma typed alone is ignored in a macro, with a warning; table above).
- **Sensitivity:** good values ranged from below 1 to about 40 in our tests, by data type, bit depth, width and
  preprocessing (the dialog's hint: the default 8 suits sparse cilia in noisy
  images, good values 0.09 to 16; with the example's width 12 and its preprocessing, noisy z-stacks needed 30–40). Lower = more and fainter lines; higher = fewer. Tune on the
  user's image by comparing runs. First values: about 30–40 for noisy confocal z-stacks (in the example, 16 traced
  extra objects and 48 lost part of a dim cilium); below 1 for 2D tissue images at 0.5–1 µm per pixel and for clean,
  high-contrast images with many filaments; otherwise the default 8. Then change it by about a factor of 2.
- **A data set: fix the thresholds** `[measured]`: the derived thresholds follow each image's brightest 0.1 % of
  voxels. Where cilia cover more of the field (many or bright cilia) those voxels lie inside the cilia and most cilia
  are missed: on 29 ICC IF z-stacks, all at sensitivity 36, fewer than 90 % of the cilia were found on 16 stacks, and
  7–28 % on the 4 most crowded or brightest. Tune the sensitivity on a few typical images, read `Sigma`,
  `Upper threshold` and `Lower threshold` from their `_CQP.txt`, and pass the median of each, all three (`c1-ridge-sigma=`, `c1-ridge-upper=`,
  `c1-ridge-lower=`) for every image: on the same 29 stacks at least 94 % of the cilia on every stack. Check the dimmest
  and the brightest image. The signal range is also lower where the cells fill only a few planes of a stack (in a
  test, a stack with cells in its lowest planes had about a third of the range of two others), so one sensitivity
  does not transfer between such stacks. The faintest typical image limits the upper threshold: above its own tuned
  value its dim cilia broke or vanished. Compare lengths too, not only counts: on the brightest of three stacks a
  fixed upper threshold at less than half its own value kept the count but made 3 of 5 cilia 2–2.5 µm longer (the
  trace steps between planes); the copy rule reduced this. `[measured]` Images with few or no filaments need fixed thresholds too (their derived thresholds come out too low).
  Tissue IF images (2D, 0.5–1 µm per pixel) did not need fixed thresholds in the test. Where the fields of a data set differ much in
  density, take the median of the values derived on several well-stained images, and leave out images whose derived
  thresholds lie far below the others (fields with few or no filaments). Fixed values need images stained and acquired
  the same way, without strong batch effects: compare typical images of each batch (plate, slide, day) first, and fix
  values per batch where their brightness differs much. `[developer]` Fixed thresholds also bound the run time:
  in a nearly empty field the derived thresholds can fall to the noise level, so ridge detection traces noise and a
  single image can take an hour or more. On well-stained images a fixed value found the same filaments as the derived
  ones over a wide range of values. Fixed values hold only for the preprocessing, width and bit depth they were read
  with; after changing any of these, derive them again. `[measured]`
- **Z method:** `in-focus` (default) traces each filament in the plane where it is sharpest; `3D` also pairs
  crossings through z. `classic` paints every plane a line is found in and joins overlapping lines through z; objects
  are as thick in z as the filament's out-of-focus light. In our tests it gave 9 more objects than in-focus on 29 ICC
  IF z-stacks of cilia, and many more on z-stacks of long filaments. It cannot tell a standing cilium from a short
  piece: with standing cilia use in-focus or 3D, or short pieces `apart` (a note warns). Set the voxel size before
  in-focus and 3D: without it, voxels count as cubes and filaments stacked in z join too easily (a note says so).
- **Copy rule** `[measured]`: needed where the blurred, out-of-focus image of a filament is shifted sideways in other
  planes (more the further from focus). Beside the filament the brightness through z then peaks in that plane, so
  `in-focus` keeps a second, dimmer line running beside the filament; it joins the filament's object or becomes its
  own, and lengths and counts come out too high. Check: a thin line beside each filament in the projection of the
  labels. Fix: the copy rule; if side lines remain, raise the reach in small steps (side lines that lie further from
  the filament than the reach stay). If they still remain, lower the ratio (a copy almost as bright as its filament
  needs a lower ratio). Risk: points of a real, dimmer filament close beside a brighter one in
  another plane are removed too, but only within the reach. A filament just above the minimum length that loses
  points can fall below it and vanish as a whole. Compare with the rule off; lower the reach or the minimum length if
  whole filaments disappear. Alternative for 2D questions: run the sharpest plane alone as a 2D image (no copies;
  filaments outside that plane are missed). If a side line stays at any reach and ratio, it usually lies beside a
  bright filament: that filament's out-of-focus light makes the side line's brightness profile through z broad, and
  such points are exempt from the copy rule (it takes them for steep or standing filaments). A smaller Subtract
  Background radius, just above the filament's width, can suppress such side lines, but in a test it also fused
  crossing filaments and lost dim stretches: compare on a crop with crossings before using it. A side line that hangs
  on its filament as a side branch leaves the filament's length along its longest path unchanged. `[measured]` `[code]`
- **Minimum length:** just below the shortest real filament; it removes short noise lines. It judges the trimmed
  object, so short cilia keep only their real length. For noisy ICC IF z-stacks of cilia at about 0.07 µm per pixel,
  10 px kept every hand-traced cilium (the shortest about 0.9 µm); 20 px lost the two shortest; the default 5 px added
  many pieces shorter than 10 px on some images. Bright round dots in the cilia channel were artefacts there; elsewhere a
  dot can be a cilium standing along z (check a side view, §4 Step 2). The detector traces each dot as a small ring
  (outline 15–25 px; its measured length is about half) or a short trace, so at 10 px they stay (9–37 per image on three of seven test
  stacks). On such images raise the minimum until these rings are dropped (20 px did in that test), or let CiliaQ remove
  cilia without a basal body.

**Known limits** (no setting removes them) `[measured]` `[wiki]`: filaments exactly above each other, less than about
2 planes apart, become one object; two filaments overlapping within one line width are traced as one line there;
three or more filaments meeting in one bright spot are not traced through it; crossings below about 30° break into
pieces; with the crossing rule on, a filament traced twice stays two objects; a tight loop at a filament's end can
split in in-focus (3D keeps it); a curled filament is cut by the parallel rule; in 3D a filament met by another at the
same depth is one label in two pieces (CiliaQ's join gap rejoins them).

### 3.7 Spot detection (only with `SPOT DETECTION (LoG/DoG)`; new in v0.2.1)

Finds punctate structures (basal bodies) with a multi-scale difference of Gaussians and writes **one voxel per
spot**. Macro keys carry the prefix `c1-spot-`. `[code]`

| dialog field | macro key | default |
|---|---|---|
| `Expected object diameter (pixels)` | `c1-spot-diameter` | 5 |
| `Diameter variation (pixels)` | `c1-spot-variation` | 1 |
| `Minimum spot contrast` | `c1-spot-contrast` | 600 |
| advanced: `Auto minimum spot intensity` / `override (used only if auto is off)` | `c1-spot-min-intensity` = `auto` or a number | auto (override 0) |
| advanced: `Scale ratio (1.6 approximates LoG)` | `c1-spot-ratio` | 1.6 |

- **The minimum spot contrast** is how much brighter a spot must be than the background right next to it, **in pixel
  intensities**, within one z-slice. It does not depend on the background level, and it means the same at every
  diameter. On z-stacks it is somewhat stricter (measured: up to about 10 % for spots thin in z). `[code]` `[measured]`
- **It depends on the bit depth and the image:** measure it (Finding the values, below). 8-bit images need a far lower
  value than 16-bit ones (0–255 against 0–65,535); 32-bit channels (e.g. after Divide by Background) are in their own
  units. The report notes when the contrast is at or above the channel's range after preprocessing, and when it is
  below 100 on a 16-bit channel whose maximum is above 4,095 (noise may pass as spots). `[code]` `[measured]`
- **Auto minimum intensity** = the 10th percentile of the channel's non-zero voxels; in a time-lapse from all time
  steps together, unless each time step is thresholded independently. `[code]`
- **Finding the values (as on the wiki)** `[measured]`: 1. Measure the diameter of a typical basal body in its
  sharpest plane, in pixels. 2. Preprocess: a small median, a pre-blur, *Subtract Background*. 3. Measure how far the
  dimmest basal body you want rises above its background **on the original image** (sharpest plane, small circle on
  it vs next to it), not the preprocessed one, and start the contrast at about a tenth of it. 4. Change it by about a
  factor of 2. 5. Check that the brightest basal bodies have one spot each: very bright ones can get extra spots on
  their out-of-focus ring at low contrast. A low contrast can also add spots under bright dots of the cilia channel,
  which CiliaQ then links to those dots as basal bodies; check the spots of a candidate on several images.
- **Example (one ICC IF z-stack, 34 basal bodies, 0.07 µm per pixel; not a setting for the user's data):** diameter
  8 px; median 1, pre-blur 5, Subtract Background 15. The dimmest basal body rose 2,138 above its background on the
  original (692 after the preprocessing; the preprocessing shrinks the rise unevenly, so the rule uses the original). Contrast 150 and 300 found all 34 basal bodies, 75 added 22 extra spots, 600 (the
  default) missed the 9 dimmest; 150 gave the brightest basal body six spots, 600 one. At another pixel size, scale the
  diameter and the pre-blur as for ridge detection (§3.6) and test. `[guess]`
- **The pre-blur matters as much as the contrast:** pre-blur 2 gave 312 spots (clusters on each basal body), 5 one per
  basal body, 8 lost the dimmest. `[measured]`
- **The diameter only needs to be about right:** 6–16 px found 33–34 spots on 8 px basal bodies; 4 found 28. Two spots
  side by side on one basal body: raise the diameter. The filter runs at three sizes from diameter − 2 × variation to
  diameter + 2 × variation. `[measured]` `[code]`
- Spots of one basal body through z are joined when they lie within one diameter and belong to the same peak of the
  brightness through z; two at the same xy with separate peaks stay two. Set the voxel size of z-stacks; without it z
  is blurred as if voxels were cubes (a note). `[code]`
- A channel with voxels that are not a number or infinite is refused (prefer Subtract Background). If no spot is
  found, a note says so. The notes are given once per channel (from the whole preprocessed channel), never per plane.
  `[code]`
- **In CiliaQ v0.2.2** set the minimum basal-body size to 1 voxel and leave its label mode off. CiliaQ has no column
  for the segmented basal-body channel itself: keep a copy (`c<n>-duplicate`) and measure it as
  channel A or B. `[code]`

### 3.8 Expansion from seeds (only with `EXPANSION from seeds (labels)`; new in v0.2.1)

Separates touching objects: seeds are found first, then each grows into a mask given by an extent threshold, and
every object gets its own label. Macro keys carry the prefix `c1-exp-`. `[code]`

| dialog field | macro key | default |
|---|---|---|
| `Seed source` | `c1-exp-seeds` | `[Ridge detection - filaments (recommended for cilia)]`; or `[High intensity cores (hysteresis-style)]`, `[Spot detection - punctate (LoG/DoG)]` |
| `Threshold for the object extent` | `c1-exp-low` | `Triangle` |
| `   value (used only if custom value is chosen)` | `c1-exp-low-thr` | 0 |
| `Minimum object size after splitting (voxels)` | `c1-exp-min-piece` | 200 |
| `Core threshold for high-intensity seeds` | `c1-exp-seed-alg` | `Otsu` |
| `Manual core threshold (if custom value is chosen)` | `c1-exp-seed-thr` | 0 |
| `Diameter of spots to seed from (px)` | `c1-exp-spot-diameter` | 5 |
| `Minimum contrast for spot seeds (intensity)` | `c1-exp-spot-contrast` | 600 |
| ridge seeds | every ridge key with the prefix `c1-exp-ridge-` | as §3.6 |

- **How:** the object extent is the voxels at or above its threshold (with the main dialog's stack handling and time
  steps; per slice uses the stack histogram). Seeds grow through the extent at the same speed; parts no seed reaches
  are dropped (the report counts them). A split that would leave a piece below the minimum size is undone. `[code]`
- **Choosing the settings (as on the wiki)** `[measured]`: seeds matching the shape (ridge for cilia and other
  filaments, spot for basal bodies; never spot seeds on cilia: 488 objects against 23 in a test). Ridge seeds: the ridge
  dialog opens next; find its settings as in §3.6. Extent: an inclusive method (Triangle in the test; Huang, Li, Mean
  much wider, Otsu too strict). Minimum size: below the smallest real object (50, 200 and 800 gave the same cilia in the
  test). One seed per object: none, it is dropped; two, it is split.
- Keep the crossing and branch rules of ridge seeds off for cilia (a cilium traced twice, or broad, gets two seeds).
  High intensity cores split any object with two bright cores (they cut cilia 7 times in the test; ridge seeds none).
  `[measured]`
- Dark-line ridge seeds: the extent and seeds come from an inverted copy; a custom extent value keeps its meaning
  (voxels at or below it are kept). `[code]`
- Notes: an automatic extent that lets every voxel pass ("objects grow over the whole image": switch the 16-bit
  histogram off, choose another method, or the third style on a zero background); a seed threshold not above the
  extent's (no object split); a custom value of 0 (warning before the run); no objects found. Refused per image: a
  time step larger than one Java array (about 2.1 billion voxels; cut the image into overlapping tiles). Spot seeds
  refuse voxels that are not a number or infinite. `[code]`
- The macro reads every source's keys; the recorder writes only those of the chosen source. `[code]`

### 3.9 PHANSALKAR and FRACTION (local and range thresholds; new in v0.2.1)

- **`PHANSALKAR local threshold`** — a local threshold for uneven background (as Fiji's Auto Local Threshold):
  `c1-phansalkar-radius` (15 px), `c1-phansalkar-k` (0.25), `c1-phansalkar-r` (0.5), `c1-phansalkar-p` (2),
  `c1-phansalkar-q` (10), the published defaults. Always per plane (stack handling does not apply); normalised by the
  stack's minimum and maximum, per time step with "Threshold every time step independently". Keeps voxels above the
  local threshold. The radius must be larger than the objects (below 2 px: a note during the run). A channel with voxels that are
  not a number or infinite is refused. On noisy images use median 2–3 (it decided the result in our test); expect
  specks and set CiliaQ's minimum size above them. `[code]` `[measured]`
- **`FRACTION of intensity range`** — threshold = background + f × (signal − background) of the whole channel:
  `c1-fraction-f` (0.05), `c1-fraction-bg-percentile` (50), `c1-fraction-signal-percentile` (99.9). `[code]`
- **`LOCAL FRACTION of intensity range`** — the same per tile, with the global fraction as a lower bound:
  `c1-fraction-f-local` (0.20), `c1-fraction-tile` (64 px), `c1-fraction-signal-percentile-local` (99), plus
  `c1-fraction-f` and `c1-fraction-bg-percentile` for the bound. LOCAL FRACTION ignores `c1-fraction-signal-percentile`
  with a warning: its lower bound always uses 99.9. `[code]`
- Both FRACTION methods follow stack handling and the time-step option. Notes during the run (progress window and
  report, not the pre-run warnings; only the first that applies): f at or below 0 or at or above 1 (for LOCAL
  FRACTION the local f), the FRACTION f above 0.10 (above the calibrated range), a tile below 8 px (only when the
  local f is inside 0–1; the tile is always raised to 8). The full 16-bit histogram option has no effect on either
  FRACTION method (a note). Refused: voxels that are not a
  number or infinite; outside the projection, an image too large for one Java array (use the projection or the
  time-step option). `[code]`

### 3.10 Automatic thresholds from the full 16-bit histogram (advanced; new in v0.2.1)

ImageJ computes automatic thresholds of 16-bit images from a 256-bin histogram, so a threshold lands on one of 256
levels between the image's minimum and maximum. With `c1-16-bit-histogram`, they are computed from all 65536 bins
(plain thresholds, hysteresis, expansion extents and seeds). The dialog's hint: "(16-bit images, automatic methods
only. Slow: Huang (about a minute per plane), Intermodes, Minimum)". `[code]`
- No effect on 8-bit images or after Divide by Background (32-bit), and for methods without an automatic histogram
  threshold (custom, Canny 3D, ridge, spot, PHANSALKAR, FRACTION): a note says so.
- **Intermodes and Minimum** often find no threshold on 65536 bins; that is detected, and the usual histogram is
  used, with a note. **Huang is very slow** with it (about a minute per plane; Shanbhag can be slow too): use another
  method, or leave the option off. `[measured]` `[code]`
- On a zero background (after Subtract Background), many methods give 0, with or without the option. Every voxel
  then passes the threshold, and the first two styles keep all of them: use the third style ("unless 0 after preprocessing"), which keeps voxels that are 0
  after preprocessing out of the mask. `[measured]` `[code]`
- **It changes each method differently** — measured on the wiki's example (ICC IF stack, 0.07 µm/px, pre-blur 2,
  Subtract Background 15, MIP; brightest pixel 31,402, so the usual bins are 123 grey values wide and the whole
  background peak sits in the first two): *RenyiEntropy* (the default), *MaxEntropy* 7266 → 1552 and *Yen* 7266 → 1660
  improved (from only the brightest cores to all cilia, as *Li* with the usual histogram); *Li* 1724 → 297 and
  *Moments* 4926 → 132 got much worse (background segmented); *Triangle* 985 → 709 and *Otsu* 4803 → 4670 barely moved.
  So the option helps where a few bright pixels squeeze background and dim cilia into the first bins; test it with the
  chosen method, never switch it on blindly. `[measured]` `[wiki]`

### 3.11 How macro options are read (revised in v0.2.1)

`[code]`

- **Missing keys take defaults** (the defaults in the tables above). No dialog appears. Write every key. A missing
  key gets no warning (only the copy key does). A misspelt key is not recognised and gets no warning either: compare
  the logged line "options: …" with what you meant. A value key written without a value (`c1-ridge-width`) is
  ignored, with a warning.
- **Flags** may be written alone (`c1-duplicate`) or with a value (`c1-duplicate=true`, `=false`); any other value
  is reported and read as off.
- **Values are matched** exactly first, then as a unique part of an allowed value, then the same ignoring case
  (`[custom threshold]`, `[otsu]` work). If nothing matches, or a part is ambiguous, the default is used and a
  warning names the key, in the Log and in the report. Numbers: a decimal comma is read as a dot; text that is no
  number keeps the default, with a warning.
- **Two routes:** either the per-channel keys, or `settings=[/path/to/previous_CQP.txt]`, which loads all
  segmentation settings from an earlier report. Other segmentation keys are then not read, and a warning **names
  them** (also `number-format`, which the file's "Number format:" line overrides); `process=`, `output=` and
  `keep-awake` still apply. Selecting a `_CQP.tif` by mistake loads the `_CQP.txt` next to it. A file that is cut off,
  names an unknown method or choice, or holds a value that is no number is refused, and the macro ends. A file of an
  earlier version loads with a note (§5.6).
- **The command name contains the version:** `run("CiliaQ Preparator v0.2.1", ...)`. Macros must be updated after an
  upgrade.
- **Recording:** `Plugins ▸ Macros ▸ Record…` records one replayable line. Since v0.2.1 it writes every value needed
  to reproduce the run (every ridge number, numbers with full precision and a dot), the chosen task, `keep-awake`,
  and the copy key explicitly. Ridge switches are recorded only when they differ from the default, the maximum length
  only when set, sigma and thresholds only when set by hand; expansion records only the chosen seed source's keys. The
  multi-task manager is recorded as the active image. A cancelled dialog records nothing. Replay a recorded line from
  the Script Editor or *Plugins › Macros › Run…*: the Recorder's own Run button blocks Fiji until the run ends.

### 3.12 Automatic thresholds and Preparator versions

`[code]` `[measured]`

- **Which results:** automatic thresholds (the 17 ImageJ methods; also hysteresis low/high and expansion thresholds)
  in the stack modes *separate threshold for each slice*, *maximum-intensity-projection* (the default) and *input
  image is no stack*, and on 2D images. Not affected: *stack histogram*, CUSTOM, FRACTION, LOCAL FRACTION, PHANSALKAR,
  Canny 3D, ridge and spot detection.
- **v0.2.1** gives the threshold of ImageJ's Threshold dialog (*Image › Adjust › Threshold*, "Dark background"), so
  you can check it there. **v0.0.2 to v0.2.0** give the same with ImageJ 1.54f or older, but one histogram bin lower
  with ImageJ 1.54g (October 2023) or later, so slightly more foreground. v0.2.0 runs were almost always made on 1.54g
  or later. One bin: one grey level in 8-bit; in 16- and 32-bit one of the 256 bins between the image's minimum and
  maximum, which is large when one bright pixel stretches the range. On test images the affected runs of v0.2.0 had a
  median 5 % more foreground voxels, up to about a third.
- **How to tell:** `_CQP.txt` files of v0.2.0 and later have "ImageJ version:" after "Plug-in version:". Older files
  do not; ask when the run was made. Reproducing an old result needs the same Preparator and the same ImageJ version.
- **Rule for assistants:** do not merge thresholded results of v0.2.1 with those of earlier versions in the affected
  modes; the *stack histogram* mode compares across versions as far as thresholds go. Loading a settings file of an
  earlier version shows a note (§5.6). **An old macro gives no note:** it runs with v0.2.1's thresholds, so treat its
  results as new and tell the user.

### 3.13 Voxels that are not a number or infinite

`[code]` `[measured]`

They occur only in 32-bit data: 32-bit inputs that hold them, and Divide by Background (always 32-bit) where the
background is 0 (0/0 = not a number, x/0 = infinite). v0.2.1:
- Voxels that are not a number pass no threshold, in every style (earlier versions let them pass, so a binary output
  turned areas without a value into objects).
- Infinite voxels pass every finite threshold. A note gives their share of the mask: check those parts or use
  Subtract Background.
- The automatic threshold of a 32-bit plane with such voxels is the Threshold dialog's threshold of its other voxels;
  a plane whose other voxels all have one value gets no threshold (nothing segmented).
- Refused (image skipped, with the count and advice): FRACTION, LOCAL FRACTION, PHANSALKAR, spot detection, spot seeds,
  Canny 3D, dark ridge lines and dark ridge seeds.
- Bright ridge lines: the detector reads them as 0 (a note gives the share of voxels that are not a number); tiles
  without a finite range are left out of the signal range, and if none is left the channel is refused.
- Results of Divide by Background on a zero background, or of 32-bit images with such voxels, differ between v0.2.1 and
  earlier versions in every mode except the stack histogram (there too in a binary style): do not merge them.

### 3.14 What the plugin refuses, and the notes it gives

`[code]`

- **Before the run** (the run does not start; a macro ends): no channel, a channel number below 1, the same channel
  twice, a preprocessing radius of 0 or less, a custom threshold that is no number, a missing 3D ImageJ Suite, and each
  method's impossible values (e.g. ridge width ≤ 0, sensitivity ≤ 0, maximum length below the minimum, kink angle
  outside 0–180°; spot diameter ≤ 0, scale ratio ≤ 1; Canny alpha ≤ 0; PHANSALKAR radius ≤ 0 or r = 0; FRACTION
  percentiles outside 0–100). In a dialog, a number field with a comma or a typo is refused.
- **Warnings before the run** (dialog with Continue / Cancel; macro: Log; repeated as WARNING in every report): Divide
  by Background (two texts: ridge, other methods), blurred twice, pre-blur not smaller than the rolling-ball radius,
  custom threshold 0, a custom expansion value of 0, the same hysteresis method twice, a binary style (intensities of
  the segmented channel meaningless).
- **Per image** (skipped, "This image was not processed - no output was written."): a channel number above the
  image's channels; expansion or FRACTION on an image too large for one Java array; voxels that are not a number for a
  method that refuses them (§3.13); pooled Canny 3D without memory; ridge: no threshold can be derived (signal range 0:
  add a pre-blur, raising the sensitivity does not help), the line contrast below twice the noise, the image smaller
  than the detector's filter, more lines per plane than the safety cap.
- **Per time step or plane** (image saved): a ridge time step whose thresholds are refused (time-step option on) is
  empty with an ERROR; a plane where the detector fails counts as empty with an ERROR.
- **Notes** (progress window or Log, and the report): a channel, time step or slice without signal is not segmented;
  mask voxels with original value 0 in "keep intensities" (choose a binary style); infinite voxels in the mask; the
  threshold removed everything, removed nothing, or made every voxel foreground; the input channel has no non-zero
  voxel (check the channel number); spot, ridge or expansion found nothing; the raw signal range below 15 × the noise
  (ridge, ridge seeds); no voxel size (in-focus, 3D, spots); Classic 2D with short pieces join or drop (standing
  cilia); ridge detection taking unusually long (45 s on one plane); more than 2^24 labels (numbers repeat); stack
  handling notes (§3.3); the 16-bit option without effect or falling back; 8-bit input with Divide by Background.

---

## 4. Finding good settings — the workflow

This follows how the CiliaQ developer optimises settings in the wiki tutorials (§9). The aim is to settle most
choices live in Fiji in minutes, and to use plugin runs only to compare a few finished candidates. `[wiki]` Ridge
detection and spot detection cannot be previewed in Fiji: for them, find the values as described in §3.6 and §3.7
and compare runs.

### Step 1 — Ask

Ask the questions in `00_START_HERE.md` §0 rule 3: microscope type, 2D, 3D or time-lapse, pixel size and z step,
which channel shows the cilia (and which the basal bodies), other stains, bit depth, and **what will be measured**
(`00_START_HERE.md` §4). Also find out:

- **Does the background sit at exactly 0 anywhere?** In Fiji, open `Analyze ▸ Histogram`, or hover the mouse over the
  background and read the value in the status bar. A zero background decides the output style (§1: use a binary
  style) and rules out Divide by Background (Step 3d).
- **How wide is a sharp cilium, in pixels?** Draw a line across one cilium, open `Analyze ▸ Plot Profile` and read the
  width at half height. This gives a scale for the radii. Measure it by hand: deriving it from an automatic threshold
  mask can be badly wrong when the threshold keeps background. `[measured]` For ridge detection, measure
  the width again after preprocessing (Step 3), because the detector sees the preprocessed image (§3.6). For basal
  bodies, measure the diameter of a typical one in its sharpest plane (§3.7).
- **Which pixel size?** The examples in §3.6 and §3.7 come from one ICC IF z-stack at 0.07 µm per pixel. At another
  pixel size, scale them first, as described after the ridge example (§3.6).
- **Low resolution?** At about 1 µm per pixel (e.g. tissue scans) a cilium is only 1–3 px wide and 2–15 px long and
  often breaks into pieces. **Upscaling 2–3× before the Preparator may help** (not tested; `Image ▸ Scale…`, bilinear
  or bicubic, all planes): it adds no information but gives the detectors more pixels across each cilium. Then adjust
  every pixel-based setting (radii, widths, diameters, minimum sizes) in the Preparator and CiliaQ, and check in
  `Image ▸ Properties…` that the pixel size was scaled too. Memory and run time grow with the pixel count (9× in 2D at
  3×). `[wiki]` `[guess]`

### Step 2 — Look at the image

Have the user extract the cilia channel (`Image ▸ Duplicate…`, choose the channel), make a maximum projection
(`Image ▸ Stacks ▸ Z Project…`, Max Intensity), and lower the displayed maximum in
`Image ▸ Adjust ▸ Brightness/Contrast` until dim cilia are visible. Then ask what they see. `[wiki]` Ask also what the
structures look like (thin lines, dots, objects that touch): this decides the method (Step 4). A dot in the projection
can be a cilium standing upright along z: check such dots in single planes or in a side view
(`Image ▸ Stacks ▸ Orthogonal Views`). `[developer]`

| what the user sees | challenge | usually helps |
|---|---|---|
| cell bodies, diffuse or out-of-focus background, debris in the channel | background structures | Subtract Background (Step 3b) |
| uneven brightness across the field | uneven background | Subtract Background; Divide by Background (Step 3d); a local threshold (§3.9) |
| some cilia much brighter than others, or bright bases and dim tips | heterogeneous intensity | small-radius Subtract Background; hysteresis; ridge detection; Canny 3D |
| gaps, dotted staining along a cilium | discontinuous staining | blur; hysteresis; ridge detection |
| grainy, noisy image; single bright pixels | noise | median filter (Step 3a); blur (a pre-blur if background removal is used) |
| cilia lying very close together or touching | fusion risk | ridge detection or expansion from ridge seeds (one label per cilium); with thresholds, avoid large blurs and Canny 3D; plan for editing |
| dots, e.g. basal bodies in their own channel | punctate structures | spot detection (§3.7) |
| one or a few extremely bright spots (aggregates, dirt) | threshold distortion (§7) | re-image, crop them out, or use a fixed threshold |

The rows come from the wiki tutorials `[wiki]`; the entries for ridge detection, spot detection, expansion and local
thresholds come from the method table in Step 4 `[developer]` `[measured]`.

### Step 3 — Test preprocessing live

Work on the projection, zoomed into the most difficult region, and use each Fiji command's **Preview** checkbox. Step
through values from too little to clearly too much, and describe what each does. Apply the chosen step before testing
the next one. `[wiki]` Test the median filter (step 1) first, then Subtract Background (step 3), then a blur, either
before background removal (pre-blur, step 2) or after it (additional blur, step 5); test Divide by Background (step 4)
only if needed, and leave out every step that is not needed. If you choose a pre-blur, apply it before Subtract
Background in the live test too, as the Preparator does (§2).

**For a data set, test the preprocessing on several images** (typical, dim, bright, crowded), not only on one: it
often decides whether one setting works for all of them. Aim for a preprocessing that makes the images more alike
(similar background and contrast of the cilia). `[developer]`

The Fiji commands below are the ones the Preparator runs, plane by plane: the same median filter, Gaussian blur and
Subtract Background (only the radius set, its other options off). `[code]` The Preparator applies them to each slice
and then thresholds a projection of the *processed* stack (with the default stack handling), so testing on a
projection is an approximation.

**For ridge and spot detection**, start from the preprocessing of their examples (§3.6, §3.7) and compare runs: ridge
detection needs a pre-blur (without one the channel is refused or nothing is found), and for spots the pre-blur
matters as much as the contrast. `[measured]`

**Starting radii from the cilium width w in pixels (Step 1)** `[wiki]`: median 1 only if the image is grainy (off
when cilia are only 1–3 px wide); pre-blur about w/3 to w/2; Subtract Background about 3 × w. For example, w = 5 px
gives median 1, pre-blur 2, background 15; w = 2 px gives pre-blur 0.5–1, background 6. Then refine with Preview.

**3a. Median filter** — `Process ▸ Filters ▸ Median…`, Preview on. A radius of 1 removes salt-and-pepper speckles
(single bright pixels) before the other steps without blurring edges. Use it when single bright pixels survive a blur,
not for smoothing. `[code]` For ridge detection and PHANSALKAR, the tests found which radius works (§3.6, §3.9).

**3b. Subtract Background** — `Process ▸ Subtract Background…`, Preview on.

- Objects wider than about twice the radius are removed; narrower ones stay. Start at about three times the width of a
  sharp cilium (e.g. 15 px for cilia 5 px wide), and less than half as wide as the broad bright structures to remove (e.g. cell bodies); lower it towards
  just above the width only while background or out-of-focus blur remains. `[wiki]`
- **Decrease the radius** to remove more background, out-of-focus blur, or to even out brightness *between* cilia. In
  the tutorials, 10 → 5 px removed more background while keeping all cilia, and 1 px left essentially only cilia in a
  tissue image. `[wiki]`
- **Increase the radius** if cilia become thinner, dimmer or break up.
- Values in practice range widely: 1–10 px in the wiki examples, 15 px in the ridge and spot examples at 0.07 µm per
  pixel (§3.6, §3.7), 50 px in a published protocol at 0.046 µm per pixel. Always choose by preview on the user's
  image. `[wiki]` `[measured]` `[paper]`
- Smaller radii raise the risk that a patchy cilium falls apart into fragments; a small blur after background removal
  reconnects it (3c). `[wiki]`
- If the answer to "are there other structures in the channel?" is no, background removal may not be needed at all.

**3c. Blur** — `Process ▸ Filters ▸ Gaussian Blur…`, Preview on; "Sigma (Radius)" corresponds to the Preparator
radius. `[code]`

- Try 0.5, 1, 2, then something clearly too large (e.g. 5) to see the range. In one tutorial, 0.5 px hardly closed
  gaps, 1–2 px connected the cilium and reduced noise, and 5 px blurred cilia away. `[wiki]`
- Blur widens the mask a little. That barely matters for length or for centreline and top-10 % intensity parameters;
  it slightly dilutes whole-cilium average intensity. `[wiki]`
- Blur also fuses cilia that lie close together, and it dims thin, dim cilia, exactly where the threshold has the
  least room.
- **Pre-blur (step 2) or additional blur (step 5)?** If background subtraction is used and the image is noisy, a
  pre-blur lets the background estimate work on a smoother image; a pre-blur of about a third to half of the
  cilium width is a reasonable start, and a pre-blur as large as the radius largely cancels the background subtraction.
  Otherwise use the additional blur, which smooths the image the threshold sees. Using both smooths twice; the plugin
  warns about it (§3.14). `[code]` `[release notes]`

**3d. Divide by Background** — consider it only if brightness varies strongly across the field or along cilia and
Subtract Background is not enough. Never use it on images whose background is (near) 0: the ratio becomes infinite or
not a number there (§3.13, §7). It works poorly on 8-bit images (a note says so). The result is a 32-bit ratio image,
so a custom threshold, the ridge sensitivity and the spot contrast must be found again in its units (§3.7, §5.4).
`[code]`

### Step 4 — Choose the method and test thresholds live

The shape of the structures (Step 2) decides first: lines, dots and touching objects have their own methods (table
below). For separated, evenly stained cilia, test the intensity thresholds live. On the preprocessed projection, open
`Image ▸ Adjust ▸ Threshold…`, tick **Dark background**, and step through the algorithms. These are the same
algorithms the Preparator offers. `[wiki]` On the same image, v0.2.1's automatic thresholds of the projection, per
slice and of 2D images equal this dialog's (§3.12). `[code]` Sort each algorithm into one of three groups:

- **inclusive**: it catches every cilium completely, but also some background;
- **strict**: it catches only cilia, but misses dim parts or dim cilia;
- **unusable**: e.g. it makes bright cilia into fat blobs, or misses most cilia. `[wiki]`

Then choose the method `[developer]` `[measured]`:

| structures, or result of the live test | method |
|---|---|
| one algorithm separates cilia and background well everywhere | that algorithm |
| no single algorithm works, but one is inclusive and one is strict | `HYSTERESIS threshold`, **low = the inclusive one, high = the strict one** (e.g. Triangle / Otsu or Li / Otsu in the tutorials; §3.4) `[wiki]` |
| thin lines that touch or cross, long flagella, or cilia that every threshold breaks into pieces | `RIDGE DETECTION (filaments)` (§3.6): one label per filament; touching filaments stay apart; for long filaments that cross, switch on the crossing rule (leave it off for cilia) |
| dots: basal bodies, centrosomes, centrioles | `SPOT DETECTION (LoG/DoG)` (§3.7) |
| touching objects that a threshold would merge | `EXPANSION from seeds (labels)` (§3.8) |
| cilia that differ in brightness across the field, when Subtract Background and hysteresis still miss the dim regions | `PHANSALKAR local threshold` or `LOCAL FRACTION` (§3.9); on a sparse, noisy ICC IF z-stack neither gave every cilium as one object: expect specks, consider joining in CiliaQ |
| unevenly labelled cilia that intensity methods, even hysteresis, break into pieces | `CANNY 3D` (§3.5) with the default pair Triangle / Otsu; at the default sigma 1, preprocess or raise sigma to 2. It detects unevenly labelled cilia more completely but produces wider masks (mostly in z) and fuses close neighbours more readily; for evenly stained cilia, intensity thresholds outline the cilium more precisely. Change the threshold pair first; alpha and sigma mainly change the mask width. Do not carry a hysteresis pair over unchecked: Li / Otsu fails with Canny 3D. `[paper]` `[wiki]` `[developer]` `[measured]` |
| a fixed threshold must apply to the whole data set, e.g. a reconstruction channel that may be empty in controls (automatic methods always find "foreground", even in empty images) | `CUSTOM threshold`, from background measurements: draw ROIs in background on several images, measure mean and SD, e.g. threshold = mean of means + 3 × mean SD. Only valid if acquisition was identical for all images. Least recommended, since it needs a lot of user supervision. `[wiki]` `[developer]` Alternative: run CiliaQ Preparator on several good images with signal; pick successful runs and take the average or median of the thresholds automatically determined and noted in the `_CQP.txt` files; apply that average or median value as custom threshold to the final data set also including empty or sparse images; like every fixed value, only without strong batch effects (fix per batch otherwise) `[measured]` `[developer]` |

On one ICC IF z-stack with 12 hand-traced cilia, ridge detection, hysteresis (Triangle low + Otsu high the most robust
pair), Canny 3D with preprocessing, and expansion from ridge seeds found every cilium as one object at some settings;
global thresholds, PHANSALKAR, FRACTION and LOCAL FRACTION did not (specks, broken or joined cilia). Preprocessing
decided more than the method's own settings. Only one test field: trends, not rules. `[measured]`

**Methods that cannot be previewed:** hysteresis, Canny 3D, ridge detection, spot detection and expansion cannot be
previewed in Fiji's Threshold dialog; test them by running the Preparator (Step 5). For hysteresis, the live test
still helps: the inclusive and the strict method found here are the low and the high. For the extent of expansion
from seeds, an inclusive method fits (Triangle in the tests, §3.8). Tune ridge and spot detection by comparing runs,
one setting at a time (e.g. half, the same and double the current sensitivity; the spot contrast in steps of about a
factor of 2, §3.7).

### Step 5 — Run 2–3 candidates

Run the Preparator on the **original, saved image** with the preprocessing from Step 3 and the method from Step 4.
Each candidate should differ from another in **one** setting, and the assistant should say what each one tests (e.g.
additional blur 1 vs. 2; hysteresis vs. Canny 3D; three ridge sensitivities). After each run, read its `_CQP.txt`
(§6.1): the thresholds it computed, and the warnings, notes and errors at its end.

**Stack handling** (`c1-stack`; not used by CUSTOM threshold, CANNY 3D, RIDGE, SPOT and PHANSALKAR, §3.3):
- For z-stacks use the maximum-intensity projection: it gives a better foreground/background ratio for small
  structures like cilia, and it is the recommended default. Use the stack histogram if the signal is uniform through
  z; it gives lower thresholds, because most voxels are background (§9, Example 5). `[paper]` `[wiki]` `[code]`
- `[apply a separate threshold for each slice]` (new in v0.2.1) suits stacks whose brightness changes strongly through
  z; for time-lapse images it pools each slice over all frames, unless every time step is thresholded independently.
  Hysteresis and expansion cannot use it: they take the stack histogram instead, with a note. `[code]`
- Use `[input image is no stack]` only for single planes: on a stack it takes the threshold from the first slice only
  (a note says so). `[code]`

**Time-lapse:** tick "Threshold every time step independently" only if brightness changes over time (e.g.
bleaching). It makes masks of different time points less comparable. `[wiki]` Every method follows it, also the ridge
thresholds and the spot minimum intensity (§3.2). `[code]` On synthetic time-lapses with a known truth `[measured]`:
with bleaching, thresholds per time step kept every cilium and its length, while one threshold for all frames lost
the fading cilia and shortened them. Without bleaching, fixed thresholds were as good or better. Per time step adapts
to each frame, so it can hide a real change of brightness over time: say so; a bleach correction before the
Preparator is the alternative. Linking the frames in CiliaQ:
`ciliaq/CILIAQ_v0.2.2.md` §2.6.

**Editing later?** Write `c1-duplicate` in the macro (in the dialog, keep "Include also an unsegmented copy of the
channel" ticked): the Editor needs the unsegmented copy. The Editor cannot edit label outputs (ridge detection,
expansion).

### Step 6 — Inspect

Viewing recipe for `_CQP.tif`: `Image ▸ Color ▸ Channels Tool…`, Composite; show only the segmented channel and its
unsegmented copy (their numbers are in `_CQP.txt`, "Channels in output image"); colour the segmented channel cyan and
the copy red (detected voxels then appear white, missed signal red); lower the maximum of the segmented channel in
Brightness/Contrast so all detected voxels are clearly visible. A maximum projection of the output gives an overview;
check single slices too, and **the whole image**, not only the region used for tuning. **Check side views (x–z) too**
(`Image ▸ Stacks ▸ Orthogonal Views`): Canny 3D and a too low hysteresis low threshold widen masks mostly in z.
`[wiki]`

Label and spot outputs look different `[code]`: ridge labels are centre lines, drawn about 3 px wide with *Estimate
width* off as in the example (§3.6), so red signal beside them is expected; judge whether each cilium has one line
along its whole length and whether touching cilia have lines of their own. Spot outputs are one voxel per spot (§1):
zoom in, and check that each basal body has one spot and the brightest ones not several (§3.7).

| what the user sees | meaning | what to change |
|---|---|---|
| cilia thinner than in the original, or broken | too strict | a more inclusive method; hysteresis (a more inclusive **low**); a larger Subtract Background radius; a small blur |
| background structures kept | too inclusive, or no background removal | a stricter method, or hysteresis (a stricter **high**); Subtract Background |
| dim cilia missing completely (hysteresis) | high threshold too strict | a more inclusive **high** |
| one cilium split into several pieces | gaps | blur; hysteresis; ridge detection `[measured]`; or join the pieces in CiliaQ v0.2.2 (*Increase range*, join gap; `ciliaq/CILIAQ_v0.2.2.md` §3.3) |
| neighbouring cilia merged | over-bridged | ridge detection or expansion from ridge seeds, read with CiliaQ's label mode (§3.6, §3.8) `[measured]`; with thresholds: a smaller blur; hysteresis: a stricter **low**; Canny 3D: lower sigma, alpha ≥ 5, or another method; the Editor (masks only) |
| bright cilia as fat blobs | inclusive threshold on very bright cilia | a stricter method; hysteresis |
| almost nothing kept | threshold near the maximum | check for bright particles (§7); a more inclusive method |
| everything kept | threshold at or below the background | check for a zero background (many automatic methods then give 0 and every voxel passes; use the third style, §3.10) and the hysteresis trap (§7) `[measured]` |
| one object fills a large part of the stack (Canny 3D) | low threshold too low on the edge strength | a stricter low method (e.g. Triangle instead of Li) |
| hollow cilia near the top or bottom of the stack (Canny 3D) | edge detection at the z border | usually fine: CiliaQ's blur before skeletonization fills them `[wiki]` |
| ridge: "found NO filaments" | sensitivity too high, wrong channel, or length limits | lower the sensitivity (steps of a factor of 3–10); check the channel and the minimum and maximum length (§3.6, §5.4) `[code]` `[guess]` |
| ridge: a thin second line beside each filament | defocused copies of the filament in other planes | the copy rule (§3.6) `[measured]` |
| ridge: crossing filaments fused into one object | crossing rule off, or a Subtract Background radius close to the filament width | the crossing rule (for long filaments; for cilia it keeps a cilium traced twice as two objects); a larger background radius (§3.6) `[measured]` |
| ridge: a few images take very long, or noise traced in nearly empty fields | thresholds derived from images with little or no signal | fixed thresholds for the data set (§3.6); skip images without signal before the run (`agents/AGENT_GUIDE.md` §4.1) `[measured]` |
| ridge: short traces or small rings on round bright dots | the dots are traced as rings | raise the minimum filament length (§3.6) `[measured]` |
| spots: several on one basal body | contrast or pre-blur too low, or diameter too small | raise the contrast, the pre-blur or the diameter (§3.7) `[measured]` |
| spots: dim basal bodies missed | contrast too high | lower it by about a factor of 2 (§3.7) `[measured]` |

### Step 7 — Decide, check on more images, stop

- Name the remaining trade-off and let the user choose the bias that suits the measurement (`00_START_HERE.md` §4).
  Example from the tutorials: hysteresis plus *adding* missed voxels in the Editor, or Canny 3D plus *removing* false
  positives. `[wiki]`
- Structures that even the user cannot classify can be kept and removed later: in the Editor (not for label outputs),
  or by excluding their IDs from CiliaQ results. `[wiki]`
- Compare the candidates also by their CiliaQ results, with one fixed CiliaQ setting (§6.3; label mode on only for
  label candidates).
- **Check the chosen setting on several images of the data set** before processing all of it, and then use one
  setting for the whole data set. `[wiki]` If it fails on some images, revisit the preprocessing (Step 3) before the
  thresholds. `[developer]`
- **Ridge detection on a data set:** tune the sensitivity on a few typical images, then pass the median of their `Sigma`,
  `Upper threshold` and `Lower threshold` for every image, and check the dimmest and the brightest image (§3.6). With
  the sensitivity alone, crowded or bright fields lost most cilia in the tests. `[measured]`
- **Spot detection on a data set:** the contrast is in pixel intensities and does not adapt to each image (§3.7), so
  check it on the dimmest images too. `[code]`
- Very heterogeneous regions in one image can be cropped into separate images and processed separately. `[wiki]`
- **Define first what a good result is for the measurement**, e.g. whole, separate filaments of the expected length
  (where a few clean ones per image are enough), or every filament however short, and judge candidates by that.
  More objects can mean more fragments, and a higher recall of short pieces may not help the question. `[measured]`
- **Tune on crops:** a region of about 500–600 px around a problem (all planes and channels kept, the voxel size
  set) runs in seconds, so settings can be compared quickly side by side; then confirm the choice on whole images,
  including a region with crossings or crowding. `[measured]`

---

## 5. Running the plugin

### 5.1 Dialog

`Plugins ▸ CiliaQ ▸ CiliaQ Preparator v0.2.1`. Every macro key in §3 corresponds to a dialog field. Most methods
open a second dialog for their own settings; every method dialog (hysteresis, Canny 3D, ridge, spot, expansion,
PHANSALKAR, FRACTION) has a **Help** button that opens its wiki page. After an update, a *What's new* dialog lists the
changes before the first dialog (dialog runs only); it comes back until *Do not show this again until the next
update* is ticked. `[code]`

### 5.2 Macro line

Open `File ▸ New ▸ Script…`, set the language to **IJ1 Macro**, paste, and press Run. Template — **write every
key**:

```javascript
open("/full/path/to/image.tif");
run("CiliaQ Preparator v0.2.1",
    "process=[active image in FIJI] " +
    "output=[save as filename + suffix 'CQP'] " +
    "number-format=[US (0.00...)] " +
    "segmentation-style=[Set intensities above thresholds to maximum possible intensity value (creates a binary image)] " +
    "channels=1 " +
    "c1-nr=3 " +
    "c1-duplicate " +
    "c1-preblur=2.000 " +
    "c1-subtract-bg=15.000 " +
    "c1-method=[HYSTERESIS threshold] c1-hyst-low=[Triangle] c1-hyst-high=[Otsu] " +
    "c1-stack=[apply threshold determined in a maximum-intensity-projection]");
```

This is the agent guide's template (`agents/AGENT_GUIDE.md` §3.1), run headless on the release code. The thresholds
are computed for each image; the radii are those of one test stack, so choose them for the user's images (§4). The
binary style keeps mask voxels whose original value is 0 (§1). In CiliaQ, measure intensities on the unsegmented
copy (channel 4 here) as channel A, not on the mask.

Other methods: replace the method keys of the template (`c1-method=… c1-hyst-low=… c1-hyst-high=…`) with these,
and its preprocessing keys where these give their own:

```
one threshold: "c1-method=[Otsu] " (or another of the 17 algorithms, §4 Step 4)
ridge (the example values of §3.6; find the user's own):
             "c1-median=1 c1-preblur=3 c1-subtract-bg=15 c1-method=[RIDGE DETECTION (filaments)] c1-ridge-width=12 c1-ridge-sensitivity=36 c1-ridge-min-length=10 c1-ridge-no-estimate-width c1-ridge-z=in-focus "
spot (the example values of §3.7; measure the diameter and the contrast):
             "c1-median=1 c1-preblur=5 c1-subtract-bg=15 c1-method=[SPOT DETECTION (LoG/DoG)] c1-spot-diameter=8 c1-spot-variation=1 c1-spot-contrast=150 "
expansion (ridge seeds; the ridge example values of §3.6):
             "c1-median=1 c1-preblur=3 c1-subtract-bg=15 c1-method=[EXPANSION from seeds (labels)] c1-exp-seeds=[Ridge detection - filaments (recommended for cilia)] c1-exp-low=[Triangle] c1-exp-min-piece=200 c1-exp-ridge-width=12 c1-exp-ridge-sensitivity=36 c1-exp-ridge-min-length=10 c1-exp-ridge-no-estimate-width c1-exp-ridge-z=in-focus "
Canny 3D:    "c1-method=[CANNY 3D] c1-canny-sigma=1.0 c1-canny-alpha=5.0 c1-canny-low=[Triangle] c1-canny-high=[Otsu] "
PHANSALKAR:  "c1-median=2 c1-preblur=2 c1-method=[PHANSALKAR local threshold] c1-phansalkar-radius=<px, larger than the cilia> "
FRACTION:    "c1-method=[FRACTION of intensity range] c1-fraction-f=0.05 c1-stack=[apply threshold determined in a maximum-intensity-projection] "
LOCAL:       "c1-method=[LOCAL FRACTION of intensity range] c1-fraction-f-local=0.20 c1-fraction-tile=64 c1-fraction-f=0.05 "
CUSTOM:      "c1-method=[CUSTOM threshold] c1-custom-thr=<value> " (measured on the user's images, §4 Step 4)
hysteresis, fixed values (replace the template's c1-hyst keys): "c1-hyst-low=[CUSTOM threshold] c1-hyst-low-thr=<low> c1-hyst-high=[CUSTOM threshold] c1-hyst-high-thr=<high> " (e.g. the medians of the thresholds in the _CQP.txt files of good runs)
```

For a second segmented channel (e.g. basal bodies with spot detection), set `channels=2` and add the same keys with
the prefix `c2-`.

**Worked pair: cilia and basal bodies in one run** `[measured]` (run headless on the release builds, 2026-12-14, on a
public ICC IF crop at 0.07 µm per pixel: raw channel 3 = cilia, raw channel 4 = basal bodies; scale the pixel values
to the user's pixel size, §3.6). Preparator:

```
process=[active image in FIJI] output=[save as filename + suffix 'CQP'] number-format=[US (0.00...)]
segmentation-style=[Set intensities above thresholds to maximum possible intensity value (creates a binary image)]
channels=2 c1-nr=3 c1-duplicate c1-median=1 c1-preblur=3 c1-subtract-bg=15 c1-method=[RIDGE DETECTION (filaments)]
c1-ridge-width=12 c1-ridge-sensitivity=36 c1-ridge-min-length=10 c1-ridge-no-estimate-width c1-ridge-z=in-focus
c2-nr=4 c2-duplicate c2-median=1 c2-preblur=5 c2-subtract-bg=15 c2-method=[SPOT DETECTION (LoG/DoG)]
c2-spot-diameter=8 c2-spot-variation=1 c2-spot-contrast=150
```

The channels shift, because each copy is inserted after its segmented channel (`_CQP.txt`, "Channels in output
image"): 1 = raw 1, 2 = raw 2, **3 = cilia labels**, 4 = cilia copy, **5 = basal-body spots**, 6 = basal-body copy.
The binary style gives a WARNING in the report that intensities of segmented channels are meaningless; for ridge and
spot channels it changes nothing (they hold labels and single voxels), so it can be ignored for them. CiliaQ v0.2.2 on
`<name>_CQP.tif`:

```
number-format=[US (0.00...)] reconstruction-channel=3 label-mode-cilia join-gap=0 measure-intensity-A channel-A=4
minimum-cilium-size=10 increase-range-cilia exclude=[cilia touching x or y or z borders] minimum-size-intensity=1
increase-range-intensity basal-stain-segmented channel-basal-stain=5 minimum-basal-body-size=1
assign=[each BB to closest cilium] max-bb-to-cilium-distance=2.0 remove=[nothing based on BB-cilia-linking]
skeleton gauss-xy=1.0 gauss-z=0.0 distance-curvature=1.0 smooth-skeleton
```

(For a time-lapse, add `tl-tracking=[linear assignment (frame-to-frame)] max-tracking-distance=5.0 max-frame-gap=0`;
to measure the basal-body stain too, add `measure-intensity-B channel-B=6`.) The basal-body distance of 2.0 µm
suited that stack; raise it to about 3 µm if basal bodies at the base of their cilia stay unassigned (the distance
is 3D, `ciliaq/CILIAQ_v0.2.2.md` §3.6). The agent guide's CiliaQ template uses the thickest-part z exclusion instead
of the x/y/z one used here (`agents/AGENT_GUIDE.md` §3.2). `remove=[nothing …]` keeps every cilium:
the default removes cilia without a basal body (and basal bodies without a cilium), which defeats the question "does each cilium have one?". Reading the
result (`<name>_CQP_CQ.txt`): a cilium has a basal body when its basal-body columns are filled; rows with empty cilium
columns are basal bodies without a cilium (centrosomes of cells without a cilium, or false spots).

### 5.3 Reusing a setting

- `settings=[/path/to/previous_CQP.txt]` applies a setting that worked to another image, or to a whole folder in a
  loop. Do not write such a file by hand. Since v0.2.1 the file also restores the number format.
- For batch processing and headless runs, see `agents/AGENT_GUIDE.md`. Skip `_CQP.tif` files in loops.

### 5.4 If the run fails

| what happens | likely reason | fix |
|---|---|---|
| `Unrecognized command: "CiliaQ Preparator v0.2.1"` | plugin not installed, or a different version | use the exact entry under `Plugins ▸ CiliaQ` |
| a setting seems ignored | a misspelt key (no warning) or a value not understood (warning) | compare the logged "options:" line and the report's settings with the macro; read the warnings in `_CQP.txt` |
| "… requires the 3D ImageJ Suite, which is not installed" (the run does not start) | hysteresis or Canny 3D without the suite | install it (*Help › Update…* › *Manage update sites*) and restart Fiji |
| one image of a batch has no `_CQP.tif`; the progress window or Log shows "This image was not processed - no output was written." | that image failed (e.g. no ridge threshold could be derived, a channel number above the image's channels, voxels that are not a number for a method that refuses them, too large for one array) | read the ERROR line |
| a ridge time step is empty with an ERROR (time-step option on) | its derived thresholds were refused (e.g. signal range 0, contrast below twice the noise); a time step with no signal at all gets a NOTE | check that time step; the image is still saved |
| a run with Huang and the 16-bit option takes very long | Huang on 65,536 bins | another method, or the option off |
| "A CiliaQ Preparator run is already in progress in this Fiji." | a second run while one works | wait, or use a second copy of Fiji |
| "… invalid entry, possibly a typo or a comma as decimal separator" | a dialog number with a comma | type numbers with a dot (macros accept a comma) |
| "… unsaved changes" / "… is not saved as a file" / "… file is an RGB" | the input image | save it as a file; use the multi-channel original |
| ridge: "no threshold can be derived, since at most 0.1 % of the channel's voxels lie above its median" | e.g. Subtract Background without a pre-blur | add a pre-blur (e.g. 2) or set sigma and thresholds; a higher sensitivity does not help |
| ridge: "the line contrast … is below twice the channel noise level" | sensitivity too low | raise it |
| ridge: "the image … is too small for sigma …" | a small crop or a large width | lower the width, or a larger image |
| ridge: "the raw signal range is only … times the noise" / "taking unusually long" / "produced … lines on plane …, above the safety cap" | thresholds follow the noise | set the thresholds by hand, raise the sensitivity, or leave the channel out |
| ridge: "found NO filaments" | sensitivity too high, wrong channel, length limits | lower the sensitivity; check the channel and the minimum and maximum length |
| ridge after Divide by Background: nothing found | the channel is in ratio units; voxels that are not a number read as 0 | prefer Subtract Background, or tune the sensitivity again |

### 5.5 Running and stopping

`[code]` `[measured]`

- Only one run at a time per Fiji; a second is refused with "A CiliaQ Preparator run is already in progress in this
  Fiji." Use a second copy of Fiji to run in parallel.
- Closing the progress window stops the run: the image in progress is finished and saved, the next images are not
  processed.
- Cancel in any dialog ends cleanly; nothing is recorded. In a macro, Esc or *Abort Macro* ends the run.
- At the end the bar says "analysis done!", "analysis done, but some notifications are available!" or "analysis done
  but some tasks failed (see notifications)!".
- Headless without macro options, the plugin logs "nothing to do".

### 5.6 Settings files of earlier versions

`[code]` `[measured]`

Files of v0.0.6 and later can be loaded. A file of an earlier version than v0.2.1 gives a note: thresholds per slice,
of the projection and of 2D images may differ (§3.12); do not merge the results with earlier ones. GUI: a dialog with
"Go on" and Cancel; macro: the Log; in both, the note is repeated in every image's report. CANNY 3D channels load with
"Threshold every time step independently" ticked (as earlier versions thresholded each time step); a CANNY 3D custom
threshold gets its own sentence (earlier versions did not apply it). Files before v0.2.1 do not record the time-step
option for hysteresis: the GUI asks in a "missing setting" dialog, a macro uses "off" with a warning. A file made with
another ImageJ version gives a Log note. Canny 3D files of v0.1.1 and older are converted, or refused where that
version's bug cannot be reproduced. Settings that did not exist in the file's version keep their defaults.

---

## 6. Reading the result

### 6.1 `_CQP.txt`

It records the settings that ran, the thresholds the plugin computed, the channel mapping, `Plug-in version`,
`ImageJ version` and, for hysteresis and Canny, the 3D ImageJ Suite version. New in v0.2.1:
- **"Warnings, notes and errors for this image"** — the last section before the footer lines (date, warranty,
  `Plug-in version:`, `ImageJ version:`, `3D ImageJ Suite version:`), one line per message, labeled: `WARNING` for the
  settings check before the run (the same in every image's report), then `NOTE` for this image's notifications
  (including macro values that were not understood) and `ERROR` for its errors. Read it first when a result looks odd.
- **Mask metrics per segmented channel:** total voxels, foreground voxels, foreground %, non-zero voxels in the input;
  "Segmented voxels with zero intensity: x of y" and, where present, "Segmented voxels that are infinite after
  preprocessing".
- A channel without signal: "Not segmented   every voxel has the same value after preprocessing (no signal)".
- For ridge detection: the signal range (median of tiles), the tiles, and the derived sigma and thresholds; for spot
  detection: the minimum spot contrast and the prominence it gives; for spots and FRACTION, per time step where
  chosen (spots: a table of time step, minimum spot intensity used, spots before and after z-consolidation).
- Per-slice thresholds: a table "Time step # / Slice # / Threshold"; PHANSALKAR: the normalisation range and the
  threshold range per slice.
- For CANNY 3D: the low and high threshold, one line "All timesteps:" when pooled, else one per time step. They
  apply to the **edge strength**, not to the intensities: do not compare them with intensity thresholds.
- For expansion with dark-line ridge seeds: "Threshold for the object extent" gives the channel's value (the one to
  type as a custom value), with a third field "(voxels at or below it are kept)".
- "Channels in output image:" also for an output without channel copies (each channel keeps its number,
  "(segmented)" marked); the label promotion line says when binary and spot channels keep 255 in a 16-bit output.
- An image of a multi-series file: "Image name: … series: n". An image that failed after it was saved: a short report
  "Processing of … FAILED after the image was saved".
- The number format of the run, so a settings file reproduces it.

### 6.2 What the threshold tells you

Compare it with the image's values: a threshold at or below the background level keeps nearly everything; one close
to the maximum keeps almost nothing. ImageJ's automatic thresholds use a 256-bin histogram (unless the 16-bit option
is on), so a few very bright voxels move them in large steps (§7, bright particles); reproduce with the same ImageJ
version. `[release notes]`
v0.2.1's thresholds per slice, of the projection and of 2D images equal those of ImageJ's Threshold dialog (*Image ›
Adjust › Threshold*, "Dark background"), so you can check them there. The 256 bins span the image's minimum to maximum
for 16- and 32-bit; 8-bit has one bin per value. Comparing versions: §3.12.

### 6.3 Compare runs; do not judge one run by an absolute number

There is no correct foreground fraction. Across 98 segmentations an expert rated as good, the fraction of the field
that was cilium varied by a factor of about 500, because fields differ in how many and how large their cilia are. What
does transfer is the **comparison of two runs on the same image**: against a good segmentation of the same field, an
over-segmented mask had more foreground in about 90 % of cases (median 2.5×), and an under-segmented mask less in
about 90 % (median 0.2×). Object count alone is unreliable, because over-segmentation both fuses neighbours and adds
specks. `[measured, internal data]`

`_CQP.txt` gives the foreground % of each segmented channel (§6.1). In ridge and spot channels the foreground is drawn
lines and single voxels (§1, §3.6), so there compare the objects in CiliaQ and look at the images instead. `[code]`

So: compare candidates, reason about their differences, and let the user's eyes decide which end is right. CiliaQ
v0.2.2 can then add a quantitative check. Run it with one fixed setting on every candidate (label mode on only for label
images), so that differences come from the segmentation only, and compare the number of cilia and of excluded cilia, the cilia without length, the
lengths and the branches (`ciliaq/CILIAQ_v0.2.2.md`). Count cilia from the header counts of `_CQ.txt`: cilia with
result rows = `of total #` − `# excluded:` − `# cilia excluded by the BB filter:` (`ciliaq/CILIAQ_v0.2.2.md` §4.2). Do
not count result rows: with segmented basal bodies, rows can also be basal bodies without a cilium. For ridge labels,
compare lengths, not volumes or whole-object intensities (§3.6). `[code]` `[measured]`

---

## 7. Traps

- **True zero background + "keep intensities"** — mask voxels with original value 0 are lost; use a binary style
  (the third style also keeps the zero background out of the mask). `[code]`
- **A macro without `c<n>-duplicate` / `c<n>-no-duplicate`** — no unsegmented copy (as before), with a message; the
  Editor then cannot be used. Write the key. `[code]`
- **Ridge width is measured in the preprocessed image** — a blur widens lines (§3.6). The spot diameter is measured
  on the original, in a basal body's sharpest plane (§3.7).
- **A batch of z-stacks with ridge detection by sensitivity only** — on crowded or bright fields most cilia are
  missed, while sparse ones look fine; fix sigma and thresholds for the data set (§3.6). `[measured]`
- **Spot contrast is in pixel intensities** — a value tuned on 16-bit images finds nothing on 8-bit ones (a note says so).
- **Divide by Background on a (near-)zero background** gives voxels that are not a number (0/0) or infinite (x/0).
  Plain thresholds and hysteresis: infinite voxels pass every threshold, so parts of the background become foreground
  (a note counts them). FRACTION, PHANSALKAR, spot detection, spot seeds, Canny 3D and dark ridge lines refuse the
  image. Bright ridge lines read them as 0 and find no lines there. A warning appears before the run; prefer Subtract
  Background (§3.13). `[code]`
- **Radii, widths and diameters are in pixels.** A setting tuned at one pixel size is wrong at another.
- **Huang with the 16-bit histogram** — about a minute per plane (dialog hint); Shanbhag can be slow too. `[measured]`
- **`[input image is no stack]` on a time-lapse** — keeps frame 1's threshold for all frames, with a note. `[code]`
- **An old macro with automatic thresholds** — runs with v0.2.1's thresholds without a note; do not merge its results
  with the old ones (§3.12).
- **Bright particles** — aggregates or dirt stretch the histogram of the automatic thresholds (§6.2), and most cilia
  vanish. Re-image, crop them out, or use a fixed threshold. `[wiki]` `[developer]` Ridge detection measures its
  signal range in tiles, so that one bright artefact does not move its thresholds (§3.6). `[code]`
- **Rescaled intensity scales** — in some exports (e.g. from image databases) most voxels are exactly 0 and the next
  value is far above 0. Every threshold between 0 and that value gives the same mask, so trying more threshold
  algorithms changes nothing; preprocessing and the choice of method matter instead. Spot it as a huge histogram spike
  at 0 with an empty gap above it. `[measured]`
- **Hysteresis on mostly-zero images** — the high-threshold algorithm can return 0; the result is then every voxel
  above 0, a plain threshold (§3.4; the note's own wording is inaccurate). Use custom values or other algorithms.
  `[release notes]` `[code]` `[measured]`

---

## 8. Further segmented channels

The Preparator can segment more than one channel (`channels=2`, keys `c2-…`; §3.2). Common uses:

- **Basal bodies** — for CiliaQ's basal-body detection (`ciliaq/CILIAQ_v0.2.2.md` §3.6). A basal body is a dot, not a
  line: give it its own settings, and do not copy the cilia settings with only the channel number changed. The dialog
  of the second channel starts with the first channel's settings: change method, preprocessing and copy.
  `[developer]` The method for dots is **`SPOT DETECTION (LoG/DoG)`** (§3.7): one voxel per basal body (CiliaQ
  v0.2.2: minimum basal-body size 1; CiliaQ v0.2.1 filters basal bodies by the minimum cilium size, so it drops
  one-voxel spots unless that is 1). Find the diameter and the contrast for the user's basal bodies as in §3.7. Keep a copy of the channel (`c<n>-duplicate`) to measure basal-body intensities. `[code]`
  `[developer]` With a threshold method, basal bodies typically need less blur than cilia and no gap bridging
  `[developer]`; spot detection, in contrast, worked best with a pre-blur of 5 in its test (§3.7) `[measured]`. A
  macro for cilia and basal bodies in one run is in §5.2.
- **A protein of interest** — to measure its overlap with cilia in CiliaQ. If some images may have no real signal
  (controls), segment the channel with a `CUSTOM threshold` determined from background (§4, Step 4), rather than
  relying on CiliaQ's "compared to background" parameters (`ciliaq/CILIAQ_v0.2.2.md` §5.2). `[wiki]` `[developer]`

**Label channels in CiliaQ** `[code]` `[measured]`: read ridge and expansion channels in CiliaQ v0.2.2 with label mode
(*Contains labels*). CiliaQ v0.2.1 reads them as masks: touching objects join and labels are read as intensities. In
time-lapses the labels are numbered anew in every time step: link with **linear assignment**, not "by label ID" and
not the classic connection. A label can be in pieces (3D T-junctions, ridge seeds with dim stretches): when CiliaQ notes
labels in several pieces, set its join gap (about 1 µm); otherwise keep 0. CiliaQ Editor v0.0.4 cannot edit label outputs. Without skeleton smoothing, CiliaQ's lengths of
ridge objects came out longer than traced by about 2 µm per cilium (short cilia up to 3–3.5×; order kept); v0.2.2's
skeleton smoothing reduces it: keep it on (dialog default; in a macro `smooth-skeleton`), and compare lengths only
within one setting, with care for very short cilia. For ridge masks keep CiliaQ's skeleton blur in z at 0 and in xy at 1–2 (the worked
pair in §5.2 uses 1; the ridge lines are already thin, and a z blur would smear the in-focus lines over the planes).
Volume, surface and whole-object intensities of ridge labels describe the drawn line (§3.6).

---

## 9. Worked cases from the wiki

Examples 1–4 are condensed from the developer's tutorials, made before ridge detection, spot detection and expansion
existed. Each links to the full page with images. What transfers is the way of working (§4), not the numbers.

**Example 1 — cilia on cultured cells.** Blurred background structures and large intensity differences within cilia.
Subtract Background 5 px removed the blurred background. In the live threshold test, Huang left cilia discontinuous,
Triangle made bright cilia into blobs, and Li worked best but still kept some background. Canny 3D at its defaults
plus Subtract Background 5 px detected all cilia evenly; masks hollow at the z borders were filled by CiliaQ's blur
before skeletonization (2.0); a few touching cilia had to be separated in the Editor. `[wiki]`
https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-find-an-appropriate-segmentation-method-for-my-data-sets%3F

**Example 2 — confocal stack of cilia in tissue.** Cilia brightness varied widely and overlapped with background
staining; Otsu on the raw projection kept background and missed cilia. Subtract Background with a decreasing radius
(5 → 1 px) removed the cell staining and evened out the cilia; a blur bridged gaps. Triangle was inclusive and Otsu
strict, so hysteresis Triangle / Otsu detected most cilia, some only sparsely. Canny 3D (with Subtract Background
only, since Canny 3D blurs itself) detected all cilia plus some background, and fused close cilia more. Conclusion:
choose the bias: hysteresis plus adding voxels in the Editor, or Canny 3D plus removing structures. `[wiki]`
https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-find-an-appropriate-segmentation-method-for-my-data-sets-%282%29%3F

**Example 3 — 3D culture with very variable intensity.** The user's setting (Subtract Background 10 px, blur 0.5 px,
RenyiEntropy on the projection) missed thin, dim cilia. Subtract Background 5 px removed more background while keeping
all cilia; a blur of 0.5 px hardly closed gaps, 1–2 px did, 5 px was far too much. Li was inclusive and Otsu strict,
so hysteresis Li / Otsu. Runs with blur 1 and 2 px were compared: 2 px lost one cilium, so 1 px was chosen. Structures
that could not be classified were kept for later removal. `[wiki]`
https://github.com/hansenjn/CiliaQ/wiki/Q&A:-Finding-better-segmentation-settings-%28Example-3%29

**Example 4 — widefield (non-confocal) 3D image.** Canny 3D at the default settings included out-of-focus blur, so
masks were wide and skeletons kinked. Subtract Background 5 px removed the out-of-focus signal (it removes objects
wider than about 10 px) and kept the sharp cilia; a 1 px blur after it (the additional blur, step 5) reconnected
patchy cilia. In CiliaQ, a larger minimum cilium size removed small spots. Skeletons then followed the cilia. `[wiki]`
https://github.com/hansenjn/CiliaQ/wiki/Q&A:-The-detected-ciliary-objects-%28_RP_3D.tif-file%29-are-much-wider-and-deformed-compared-to-how-I-see-the-cilia-in-the-image%3F-Why%3F

Where cilia touched (Examples 1 and 2) or broke into pieces, v0.2.1 adds ridge detection and expansion from ridge
seeds as candidates to compare (§4, Step 4). For off-focus blur (Example 4), the wiki page now also has an update for
v0.2.1: choose the Subtract Background radius from the cilium width (start at about 3× the width, lower it towards
just above the width while blur remains; small radii lose dim parts and can fuse crossing cilia), ridge detection with
*2D in-focus plane*, and the copy rule where the blurred image lies beside the cilium. `[wiki]`

**Example 5 — one stack, every threshold setting varied (method pages; measured with v0.2.0 in November 2026, the
thresholds of the projection rerun with the v0.2.1 release code in December 2026).** An ICC IF image of cilia,
2048 × 2048 px, 14 planes, 0.07 µm per pixel, 0.70 µm between planes; preprocessing in all runs: pre-blur 2, Subtract
Background 15; MIP stack handling unless stated; binary output; objects counted 26-connected, for the whole field.
`[wiki]` `[measured]`

The table gives the v0.2.1 numbers; those of v0.2.0 (projection thresholds one bin lower, §3.12) are in
`preparator/PREPARATOR_v0.2.0.md` §9.

| run | thresholds | objects | what it looked like |
|---|---|---|---|
| Triangle alone | 985 | 172 | cilia at full width plus over 150 specks |
| Otsu alone | 4803 | 22 | no specks; cilia thin; the cilium with a dim middle in two pieces |
| hysteresis Triangle / Otsu (default) | 985 / 4803 | 15 | full width, no specks |
| hysteresis, low 400 (too low) | 400 / 4803 | 14 | masks much wider than the cilia, most visibly in x–z; a speck merges with a cilium |
| hysteresis, low 2000 (too high) | 2000 / 4803 | 16 | masks shrink to the brightest parts; the dim-middle cilium breaks in two |
| hysteresis, high 1500 (too low) | 985 / 1500 | 52 | background specks kept |
| hysteresis, high 10000 (too high) | 985 / 10000 | 8 | dim cilia gone completely |
| hysteresis, high 20000 | 985 / 20000 | 3 | only the brightest objects; kept objects unchanged in size |
| hysteresis, stack histogram | 739 / 3571 | 19 | lower thresholds (most voxels are background) |
| hysteresis Otsu / Triangle (inverted) | 4803 / 985 | 171 | the note "not below the high threshold"; about Triangle alone (172): everything above the high value |
| Canny 3D defaults (Triangle / Otsu, sigma 1, alpha 5) | edge strength | 18 | cilia whole plus a few specks; **1.7× the volume of the hysteresis masks, mostly in z** |
| Canny 3D Li / Otsu | edge strength | 1 | one object holding 23 % of all voxels of the stack |
| Canny 3D Otsu / MaxEntropy (too strict) | edge strength | 13 | a dim cilium lost; the dim-middle cilium in two |
| Canny 3D alpha 1 / 2 / 5 / 10 | – | 17 / 17 / 18 / 18 | alpha 1: 1.75× the volume of alpha 5, mostly in z; 2: 1.2×; 10 = 5 |
| Canny 3D sigma 0.5 / 1 / 2 / 4 | – | 20 / 18 / 17 / 14 | 0.5 ≈ 1 (the pre-blur had already smoothed); 2 wider; 4 much wider, a speck joins a cilium |

What transfers: the direction of each change, not the numbers. Hysteresis: low = width, high = which objects; the
high never thins a kept object. Canny 3D: the threshold pair decides the objects, alpha and sigma the width.

Method pages with measured examples (they describe the newest version and may since have changed):
- Hysteresis threshold: https://github.com/hansenjn/CiliaQ/wiki/Hysteresis-threshold-in-CiliaQ-Preparator
- Canny 3D: https://github.com/hansenjn/CiliaQ/wiki/Canny-3D-in-CiliaQ-Preparator
- Ridge detection: https://github.com/hansenjn/CiliaQ/wiki/Ridge-detection-in-CiliaQ-Preparator
- Spot detection: https://github.com/hansenjn/CiliaQ/wiki/Spot-detection-in-CiliaQ-Preparator
- Expansion from seeds: https://github.com/hansenjn/CiliaQ/wiki/Expansion-from-seeds-in-CiliaQ-Preparator
- PHANSALKAR: https://github.com/hansenjn/CiliaQ/wiki/Phansalkar-local-threshold-in-CiliaQ-Preparator
- FRACTION: https://github.com/hansenjn/CiliaQ/wiki/Fraction-thresholds-in-CiliaQ-Preparator
- Macros: https://github.com/hansenjn/CiliaQ/wiki/Macros-in-CiliaQ-Preparator

---

## 10. Not covered here

- CiliaQ's settings and results: `ciliaq/CILIAQ_v0.2.2.md` (label mode for ridge and expansion outputs).
- Manual correction: `editor/EDITOR_v0.0.4.md`.
- Running headless or in batch by an agent: `agents/AGENT_GUIDE.md`.
- Preparator v0.2.0 and older: `preparator/PREPARATOR_v0.2.0.md`.
- The written tutorial for users, with screenshots of every dialog:
  https://github.com/hansenjn/CiliaQ/wiki/Tutorial-CiliaQ-Preparator (point beginners to it).
- How the automatic threshold methods work (Triangle, Otsu, MinError explained on one image; all 17 compared; images
  with few or no cilia; zero backgrounds; the 16-bit option):
  https://github.com/hansenjn/CiliaQ/wiki/Intensity-thresholds-in-CiliaQ-Preparator
