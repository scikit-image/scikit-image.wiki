* Clean-up
  * Move and deprecate functions
    * `canny` from `filter` to `feature`
    * `threshold_*` from `filter` to `exposure`
  * Refactor `canny` detector so that we can use non-maximal filtering on its own (this would have been useful for teaching)
* Fixes
  * Fix watershed tie-breaking for boundaries
  * Update active image for `skimage.viewer` tools when a new image is opened (the displayed image changes, but the image used for filter doesn't currently change)
  * Fix blitting behavior for `skimage.viewer`.
* Improvements
  * Add `int64` support to our `img_as_*` functions
  * Deprecate `filter` module and rename to `filters` or `filtering` (so we don't shadow the builtin `filter`)
* Features
  * Add IPython widgets for replicating `skimage.viewer.canvastools`
  * Add flag to normalize gradients in Canny edge detector so that the threshold values don't need to be adjusted as you change `sigma`
  * There's also an old list of [[requested features]]