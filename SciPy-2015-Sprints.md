Key
---
X : solved
- : no simple solution

```
nosetests --with-timer --timer-top-n 20

As of 661b8e60c0c820aefbf695320e0edb510e50a174

[X] skimage.io.tests.test_multi_image.TestMultiImage.test_getitem: 3.2813s
[-] skimage.restoration.tests.test_restoration.test_unsupervised_wiener: 3.0921s
    Note: https://github.com/yalsayyad/scikit-image/blob/demos/examples/uSupWeinerTest.ipynb
[X] skimage.filters.rank.tests.test_rank.test_entropy: 2.2910s
[X] skimage.io.tests.test_multi_image.TestMultiImage.test_concatenate: 2.1498s
[X] skimage.feature.tests.test_censure.test_keypoints_censure_moon_image_star: 1.9726s
[-] skimage.transform.tests.test_radon_transform.test_radon_iradon('cubic', 'shepp-logan'): 1.6627s
[X] skimage.feature.tests.test_blob.test_blob_log: 1.4323s
[X] skimage.filters.rank.tests.test_rank.test_compare_8bit_unsigned_vs_signed: 1.3723s
[X] skimage.filters.rank.tests.test_rank.test_compare_8bit_vs_16bit: 1.3387s
[ ] skimage.segmentation.tests.test_random_walker.test_spacing_1: 1.2652s
[X] skimage.feature.tests.test_censure.test_keypoints_censure_moon_image_octagon: 1.1049s
[looking] skimage.transform.tests.test_radon_transform.test_iradon_sart: 1.0691s
[X] skimage.restoration.tests.test_denoise.test_nl_means_denoising_3d: 1.0381s
[-] skimage.io.tests.test_pil.test_all_color: 0.8926s
[ ] skimage.graph.tests.test_heap.test_heap: 0.7830s
[ ] skimage.segmentation.tests.test_random_walker.test_multispectral_3d: 0.5528s
[ ] skimage.morphology.tests.test_watershed.TestWatershed.test_watershed09: 0.5276s
[ ] skimage.segmentation.tests.test_felzenszwalb.test_minsize: 0.5207s
[ ] skimage.feature.tests.test_blob.test_blob_doh: 0.5067s
[ ] skimage.feature.tests.test_orb.test_keypoints_orb_desired_no_of_keypoints: 0.4416s
----------------------------------------------------------------------
Ran 1342 tests in 57.874s

OK (SKIP=47)
```