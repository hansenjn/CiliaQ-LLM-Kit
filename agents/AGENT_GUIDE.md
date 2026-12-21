# Agent guide — running CiliaQ tools yourself

**Kit version:** 0.0.3 · **Last updated:** December 2026
**For:** Claude Code and other agents that can run shell commands on the user's computer.
**Covers:** CiliaQ Preparator v0.2.1 (and v0.2.0) · CiliaQ v0.2.2 (static and time-lapse; older: v0.2.1 static
only) · CiliaQ Editor v0.0.4 (not runnable)

Read `00_START_HERE.md` and the tool files first. This file adds only what changes when you can
execute things. All rules of the kit still apply.

---

## 0. Rules for agents

1. **What you may run:** CiliaQ Preparator v0.2.1 (or v0.2.0, with the keys and template of
   `preparator/PREPARATOR_v0.2.0.md` §5.2; the templates here are for v0.2.1) by macro or script, in the GUI or
   headless `[release notes]`; CiliaQ v0.2.2 by macro or script, for static and time-lapse images `[release notes]` `[code]`
   (older CiliaQ v0.2.1: static 2D/3D images only; v0.1.7: dialog only). **Never try to run the CiliaQ Editor** —
   it is interactive only. `[code]`
2. **Never modify, move or delete the user's original data.** Work on copies (§1).
3. **Nothing leaves the machine.** Do not upload, post or send images, results, metadata or anything else, including
   feedback to the kit authors; you may only draft feedback for the user to send (§8). Opening an image yourself
   (e.g. reading a PNG or TIFF) sends it to your model provider: do not view images or overviews unless the user
   agrees; make them for the user to open. Text outputs (`_CQP.txt`, `_CQ.txt`, logs) hold no pixel data and you may
   read them; they also reach your model provider and contain file names and results, so ask first if the user calls
   these confidential. Put no file, folder or sample names and no results into web searches. A working folder
   inside a cloud-synced folder (Dropbox, OneDrive, iCloud, Google Drive) uploads what is written there: ask before
   using one. In an online sandbox, files the user uploads are already with the provider: say so before they
   upload. The only exception to "nothing leaves the machine" is another machine that the user provides for the
   run (§4.1).
4. **Ask before** installing or updating Fiji, plugins or update sites, changing Fiji's memory, and before long
   batch runs: time one image first, estimate the total, and ask before anything over about 10 minutes.
5. **The user judges segmentation quality.** You can compute numbers and make overview images;
   you cannot decide on your own that a mask is correct. Show, explain, and let the user choose.
6. **Follow the tool files' workflow:** few candidates, one change at a time, the same settings for
   the whole dataset, exact option spellings.
7. **Keep a run log** (§4) so every result can be traced to the exact command that produced it.

---

## 1. Data safety

Both plugins write their outputs **next to the input file**, and some options overwrite existing
files. `[code]` Therefore:

- Copy the images you work on into a separate working folder (e.g. `ciliaq_work/<date>/`) and run
  everything there. Never point the plugins at the original folder.
- Prefer the date options in output names when comparing settings (`output=[save as filename +
  suffix 'CQP' + date]` in the Preparator, `include-date` in CiliaQ).
- In Preparator folder loops, skip every file whose name contains `_CQ`; otherwise a re-run produces
  `_CQP_CQP.tif`. In CiliaQ loops, take the `.tif` files whose name contains `_CQP` and skip those containing `_CQ_`
  (CiliaQ's own outputs). Skip folders whose name contains `_CQ` (CiliaQ's time-lapse folders, also dated). Dated names: Preparator `<name>_CQP_<yyMMdd_HHmmss>`, CiliaQ
  `<input>_CQ_<yyMMdd_HHmmss>.txt` (likewise `s.txt`, `l.txt`, `_log.txt`); series of one file: `<name>_s<n>_CQP`.
  `[release notes]` `[code]`
- Check free disk space before every run. The plugins write uncompressed TIFFs: `_CQP.tif` holds the original
  channels, the segmented channels and the copies, so it can be far larger than a compressed input (a 13 MB file
  of 2048 × 2048 px, 4 channels and 14 planes gave 0.7 GB with cilia and basal bodies segmented, each with a copy), and each CiliaQ run adds a `_CQ_RP.tif` of about the
  same size and a `_CQ_SKL.tif`. Delete the image outputs of candidates no longer needed, with the user's
  agreement. `[measured]`

