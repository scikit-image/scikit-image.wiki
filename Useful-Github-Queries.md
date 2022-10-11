## Common queries used to find stalled issues, outstanding work items, etc.

This is for searching github.com, common git commands and problems can be found in [this repo](https://github.com/git-tips/tips)

Basic github search info is on [their page](https://help.github.com/articles/using-search-to-filter-issues-and-pull-requests/), here we provide some convienient clickable links

### [Dormant issues](https://github.com/scikit-image/scikit-image/labels/%3Asleeping%3A%20Dormant)

### Open pull requests
[with at least one approval](https://github.com/numpy/numpy/pulls?utf8=%E2%9C%93&q=state%3Aopen+type%3Apr+review%3Aapproved)

[sorted by least-commented](https://github.com/numpy/numpy/pulls?q=is%3Apr+is%3Aopen+sort%3Acomments-asc). Exposes PRs that have not gotten any feedback

[sorted by most-commented](https://github.com/numpy/numpy/pulls?q=is%3Apr+is%3Aopen+sort%3Acomments-desc). Maybe time to close/merge and move on?

[sorted by oldest](https://github.com/numpy/numpy/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc)

[sorted by least-recently-updated](https://github.com/numpy/numpy/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc)

[with no labels](https://github.com/numpy/numpy/pulls?q=is%3Aopen+is%3Apr+no%3Alabel)
