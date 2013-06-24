[``scikit-image``](http://skimage.org) is an image processing library that builds on top of
[SciPy](http://scipy.org).  Our aim is to have a clean, Pythonic interface, with
easy-to-understand examples.  ``scikit-image`` is used in research,
industrial applications, and teaching.  In this sprint,
we'll focus on:

- Porting to Python 3 without ``2to3`` (also see [this PR](https://github.com/scikit-image/scikit-image/pull/538#issuecomment-17140608)).
- Reviewing outstanding pull requests (See [PR page](https://github.com/scikit-image/scikit-image/pulls))
- Adding fixes to outstanding issues
    - [Add CIELUV color conversion](https://github.com/scikit-image/scikit-image/issues/548)
    - [Allow ``imsave`` to save file handle](https://github.com/scikit-image/scikit-image/issues/533)
    - [Fix gaps in ellipse drawing](https://github.com/scikit-image/scikit-image/issues/481)
    - [Fix dtype compatibility of rank filters](https://github.com/scikit-image/scikit-image/issues/466)
    - [Fix return value of ``corner_foerstner``](https://github.com/scikit-image/scikit-image/issues/465)
- Refactoring the I/O plugin infrastructure (also see [this thread](https://groups.google.com/d/msg/scikit-image/M0JvD7zzy08/lrF1KaQqePIJ)).
- Updating the user guide and adding more examples

...or simply bring your idea along and we'll help you implement it!