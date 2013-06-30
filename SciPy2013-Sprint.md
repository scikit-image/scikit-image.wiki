[``scikit-image``](http://skimage.org) is an image processing library that builds on top of
[SciPy](http://scipy.org).  Our aim is to have a clean, Pythonic interface, with
easy-to-understand examples.  ``scikit-image`` is used in research,
industrial applications, and teaching.  In this sprint,
we'll focus on:

- ~~Porting to Python 3 without ``2to3`` (also see [this PR](https://github.com/scikit-image/scikit-image/issues/607)).~~ PR [620](https://github.com/scikit-image/scikit-image/pull/620)
- Reviewing outstanding pull requests (See [PR page](https://github.com/scikit-image/scikit-image/pulls))
- Adding fixes to outstanding issues
    - [Add CIELUV color conversion](https://github.com/scikit-image/scikit-image/issues/548)
    - ~~[Allow ``imsave`` to save file handle](https://github.com/scikit-image/scikit-image/issues/533)~~ PR [613](https://github.com/scikit-image/scikit-image/pull/613)
    - ~~[Fix gaps in ellipse drawing](https://github.com/scikit-image/scikit-image/issues/481)~~PR [510](https://github.com/scikit-image/scikit-image/pull/510)
    - ~~[Fix dtype compatibility of rank filters](https://github.com/scikit-image/scikit-image/issues/466)~~ PR [621](https://github.com/scikit-image/scikit-image/pull/621)
    - [Fix return value of ``corner_foerstner``](https://github.com/scikit-image/scikit-image/issues/465)
- Refactoring the I/O plugin infrastructure (also see [this thread](https://groups.google.com/d/msg/scikit-image/M0JvD7zzy08/lrF1KaQqePIJ)).
- Adding IPython notebook generation to the gallery
- Updating the user guide and adding more examples
    - The user guide needs more topic and goal-specific tutorials targeted to people new to image processing
    - If you find any [functions](http://scikit-image.org/docs/dev/api/api.html) or
      [gallery examples](http://scikit-image.org/docs/dev/auto_examples/) confusing or
      lacking in details, we'll help you improve the documentation and examples so that
      everyone benefits.

...or simply bring your idea along and we'll help you implement it!