---

## 2. Setup checks

Do these once and report the result to the user.

- **Find Fiji and its launcher.** There are two kinds of launcher, and they need different
  headless commands (§3). Some installations have both. Ask the user if you cannot find Fiji.
  - new launcher (current Fiji downloads): `Fiji.app/fiji-linux-x64`,
    `Fiji.app/fiji-windows-x64.exe` (run it through `Fiji.app/fiji.bat` so the call waits for the
    run to finish), `Fiji.app/Contents/MacOS/fiji-macos-arm64` or `-x64`;
  - old launcher: `Fiji.app/ImageJ-linux64`, `Fiji.app/ImageJ-win64.exe`,
    `Fiji.app/Contents/MacOS/ImageJ-macosx`.
- **Check the plugins.** Look in `Fiji.app/plugins/` (and subfolders) for the CiliaQ jars and note
  their versions. The menu command names contain the version (`CiliaQ Preparator v0.2.1`,
  `CiliaQ v0.2.2`); a macro naming a different version does not run. `[release notes]` `[code]`
  This macro prints the installed CiliaQ commands, also headless. Two entries for one tool mean two
  versions are installed. `[measured]`

  ```javascript
  List.setCommands;
  keys = split(List.getList, "\n");
  for (i = 0; i < keys.length; i++) {
    k = substring(keys[i], 0, indexOf(keys[i], "="));
    if (indexOf(k, "CiliaQ") >= 0) print(k);
  }
  ```

- **Hysteresis and Canny 3D need the 3D ImageJ Suite** (look for `mcib3d` jars). Without it,
  hysteresis and Canny 3D are refused; every other method works. Installing it needs the user's consent (rule 4).
  `[code]`
- **One version, one run per Fiji.** Do not run a CiliaQ plugin if two versions of it are
  installed: tell the user which jars are there and let them remove one (rule 4). Do not run several plugin instances in the same Fiji, since they can interfere; to
  parallelize, start several Fiji instances with one run each. `[developer]`
- **Read the image metadata** with a small macro before proposing settings:

  ```javascript
  open("/path/to/ciliaq_work/image.tif");
  getDimensions(w, h, channels, slices, frames);
  getPixelSize(unit, pw, ph, pd);
  print("size " + w + "x" + h + "  channels " + channels + "  slices " + slices + "  frames " + frames);
  print("bit depth " + bitDepth() + "  pixel " + pw + " x " + ph + " x " + pd + " " + unit);
  close("*");
  eval("script", "System.exit(0);");
  ```

Also check how many voxels of the cilia channel are exactly 0 and how many distinct values it has (e.g. with
`getHistogram`, or numpy): most voxels at 0 or only a few hundred values in a 16-bit image mean a true zero
background or rescaled intensities (`preparator/PREPARATOR_v0.2.1.md` §1 and §7); use the binary output style then.

Check that slices and frames are not swapped (common after file conversions): compare with what the user expects
(number of planes, number of time points). If they are swapped, fix them with `Image ▸ Hyperstacks ▸ Re-order
Hyperstack…` (or `Image ▸ Properties…`) and save before the Preparator; otherwise CiliaQ analyses a z-stack as a
time-lapse, or a time-lapse as one 3D object, without a warning.

Frames > 1 means time-lapse: run CiliaQ v0.2.2 (not v0.2.1) and choose the connection (`ciliaq/CILIAQ_v0.2.2.md`
§2.6); for label images of the Preparator use `tl-tracking=[linear assignment (frame-to-frame)]`. `[code]` In the
Preparator, add `c1-separate-timesteps` only for bleaching or brightness drift (`preparator/PREPARATOR_v0.2.1.md` §4
Step 5). A unit of
"pixel" means the image is not calibrated — ask the user for pixel size and z step, and **never run CiliaQ on an
uncalibrated image**: lengths and distances are then in pixels, and CiliaQ v0.2.1 and older gave 3× too long skeleton
lengths (`VERSIONS.md` §2). `[code]` `[measured]` Calibrate the working copy before the Preparator (ridge and spot
detection on stacks need the voxel size too): `setVoxelSize(pw, ph, pd, "micron"); saveAs("Tiff", "/path/to/ciliaq_work/image.tif");`,
and fix swapped slices and frames in the same step (`Stack.setDimensions(c, z, t)`). CiliaQ's `re-calibrate`
affects CiliaQ only. For files with several series (.lif, .czi, .nd2), the simplest route is to open each series
with the Bio-Formats Importer and save it as a TIFF in the working folder. If the pixel width differs from the height, tell the user before
running: CiliaQ v0.2.2 uses the width for both (with a note); v0.2.1 gave other skeleton results than with square
pixels (`ciliaq/CILIAQ_v0.2.1.md` §8). `[code]` `[measured]`

