[Current porting roadmap](https://github.com/scikit-image/scikit-image/wiki/skimage2-porting-roadmap)

Other lists and resources that touch and inform this document:

- [Meta-issue: pending API changes for 1.0 #5439](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796) ([comment](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796) pulled into this doc on 2023-02-10)
- [A pragmatic pathway towards skimage2 (discuss.scientific-python.org/t/530)](https://discuss.scientific-python.org/t/a-pragmatic-pathway-towards-skimage2/530/10)
- [Restructuring of API #2538](https://github.com/scikit-image/scikit-image/issues/2538)
- [skimage2 API (GitHub Project)](https://github.com/orgs/scikit-image/projects/4)
- [Registration and warping (GitHub Project)](https://github.com/orgs/scikit-image/projects/5) proposes designing our API for n-dimensional registration.
- [Old HackMD version of this list](https://hackmd.io/f4_EjhYURxGvxqzaEjPeBQ?both)
- Timeline & process from [skimage2 coordination meeting](https://github.com/scikit-image/skimage-archive/blob/main/meeting-notes/2024/2024-01-29_skimage2-meeting.md#timeline--process) on January 29, 2024

## Proposed API changes surrounding skimage2

(These were identified during porting sprints/meetings.)

These changes are difficult to do with deprecations.

### Whole library

- [ ] Consistently **preserve the range of user-provided inputs** [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
    - How do we handle this for functions that *do* need to know the range?
    - Examples?
        - [structural_similarity](https://scikit-image.org/docs/stable/api/skimage.metrics.html#skimage.metrics.structural_similarity)
    - If range needs to be known, it is a required user keyword, `data_range=...`.
  - See also this argument in [#3009 (comment)](https://github.com/scikit-image/scikit-image/issues/3009#issuecomment-644533409) for not rescaling to [0, 1], [#5281 (comment)](https://github.com/scikit-image/scikit-image/pull/5281#issuecomment-864646679), and [Remove preserve_range kwarg #6319](https://github.com/scikit-image/scikit-image/pull/6319)
  - [ ] Remove `preserve_range` and don't scale cval in `skimage.transform.warp` [#7336](https://github.com/scikit-image/scikit-image/issues/7336)
  - Funcs using `img_as_float` internally: [Tracking: Optional range preservation #7796](https://github.com/scikit-image/scikit-image/issues/7796)
  - **Sprint: No need for cval rescale, once `preserve_range` is always True in skimage2**
- [ ] **Functions** that take in x/y (transposed) coordinates **should take axis-aligned (aka rc) coordinates** instead. [#5439 (Juan's request)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-866642190), [#5439 (Greg's list)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796). related: [#2275](https://github.com/scikit-image/scikit-image/issues/2275)
    - past tentative work (closed PR): [#3148](https://github.com/scikit-image/scikit-image/pull/3148)
	- our [coordinate conventions](https://scikit-image.org/docs/stable/user_guide/numpy_images.html#coordinate-conventions)
    - [OpenCV?](https://stackoverflow.com/questions/25642532/opencv-pointx-y-represent-column-row-or-row-column)
	- **Sprint: Still want this for skimage2!** Will need to screen our API for where this applies...
- [ ] **Unify boundary extension mode names** used across the library. [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
  - Currently we have 21 functions that use boundary mode names compatible with [scipy.ndimage](https://docs.scipy.org/doc/scipy/tutorial/ndimage.html#ndimage-interpolation-modes) while we have another set of 12 functions that use names compatible with `numpy.pad`. Filtering/morphology functions tend to use the scipy.ndimage names while those in restoration/transforms tend to use the NumPy ones. Out of these the subtle difference between reflect/mirror/symmetric can be quite confusing to users with reflect unfortunately being a valid name, but with different behavior in the two conventions!
  - [list](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-903344391) of specific functions following each convention
  - **Sprint: We probably want to follow `scipy.ndimage` for skimage2!**
- Promote small integer types to float32 instead of float64. Conserves memory and may have some performance benefit, but can change precision of resulting floating point computations [#6310](https://github.com/scikit-image/scikit-image/issues/6310). cuCIM already changed to this convention in June 2022 because the benefit of float32 vs. float64 for performance is large on GPU ([cucim#278](https://github.com/rapidsai/cucim/pull/278))

### `skimage.feature`

- [ ] `skimage.feature.canny`'s `mode` argument should not default to `constant`, since that usually results in an edge on the boundary. [#6874 (comment)](https://github.com/scikit-image/scikit-image/pull/6874#issuecomment-1500554308) [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1500549134)
	- **Sprint: still relevant, should be changed to `"nearest"`**
- [x] Use Euclidean distance in `skimage.feature.peak_local_max` as new default for the `p_norm` parameter [#6608](https://github.com/scikit-image/scikit-image/issues/6608)
	- **Sprint: still relevant and agree**
    - Implemented in [#8039](https://github.com/scikit-image/scikit-image/pull/8039)

### `skimage.filters`

- [ ] Switch the sign of the internal Laplace operator in `skimage.filters.laplace` so that it returns a negative number at the position of a maximum. [#7357](https://github.com/scikit-image/scikit-image/issues/7357)

### `skimage.measure`

- Change regionprops so that indices match labels [#2755](https://github.com/scikit-image/scikit-image/issues/2755)
    - Return a dictionary, keyed on `label`, instead of a list: `{1: RegionProp<label=1>, 2: RegionProp<label=2>, ...}`
    - Instead of dictionary, perhaps we return a set.
	- **Sprint: come back later with Juan's perspective...**

### `skimage.morphology`

- [ ] Update API and behavior of morphological filters as described in [#7238](https://github.com/scikit-image/scikit-image/issues/7238). Change default mode to `"ignore"` to have less impact
	- **Sprint: still want this and need skimage2**
- [ ] Set `mirror` to same value for gray and binary morphology operators (see [#6695](https://github.com/scikit-image/scikit-image/pull/6695))

### `skimage.restoration`

- [ ] Remove default clipping and switch to `clip=False` as the new default in deconvolution functions in `skimage.restoration` [#7477 (comment)](https://github.com/scikit-image/scikit-image/pull/7477#discussion_r1712749908).
    - `clip` is useful since restoration often produces ringing, but agreed it should not be on by default.
    - Remove `clip` and encourage user to provide `data_range`. We need `data_range` for clipping anyway.
	- **Sprint: keep for skimage2**

### `skimage.segmentation`

- [ ] In `watershed` function, compute local minima with `ski.morphology.label(ski.morphology.local_minima(image))` [#7117](https://github.com/scikit-image/scikit-image/issues/7117)?
	- **Sprint: keep for skimage2**

### `skimage.transform`

- [ ] Make behavior of the `shear` parameter in `skimage.transform.AffineTransform` consistent [#6717 (comment)](https://github.com/scikit-image/scikit-image/pull/6717#issuecomment-1423602071
    - **Sprint decision:** Passing in a single scalar value shouldn't be interpreted as `shear_x, shear_y = (shear, 0)`. Force user to pass a tuple. )

---

## Proposed API changes, doable independent of skimage2

These should be doable with normal deprecations, right away.

- [ ] Add a `coordinates` or similar flag to each function in `skimage.transform`, to change it from working with `xy` to `rc`. For 2.0, we'll change the default from `xy` to `rc`.
  - See "Functions that take in x/y (transposed) coordinates should take axis-aligned (aka rc) coordinates instead" above.
- [ ] Maybe consolidate footprint generating functions in their public `footprint` namespace or even `skimage.shapes` module? [#2538](https://github.com/scikit-image/scikit-image/issues/2538)
  - `ski.morphology.footprint.disk` vs `ski.morphology.footprint_disk`? Probably will stick to single level deep submodule, to make it easier to discover: `footprint_*`.
  - [x] [Replace square, rectangle, cube with footprint_rectangular #7566](https://github.com/scikit-image/scikit-image/pull/7566)
  - [ ] [Refactor to skimage.morphology.footprint_ellipse #7628](https://github.com/scikit-image/scikit-image/pull/7628)
- [ ] Use consistent API and parameters for footprint generation. [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
  - These are currently a mess of size, width, height, m, n, radius, etc. [#4536](https://github.com/scikit-image/scikit-image/issues/4536). I would argue that we really only need a n-dimensional rectangle implementation rather than separate square, rectangle, cube, etc. Likewise an n-dimensional sphere (or more generally an n-dimensinal ellipse) rather than ball and disk.I would argue that the shape is not quite right currently in disk/ball/ellipse generation functions and should be changed (needing adjustment by 0.5 pixels internally): [discussion under "Use a consistent API (e.g. using radius) ..."](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
  - **Sprint:** Use `selem_type(shape=...)`. Default to 2D name, since that's the most common use-case, but support higher-dimensional (at least 3). For circle `disk(shape=(3, 3))` for sphere `disk(shape=(3, 3, 3))`. `disk` can also support ellipse/ellipsoid, it's not too confusing. 
    Other names: `rectangle`
    Examples from diplib's [ShapeCode](https://diplib.org/diplib-docs/dip-StructuringElement.html#dip-StructuringElement-ShapeCode)
- [ ] Prefer composed footprints as default where possible (`decomposition="sequence"`) for performance reasons
- [ ] Create nicer container for decomposed footprints, that's still usable as a primitive tuple or similar
    - E.g., dataclass
    - Must allow for easy conversion to dense footprint
    - Should have `repr` that renders it intuitively (display dense version)
- [ ] `binary_` morphological functions should be deprecated because they use SciPy's (regressed) slow versions under the hood [scipy/scipy#13991](https://github.com/scipy/scipy/issues/13991), [#1990](https://github.com/scikit-image/scikit-image/issues/1190)
  - If we add back a faster binary version at some point, can just do it internally for binary input
  - [ ] [Deprecate slow `binary_*` functions in skimage.morphology #7665](https://github.com/scikit-image/scikit-image/pull/7665)
- [ ] Turn `skimage.io` module into a thin wrapper around imageio [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
  - [x] [Deprecate skimage.io plugin infrastructure #7353](https://github.com/scikit-image/scikit-image/pull/7353)
- [ ] Unify interface for algorithms that expect binary images. Either, only accept binary images ([maybe preferred](https://github.com/scikit-image/scikit-image/pull/7095#issuecomment-1829765667)) or convert implicitly to binary images everywhere. [#7095 (comment)](https://github.com/scikit-image/scikit-image/pull/7095#issuecomment-1693596992)
    - Team sense: require user to explicitly convert. This avoids accidentally accepting the wrong argument (user passes in image, instead of mask, e.g.).
    - Not skimage2, can be done right now.
- [ ] Remove legacy property names. We have some properties that have even been renamed twice, leaving a mess of legacy names that are still supported (and, hence, tested), which represents a certain maintenance burden. [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
    - Not documented, so really no problem, and not urgent for skimage2.
    - **Sprint: We can deprecate and remove these any time we like (e.g., right now).**
- [ ] In `skimage.draw`, accept coordinates as a single keyword value, e.g. `center=(0,1)`, rather than splitting into `row=0` and `col=1`, as it is currently done. This will allow us to extend to N-D in the future. [#2538 (comment)](https://github.com/scikit-image/scikit-image/issues/2538#issuecomment-531203041)
    - `ski.draw.circle_perimeter(r, c, radius, method='bresenham', shape=None)`
    - Typically called as `circle_perimeter(10, 10, 50)`
    - Could change outside of skimage2, but would then become: `circle_perimeter(center=(10, 10), radius=50)` (via keyword-only arguments)
    - **Sprint: deprecate using positional arguments for separate dimensions, use stuff like `center`**
- [ ] Consistently use `label_image` as the parameter name refering to label images. [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
    - [ ] In docstrings, docs, plain English, use "label image" everywhere instead of "labeled image" and "labels image" (unless it's actually part of the meaning of the sentence, e.g., "... and we end up with a labeled image").
- [ ] Consistently use `image` rather than `img`, `arr`, `data`, etc for image inputs. [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
- [x] Move `skimage.future.graph` to `skimage.graph`. [#3105](https://github.com/scikit-image/scikit-image/issues/3105)
  - Completed in [#6674](https://github.com/scikit-image/scikit-image/pull/6674)
- [x] Change `output` to `out` in `skimage.filters.gaussian` for consistency with other skimage functions supporting output to a user-provided array. [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
  - Older use of an in_place kwarg was already deprecated some in places in 0.19.
  - [x] [Deprecate output and positional args in filters.gaussian #7225](https://github.com/scikit-image/scikit-image/pull/7225)
- [ ] Make functions in `skimage.filters.threshold` behave consistently. [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
  - Many currently return a numeric threshold value, but some return a thresholded image instead. 
  - **Sprint:**
      - There are three cases to deal with:
          1. Function that returns threshold
          2. Threshold can be scalar or array
          3. Function that computes thresholded image directly
      - Suggested interface:
        `threshold_*` -> scalar or array threshold
        `thresholded_image_*` -> thresholded image
      - Can be done outside `skimage2`
      - May want to flesh out the collection of functions so that we can (in most cases) *either* calculate the threshold image or the threshold value(s).
- [ ] Consistently use `num_workers` / `workers` for any parameter related to the number of threads/processes [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796) 
  - [ ] [Use num_workers instead of alternate parameter names #7302](https://github.com/scikit-image/scikit-image/pull/7302), WIP waiting for SPEC
  - **Sprint: agreed to standardize our library on `num_workers`**
- [ ] Resolve API inconsistency between the parameter names `min_size` and `area_threshold` in `remove_small_holes` and `remove_small_objects` [#4003](https://github.com/scikit-image/scikit-image/issues/4003)
  - **Sprint: Not a strong preference, but seems like agreement to move back to `min_size`** (for now, will check again)
- [ ] Address nomenclature for `perimeter`, `area`, `volume` in `regionprops` for 2D and 3D cases [#3812](https://github.com/scikit-image/scikit-image/issues/3812).
    - S: [my suggestion](https://github.com/scikit-image/scikit-image/issues/3812#issuecomment-2322941472)
- [x] Remove `skimage.viewer` module as napari is a more actively developed and more powerful third-party alternative. [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
- [X]  Unify API on seed keyword for random seeds / generator [#5359](https://github.com/scikit-image/scikit-image/issues/5359)
  - [x] [Unify API on seed keyword for random seeds / generator](https://github.com/scikit-image/scikit-image/pull/6258)
- [x] Where function signatures still use `im1, im2`, finally replace them with either `image0, image1` or `reference_image, target_image`. [#4187](https://github.com/scikit-image/scikit-image/pull/4187)
   - [x] [Deprecate function plot_matches in favor of plot_matched_features #7255](https://github.com/scikit-image/scikit-image/pull/7255)
   - [x] [Standardize function signature of compare_images. #7322](https://github.com/scikit-image/scikit-image/pull/7322)
- [ ] Audit our modules to cluster functions based on purpose and "interchangeability". [#5439 (comment)](https://github.com/scikit-image/scikit-image/issues/5439#issuecomment-1046269796)
  - > "The "big picture" in this case is to be sklearn-like in that it will enable easier interoperability between skimage and libraries replicating or extending the skimage API."
  - TODO: The comment above missing, and the link in the issue is broken. Please clarify the intent / meaning of this item.
- [ ] Potentially move thresholding functions to their own new submodule, e.g. `skimage.binarize`. [#2538](https://github.com/scikit-image/scikit-image/issues/2538)
  - S: `binarize` doesn't fit for me with other submodule names; `threshold` would be fine?
      - In this case, we can also immediately rename the functions to whatever we want. Recall `threshold_image_*`  vs `threshold_` discussion.
- [ ] Rename `skimage.util.img_as_*` functions to `rescale_to_*`. [#1234](https://github.com/scikit-image/scikit-image/issues/1234)
  - S: +1 With scaling / data-type range interpretation deprecated in most contexts, it makes sense to be explicit here.
  - [ ] [Rename img_as_* functions to rescale_to_* #7697](https://github.com/scikit-image/scikit-image/pull/7697)
