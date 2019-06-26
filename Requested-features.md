# WARNING: 

**this page has not been updated for a while and does not reflect our current top priorities...**
In doubt, open an issue.

## Administrative and web

* Improve website (ask Stéfan for details)
* Get interactive gallery running again
* Add survey to website (see e.g. https://getsitecontrol.com/)

## Implement Algorithms

* Add Eldad Afik's [ring detector](https://github.com/eldad-a/ridge-directed-ring-detector)
* Add [BM3D denoising](https://www.researchgate.net/publication/246418250_Image_denoising_with_block-matching_and_3D_filtering) (see also [IPOL publication](http://www.ipol.im/pub/art/2012/l-bm3d/))
* [Enhanced Correlation Coefficient](http://ieeexplore.ieee.org/abstract/document/4515873/) (useful for registration)
* Contour following as described in Suzuki, S. and Abe, K., "Topological Structural Analysis of Digitized Binary Images by Border Following". CVGIP 30 1, pp 32-46 (1985).
* Unify [image registration](http://pyimreg.github.io/)
* [COSFIRE](http://www.cs.rug.nl/~george/articles/PAMI2013.pdf) [see also [George Azzopardi's publications](http://www.cs.rug.nl/~george/research-activities/)]
* Full implementation of [dynamic time warping](http://www.jstatsoft.org/v31/i07/) [also see [R package](http://dtw.r-forge.r-project.org/)--but don't study their GPL'd code]
* [Fast Radon Transform](http://www.pnas.org/content/103/51/19249.full)
  - Brady, "A Fast Discrete Approximation Algorithm for the Radon Transform", SIAM J. Comput., 27(1), 2006
  - A fast digital Radon transform--An efficient means for evaluating the Hough transform WA Götz, HJ Druckmüller - Pattern Recognition, 1996
* [Face detection](https://groups.google.com/d/msg/scikit-image/Vx0hqtp9pyc/exKUsD_BEZUJ)
  - Largely implemented: https://github.com/scikit-image/scikit-image/pull/1570
* Graph cut segmentation
  - Partially implemented as part of Region Adjacency Graph work
* [Image colorization](http://www.cs.huji.ac.il/~yweiss/Colorization/).
* Fast 2D convex hull (consider using CellProfiler version).
  [Algorithm overview](http://www.tcs.fudan.edu.cn/rudolf/Courses/Algorithms/Alg_cs_07w/Webprojects/Zhaobo_hull/index.html#section26>).
  [One free implementation](http://cm.bell-labs.com/cm/cs/who/clarkson/2dch.c>).
  (Compare against current implementation.)
* ~~Convex hulls of objects in a labels matrix (simply adapt current convex hull 
  image code--this one's low hanging fruit).  Generalise this solution to also
  skeletonize objects in a labels matrix.~~
* ~~Binary features (BRIEF, BRISK, FREAK) (gsoc project).~~
* ~~[STAR features](http://pr.willowgarage.com/wiki/Star_Detector>) (gsoc project).~~
* [Blurring kernel estimation](https://groups.google.com/forum/?fromgroups#!searchin/scikit-image/challenge/scikit-image/phSilruONQE/D-L_3GmL_QAJ); also see [this paper](http://cg.postech.ac.kr/research/fast_motion_deblurring/)
* [Blob Detection](https://en.wikipedia.org/wiki/Blob_detection)
   * ~~Laplacian of Gaussian(LoG)~~
   * ~~Difference of Gaussians(DoG)~~
   * ~~Determinant of Hessian~~
   * Hessian Laplace
   * Maximally stable extremum regions(MSER) [in progress by Vighnesh]

## Drawing (directly on an ndarray)

* ~~Wu's algorithm for circles (PR submitted)~~
* Text rendering [using matplotlib](https://gist.github.com/pelson/bf7cd805ea2d3eabc6a4) [another example](https://gist.github.com/neothemachine/ec1d11172d4edf8221af); all drawing primitives can be done via matplotlib, now that it is a dependency
* ~~Add anti-aliasing~~


## Adapt existing code for use

These snippets and packages have already been written.  Some need to be
modified to work as part of the scikit, others may be lacking in documentation
or tests.

   * 2D image warping via thin-plate splines [ask Zach Pincus]


## Rework linear filters

* Should take kernel or function for parameter (currently only takes function)
* Kernel shape should be specifiable (currently defaults to image shape)
* Fast, SSE2 convolution (see prototype in pull requests) [let's see where LLVM + GPU frameworks go]

## io

* Update `qt_plugin.py` and other plugins to view collections [initial version done for matplotlib, but can be much improved]

## viewer

* Improve the paint tool to be smooth
* ~~Using the visualization tools, add an FFT-domain image editor~~ [done as external tool by Vighnesh]
* Add fuzzy and lasso selectors
* Reimplement viewer in Javascript

## docs

* Finish up interactive Docker gallery
* Add examples to the gallery
* Write topics for the [user guide](http://skimage.org/docs/dev/user_guide.html).
* Integrate BiBTeX plugin into Sphinx build
* ~~Export examples as IPython notebooks~~

## Build and testing

* ~~Update Travis CI to also test examples in docs~~

## Merge code provided by [CellProfiler](http://www.cellprofiler.org) team

* ~~Roberts filter - convolution with diagonal and anti-diagonal
  kernels to detect edges~~
* ~~Minimum enclosing circles of objects in a labels matrix~~ -- can be done using regionprops
* spur removal, thinning, thickening, and other morphological operations on
  binary images, framework for creating arbitrary morphological operations
  using a 3x3 grid.

Their SVN repository is read-accessible at

* https://svn.broadinstitute.org/CellProfiler/trunk/CellProfiler/cellprofiler

The files for the above algorithms are

* https://svn.broadinstitute.org/CellProfiler/trunk/CellProfiler/cellprofiler/cpmath/cpmorphology.py
* https://svn.broadinstitute.org/CellProfiler/trunk/CellProfiler/cellprofiler/cpmath/filter.py

There are test suites for the files at

* https://svn.broadinstitute.org/CellProfiler/trunk/CellProfiler/cellprofiler/cpmath/tests/test_cpmorphology.py
* https://svn.broadinstitute.org/CellProfiler/trunk/CellProfiler/cellprofiler/cpmath/tests/test_filter.py

Quoting a message from Lee Kamentsky to Stefan van der Walt sent on
5 August 2009::

  We're part of the Broad Institute which is non-profit. We would be happy
  to include our algorithm code in SciPy under the BSD license since that is
  more appropriate for a library that might be integrated into a
  commercial product whereas CellProfiler needs the more stringent
  protection of GPL as an application.

In 2010, Vebjorn Ljosa officially released parts of the code under a
BSD license ([BSD license announcement](http://skimage.org/docs/dev/cell_profiler.html) | [original message](http://groups.google.com/group/scikits-image/browse_thread/thread/c4f8fc584bfd839d)).

Thanks to Lee Kamentsky, Thouis Jones and Anne Carpenter and their colleagues
who contributed.