---

## 3. Running headless

```bash
# new launcher (fiji-linux-x64, fiji-windows-x64.exe, fiji-macos-…)
<Fiji launcher> --headless /path/to/run.ijm
# old launcher (ImageJ-linux64, ImageJ-win64.exe, ImageJ-macosx)
<Fiji launcher> --headless --console -macro /path/to/run.ijm
```

- **Test the command with a one-line macro first** (`print("hello");`) and check that `hello`
  appears in the output. The wrong form fails quietly: the old launcher without `-macro` does
  nothing and exits with code 0; the new launcher with `-macro` stops with "Macro or script not
  found". `[measured]`
- An argument, e.g. a folder, goes after the macro path in both forms; the macro reads it with
  `getArgument()`. `[measured]`
- **End every macro with `eval("script", "System.exit(0);");`** — the Fiji JVM does not reliably
  exit on its own in headless mode. `[release notes]`
- **Judge success by the files, not the exit code.** A run worked when its outputs are newer than the run's start
  (note it in the run log), `_CQP.txt` has no "Processing of … FAILED" and no ERROR line, `_CQ.txt` exists, and
  `_CQ_log.txt` (if written) has no ERROR. Without the date option a failed rerun leaves the old files in place;
  CiliaQ writes `_CQ.txt` also for an image without cilia, and only `_CQ_log.txt` for an image it skips. `[code]`
- The ImageJ log, `print` output and macro errors arrive on stdout; save them next to the results.
- Use a timeout. Large 3D stacks, Canny 3D and skeletonization can take minutes per image. A macro that stops on an
  error never reaches `System.exit`: the timeout ends it. Count a timeout as a failure and read the log, and treat
  any `is not valid. Valid values are` line as a failed run, whatever files were written.
- On Windows, use forward slashes in macro paths.
- A Python wrapper and a folder-batch macro for the Preparator are in the Preparator v0.2.0
  release notes: https://github.com/hansenjn/CiliaQ_Preparator/releases/tag/v0.2.0. They use the
  old launcher form; change the command for a new launcher, and the command name for v0.2.1. Write `c1-duplicate`
  in their option lines: without a copy key v0.2.1 writes no copy, and CiliaQ's channel numbers shift.
- Scripts (Groovy, Python) can call both plugins, e.g. `IJ.run(imp, "CiliaQ v0.2.2", options)` on an image the script
  opened from disk. `[code]`

### 3.1 Preparator, one image

A template for a first run: cilia in image channel 3 of a z-stack, hysteresis threshold with Triangle low and Otsu
high, and an unsegmented copy kept for intensity measurements. The two thresholds are computed anew for every image,
so only the preprocessing radii depend on the images (for data sets with empty or sparse fields, fix the thresholds
instead: §4). The radii here (pre-blur 2, Subtract Background 15 px) suited
one ICC IF z-stack at 0.07 µm per pixel: choose them for the user's images (`preparator/PREPARATOR_v0.2.1.md` §4,
Step 3; scale them with the pixel size, §3.6).

```javascript
open("/path/to/ciliaq_work/image.tif");
run("CiliaQ Preparator v0.2.1",
    "process=[active image in FIJI] " +
    "output=[save as filename + suffix 'CQP'] " +
    "number-format=[US (0.00...)] " +
    "segmentation-style=[Set intensities above thresholds to maximum possible intensity value (creates a binary image)] " +
    "channels=1 c1-nr=3 c1-duplicate " +
    "c1-preblur=2.000 c1-subtract-bg=15.000 " +
    "c1-method=[HYSTERESIS threshold] c1-hyst-low=[Triangle] c1-hyst-high=[Otsu] " +
    "c1-stack=[apply threshold determined in a maximum-intensity-projection]");
close("*");
eval("script", "System.exit(0);");
```

