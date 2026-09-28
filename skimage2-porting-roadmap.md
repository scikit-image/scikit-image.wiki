> Auto-generated from GitHub issues/PRs with the labels
> "🥾 Path to skimage2" and "✋ Wait for skimage2"
> in the [scikit-image/scikit-image](https://github.com/scikit-image/scikit-image) repository,
> cross-referenced with the [API changes for skimage2 wiki](https://github.com/scikit-image/scikit-image/wiki/API-changes-for-skimage2)
> and the [skimage2 GitHub project board](https://github.com/orgs/scikit-image/projects/4).

## Overview

scikit-image is transitioning to a new `skimage2` namespace ([SKIP 4](https://github.com/scikit-image/scikit-image/blob/main/doc/source/skips/4-transition-to-v2.rst)) that introduces backward-incompatible API improvements alongside the existing `skimage` namespace. This roadmap tracks all functions with planned or in-progress skimage2 changes, organized by subpackage.

**Status legend:**
- 🔧 In progress — PR open or partially ported
- 📋 Planned — issue open, not yet started
- ⚠️ Blocked — waiting on a dependency or decision

---

## Cross-cutting concerns

These issues affect multiple subpackages or the overall skimage2 architecture:

- [#8088](https://github.com/scikit-image/scikit-image/issues/8088) — Policy for Skimage2 docstrings (📋)
- [#8058](https://github.com/scikit-image/scikit-image/issues/8058) — Avoiding `skimage2.ExperimentalAPIWarning` internally in `skimage` wrappers (📋)
- [#8148](https://github.com/scikit-image/scikit-image/issues/8148) — One page per function / class in HTML docs for skimage2 (📋)
- [#8125](https://github.com/scikit-image/scikit-image/issues/8125) — NumPy printing in doctests depends on invocation (📋)
- [PR #8097](https://github.com/scikit-image/scikit-image/pull/8097) — Update SKIP 4 (import hierarchy, backporting, testing) (🔧 open)
- [PR #8096](https://github.com/scikit-image/scikit-image/pull/8096) — Add dedicated style guide for skimage2 (🔧 open)
- [PR #8105](https://github.com/scikit-image/scikit-image/pull/8105) — Big-bang vs bit-by-bit porting strategy (🔧 draft)
- [PR #8154](https://github.com/scikit-image/scikit-image/pull/8154) — One page per function / class in HTML docs for skimage2 (🔧 open)
- [#6262](https://github.com/scikit-image/scikit-image/issues/6262) — Repo branching for skimage 1.0, skimage2 (📋 dormant)
- [#6448](https://github.com/scikit-image/scikit-image/issues/6448) — Handling newly introduced deprecations (SKIP 4 clarification) (📋 dormant)
- [#8064](https://github.com/scikit-image/scikit-image/issues/8064) — Intermittent circular import failure during pytest setup (📋 bug)
- [PR #8083](https://github.com/scikit-image/scikit-image/pull/8083) — Allow 3D check of input arrays for channel axis (🔧 open)
- [PR #8065](https://github.com/scikit-image/scikit-image/pull/8065) — Updates test suite to be used with pytest-run-parallel (🔧 open)
- [PR #8134](https://github.com/scikit-image/scikit-image/pull/8134) — Document how to run doctests only (🔧 open)
- [#7796](https://github.com/scikit-image/scikit-image/issues/7796) — Tracking: Optional range preservation (📋 — tracking funcs that use `img_as_float` internally)

### Value range scaling (preserve_range / prescale)

A cross-cutting change: `skimage2` drops automatic value-range rescaling. Functions that need it use an explicit `prescale` parameter or expose `rescale_legacy` / `rescale_minmax`.

- [#8012](https://github.com/scikit-image/scikit-image/issues/8012) — Reconsider `clip=True` for Skimage 2 (📋)
- [#8009](https://github.com/scikit-image/scikit-image/issues/8009) — `skimage.util.dtype._convert` does not respect `uniform` attribute for int→float conversions (📋)
- [#7336](https://github.com/scikit-image/scikit-image/issues/7336) — `warp` does not scale `cval` leading to unexpected behavior with `preserve_range=False` (📋)
- [#6319](https://github.com/scikit-image/scikit-image/pull/6319) — Remove `preserve_range` kwarg (📋, also tagged "Wait for skimage2"; see [#3009](https://github.com/scikit-image/scikit-image/issues/3009), [#5281](https://github.com/scikit-image/scikit-image/pull/5281))
- [#3373](https://github.com/scikit-image/scikit-image/issues/3373) — Code audit: usage of `img_as_float` (📋 — detailed classification of functions by range sensitivity)

### Coordinate conventions (xy → ij)

A major cross-cutting change: skimage2 uses array (ij) coordinate ordering instead of the image-processing (xy) convention used in skimage. The primary tracking issue is [#7728](https://github.com/scikit-image/scikit-image/issues/7728). Related: [#5439](https://github.com/scikit-image/scikit-image/issues/5439), [#2275](https://github.com/scikit-image/scikit-image/issues/2275), [#3148](https://github.com/scikit-image/scikit-image/pull/3148) (closed). See also the **transform** and **draw** sections for specific affected functions.

---

## "Wait for skimage2" issues & PRs

These items are explicitly tagged "Wait for skimage2" and should be reviewed to determine whether they can be applied during the current transition phase:

- [PR #7521](https://github.com/scikit-image/scikit-image/pull/7521) — Promote 8- and 16-bit integer dtypes to float32 instead of float64 ([#6310](https://github.com/scikit-image/scikit-image/issues/6310)) (🔧 wait for skimage2)
- [PR #6318](https://github.com/scikit-image/scikit-image/pull/6318) — Rename `img_as_*` to `rescale_to_*` (🔧 draft, wait for skimage2)
- [PR #6319](https://github.com/scikit-image/scikit-image/pull/6319) — Remove `preserve_range` kwarg (always preserve range by default) (🔧 draft, wait for skimage2)
- [PR #6274](https://github.com/scikit-image/scikit-image/pull/6274) — Proposal for stain unmixing functionality improvements (🔧 wait for skimage2)
- [PR #6364](https://github.com/scikit-image/scikit-image/pull/6364) — Make boundary mode names consistent and improve their documentation (🔧 draft, wait for skimage2)
- [#4536](https://github.com/scikit-image/scikit-image/issues/4536) — Size of structuring elements is inconsistent across footprint functions (📋 wait for skimage2)
- [#6425](https://github.com/scikit-image/scikit-image/issues/6425) — Center definition in `radon` and `iradon` — proposed change (📋 wait for skimage2)

---

## color

- [#1234](https://github.com/scikit-image/scikit-image/issues/1234) — Rename conversion functions `img_as_*` → `rescale_to_*` (📋, [PR #7697](https://github.com/scikit-image/scikit-image/pull/7697))
- [PR #3651](https://github.com/scikit-image/scikit-image/pull/3651) — Update image's luminance extraction to current BT.709-6 recommendation (📋)
- [#6333](https://github.com/scikit-image/scikit-image/issues/6333) — Enhance gallery example on color separation of stained tissues (📋 dormant)

---

## data

### `binary_blobs`
- [PR #7878](https://github.com/scikit-image/scikit-image/pull/7878) — Remove data files from the main repo (🔧 dormant)

---

## draw

- [#7734](https://github.com/scikit-image/scikit-image/issues/7734) — Provide coordinates as single keyword argument (e.g., `center=(0,1)`) instead of splitting into `row=0` and `col=1`; enables future N-D extension (📋)

---

## feature

### `canny`
- [#8137](https://github.com/scikit-image/scikit-image/issues/8137) — `ski2.feature.canny` is still using legacy scaling (📋)

### `peak_local_max`
- [#8090](https://github.com/scikit-image/scikit-image/issues/8090) — Default `footprint` interferes with `min_distance` in `peak_local_max` (📋 bug)
- [PR #8057](https://github.com/scikit-image/scikit-image/pull/8057) — Align `corner_peaks` with `peak_local_max` (deprecate `corner_peaks`) (🔧 open)

### `blob_dog` / `blob_log` / `blob_doh`
- [#6657](https://github.com/scikit-image/scikit-image/issues/6657) — `blob_dog`/`log`/`doh` do not work the same with float and non-float dtype images (📋)

### `masked_register_translation` / `phase_cross_correlation`
- [#4320](https://github.com/scikit-image/scikit-image/issues/4320) — `masked phase_cross_correlation()` shift vector convention (📋)

---

## filters

### `gaussian`
- [PR #8069](https://github.com/scikit-image/scikit-image/pull/8069) — Port `gaussian` to `skimage2.filters` (drop `preserve_range`, move from `_shared`) (🔧 open draft)
- [#5439](https://github.com/scikit-image/scikit-image/issues/5439) — Change `output` to `out` in `filters.gaussian` for consistency ([PR #7225](https://github.com/scikit-image/scikit-image/pull/7225)) (📋)

### `laplace`
- [#7357](https://github.com/scikit-image/scikit-image/issues/7357) — `filters.laplace` result has the wrong sign (📋)
- [#7724](https://github.com/scikit-image/scikit-image/issues/7724) — Add option to flip Laplacian sign (📋 — prerequisite for skimage2 flip)
- [PR #7888](https://github.com/scikit-image/scikit-image/pull/7888) — Support more definitions of the Laplacian operator (🔧 draft, supersedes #7366)

### Boundary mode names
- [#6345](https://github.com/scikit-image/scikit-image/issues/6345) — Edge modes are either undocumented, or that documentation is hard to find (📋)
- [PR #6364](https://github.com/scikit-image/scikit-image/pull/6364) — Make boundary mode names consistent and improve their documentation (🔧 draft, wait for skimage2)

### Threshold functions
- [#7731](https://github.com/scikit-image/scikit-image/issues/7731) — Create `skimage.threshold` submodule; naming: `threshold.otsu` → scalar, `threshold.otsu_image` → binary image (📋 dormant)
- [PR #7781](https://github.com/scikit-image/scikit-image/pull/7781) — Refactor thresholding to `skimage.segmentation` (alternative to #7731) (🔧 open dormant)
- [#5439](https://github.com/scikit-image/scikit-image/issues/5439) — Make functions in `skimage.filters.threshold` behave consistently: some return threshold value, others return thresholded image (📋)
- [#2538](https://github.com/scikit-image/scikit-image/issues/2538) — Potentially move thresholding functions to their own submodule (📋)

---

## measure

### `regionprops`
- [#2755](https://github.com/scikit-image/scikit-image/issues/2755) — Change `regionprops` so that indices match labels; return a dictionary keyed on `label` instead of a list (📋)
- [#3812](https://github.com/scikit-image/scikit-image/issues/3812) — Address nomenclature for `perimeter`, `area`, `volume` in `regionprops` for 2D and 3D cases (📋)

---

## metrics

### `structural_similarity`
- [PR #8162](https://github.com/scikit-image/scikit-image/pull/8162) — Fix `structural_similarity` win_size / gaussian_weights conflict (🔧 open)

---

## morphology

### Grayscale operators (`erosion`, `dilation`, `opening`, `closing`, `white_tophat`, `black_tophat`)
- [#7238](https://github.com/scikit-image/scikit-image/issues/7238) — Breaking change suggestions for morphological operators: default `mode='ignore'`, align gray/binary mirroring behavior (📋)

### Footprint-generating functions
- [#7729](https://github.com/scikit-image/scikit-image/issues/7729) — Unify API for footprint-generating functions (`footprint_*` prefix, generalize signatures, consistent `shape=` parameter) (📋)
- [PR #7746](https://github.com/scikit-image/scikit-image/pull/7746) — Separate dense and decomposed footprint API (`footprint_cross_decompose`, `footprint_decomposed_rectangle`) (🔧 draft)
- [#4536](https://github.com/scikit-image/scikit-image/issues/4536) — Consistent API for footprint generation parameters (size, width, height, radius, etc.); also tagged "Wait for skimage2" (📋)
- [#7736](https://github.com/scikit-image/scikit-image/issues/7736) — Separate decomposed footprint generation into extra functions (📋, child of #7729)
- [#7730](https://github.com/scikit-image/scikit-image/issues/7730) — Create nicer container for decomposed footprints (📋 dormant)
- [#5439](https://github.com/scikit-image/scikit-image/issues/5439) — Prefer composed footprints as default (`decomposition="sequence"`) for performance; create nicer container for decomposed footprints (📋)

### Binary morphological functions
- [#7665](https://github.com/scikit-image/scikit-image/pull/7665) — Deprecate slow `binary_*` functions (use SciPy's regressed slow versions); if needed later, add faster binary version internally for binary input (📋)

---

## registration

- (No skimage2-specific issues yet. See the [Registration and warping project](https://github.com/orgs/scikit-image/projects/5) for n-dimensional registration API design.)

---

## restoration

### Deconvolution functions (`wiener`, `unsupervised_wiener`, `richardson_lucy`)
- [#8012](https://github.com/scikit-image/scikit-image/issues/8012) — Remove default clipping; switch to `clip=False` as the new default. Remove `clip` and encourage user to provide `data_range` instead ([#7477 comment](https://github.com/scikit-image/scikit-image/pull/7477#discussion_r1712749908)) (📋)

---

## segmentation

### `flood` / `flood_fill` (double export)
- [#7973](https://github.com/scikit-image/scikit-image/issues/7973) — Deprecate double export of `flood` and `flood_fill` from `segmentation` (📋)

### `label_image` parameter naming
- [#7733](https://github.com/scikit-image/scikit-image/issues/7733) — Consistently use `label_image` to refer to label argument (📋)

### `watershed`
- [#7117](https://github.com/scikit-image/scikit-image/issues/7117) — Compute local minima with `ski.morphology.label(ski.morphology.local_minima(image))` (📋)

### `remove_small_objects` / `remove_small_holes`
- [#4003](https://github.com/scikit-image/scikit-image/issues/4003) — Resolve API inconsistency between `min_size` and `area_threshold` parameter names (📋)

### Binary image input convention
- [#7735](https://github.com/scikit-image/scikit-image/issues/7735) — Never implicitly convert binary images: for all functions that require binary inputs, check dtype and do not perform implicit conversion (📋 dormant)
- [#7095](https://github.com/scikit-image/scikit-image/issues/7095) — Unify interface for algorithms that expect binary images: require user to explicitly convert rather than accepting non-binary input implicitly (📋)

---

## transform

### Coordinate conventions (xy → ij)
- [#7728](https://github.com/scikit-image/scikit-image/issues/7728) — Enable ij-coordinate conventions in `skimage.transform` (📋)
- [#7971](https://github.com/scikit-image/scikit-image/issues/7971) — Coordinate / angle conventions in `hough_line` (📋)
- [#7766](https://github.com/scikit-image/scikit-image/issues/7766) — `hough_line_peaks` argument `threshold` needs different default value or better documentation (📋)
- [#1749](https://github.com/scikit-image/scikit-image/issues/1749) — Ensure correct coordinate usage in RANSAC warping example (📋)
- [PR #7883](https://github.com/scikit-image/scikit-image/pull/7883) — Rewrite `_geometric` docstrings for SK2 xy-ij change (🔧 open)
- [PR #7031](https://github.com/scikit-image/scikit-image/pull/7031) — Describe rotation as counter-clockwise in projective transforms (🔧 open)

### `AffineTransform` and geometric transforms
- [#6717](https://github.com/scikit-image/scikit-image/pull/6717#issuecomment-1423602071) — Make behavior of the `shear` parameter in `AffineTransform` consistent: force user to pass a tuple rather than interpreting scalar as `(shear, 0)` (📋)
- [PR #7754](https://github.com/scikit-image/scikit-image/pull/7754) — Refactor transform initialization (keyword-only params, `identity` constructor) (📋 — closed but changes not merged)

### `hough_circle_peaks`
- [#7633](https://github.com/scikit-image/scikit-image/issues/7633) — `hough_circle_peaks` uses xy coordinates, not row/col (📋)

### `radon` / `iradon`
- [#6425](https://github.com/scikit-image/scikit-image/issues/6425) — Center definition in `radon` and `iradon` — proposed change (📋, tagged "Wait for skimage2")
- [PR #6489](https://github.com/scikit-image/scikit-image/pull/6489) — Radon/iradon: rotation center re-definition & user definition support (📋)

### `pyramid_gaussian`
- [#6374](https://github.com/scikit-image/scikit-image/issues/6374) — Clarify that `pyramid_gaussian` returns a generator, not a sequence of images (📋)

### `apply_parallel`
- [PR #5587](https://github.com/scikit-image/scikit-image/pull/5587) — Fix apply parallel mode (avoid unneeded boundary padding) (🔧 open)

---

## util

### Value rescaling / dtype conversion
- [#8009](https://github.com/scikit-image/scikit-image/issues/8009) — `dtype._convert` does not respect `uniform` attribute for int→float conversions (📋)
- [#7295](https://github.com/scikit-image/scikit-image/issues/7295) — `intensity_limits` would be a better name for `dtype_limits` (📋)
- [#1234](https://github.com/scikit-image/scikit-image/issues/1234) — Rename `img_as_*` functions to `rescale_to_*` (📋, [PR #7697](https://github.com/scikit-image/scikit-image/pull/7697), [PR #6318](https://github.com/scikit-image/scikit-image/pull/6318) tagged "Wait for skimage2")

### `clip=True` default
- [#8012](https://github.com/scikit-image/scikit-image/issues/8012) — Reconsider `clip=True` for Skimage 2 (affects `random_noise`) (📋)

---

## API-wide naming and convention cleanups

- [#2538](https://github.com/scikit-image/scikit-image/issues/2538) — Restructuring of API (📋 — umbrella issue: `image` vs `img`, `label_image` vs `labels`, `row`/`col` conventions, new `shapes` module, new `binarize` module)
- [#7733](https://github.com/scikit-image/scikit-image/issues/7733) — Consistently use `label_image` to refer to label argument (📋)
- [#5439](https://github.com/scikit-image/scikit-image/issues/5439) — Consistently use `image` rather than `img`, `arr`, `data`, etc for image inputs (📋)
- [#5359](https://github.com/scikit-image/scikit-image/issues/5359) — Unify API on `seed` keyword for random seeds / generator ([PR #6258](https://github.com/scikit-image/scikit-image/pull/6258)) (📋)
- [#4187](https://github.com/scikit-image/scikit-image/pull/4187) — Replace `im1, im2` with `reference_image, target_image` ([PR #7255](https://github.com/scikit-image/scikit-image/pull/7255), [PR #7322](https://github.com/scikit-image/scikit-image/pull/7322)) (📋)
- [#5439](https://github.com/scikit-image/scikit-image/issues/5439) — Consistently use `num_workers` for thread/process count parameters ([PR #7302](https://github.com/scikit-image/scikit-image/pull/7302)) (📋)
- [#5439](https://github.com/scikit-image/scikit-image/issues/5439) — Audit modules to cluster functions by purpose and "interchangeability" (sklearn-like API) (📋)

---

## Porting checklist

When porting a function from `skimage` to `skimage2`, review the following items:

### Big picture

- [ ] Reconsider API changes that can be addressed with conventional deprecation mechanisms later on. 
- [ ] Look for related discussions, issues and pull requests. Check if things should be merged into the current work item or if they have an impact on it. Close (or comment on) related items if the current item makes them obsolete.

### Value range and dtype
- [ ] **Remove automatic scaling**: The function must work without rescaling input, or offer an explicit `prescale` parameter (e.g., `prescale="legacy"` or `prescale="minmax"`)
- [ ] **Use `_supported_float_type` for conversion to float**: In skimage2 this will yield float32 for (uint8, int8, uint16, int16) instead of float64
- [ ] **Reconsider `clip=True`**: Default should be `clip=False` for floating-point results; `clip=True` should only remain where it clips to the input image's range
- [ ] **Make `data_range` explicit**: Where applicable (e.g., `structural_similarity`), require `data_range` rather than inferring it from dtype
- [ ] **Use `rescale_legacy` / `rescale_minmax`**: If the algorithm needs value-range knowledge, use `skimage2.util.rescale_legacy` or `rescale_minmax`

### Coordinates
- [ ] **Use ij (array) coordinate order**: Change from xy (column, row) to ij (row, column) order in all coordinate pairs, center arguments, and angle definitions
- [ ] **Document the convention change**: Add porting advice using the `@skimage2_change` decorator so the migration guide is auto-populated
- [ ] **Audit all functions that accept or return coordinate pairs, centers, or angles**: These are the most affected by the coordinate convention change

### Boundary modes
- [ ] **Use `scipy.ndimage` mode names**: Replace `numpy.pad` mode names (`symmetric` → `reflect`, `edge` → `nearest`) for consistency
- [ ] **Default to `mode='ignore'` for morphology**: Ensures morphological properties hold near edges (closing is extensive, opening is anti-extensive)
- [ ] **Reconsider default boundary mode for each function**: Evaluate whether the current default makes sense or should be changed (e.g., morphology → `ignore`)

### Morphology
- [ ] **Mirror footprint in dilation**: `skimage2.morphology.dilation` should mirror the footprint (align with `scipy.ndimage.grey_dilation`); `closing` and `black_tophat` also mirror ([#7238](https://github.com/scikit-image/scikit-image/issues/7238))
- [ ] **Separate dense and decomposed footprint APIs**: Deprecate `decomposition` kwarg on `footprint_rectangle` in favor of `footprint_decomposed_rectangle` etc. ([#7729](https://github.com/scikit-image/scikit-image/issues/7729), [PR #7746](https://github.com/scikit-image/scikit-image/pull/7746))

### API uniqueness
- [ ] **Functions should be exposed in only one place**: Remove double exports (e.g., `flood`/`flood_fill` from both `morphology` and `segmentation` → only `morphology`; `label` from both `morphology` and `measure` → single location) ([#7973](https://github.com/scikit-image/scikit-image/issues/7973), [#8117](https://github.com/scikit-image/scikit-image/issues/8117))

### API cleanliness
- [ ] **Force keyword-only arguments**: After the first positional argument (`image`), make all parameters keyword-only
- [ ] **Consistent parameter names**: Use `label_image` not `labels` ([#7733](https://github.com/scikit-image/scikit-image/issues/7733)); use `image` not `img`/`im` ([#2538](https://github.com/scikit-image/scikit-image/issues/2538)); use `seed` not `random_state`/`random_seed` ([#5359](https://github.com/scikit-image/scikit-image/issues/5359))
- [ ] **Rename misleading functions**: e.g., `img_as_ubyte` → `rescale_to_ubyte` ([#1234](https://github.com/scikit-image/scikit-image/issues/1234)); `dtype_limits` → `intensity_limits` ([#7295](https://github.com/scikit-image/scikit-image/issues/7295))
- [ ] **Use `shape` instead of `length` / `n_dim`**: e.g., `binary_blobs(shape=(256, 256))` instead of `binary_blobs(length=256, n_dim=2)` ([PR #7976](https://github.com/scikit-image/scikit-image/pull/7976))

### Testing and documentation
- [ ] **Independent test suite**: Each API namespace must have its own tests; don't share test files between `skimage` and `skimage2`
- [ ] **Porting decorator**: Use `@skimage2_change` decorator to add `PendingSkimage2Change` warnings and auto-populate the migration guide

### Import hierarchy
- [ ] **`skimage2` must not eagerly import `skimage`**: If needed, use lazy/deferred imports
- [ ] **`skimage` may import `skimage2` (via `_skimage2`)**: Implementation lives in `_skimage2`; `skimage2` is the public namespace with `ExperimentalAPIWarning`
