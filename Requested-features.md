# WARNING: 

**This page is updated infrequently, and does not always reflect our current top priorities. Please refer to the [Feature request issue tag](https://github.com/scikit-image/scikit-image/labels/%3Apray%3A%20Feature%20request) instead.**

Before adding a new feature, please discuss it on the [developer forum](https://discuss.scientific-python.org/c/contributor/skimage) first.

## Administrative and web

* Port website to Hugo (ask Stéfan for details)
* Get interactive gallery running again
* Add survey to website (see e.g. https://getsitecontrol.com/)

## Implement Algorithms

* Rotational symmetry feature detectors (see Ch 4 of Björn Johansson's thesis, [Low Level Operations and Learning in Computer Vision](http://www.diva-portal.org/smash/get/diva2:244321/FULLTEXT02.pdf))
* Add Eldad Afik's [ring detector](https://github.com/eldad-a/ridge-directed-ring-detector)
* Add [BM3D denoising](https://www.researchgate.net/publication/246418250_Image_denoising_with_block-matching_and_3D_filtering) (see also [IPOL publication](http://www.ipol.im/pub/art/2012/l-bm3d/))
* [Enhanced Correlation Coefficient](http://ieeexplore.ieee.org/abstract/document/4515873/) (useful for registration)
* Contour following as described in Suzuki, S. and Abe, K., "Topological Structural Analysis of Digitized Binary Images by Border Following". CVGIP 30 1, pp 32-46 (1985).
* Unify [image registration](http://pyimreg.github.io/)
* [COSFIRE](http://www.cs.rug.nl/~george/articles/PAMI2013.pdf) [see also [George Azzopardi's publications](http://www.cs.rug.nl/~george/research-activities/)]
* [Fast Radon Transform](http://www.pnas.org/content/103/51/19249.full)
  - Brady, "A Fast Discrete Approximation Algorithm for the Radon Transform", SIAM J. Comput., 27(1), 2006
  - A fast digital Radon transform--An efficient means for evaluating the Hough transform WA Götz, HJ Druckmüller - Pattern Recognition, 1996
* Fast 2D convex hull (consider using CellProfiler version).
  [Algorithm overview](https://web.archive.org/web/20100306010010/http://www.tcs.fudan.edu.cn/rudolf/Courses/Algorithms/Alg_cs_07w/Webprojects/Zhaobo_hull/index.html#section26).
  [One free implementation](https://web.archive.org/web/19980715014112/http://cm.bell-labs.com/cm/cs/who/clarkson/2dch.c).
  (Compare against current implementation.)
* [Blurring kernel estimation](https://groups.google.com/forum/?fromgroups#!searchin/scikit-image/challenge/scikit-image/phSilruONQE/D-L_3GmL_QAJ); also see [this paper](http://cg.postech.ac.kr/research/fast_motion_deblurring/)
* [Blob Detection](https://en.wikipedia.org/wiki/Blob_detection)
   * ~~Laplacian of Gaussian(LoG)~~
   * ~~Difference of Gaussians(DoG)~~
   * ~~Determinant of Hessian~~
   * Hessian Laplace
   * Maximally stable extremum regions(MSER) [in progress by Vighnesh]

## Drawing (directly on an ndarray)

* Text rendering [using matplotlib](https://gist.github.com/pelson/bf7cd805ea2d3eabc6a4) [another example](https://gist.github.com/neothemachine/ec1d11172d4edf8221af); See [#877](https://github.com/scikit-image/scikit-image/issues/877)

## Adapt existing code for use

These snippets and packages have already been written.  Some need to be
modified to work as part of the scikit, others may be lacking in documentation
or tests.

   * 2D image warping via thin-plate splines [ask Zach Pincus]


## Rework linear filters

* Should take kernel or function for parameter (currently only takes function)
* Kernel shape should be specifiable (currently defaults to image shape)
* Fast, SSE2 convolution (see prototype in pull requests) [let's see where LLVM + GPU frameworks go]
* [Correlation with sparse kernels](https://github.com/jni/skan/blob/ce6b0af1b6541371cbaa173c866694cc3ed3d659/skan/vendored/thresholding.py#L19-L71)

## viewer

_Slated for deprecation_

* Improve the paint tool to be smooth
* Add fuzzy and lasso selectors
* Reimplement viewer in Javascript

## docs

* Finish up interactive Docker gallery
* Add examples to the gallery
* Write topics for the [user guide](http://skimage.org/docs/dev/user_guide.html).