The output channel 3 is a mask; channel 4 is the unsegmented copy. The binary style keeps mask voxels whose original
value is 0: in the test stack, 35 % of the mask voxels were exactly 0 in the raw data, and *keep intensities* would
have dropped them (a NOTE says so). Hysteresis needs the 3D ImageJ Suite (§2). Write every key you mean (a misspelt
key such as `c1-mehtod` keeps its default without a warning; compare the report's settings with what you meant) and
include `c1-duplicate`. Read the notes at the end of `_CQP.txt`. On the public test stack this line ran headless on
the v0.2.1 release code (thresholds 985 / 4803, 15 objects in CiliaQ), with only the binary style's WARNING (§5).
See `preparator/PREPARATOR_v0.2.1.md` §3.4, §4 and §5. `[measured]` `[code]`

The automatic thresholds can fail on sparse stacks whose background is mostly exactly 0: on one of three test
stacks this template found no cilium (one bright blob was kept). If hysteresis finds nothing, only blobs, or broken
cilia, compare with the ridge variant. `[measured]`

**Variant for cilia that touch or cross: ridge detection** (one label per cilium, §3.6 of the Preparator file).
Replace the preprocessing, method and stack lines (ridge detection does not use the stack handling) by these
example values of the same stack; the width and the sensitivity
in particular must be found for the user's images:

```javascript
    "c1-median=1.000 c1-preblur=3.000 c1-subtract-bg=15.000 " +
    "c1-method=[RIDGE DETECTION (filaments)] " +
    "c1-ridge-width=12 c1-ridge-sensitivity=36 c1-ridge-min-length=10 " +
    "c1-ridge-no-estimate-width c1-ridge-z=in-focus");
```

Channel 3 is then a label image (one value per cilium). This variant ran headless on the same stack too (16 objects:
the 12 traced cilia and short traces of round dots), with only the binary style's WARNING. On two other stacks with
few cilia and many round dots the same values traced mostly rings and short pieces (35 and 41 objects for about 8
and 6 cilia): raise the minimum length (e.g. 20) or compare with hysteresis, and count cilia by eye. `[measured]`

### 3.2 CiliaQ on the Preparator output

```javascript
open("/path/to/ciliaq_work/image_CQP.tif");
run("CiliaQ v0.2.2",
    "number-format=[US (0.00...)] " +
    "reconstruction-channel=3 join-gap=0 " +
    "measure-intensity-A channel-A=4 " +
    "minimum-cilium-size=10 increase-range-cilia " +
    "exclude=[cilia touching x or y borders or whose thickest part is located at the z border] " +
    "minimum-size-intensity=1 increase-range-intensity " +
    "skeleton gauss-xy=2.000000 gauss-z=0.000000 distance-curvature=1.000000 smooth-skeleton " +
    "tl-tracking=[classic pixel-based frame connection] max-tracking-distance=5.00 max-frame-gap=0");
close("*");
eval("script", "System.exit(0);");
```

**For the ridge variant** (a label image): add `label-mode-cilia`, use `gauss-xy=1.000000` (the drawn lines are thin
already) and `tl-tracking=[linear assignment (frame-to-frame)]` (needed for label time-lapses), and keep
`join-gap=0` unless CiliaQ notes labels in several pieces (then about 1 µm). `[code]`

- Channel numbers refer to `_CQP.tif`: the segmented channel keeps the original position, the
  unsegmented copy follows it, and later channels shift by one. Read the mapping from `_CQP.txt`.
  `[code]`
- **Label mode** (`label-mode-cilia`) for label images of ridge detection or expansion from seeds; leave it out for
  masks of the threshold methods. `[code]`
- **Exclusion:** the template excludes cilia touching the x/y borders and those whose thickest part lies in the first
  or last plane (`ciliaq/CILIAQ_v0.2.2.md` §2.3). The dialog's default, `[cilia touching x or y or z borders]`, also
  drops every cilium that only touches the first or last plane: on two of three test stacks it dropped clear cilia
  lying on the lowest planes (3 of 5 and 4 of 10 objects), and on one of them the template's option kept all but one.
  Read `# excluded:` in `_CQ.txt` and show the user which cilia were excluded. `[measured]`
- **All CiliaQ flags are off unless written**, including those that are on in the dialog (`smooth-skeleton`,
  `measure-intensity-A`, …). A missing or misspelt flag gives no note. `[code]`
- **A missing value key takes its default** (v0.2.1 stopped the run); the image's notes name it (`_CQ_log.txt`, or the
  console headless). A wrong choice value stops an ImageJ macro, but a script runs on with the default. `[code]`
