# Complexity reference

Assume for this page that the image has resolution ```m```x```n```, where ```m```>=```n```.

| Algorithm | Complexity | Benchmarks |
| --- | --- | --- |
| Reading in the image | mn | |
| [SVD](https://en.wikipedia.org/wiki/Singular_value_decomposition) | mn^2 | |
| Matrix Convolution filter with ixi mask | mni^2 | |
| Canny Edge Detection | mn log(mn) | |