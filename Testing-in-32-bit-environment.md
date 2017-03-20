Description
-----------

Sometimes, there is a need to debug the library in 32-bit environments. Providers of continuous integration (CI) services (Travis CI, AppVeyor), however, do not support the creation of such kind of instances.

Instructions
------------

All of the steps below are written in the assumption that you have `docker` installed, configured, and running.

__Step 1.__ Get a local copy of `scikit-image`, and switch to the branch you are going to test (`master` in our case):
```
cd scikit-image
git checkout master
git pull
```

__Step 2.__ Get the following `docker` image:
```
docker pull matthewbrett/trusty:32
docker run --rm -ti -e PYTHON_VERSION=2.7 -v $PWD:/io matthewbrett/trusty:32 /bin/bash
```

__Step 3.__ Install the basic dependencies:
```
pip install Cython numpy nose
# Matplotlib i686 wheels are not on pypi
pip install -f https://5cf40426d9f06eb7461d-6fe47d9331aba7cd62fc36c7196769e4.ssl.cf2.rackcdn.com matplotlib
```

__Step 4.__ Execute the tests (specific one, in this example):
```
cd /io  # now in scikit-image directory from host
pip install -e .
nosetests skimage/filters/tests/test_thresholding.py:test_threshold_minimum
```

Acknowledgments
---------------

Thanks to Matthew Brett (https://github.com/matthew-brett) for providing this manual.

https://github.com/scikit-image/scikit-image/issues/2527#issuecomment-283220552