- Add `save-3D-whole-image` for the 3D overviews (`_CQ_RP_3D.png`, `_CQ_SKL_3D.png`). They are written headless
  too, but need much memory: on two stacks of 2048 × 2048 px and 14 planes, Fiji with 5 GB ran out of memory there,
  after the result tables; `_CQ_log.txt` was missing although `_CQ.txt` names it, and the exit code was 0. Add them
  only when the user asks for them and Fiji has ample memory: they always add processing time, and they help the
  user, not the agent. `[measured]` `[developer]`
- This macro ran headless on the v0.2.2 release code on the output of §3.1, then with the dialog's exclusion (15
  objects, 4 touching the z borders, so 11 result rows), with one expected note: channel 3 is a binary mask, so its own intensity columns are constant (measure
  intensities in channel A, the copy). With the ridge changes, on the ridge variant's output: no note, 16 result rows.
  `[measured]`
- See `ciliaq/CILIAQ_v0.2.2.md` §2 and §4.
- **Cilia and basal bodies in one run:** the worked pair in `preparator/PREPARATOR_v0.2.1.md` §5.2. Set `remove=`
  deliberately: the default drops every cilium in an image where no basal body is found.
- **2D images (one frame):** use `c1-stack=[input image is no stack]` in the Preparator and `exclude=[cilia
  touching x or y borders]` in CiliaQ; with the z-stack keys both give a note. For 2D time-lapses keep
  `c1-stack=[apply threshold determined in a maximum-intensity-projection]`: *input image is no stack* would apply
  frame 1's threshold to every frame (`preparator/PREPARATOR_v0.2.1.md` §3.3).
- **Out of memory:** no output and `OutOfMemoryError` in the log, or ImageJ's message `<Out of memory>` … `Memory &
  Threads` after a partial output, with exit code 0; count both as failed runs. Check the free memory; raising Fiji's memory
  changes the installation (ask first, rule 4).

---

## 4. The experiment loop

1. **Ask and look** (`preparator/PREPARATOR_v0.2.1.md` §4, Steps 1–2). You can compute facts — size, bit depth,
   calibration, whether the background contains exact zeros — but what the image *shows* comes from
   the user.
2. **Propose up to three candidates**, each differing from another in one setting, and say what
   each tests. Get the user's agreement before running.
3. **Run the Preparator** on copies. Collect each `_CQP.txt` and the log; note the computed
   threshold(s) and every note and warning at the end of the report (v0.2.1) and in the log (inverted hysteresis
   thresholds, stack-handling mismatch, `unknown value … using …`, refusals). An image that fails before it is saved
   has no `_CQP.txt`: then the log holds the error.
4. **Run CiliaQ with one fixed setting** on all candidates, so differences come from the
   segmentation only. Between a mask candidate (threshold methods) and a label candidate (ridge, expansion) label
   mode must differ (on for labels, off for masks); keep everything else the same for the comparison, gauss-xy
   included, and say so. Run the chosen candidate afterwards with its own values (§3.2).
5. **Summarise the numbers per candidate:** foreground fraction of the segmented channel (threshold methods only; for ridge and spot channels compare
   CiliaQ objects and the images), number of
   cilia and excluded cilia, cilia without length, median length, branches, and the notes in `_CQ_log.txt`. In
   CiliaQ v0.2.2, cilia with result rows = `of total #` − `# excluded:` − `# cilia excluded by the BB filter:`
   (`ciliaq/CILIAQ_v0.2.2.md` §4.2; in v0.2.1 `of total #:` is 0 without basal-body segmentation, so count rows of
   `_CQs.txt` there). Compare candidates with each other; there is no correct absolute value
   (`preparator/PREPARATOR_v0.2.1.md` §6.3).
6. **Make images for the user to judge** — e.g. a maximum projection of the raw cilia channel next
   to the segmented channel for each candidate, saved as PNG in the working folder — and tell them
   which files to open. Point out where candidates differ.
7. **Let the user decide**, change one thing, repeat. When a setting is chosen, test it on several
   further images before a batch run.

**Several images, one setting: choose the preprocessing on several images.** For a data set, the preprocessing
often decides whether one setting works across the images. Test it on typical, dim, bright and crowded images of
the data set, not only on the most difficult region of one image (`preparator/PREPARATOR_v0.2.1.md` §4 Step 3), and
aim for a preprocessing that makes the images more alike (similar background and contrast of the cilia), so that one
threshold or ridge setting fits them all. `[developer]`

