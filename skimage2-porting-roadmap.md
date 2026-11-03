> Sources: GitHub issues and PRs with the labels "🥾 Path to skimage2", "✋ Wait for skimage2" and "🌐 Coordinate convention", plus related items with the labels "📜 type: API", "🔽 Deprecation" and "⚖ Needs decision";
> the [API changes for skimage2](https://github.com/scikit-image/scikit-image/wiki/API-changes-for-skimage2) wiki page;
> the [skimage2 project board](https://github.com/orgs/scikit-image/projects/4).
>
> Last reviewed: 2026-11-03 (`main` at e098ebbb6).

## Overview

[SKIP 4](https://github.com/scikit-image/scikit-image/blob/main/doc/source/skips/4-transition-to-v2.rst) defines the transition to the `skimage2` API.
This page tracks open skimage2 work by subpackage, and gives a checklist for API changes.

**Current architecture** (since the "megamove", [PR #8204](https://github.com/scikit-image/scikit-image/pull/8204), 2026-06-12):

- All implementations live in `src/_skimage2`. `_skimage2` does not import `skimage`.
- `skimage2` is a thin public wrapper around `_skimage2`. It emits `ExperimentalAPIWarning` on import.
- `skimage` (v1 API) imports from `_skimage2`. Where the v2 API differs, the v1 function is a wrapper that keeps the old behavior.
- Tests for each API are separate: `tests/skimage` and `tests/skimage2`.
- `skimage2` exposes the full API already. The remaining work is to change the v2 API where we want it to differ, and to remove from v2 what we do not want to keep.

**Status legend:**
- 🔧 In progress: PR open
- 📋 Planned: issue open, no PR
- ⚖️ Needs decision
- 🗑️ Remove from v2
- 💤 Dormant: no recent activity

---

## How to change the v2 API

1. Change the implementation and signature in `_skimage2`.
2. In `skimage`, keep the v1 behavior with a wrapper around the `_skimage2` implementation.
3. Decorate the v1 wrapper with `ski2_migration_decorator` (`skimage/_migration.py`). The decorator emits a silent `PendingSkimage2Change` warning and adds the text to the [migration guide](https://scikit-image.org/docs/stable/user_guide/skimage2_migration.html).
4. Update the tests in `tests/skimage2`. Keep the tests in `tests/skimage` for the v1 behavior.

**To remove an API from v2:** move the implementation from `_skimage2` to `skimage`, and decorate it with a migration message that names the v2 replacement.
Examples: [PR #8245](https://github.com/scikit-image/scikit-image/pull/8245) (`binary_*`), [PR #8248](https://github.com/scikit-image/scikit-image/pull/8248) (`corner_peaks`).

---

## Cross-cutting concerns

### Process and infrastructure
- [#8088](https://github.com/scikit-image/scikit-image/issues/8088) — Policy for skimage2 docstrings (📋 💤)
- [PR #8096](https://github.com/scikit-image/scikit-image/pull/8096) — Add dedicated style guide for skimage2 (🔧)
- [#8125](https://github.com/scikit-image/scikit-image/issues/8125) — NumPy printing in doctests depends on invocation (⚖️ 💤)
- [#8195](https://github.com/scikit-image/scikit-image/issues/8195) — Profile the migration decorator once it is used heavily (📋)
- [#8278](https://github.com/scikit-image/scikit-image/issues/8278) — Run the CI benchmarks against skimage2 instead of skimage (📋)
- [#8232](https://github.com/scikit-image/scikit-image/issues/8232) — Merge conflicts in pre-megamove PRs (📋)
- [PR #8220](https://github.com/scikit-image/scikit-image/pull/8220) — Pickle compatibility after the megamove (🔧 draft)
- [PR #8033](https://github.com/scikit-image/scikit-image/pull/8033) — Fix docstub errors and point CI at `_skimage2` (🔧)
- [#8064](https://github.com/scikit-image/scikit-image/issues/8064) — Intermittent circular import during pytest setup (📋 💤; reported before the megamove, check if it still occurs)
- [#6448](https://github.com/scikit-image/scikit-image/issues/6448) — Handling of new deprecations (SKIP 4 clarification) (📋 💤)

### Public API surface and object identity
- [PR #8393](https://github.com/scikit-image/scikit-image/pull/8393) — v1 functions return v1 classes, v2 functions return v2 classes (🔧 draft)
- [PR #8392](https://github.com/scikit-image/scikit-image/pull/8392) / [#8390](https://github.com/scikit-image/scikit-image/issues/8390) — Expose `RegionProperties` under `skimage*.measure` (🔧; 0.27.0rc1 regression)
- [#8322](https://github.com/scikit-image/scikit-image/issues/8322) — Find and avoid references to undocumented API (e.g. `ArrayMap`) (📋)
- [PR #6905](https://github.com/scikit-image/scikit-image/pull/6905) — Generate a table of the full runtime API (🔧 draft 💤)
- [PR #6700](https://github.com/scikit-image/scikit-image/pull/6700) — Prefix private modules in `skimage.filters` with an underscore (🔧)
- [#6593](https://github.com/scikit-image/scikit-image/issues/6593) — Are `lpi_filter` and `ridges` public API? (⚖️)

### Channel axis
- [#8367](https://github.com/scikit-image/scikit-image/issues/8367) — Add `channel_axis` to `resize`; do not infer a channel axis from `output_shape` (📋; see also [#2630](https://github.com/scikit-image/scikit-image/issues/2630))
- [PR #8083](https://github.com/scikit-image/scikit-image/pull/8083) — Allow a 3D check of input arrays for the channel axis (🔧)
- [PR #6838](https://github.com/scikit-image/scikit-image/pull/6838) — Specify the channel axis when comparing multichannel images (🔧)

### Value range and dtype

skimage2 does not rescale the value range automatically. Functions that need range information take an explicit `prescale` parameter, or the user calls `skimage2.util.rescale_legacy` / `rescale_minmax`.

- [#7796](https://github.com/scikit-image/scikit-image/issues/7796) — Tracking: optional range preservation (📋; lists the functions that still rescale)
- [#3373](https://github.com/scikit-image/scikit-image/issues/3373) — Code audit: usage of `img_as_float` (📋; classifies functions by range sensitivity)
- [#3009](https://github.com/scikit-image/scikit-image/issues/3009) — Fixes for data types and other common error sources (discussion)
- [PR #6319](https://github.com/scikit-image/scikit-image/pull/6319) — Remove `preserve_range` (🔧 draft 💤)
- [#8012](https://github.com/scikit-image/scikit-image/issues/8012) — Reconsider `clip=True` (📋 💤)
- [#8009](https://github.com/scikit-image/scikit-image/issues/8009) — `util.dtype._convert` ignores `uniform` for int→float (📋 💤)
- [#7336](https://github.com/scikit-image/scikit-image/issues/7336) — `warp` does not scale `cval` when `preserve_range=False` (📋)
- [PR #7521](https://github.com/scikit-image/scikit-image/pull/7521) / [#6310](https://github.com/scikit-image/scikit-image/issues/6310) — Promote 8- and 16-bit integers to float32, not float64 (🔧; `_supported_float_type` still returns float64 for these dtypes)
- [#4442](https://github.com/scikit-image/scikit-image/issues/4442) — Drop support for 32- and 64-bit integer images? (⚖️)
- [#8361](https://github.com/scikit-image/scikit-image/issues/8361) — Use NumPy 2.6 `minmax` (📋)

### Coordinate conventions (xy → ij)

skimage2 uses array (row, column) order for coordinates, centers and angles.
Primary tracking issue: [#7728](https://github.com/scikit-image/scikit-image/issues/7728).

- [#8318](https://github.com/scikit-image/scikit-image/issues/8318) — How do `rotate` and `swirl` behave in v2 conventions? (⚖️)
- [#2275](https://github.com/scikit-image/scikit-image/issues/2275) — Conversion helpers between `cartesian`, `xy` and `rc` (⚖️)
- Affected functions are listed in the **transform**, **draw** and **feature** sections.

---

## color
- [PR #3651](https://github.com/scikit-image/scikit-image/pull/3651) — Use the current BT.709-6 luminance coefficients (⚖️)
- [PR #6274](https://github.com/scikit-image/scikit-image/pull/6274) — Improve stain unmixing (🔧; labelled "Wait for skimage2")
- [#6333](https://github.com/scikit-image/scikit-image/issues/6333) — Improve the gallery example on stain separation (📋 💤)

## data
- [PR #8285](https://github.com/scikit-image/scikit-image/pull/8285) — Add `fetch()` and `fetch_<name>()` to `skimage2.data` (🔧)
- [#8286](https://github.com/scikit-image/scikit-image/issues/8286) — Serve example data from a CDN, drop bundled copies (📋)
- [PR #7878](https://github.com/scikit-image/scikit-image/pull/7878) — Remove data files from the main repo (🔧 💤)

## draw
- [#7734](https://github.com/scikit-image/scikit-image/issues/7734) — Give coordinates as one argument (e.g. `center=(r, c)`), not as `r`, `c` (📋)
- [#7263](https://github.com/scikit-image/scikit-image/issues/7263) — Align the arguments of `ellipse` and `ellipse_perimeter` (📋 💤)
- [#6691](https://github.com/scikit-image/scikit-image/issues/6691) — Allow negative coordinates in `polygon` and others (📋 💤)

## feature
- [PR #8248](https://github.com/scikit-image/scikit-image/pull/8248) — 🗑️ `corner_peaks`: remove from v2 in favor of `peak_local_max` (🔧 draft; `min_distance` behavior differs)
- [#8090](https://github.com/scikit-image/scikit-image/issues/8090) — `peak_local_max`: default `footprint` interferes with `min_distance` (📋 💤)
- [#6657](https://github.com/scikit-image/scikit-image/issues/6657) — `blob_*` results differ for float and integer input (📋; check against `prescale`, [PR #7858](https://github.com/scikit-image/scikit-image/pull/7858))
- [#6011](https://github.com/scikit-image/scikit-image/issues/6011) — `graycomatrix`: are angles clockwise or counter-clockwise? (📋, coordinate convention)
- [#6170](https://github.com/scikit-image/scikit-image/issues/6170) — Rename `hessian_matrix_eigvals` to `hessian_tensor_eigenvalues` (📋)
- [#4000](https://github.com/scikit-image/scikit-image/issues/4000) — `corner_foerstner` return type differs from other `corner_*` functions (📋)

## filters

### `laplace`
- [#7357](https://github.com/scikit-image/scikit-image/issues/7357) — Result has the wrong sign (📋)
- [#7724](https://github.com/scikit-image/scikit-image/issues/7724) — Option to flip the sign (📋 💤)
- [PR #7888](https://github.com/scikit-image/scikit-image/pull/7888) — Support more definitions of the Laplacian (🔧 draft)

### `hessian`
- [#8337](https://github.com/scikit-image/scikit-image/issues/8337) — `hessian` filter is broken: remove or rewrite? (⚖️)

### Boundary modes
- [PR #6364](https://github.com/scikit-image/scikit-image/pull/6364) — Consistent mode names and better documentation (🔧 draft; labelled "Wait for skimage2")
- [#6345](https://github.com/scikit-image/scikit-image/issues/6345) — Edge modes are undocumented or hard to find (📋)
- [#2990](https://github.com/scikit-image/scikit-image/issues/2990) — Edge artifact with `reflect` mode (⚖️)

### Thresholding
- [#7731](https://github.com/scikit-image/scikit-image/issues/7731) — New `threshold` submodule; `otsu` returns a scalar, `otsu_image` returns a binary image (📋 💤)
- [PR #7781](https://github.com/scikit-image/scikit-image/pull/7781) — Move thresholding to `segmentation` (🔧; alternative to #7731)
- [#2538](https://github.com/scikit-image/scikit-image/issues/2538) — Restructuring of API (includes a thresholding module)

### Rank filters
- [#7717](https://github.com/scikit-image/scikit-image/issues/7717) — Deprecate `shift_x` and `shift_y` (📋)

## graph
- [#1696](https://github.com/scikit-image/scikit-image/issues/1696) — Update the API of `RAG` (📋)

## io
- [PR #8203](https://github.com/scikit-image/scikit-image/pull/8203) — 🗑️ Remove the plugin infrastructure (🔧 draft)
- [#7553](https://github.com/scikit-image/scikit-image/issues/7553) — Make `imread_collection_wrapper` private or deprecate it (📋 💤)

## measure
- [#2755](https://github.com/scikit-image/scikit-image/issues/2755) — `regionprops`: index by label; return a dict keyed on label (📋)
- [#3812](https://github.com/scikit-image/scikit-image/issues/3812) — `regionprops`: names for `perimeter`, `area`, `volume` in 2D and 3D (📋)
- [#4308](https://github.com/scikit-image/scikit-image/issues/4308) — Rationalize dtype handling in `measure` (⚖️)

## morphology

### Footprints
Each footprint shape gets one N-D `footprint_<shape>` function for the dense case, and a separate function for the decomposed case.

| Shape | v1 functions | Status |
|---|---|---|
| rectangle | `square`, `rectangle`, `cube` | ✅ done ([PR #7566](https://github.com/scikit-image/scikit-image/pull/7566), [PR #8244](https://github.com/scikit-image/scikit-image/pull/8244)); [PR #7993](https://github.com/scikit-image/scikit-image/pull/7993) completes the v1 deprecation |
| ellipse | `ellipse`, `disk`, `ball` | 🔧 [PR #8249](https://github.com/scikit-image/scikit-image/pull/8249) |
| diamond | `diamond`, `octahedron` | 🔧 [PR #8305](https://github.com/scikit-image/scikit-image/pull/8305) (draft) |
| octagon | `octagon` | 🔧 [PR #7626](https://github.com/scikit-image/scikit-image/pull/7626) (pre-megamove draft) |
| star | `star` | 📋 |

- [#7729](https://github.com/scikit-image/scikit-image/issues/7729) — Unify the API of footprint functions (📋; umbrella)
- [#7736](https://github.com/scikit-image/scikit-image/issues/7736) — Separate decomposed footprint generation into extra functions (📋)
- [PR #7746](https://github.com/scikit-image/scikit-image/pull/7746) — Separate dense and decomposed footprint API (🔧 draft; check if the per-shape PRs replace it)
- [#7730](https://github.com/scikit-image/scikit-image/issues/7730) — Better container for decomposed footprints (📋 💤)
- [#4536](https://github.com/scikit-image/scikit-image/issues/4536) — Footprint size is inconsistent across functions (📋; labelled "Wait for skimage2")

### Grayscale operators
- [#7238](https://github.com/scikit-image/scikit-image/issues/7238) — Breaking changes for grayscale operators (📋; `mode="ignore"` and footprint mirroring are done, check what remains)

### Binary operators
- [PR #8245](https://github.com/scikit-image/scikit-image/pull/8245) — 🗑️ Remove `binary_erosion`, `binary_dilation`, `binary_opening`, `binary_closing` from v2 (🔧)
- [PR #7748](https://github.com/scikit-image/scikit-image/pull/7748) — Require boolean input for isotropic operators (🔧)
- [#7735](https://github.com/scikit-image/scikit-image/issues/7735) — Never convert binary images implicitly (📋 💤)

### Double exports
- [#8117](https://github.com/scikit-image/scikit-image/issues/8117) — `morphology.label` and `measure.label` are the same function (⚖️ 💤)

## registration
- [#4320](https://github.com/scikit-image/scikit-image/issues/4320) — Shift vector convention of masked `phase_cross_correlation` (📋)
- [PR #7913](https://github.com/scikit-image/scikit-image/pull/7913) — Affine registration (🔧)
- [Registration and warping project](https://github.com/orgs/scikit-image/projects/5) — N-D registration API design

## restoration
- [#8012](https://github.com/scikit-image/scikit-image/issues/8012) — `wiener`, `unsupervised_wiener`, `richardson_lucy`: default to `clip=False`, or remove `clip` and ask for `data_range` (📋 💤)
- [#7563](https://github.com/scikit-image/scikit-image/issues/7563) — Make `restoration.uft` private (📋 💤)

## segmentation
- [#7973](https://github.com/scikit-image/scikit-image/issues/7973) — Export `flood` and `flood_fill` from one subpackage only (📋 💤; duplicate: [#4618](https://github.com/scikit-image/scikit-image/issues/4618))
- [#7733](https://github.com/scikit-image/scikit-image/issues/7733) — Use `label_image` for all label arguments (📋)

## transform

### Coordinate conventions
- [#7728](https://github.com/scikit-image/scikit-image/issues/7728) — Enable ij conventions in `transform` (📋; primary tracking issue)
- [#7971](https://github.com/scikit-image/scikit-image/issues/7971) — Coordinate and angle conventions in `hough_line` (📋)
- [#7972](https://github.com/scikit-image/scikit-image/issues/7972) — xy conventions in `probabilistic_hough_line` (📋 💤)
- [#7633](https://github.com/scikit-image/scikit-image/issues/7633) — `hough_circle_peaks` uses xy, not row/col (📋 💤)
- [#7766](https://github.com/scikit-image/scikit-image/issues/7766) — `hough_line_peaks`: default of `threshold` (📋 💤)
- [#1749](https://github.com/scikit-image/scikit-image/issues/1749) — Coordinate usage in the RANSAC warping example (📋)
- [PR #7031](https://github.com/scikit-image/scikit-image/pull/7031) — Describe rotation as counter-clockwise in projective transforms (🔧)

### Geometric transforms
- `AffineTransform`: require a tuple for `shear`; do not interpret a scalar as `(shear, 0)` (📋; no issue yet, see [this comment](https://github.com/scikit-image/scikit-image/pull/6717#issuecomment-1423602071))

### `resize`
- [#8367](https://github.com/scikit-image/scikit-image/issues/8367) — Explicit `channel_axis` (📋)

### `radon` / `iradon`
- [#6425](https://github.com/scikit-image/scikit-image/issues/6425) — Center definition (📋 💤; labelled "Wait for skimage2")
- [PR #6489](https://github.com/scikit-image/scikit-image/pull/6489) — Rotation center: new definition and user-defined center (🔧)

### `pyramid_gaussian`
- [#6374](https://github.com/scikit-image/scikit-image/issues/6374) — Document that it returns a generator (📋)

## util
- [PR #6318](https://github.com/scikit-image/scikit-image/pull/6318) / [#1234](https://github.com/scikit-image/scikit-image/issues/1234) — Rename `img_as_*` to `rescale_to_*` (🔧 draft; labelled "Wait for skimage2")
- [#7295](https://github.com/scikit-image/scikit-image/issues/7295) — Rename `dtype_limits` to `intensity_limits` (📋 💤)
- [#8012](https://github.com/scikit-image/scikit-image/issues/8012) — `random_noise`: reconsider `clip=True` (📋 💤)
- [PR #5587](https://github.com/scikit-image/scikit-image/pull/5587) — `apply_parallel`: avoid unneeded boundary padding (🔧)

## future
- 🗑️ `skimage.future` is not part of v2. `TrainableSegmenter`, `fit_segmenter`, `predict_segmenter`, `manual_polygon_segmentation` and `manual_lasso_segmentation` have migration messages.

---

## API-wide naming
- [#2538](https://github.com/scikit-image/scikit-image/issues/2538) — Restructuring of API (umbrella: `image` vs `img`, `label_image` vs `labels`, row/col conventions, `shapes` and `binarize` modules)
- [#7733](https://github.com/scikit-image/scikit-image/issues/7733) — `label_image` for label arguments (📋)
- Use `image`, not `img`, `arr` or `data`, for image inputs (📋; no issue yet)
- Group functions by purpose and interchangeability, like scikit-learn (📋; no issue yet)

---

## Completed
- **Infrastructure:** `src` layout ([#7864](https://github.com/scikit-image/scikit-image/pull/7864)); import warning ([#7873](https://github.com/scikit-image/scikit-image/pull/7873)); `_skimage2` namespace ([#8093](https://github.com/scikit-image/scikit-image/pull/8093), [#8102](https://github.com/scikit-image/scikit-image/pull/8102)); megamove ([#8204](https://github.com/scikit-image/scikit-image/pull/8204)); submodule imports ([#8310](https://github.com/scikit-image/scikit-image/pull/8310)); migration decorator ([#8114](https://github.com/scikit-image/scikit-image/pull/8114), [#8179](https://github.com/scikit-image/scikit-image/pull/8179)); HTML API reference ([#8111](https://github.com/scikit-image/scikit-image/pull/8111), [#8154](https://github.com/scikit-image/scikit-image/pull/8154)); SKIP 4 updates ([#7866](https://github.com/scikit-image/scikit-image/pull/7866), [#8097](https://github.com/scikit-image/scikit-image/pull/8097)); migration guide ([#7785](https://github.com/scikit-image/scikit-image/pull/7785)); parallel test suite ([#8065](https://github.com/scikit-image/scikit-image/pull/8065)); doctest instructions ([#8134](https://github.com/scikit-image/scikit-image/pull/8134)).
- **Value range:** `rescale_legacy` and `rescale_minmax` ([#8075](https://github.com/scikit-image/scikit-image/pull/8075)); `prescale` in blob functions ([#7858](https://github.com/scikit-image/scikit-image/pull/7858)); `gaussian` without `preserve_range` ([#8069](https://github.com/scikit-image/scikit-image/pull/8069)); `canny` without legacy scaling ([#8137](https://github.com/scikit-image/scikit-image/issues/8137)).
- **v2 APIs with migration messages:** `data.binary_blobs` ([#7976](https://github.com/scikit-image/scikit-image/pull/7976), [#8214](https://github.com/scikit-image/scikit-image/pull/8214)); `feature.peak_local_max` ([#8039](https://github.com/scikit-image/scikit-image/pull/8039)); `feature.canny` ([#8047](https://github.com/scikit-image/scikit-image/pull/8047)); `filters.gaussian`; `graph.pixel_graph` and `metrics.contingency_table` return sparse arrays ([#8287](https://github.com/scikit-image/scikit-image/pull/8287)); `metrics.structural_similarity` ([#8104](https://github.com/scikit-image/scikit-image/pull/8104), [#8162](https://github.com/scikit-image/scikit-image/pull/8162)); grayscale morphology with `mode="ignore"` and mirrored footprints in `dilation` ([#8046](https://github.com/scikit-image/scikit-image/pull/8046), [#8060](https://github.com/scikit-image/scikit-image/pull/8060)); `footprint_rectangle`.
- **Deprecations in v1:** `remove_small_*` use `max_size` ([#7739](https://github.com/scikit-image/scikit-image/pull/7739)); `regionprops` names ([#7778](https://github.com/scikit-image/scikit-image/pull/7778)); `workers` for thread counts ([#7302](https://github.com/scikit-image/scikit-image/pull/7302)); `rng` for random seeds ([#6258](https://github.com/scikit-image/scikit-image/pull/6258)); `gaussian` `out` and positional arguments ([#7225](https://github.com/scikit-image/scikit-image/pull/7225)); slow `binary_*` functions ([#7665](https://github.com/scikit-image/scikit-image/pull/7665)); transform initialization and `estimate` ([#7754](https://github.com/scikit-image/scikit-image/pull/7754), [#7771](https://github.com/scikit-image/scikit-image/pull/7771)); `io` plugins ([#7353](https://github.com/scikit-image/scikit-image/pull/7353)); `compare_images` signature ([#7322](https://github.com/scikit-image/scikit-image/pull/7322)); `plot_matches` ([#7255](https://github.com/scikit-image/scikit-image/pull/7255)).
- **Documentation:** `_geometric` docstrings for the xy → ij change ([#7883](https://github.com/scikit-image/scikit-image/pull/7883)).

---

## Checklist for v2 API changes

### Big picture
- [ ] Reconsider API changes that conventional deprecation can handle later.
- [ ] Look for related issues and PRs. Merge them into the current work, or close them if the current work makes them obsolete.
- [ ] Decide if the function stays in v2. If not, move it back to `skimage` and give a migration message.

### Value range and dtype
- [ ] **No automatic rescaling.** The function works on the input range, or takes an explicit `prescale` parameter.
- [ ] **Use `rescale_legacy` / `rescale_minmax`** from `skimage2.util` where the algorithm needs a known value range.
- [ ] **Use `_supported_float_type` for float conversion.** After [PR #7521](https://github.com/scikit-image/scikit-image/pull/7521), it gives float32 for 8- and 16-bit integers.
- [ ] **Reconsider `clip=True`.** Default to `clip=False` for floating-point results. Keep clipping only to the input range.
- [ ] **Require `data_range`** where the function needs it (e.g. `structural_similarity`). Do not infer it from the dtype.

### Coordinates
- [ ] **Use ij (row, column) order** for coordinate pairs, centers and angles.
- [ ] **Audit every argument and return value** that holds coordinates, centers or angles.
- [ ] **Give one coordinate argument**, e.g. `center=(r, c)`, not `r` and `c` ([#7734](https://github.com/scikit-image/scikit-image/issues/7734)).

### Boundary modes
- [ ] **Use `scipy.ndimage` mode names**: `reflect`, not `symmetric`; `nearest`, not `edge`.
- [ ] **Reconsider the default mode.** Examples: morphology uses `ignore`; `canny` uses `nearest`.

### Channels and dimensions
- [ ] **Explicit `channel_axis`.** Do not infer a channel axis from shapes ([#8367](https://github.com/scikit-image/scikit-image/issues/8367)).
- [ ] **Support N-D input** where the algorithm allows it. Use `shape=` instead of `length` / `n_dim` (e.g. `binary_blobs(shape=(256, 256))`).

### API uniqueness and surface
- [ ] **Export each function from one place only** ([#7973](https://github.com/scikit-image/scikit-image/issues/7973), [#8117](https://github.com/scikit-image/scikit-image/issues/8117)).
- [ ] **Document every public object** that a public function returns or accepts ([#8322](https://github.com/scikit-image/scikit-image/issues/8322)). Make the others private.
- [ ] **Separate dense and decomposed footprint functions.** No `decomposition` keyword.

### API cleanliness
- [ ] **Keyword-only arguments** after `image` (or the first positional argument).
- [ ] **Consistent names:** `image`, not `img`/`im`; `label_image`, not `labels` ([#7733](https://github.com/scikit-image/scikit-image/issues/7733)); `rng` for random generators; `workers` for thread counts; `out` for output arrays.
- [ ] **Accurate function names:** e.g. `rescale_to_ubyte`, not `img_as_ubyte` ([#1234](https://github.com/scikit-image/scikit-image/issues/1234)); `intensity_limits`, not `dtype_limits` ([#7295](https://github.com/scikit-image/scikit-image/issues/7295)).
- [ ] **Modern return types:** sparse arrays, not sparse matrices ([#8287](https://github.com/scikit-image/scikit-image/pull/8287)).

### Migration, tests and documentation
- [ ] **Decorate the v1 wrapper with `ski2_migration_decorator`.** The text goes into the warning and the migration guide.
- [ ] **Separate tests:** v2 behavior in `tests/skimage2`, v1 behavior in `tests/skimage`.
- [ ] **v2 docstrings and examples use `skimage2`** ([#8088](https://github.com/scikit-image/scikit-image/issues/8088)).

### Import hierarchy
- [ ] **`_skimage2` does not import `skimage` or `skimage2`.**
- [ ] **`skimage` and `skimage2` import only from `_skimage2`.**
