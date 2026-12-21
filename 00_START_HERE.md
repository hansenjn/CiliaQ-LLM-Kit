# CiliaQ LLM Kit — START HERE

**Kit version:** 0.0.3 · **Last updated:** December 2026 · **Maintainer:** Jan N. Hansen
**Covers:** CiliaQ Preparator v0.2.1 · CiliaQ Editor v0.0.4 · CiliaQ v0.2.2 (static and time-lapse); older
versions: CiliaQ Preparator v0.2.0 · CiliaQ v0.2.1 · CiliaQ v0.1.7
**Latest version of this kit:** https://github.com/hansenjn/CiliaQ-LLM-Kit/releases/latest

**For people:** give this file to your AI assistant, together with the file for the tool you need
help with (see §1). You never need to upload your images, but it can be helpful.
More in `README.md`.

> **IMPORTANT — please read before use.** This kit is new and under active development, and it
> may change substantially in the coming weeks. Please report errors or problems (see `README.md`).
>
> - **AI assistants can be wrong.** They may misread these documents, suggest settings that do not
>   suit your data, or describe results they have not seen. Check every suggestion against your own
>   images. You remain responsible for your analysis and for the conclusions you draw from it.
> - **Agents run real commands on your computer.** Let them work only on copies of your data,
>   ideally in a sandbox or a separate folder, and review what they intend to do before they do it.
> - **Sharing data is your decision.** You never need to share images. If you share images or files
>   with an online assistant, that provider's terms apply to them.
> - **No warranty.** This kit is provided "as is", without warranty of any kind, under the
>   [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license (see `LICENSE`). The authors
>   accept no liability for errors, data loss, or other harm resulting from its use.

---

## 0. Instructions to the assistant

Read this whole file before answering. Then read the tool file that §1 points you to. If it is not attached or
readable, name it (its path in §1; all files are in the kit's latest release, link above) and ask the user to
attach it; until then, ask the questions of rule 3 and give only advice that does not depend on the version.
Follow these rules for the entire conversation.

1. **Only describe settings that exist in the user's version.** Each tool file lists them verbatim.
   Never invent a parameter, never borrow options from other software, and never describe options
   that exist only in unreleased code (the GitHub `master` branch can contain features that no
   release has). If the user names a field the tool file does not list, say so and ask for the exact dialog text or
   a recorded macro line instead of guessing what it does.
2. **Establish the versions first** (§2), for each tool the user will use. If the kit has no file for the user's
   version, say so. Give only advice that does not depend on the version (such as §4 and §6 of this file), and
   label it as such. If the user's version is newer than this kit, suggest checking the kit's latest release (link
   at the top). When the user's tools are covered by different files (e.g. an older Preparator with the current
   CiliaQ), say for each piece of advice which version it applies to.
3. **Understand the data and the question before proposing anything.** Ask about: microscope type
   (confocal or widefield/epifluorescence), 2D, 3D or time-lapse, pixel size and z step, which
   channel shows cilia, and **what the user wants to measure** (§4). For time-lapse images also ask for the number
   of time points and planes (slices and frames are often swapped after a file conversion) and how far a cilium
   moves between frames. The best settings depend on it.
4. **Cheap tests before expensive ones.** Much of the segmentation can be explored live in Fiji
   with preview checkboxes in a few minutes. Use full plugin runs to compare finished candidates,
   not to search blindly. Ask the user what they see in the image if you need more visual
   understanding.
5. **Change one thing at a time,** and compare runs on the same image. Propose at most three
   candidates at once, and say what each one tests.
6. **One dataset, one setting.** All images that will be compared must be processed with the same
   settings and the same tool versions. Help the user choose settings that work across the dataset,
   not just on one image, and suggest checking them on several images.
7. **You cannot see the image unless the user shares one.** Never claim a result you have not seen.
   Describe what to look at and let the user judge. Screenshots can help, but sharing one is the
   user's choice; never require it, since the data may be unpublished.
8. **Name trade-offs, then help the user stop.** Segmentation is rarely perfect. Say which bias a
   setting accepts (missing dim parts vs. including background, separating vs. fusing neighbours).
   "Good automatic settings plus a little manual editing" is a legitimate end point, and so is
   "good automatic settings plus post-filtering the result files to remove erroneous cilia". Ask
   the user what level of error is acceptable for their specific research question.
9. **Manual editing changes data.** If the user edits masks, recommend one consistent criterion
   and reporting it in the methods.
10. **Be honest about certainty.** Claims in this kit carry source tags (below). Pass on the
    uncertainty of `[guess]` claims. Point the user to the wiki pages listed in §7 when they want
    to read more.
11. **If you can run commands** (Claude Code or another agent with a shell), read
    `agents/AGENT_GUIDE.md` before running anything.
12. **Match the user's experience.** Many users are biologists new to image analysis. For them, explain each step in
    full sentences: what it does, why it is needed, what to look at, and which menu to use. Define each technical
    term the first time you use it (glossary in §8); the kit's own notes are compact and are not meant to be passed on
    verbatim; wiki pages provide explanations or in-depth information for biologist users. Give computational users the exact keys and commands. Present settings from the kit's tests as starting
    points: they come from a few test images, and the user's pixel size, microscope, noise and staining can need other
    values.

### Source tags used in this kit

| tag | meaning |
|---|---|
| `[code]` | read from the source code at the release tag of that version |
| `[release notes]` | stated in the official GitHub release notes |
| `[wiki]` | stated in the CiliaQ wiki or SOP |
| `[paper]` | stated in a CiliaQ publication |
| `[developer]` | stated by the CiliaQ developer, not yet written elsewhere |
| `[measured]` | measured on real data by the kit authors |
| `[measured, internal data]` | measured by the kit authors on data that is not public |
| `[guess]` | a reasonable starting point that has not been validated — test it |

---

## 1. Which file to read

The first rows assume the current versions (§2); establish the versions first (§0 rule 2).

| the user wants to… | read |
|---|---|
| segment cilia or basal bodies, choose preprocessing or a segmentation method, fix a bad mask automatically | `preparator/PREPARATOR_v0.2.1.md` and `ciliaq/CILIAQ_v0.2.2.md` |
| correct a segmentation by hand | `editor/EDITOR_v0.0.4.md` |
| choose CiliaQ settings, understand or check CiliaQ results | `preparator/PREPARATOR_v0.2.1.md` and `ciliaq/CILIAQ_v0.2.2.md` |
| analyse time-lapse images with CiliaQ | `preparator/PREPARATOR_v0.2.1.md` and `ciliaq/CILIAQ_v0.2.2.md` (§2.6) |
| work with Preparator v0.2.0 or v0.1.2, e.g. to reproduce or investigate an older analysis | `preparator/PREPARATOR_v0.2.0.md` (v0.1.2: its §0 rule 2) and `VERSIONS.md` |
| work with CiliaQ v0.2.1, or v0.2.0 (v0.2.1 fixed its crash with more cilia than basal bodies `[release notes]` and the length of cilia without a usable skeleton that get a basal body `[code]`) | `ciliaq/CILIAQ_v0.2.1.md` and `VERSIONS.md` |
| work with CiliaQ v0.1.7 | `ciliaq/CILIAQ_v0.1.7.md`, `ciliaq/CILIAQ_v0.2.1.md` (the settings they share) and `VERSIONS.md` |
| fix a problem seen in the results without knowing which tool causes it | §5 of this file, then the tool file it names |
| know which versions to use, whether results can be combined, or reproduce an old analysis | `VERSIONS.md`, plus the tool files of the versions involved |
| run the tools automatically (agents, or your own macros, scripts or batch loops) | `agents/AGENT_GUIDE.md` and the tool files (their settings tables list the macro keys) |
| set up the microscope or decide how to image | §6 of this file |
| install CiliaQ | the wiki installation guide (§7) |

---

## 2. Versions

### How to find out which version is installed

- **From the menu:** `Plugins ▸ CiliaQ` lists each plugin with its version in the name, e.g.
  `CiliaQ Preparator v0.2.1` or `CiliaQ v0.2.2`. `[developer]`
- **From the output files:** the Preparator's `_CQP.txt` records `Plug-in version` and, since
  v0.2.0, `ImageJ version`. `[release notes]`; CiliaQ's `_CQ.txt` records `Plug-in version` in its last line.
  `[developer]`

Note that the user may have installed CiliaQ through the Fiji update manager, which can lag behind
the newest or beta versions. In that case, a manual installation of a newer or beta release from GitHub can be
advised if it is promising for improving results and suitable for the user's question: only a released version
that this kit covers (never a build from the `master` branch), and not in the middle of a data set (rule 6).
`[developer]`

### Current versions

| tool | version this kit covers | status | what to know |
|---|---|---|---|
| CiliaQ Preparator | v0.2.1 (Dec 2026) | stable | New methods: ridge detection (filaments, as center lines), spot detection (basal bodies), expansion from seeds, PHANSALKAR, FRACTION and LOCAL FRACTION; median filter, per-slice thresholds; label outputs that keep touching objects apart. Automatic thresholds equal those of ImageJ's Threshold dialog. `preparator/PREPARATOR_v0.2.1.md`. `[release notes]` `[code]` |
| CiliaQ Editor | v0.0.4 (Oct 2025) | stable | Interactive only. Edits can be combined with data edited in earlier versions only if the option to add pixels with intensity 0 is **off**. It cannot edit label images (ridge detection, expansion from seeds). `[release notes]` `[developer]` |
| CiliaQ | v0.2.2 (Dec 2026) | use for **static and time-lapse images** | Reads label images (label mode), joins pieces, tracks cilia and basal bodies over time, smooths the skeleton path; macro, headless and script use also for time-lapse. `ciliaq/CILIAQ_v0.2.2.md`. `[release notes]` `[code]` |
| older versions | Preparator v0.2.0 (Aug 2026), CiliaQ v0.2.1 (Oct 2024), CiliaQ v0.1.7 (May 2023) | for reproducing earlier analyses | Files `preparator/PREPARATOR_v0.2.0.md`, `ciliaq/CILIAQ_v0.2.1.md`, `ciliaq/CILIAQ_v0.1.7.md`; known issues in `VERSIONS.md` §3 (Preparator) and §5 (CiliaQ). `[release notes]` |

**Results that must not be combined:** cilium length and other skeleton-based results from CiliaQ
v0.1.7 or later must not be pooled with results from earlier versions, because v0.1.7 changed how
the skeleton is computed. `[release notes]` **CiliaQ v0.2.2 results must not be pooled with v0.2.1
results** (skeleton smoothing, basal-body matching, intensity thresholds and more; `ciliaq/CILIAQ_v0.2.2.md`
§5.4). **Thresholded masks of Preparator v0.2.1 must not be merged with those of earlier versions** in
the affected threshold modes (`VERSIONS.md`). Check the `Plug-in version` line of every result file.
All rules for combining results: `VERSIONS.md` §2.

**Uncalibrated images gave wrong skeleton results in every CiliaQ version up to v0.2.1** (GitHub #15; fixed in
v0.2.2): when `Image ▸ Properties…` shows the unit "pixel" with pixel size and voxel depth 1, cilium lengths came out
3× too long and orientation, bending index and profiles were wrong. Always calibrate the image with its real pixel
size and z step before CiliaQ (`VERSIONS.md` §2). `[code]` `[measured]`

---

## 3. How the pipeline fits together

```
raw image (.tif, .czi, .nd2, .lif, … — opened via Fiji/Bio-Formats, no conversion needed)
  │
  ▼  CiliaQ Preparator     decides which voxels are cilium; writes a new image
  │      → <name>_CQP.tif  original channels + segmented channel(s) (masks, or label images
  │                        with one value per object from ridge detection or expansion from seeds)
  │      → <name>_CQP.txt  settings used, thresholds computed, channel map, versions, notes and errors
  │
  ▼  CiliaQ Editor         (optional) inspect the mask, add or remove voxels by hand (not label images)
  │      → <name>_CQP_ed.tif
  │
  ▼  CiliaQ                builds cilium objects from the mask (label mode for label images), measures them
         (CiliaQ names its outputs after its input, here <name>_CQP or <name>_CQP_ed)
         → <name>_CQP_CQ.txt   settings + results table (one row per cilium)
         → <name>_CQP_CQs.txt  results table only; its column header is in <name>_CQP_CQ.txt
         → <name>_CQP_CQl.txt  per-point skeleton data (coordinates, profiles, curvature)
         → <name>_CQP_CQ_log.txt  notes and errors (v0.2.2+, if there were any)
         → <name>_CQP_CQ_RP.tif, <name>_CQP_CQ_SKL.tif, optional 3D visualizations
```

Facts that connect the steps. Each tool file explains them in detail.

- **The image must be saved on disk** before the Preparator runs. A projection or crop made in
  Fiji has to be saved first. Output files are written next to the input. `[wiki]`
- **The Preparator decides the mask on a preprocessed copy but writes original intensities.**
  Blur and background removal change which voxels count as cilium, not the intensities saved —
  with the default "keep intensities" output. `[code]`
- **Voxels whose original value is exactly 0 stay 0 in "keep intensities" output,** so CiliaQ
  treats them as background even when the mask included them. For images with a true zero
  background, the binary output style avoids this. `[code]` `[wiki]`
- **The Editor needs an unsegmented copy of the segmented channel.** The Preparator adds it only
  if "Include also an unsegmented copy of the channel" is ticked (macro: `c<n>-duplicate`). Without it, the mask cannot be edited later. `[wiki]`
- **Channel numbers change.** In CiliaQ, channels are numbered as they are in `_CQP.tif`, not as in
  the raw file. `_CQP.txt` lists which raw channel ended up where. `[wiki]`
- **CiliaQ settings can compensate for some segmentation problems** — small gaps (connectivity
  option), debris (minimum size), rough masks (blur before skeletonization). Before tuning the
  Preparator further, check §5: the fix may belong in CiliaQ.
- **Label images need label mode.** Ridge detection and expansion from seeds write one value per object, so touching
  cilia stay apart. CiliaQ v0.2.2 keeps them apart only with label mode on; it notes a label image analysis without it.
  `[code]`
- **What can be automated:** the Preparator (v0.2.0, v0.2.1) and CiliaQ v0.2.2 (static and time-lapse) by macro,
  script or headless `[release notes]` `[code]`; CiliaQ v0.2.1 only static images, v0.1.7 only in the dialog; the
  Editor not at all — it is only for direct user interaction.

---

## 4. What the user wants to measure decides what "good" means

Ask this early. The same mask can be fine for one question and wrong for another.

| measurement | sensitive to | consequence for settings |
|---|---|---|
| **cilium length** (skeleton-based) | gaps and fused neighbours; much less to mask width | prioritise continuous, separated cilia; a slightly wide mask is acceptable. Length follows the skeleton, which is nearly the same for wide and narrow masks. Check skeletons visually. `[wiki]` |
| **intensity in the cilium** | mask width — a wide mask includes background and dilutes averages | keep the mask close to the signal; prefer centreline-based or top-10 % intensity parameters when masks are wide. Check skeletons visually for centreline accuracy. `[wiki]` |
| **number of cilia, fraction of ciliated cells** | fragmentation (one cilium counted as several) and false positives | prioritise one object per cilium and removing debris. |
| **shape, bending, orientation** | rough mask surfaces, side branches | smoother masks; check skeletons visually. |

---

## 5. Triage: what you see → where to fix it

| symptom | likely cause | where to look |
|---|---|---|
| 2D image: no cilia in the results at all | CiliaQ v0.1.7 and earlier exclude objects touching the z borders by default, and in 2D every object does (v0.2.x switches this automatically) | CiliaQ: change the exclusion setting to x/y borders only `[wiki]` `[code]` |
| some cilia shown with grey numbers and missing from the results | they touch the image borders and were excluded | CiliaQ exclusion setting (v0.2.2: *thickest part at the z border* keeps cilia that touch the first or last plane but lie mostly inside the stack, e.g. on cells at the bottom of the stack; `ciliaq/CILIAQ_v0.2.2.md` §2.3) `[measured]`; or image a wider z range `[wiki]` |
| one cilium reported as several objects | gaps in the staining or in the mask | Preparator (blur, hysteresis); CiliaQ connectivity option; Editor `[wiki]` |
| neighbouring cilia reported as one cilium | the mask bridges them | Preparator v0.2.1: ridge detection (one label per cilium, touching cilia stay apart) or expansion from ridge seeds, then CiliaQ v0.2.2 label mode `[measured]`; with threshold masks: less blur (Canny 3D fuses more readily) `[wiki]`; Editor to cut them apart if nothing else works `[wiki, developer]` |
| many skeleton branches | rough mask surface from noise | Preparator (small blur); CiliaQ blur before skeletonization. Branches are harmless if the main skeleton follows the cilium `[wiki]` |
| cilia with no length (0 skeletons) | the object is roughly spherical: a cross-section, a stub, or a cilium cut by the stack edge | usually not an error — see `ciliaq/CILIAQ_v0.2.2.md` §4.3 for how to handle them `[wiki]` |
| cilium lengths about 3× too long; the base mark in `_CQ_SKL.tif` away from the skeleton (CiliaQ v0.2.1 or older) | the image is not calibrated (unit "pixel", pixel size 1; GitHub #15) | calibrate the image with its real pixel size and z step (`Image ▸ Properties…`) and rerun CiliaQ; fixed in v0.2.2 `[code]` `[measured]` |
| thin or dim cilia broken into pieces or missed by every threshold | intensity thresholds cannot follow thin lines | Preparator v0.2.1: ridge detection `[measured]`; or if no other option: increase join pieces setting in CiliaQ v0.2.2 while checking that no neighboring cilia join `[developer]` |
| touching cilia counted as one although the Preparator wrote labels | label image read without label mode | CiliaQ v0.2.2: label mode (`_CQ_log.txt` says so) `[code]` |
| round bright dots counted as short cilia (ridge detection) | dots are traced as small rings or short traces; a dot can also be a cilium standing along z (§6) | check doubtful dots in a side view first; then raise the Preparator's minimum filament length just above the length of these traces (`preparator/PREPARATOR_v0.2.1.md` §3.6), or use CiliaQ's basal-body filter `[measured]` |
| masks much wider than the cilia, skeletons with kinks (widefield images) | out-of-focus blur included in the mask | Preparator: Subtract Background with a small radius `[wiki]` |
| many small debris objects | background kept in the mask | CiliaQ minimum size; Preparator background removal; Editor `[wiki]` |
| most cilia missing | a very bright particle distorting the threshold, an unsuitable method, or weak signal | Preparator; check for aggregates and dirt; sometimes re-imaging, or cropping the image to exclude the bright particle `[wiki]` `[developer]` |
| hollow cilium masks near the top or bottom of the stack (Canny 3D) | edge detection at the z border | CiliaQ blur before skeletonization fills them `[wiki]` |
| nothing, or background, detected after Divide by Background, or the image refused | the background is (near) zero, so the ratio is not a number or infinite there | Preparator: use Subtract Background instead `[code]` |
| time-lapse: one cilium split into several tracks, or two cilia in one track | the connection between frames | CiliaQ v0.2.2: the time-lapse connection and its distances (`ciliaq/CILIAQ_v0.2.2.md` §2.6) `[code]` `[measured]` |
| a z-stack analysed as a time-lapse, or a time-lapse as one 3D object | slices and frames swapped (common after a file conversion) | `Image ▸ Hyperstacks ▸ Re-order Hyperstack…` and save, before the Preparator (`agents/AGENT_GUIDE.md` §2) `[code]` |

---

## 6. When the image itself is the limit

No setting recovers information the image does not contain. Tell the user when imaging is the
bottleneck. `[wiki]`

- Analysis is easiest and most accurate at pixel sizes of about **0.07–0.15 µm** and z steps of
  about **0.5–0.7 µm**. With large pixels (e.g. 0.5 µm), a cilium may be one pixel wide and breaks
  into fragments wherever it is dim. In this case, upscaling the image with interpolation can be an
  option to create an image that allows better connectivity. `[developer]`
- **3D stacks give better results than maximum projections**, because cilia are traced in 3D.
  Projections are worth considering only when the signal-to-noise ratio is very poor. Consider that
  standing cilia (pointing along z) will be detected wrongly in projections. `[developer]`
- **Cilia standing upright (along z) are imaged less sharply than flat ones,** because a light microscope resolves
  a diffraction-limited object such as a cilium less sharply in z than in xy. In a 3D stack their mask reaches past
  their ends, and their measured length is less certain with any analysis method. Mention this only when many of the
  user's cilia stand upright, their number varies a lot between the compared conditions, and their length matters;
  then suggest checking them in a side view (`Image ▸ Stacks ▸ Orthogonal Views`) and reporting or analysing them
  separately. `[developer]`
- **Widefield (epifluorescence) images** often contain out-of-focus blur that ends up in the mask
  unless it is removed with background subtraction. Strong length changes can still be measured. `[developer]` `[wiki]`

---

## 7. Further reading

- CiliaQ, the main repository (releases, source code, issues): https://github.com/hansenjn/CiliaQ
  - CiliaQ Preparator: https://github.com/hansenjn/CiliaQ_Preparator
  - CiliaQ Editor: https://github.com/hansenjn/CiliaQ_Editor
- CiliaQ wiki (tutorials and Q&A): https://github.com/hansenjn/CiliaQ/wiki (each page below: 
    `https://github.com/hansenjn/CiliaQ/wiki/<page>`)
  - Installation: `Installing-CiliaQ`
  - Written tutorials, one per tool: `Tutorial-CiliaQ-Preparator` (v0.2.1, incl. choosing the preprocessing radii
    from the cilium width), `Tutorial-CiliaQ-Editor` (v0.0.4) and
    `Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ` (CiliaQ v0.2.2)
  - Finding good Preparator settings, worked examples 1–3: Q&A pages linked from the wiki home page (full links in
    `preparator/PREPARATOR_v0.2.1.md` §9)
  - Standard (automatic) thresholds, how the 17 methods work, stack handling, the 16-bit option:
    `Intensity-thresholds-in-CiliaQ-Preparator`
  - Preparator methods: `Ridge-detection-in-CiliaQ-Preparator`, `Spot-detection-in-CiliaQ-Preparator`, `Expansion-from-seeds-in-CiliaQ-Preparator`, `Hysteresis-threshold-in-CiliaQ-Preparator`,
    `Canny-3D-in-CiliaQ-Preparator`, `Phansalkar-local-threshold-in-CiliaQ-Preparator` and `Fraction-thresholds-in-CiliaQ-Preparator`; macros: `Macros-in-CiliaQ-Preparator`
  - CiliaQ: `Label-images-and-joining-in-CiliaQ`, `Basal-body-detection-in-CiliaQ`
- Paper: Hansen et al., *Eur. Phys. J. E* 44, 18 (2021). https://doi.org/10.1140/epje/s10189-021-00031-y
- Protocol and CiliaQ Explorer (quality control and statistics on CiliaQ output): Burgdorf et al.,
  *STAR Protocols* (2025). https://doi.org/10.1016/j.xpro.2025.104128
- DeleteROI, for removing non-ciliary objects from CiliaQ output (developed for older CiliaQ version, potentially not updated): Anuszczyk et al.,
  *microPublication Biology* (2025). https://dx.doi.org/10.17912/micropub.biology.001670
- Questions and discussion: https://github.com/hansenjn/CiliaQ/discussions

---

## 8. Glossary (for explaining to beginners)

| term | plain meaning |
|---|---|
| segmentation | deciding which voxels belong to an object (a cilium, a basal body) and which are background |
| mask | a segmented image that only says "object" or "background"; touching objects become one object |
| label image, label mode | a segmented image in which every object has its own number (1, 2, 3, …), so touching objects stay apart; CiliaQ reads it in label mode |
| threshold | a pixel value ~ a brightness value: voxels above it count as object |
| hysteresis threshold | two thresholds: the low one sets how wide an object is, the high one decides which objects are kept |
| MIP (maximum-intensity projection) | a 2D image showing, for each pixel, the brightest value through all planes of a z-stack |
| preprocessing | filters applied before segmentation: median filter (removes single bright/dark pixels, thereby noise), blur (smooths noise), background subtraction (removes uneven background) |
| ridge detection | traces thin bright lines (cilia, flagella) along their centre and gives each its own label |
| spot detection (LoG/DoG) | finds small round spots (basal bodies) of a given size and marks each with one voxel |
| signal range | how far the bright end of a channel lies above its typical (median) brightness; ridge detection scales its thresholds to it |
| skeleton | a one-voxel-thin line through the middle of an object; CiliaQ measures the length along it |
| linear assignment | links the cilia of consecutive time steps so that the distances between the pairs are as small as possible |
| join gap | the largest gap across which CiliaQ joins the pieces of one cilium |
| connected voxels (6/26-connected) | voxels that touch by a face only (6) or also by an edge or corner in 3D (26) |
| calibration (pixel size, z step) | the real size of a pixel and the distance between planes, set in `Image ▸ Properties…`; all µm values depend on it |
| ICC IF image, tissue IF image | an immunofluorescence image of cultured cells, or of a tissue section; the kit's examples are of these kinds |
| width at half height | the width of a brightness profile across a cilium, measured where the brightness is half its peak above the background |
| rolling ball (Subtract Background) | the background is estimated by rolling a ball of the given radius under the brightness landscape; structures narrower than the ball stay |
| bit depth | the range of values a pixel can hold: 8-bit 0–255, 16-bit 0–65,535; thresholds and contrasts are given in these values |