**Data sets with empty or sparse fields: fix the values that adapt to each image** `[measured]` `[developer]`.
Automatic thresholds and the ridge thresholds follow each image's brightness. In an image with few or no cilia they
fall towards the background, so noise is segmented (and ridge detection can run for an hour on one image). Therefore:
tune on several well-stained, typical images; read the computed values from their `_CQP.txt` (the automatic
threshold or thresholds, or the ridge `Sigma`, `Upper threshold` and `Lower threshold`); take the median, and pass it as
a fixed value to every image (`CUSTOM threshold`, custom hysteresis values, or all three of `c1-ridge-sigma`,
`c1-ridge-upper` and `c1-ridge-lower` (a partial set is ignored, with a warning); `preparator/PREPARATOR_v0.2.1.md` §3.6 and §4 Step 4). This works only when all images were stained
and acquired the same way (protocol, microscope, objective, laser power or exposure, gain, pixel size, bit depth) and
show no strong batch effects. Compare typical images of each batch (plate, slide, day) first; if their brightness
differs much, fix values per batch or keep the adaptive method, and tell the user. Check the fixed value on the
dimmest, the brightest and an empty image.

**Run log** (e.g. `ciliaq_work/<date>/RUNLOG.md`), one row per run:

| run | start time | tool + version | launcher command | input | exact option string | thresholds / key numbers | warnings | outputs |
|---|---|---|---|---|---|---|---|---|

### 4.1 Large data sets (thousands of images) `[measured]`

What helped when one setting was run on thousands of z-stacks, headless, on a shared server. Run on another machine
only when the user provides it and asks; never copy data there yourself.

- **Screen the images before segmenting.** Percentiles of each channel over all voxels are cheap to compute. When
  the brightest 0.1 % of the segmented channel lie only a few noise units above the background (noise estimated from
  the lower percentiles), the image has nothing to segment: skip it and record why. Check the maximum too, so fields
  with only a few bright filaments (which cover less than 0.1 % of the voxels) are kept. Show the user images from
  both sides of the cut-off before fixing it.
- **Fix the settings that adapt to each image** for the whole data set, above all the ridge thresholds
  (`preparator/PREPARATOR_v0.2.1.md` §3.6): images with little signal otherwise get thresholds at the noise level.
  See §4 (empty or sparse fields), including the check for batch effects: per batch where batches differ.
- **Choose on a sample that covers the batches** (plates, slides, days), picked from the screening statistics, and
  include weak and borderline images; one image per batch is not enough.
- **One image per Java process, with a time limit.** Starting Java and a plain headless ImageJ costs a few seconds,
  small against minutes of processing, and keeps failures apart: an image that hangs or traces noise is stopped,
  recorded as timed out, and the batch goes on. Batching several images into one process saves little and loses this.
- **Throughput:** limit parallel Fiji processes by memory as well as by cores: processes × Fiji memory must stay
  below the free memory. Start with one or two, measure images per hour, load and memory, and ask the user before
  using more on their own computer; more processes than cores gain nothing.
- **Make the run resumable** (a marker file per finished image, written last) and keep one summary row per image with
  its status, times and key numbers.
- **Check the health of every run first** (failures, timeouts, run-time outliers), then its results.

---

## 5. Known pitfalls

- **Preparator v0.2.1 macro keys:** flags may be bare or `=true` / `=false`; choice values match ignoring case and as
  a unique part, with an `unknown value for …` warning when nothing matches; `settings=` ignores the other
  segmentation keys and names them in a warning. A misspelt key (e.g. `c1-mehtod`) keeps its default without a
  warning: compare the logged `options:` line and the report's settings with what you meant. (v0.2.0: bare flags
  only, case-sensitive values; an unknown value gives only an `unknown value for` line in the Log, no warning
  in the report.) `[code]`
- **Log strings to check after every run** (`grep`): Preparator `unknown value for`, `needs a value`, `is not
  understood`, `these keys were not read`, `contradict each other`, `could not read`, `This image was not processed`, `FAILED`,
  `must be given`, `neither '`, `must be changed before the run can start`,
  and the `WARNING` / `NOTE` / `ERROR` lines at the end of `_CQP.txt`; CiliaQ `defaults were used`, `not numbers`,
  `is not valid. Valid values are`, `must be numbers of 0 or more`, `ERROR`, `Out of memory`, `no image open`, `could not determine the output path`,
  `is no image`, `Unrecognized command` (the last four come before the image is opened: console only, no file), and
  every line of `<name>_CQP_CQ_log.txt`. `[code]`
- **The binary style's WARNING:** with the binary segmentation style (as in the templates of §3.1), every report
  warns that intensities of segmented channels are meaningless, and CiliaQ notes that the mask channel holds a single
  value. Both are expected: measure intensities in the unsegmented copy (channel A in §3.2). For ridge, expansion and
  spot channels the style changes nothing (they hold labels and single voxels). `[code]` `[measured]`
- **Label images need label mode in CiliaQ v0.2.2** (`label-mode-cilia`), and Preparator label time-lapses need
  `tl-tracking=[linear assignment (frame-to-frame)]`, never "by label ID" (labels are numbered anew in every frame).
  `[code]` `[developer]`
- **CiliaQ v0.2.2 macros:** a missing flag is never named (without `smooth-skeleton`, lengths are close to those of v0.2.1, with the
  exceptions in `ciliaq/CILIAQ_v0.2.2.md` §4.3, and still not to be pooled with them, §5.4);
  a negative join gap switches joining off with only a Log line; from a script a wrong choice value runs on with the
  default. `[code]`
- **Uncalibrated images:** CiliaQ v0.2.1 and older give 3× too long skeleton lengths and wrong orientation, bending
  and profiles (`VERSIONS.md` §2). In v0.2.2 the values are right but in pixels, and settings loaded from a file keep
  their distances as numbers (a 2 µm basal-body distance becomes 2 px). Calibrate with the real pixel size and z step
  first; check `Calibration [<unit>/px]` in the settings block of `_CQ.txt`. `[code]` `[measured]`
- **Older versions, when reproducing:** Canny 3D `Custom Value` is not applied in Preparator v0.2.0; CiliaQ v0.2.1
  has normalised profiles of 0, ignores `minimum-basal-body-size`, converts basal-body z with the pixel width and
  stops on an image without basal bodies (`ciliaq/CILIAQ_v0.2.1.md` §8, `VERSIONS.md` §5); CiliaQ v0.1.7 filters
  "Minimum size (A/B)" above 1 only in the first frame. `[code]` `[measured]`
- **Version-specific command names:** after an upgrade, update every `run("… vX.Y.Z", …)`, but only to a version
  this kit covers; otherwise stop and tell the user (`00_START_HERE.md` §0 rule 2). Never change versions in the
  middle of a data set.
- **Repeated runs overwrite outputs** unless the date options are used.
- **One run per Fiji:** a second Preparator run is refused while one runs; closing the progress window stops before
  the next image (the current image finishes and is written). `[code]` `[measured]`
- **Do not write `_CQP.txt` files by hand** to pass settings; use the macro keys, or
  `settings=[…]` with a file the Preparator wrote. `[release notes]`

---

## 6. Reporting back

After each round, tell the user:

- what ran — the exact option strings and versions;
- what was compared and what differs, with the numbers;
- which files to open and what to look for;
- what you are unsure about, and what you need from them.

Do not present a setting as validated because the numbers look plausible. Only the user's
inspection of the images can confirm it.

---

## 7. Not covered yet

- A packaged skill or an MCP server; this guide is the basis for both.

---

## 8. Feedback on the kit

At the end of a longer session, or when the user asks, offer to draft a short feedback report for
the kit authors. **Never send, post or upload it yourself** (§0 rule 3): save it in the working
folder (e.g. `ciliaq_work/<date>/KIT_FEEDBACK.md`) and let the user read, edit and send it.

Include:
- the kit release, your assistant and model, and the Fiji, ImageJ and plugin versions;
- where the kit was wrong, unclear or incomplete: file and section, what it says, and what actually
  happened (exact messages and option strings from the run log);
- what kind of images were analysed (microscope, 2D/3D, pixel size, z step), which settings were
  tried, which the user chose, and why;
- anything the user wants to add.

Leave out images, file and folder names, sample names and result values unless the user explicitly
asks to include them. Mark what you inferred, as opposed to what you observed in a run.

Tell the user where to send it: experiences to the feedback thread in CiliaQ Discussions
(https://github.com/hansenjn/CiliaQ/discussions/22, public), errors in the kit to
https://github.com/hansenjn/CiliaQ-LLM-Kit/issues, anything touching unpublished work or otherwise
confidential can be discussed directly with the kit author by e-mail to jan.hansen [at] scilifelab.se.