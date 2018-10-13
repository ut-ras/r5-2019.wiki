# RAS Region V Robotics Software Reading List

## Languages
- Python 3, for vision and control
    - [A few (many actually) Python tips](https://www.youtube.com/watch?v=OSGv2VnC0go) - watch this for some tips on how to be more 'pythonic'
    - Take a look at ```threading``` and ```multiprocessing```
- C++ / Arduino
    - May also be used to implement computations used in vision or decision making algorithms, and called as Python modules
- [Rust?](https://doc.rust-lang.org/book/2018-edition/foreword.html)

## Frameworks
- OpenCV (See below)
- Numpy (with emphasis on linear algebra)
- Possible web server run using [flask](http://flask.pocoo.org/) or [django](https://www.djangoproject.com/); this server would be used for controlling multiple robots or providing a debug output.

## OpenCV
[OpenCV](https://opencv.org/) will be used to identify obstacles, cubes, the mothership, etc.

- [Good general tutorials on OpenCV for Python](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_tutorials.html)
- Relevant algorithms:
	- SIFT: Scale Invariant Feature Transform
		- a feature detector specializing in edges
		- old-ish (2004) but still quite effective
		- good tutorial [here](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_feature2d/py_matcher/py_matcher.html)

	- SURF: Speeded Up Robust Features
		- feature detector specializing in regions of colors (a blob detector)
		- faster than SIFT, and better in many circumstances
		- tutorial [here](https://docs.opencv.org/3.0-beta/doc/py_tutorials/py_feature2d/py_surf_intro/py_surf_intro.html)

	- **NOTE:** in order to use SIFT / SURF, you will need to [build OpenCV with the opencv_contrib package](https://www.pyimagesearch.com/2015/07/16/where-did-sift-and-surf-go-in-opencv-3/); also in the tutorial, instead of creating a SIFT/SURF detector with ```cv2.SIFT()``` or ```cv2.SURF```, these detectors have been moved to ```xfeatures2d```:
	```python
	sift = cv2.xfeatures2d.SIFT_create()	# Returns SIFT object
	surf = cv2.xfeatures2d.SURF_create()	# Returns SURF object
	```

	- Hough line transform / circle transform
		- Detect lines and circles in an image
		- [Tutorial for lines](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_houghlines/py_houghlines.html)
		- [Tutorial for circles](https://www.pyimagesearch.com/2014/07/21/detecting-circles-images-using-opencv-hough-circles/)

	- QR Code scanning with ZBar (an external library)
		- [Tutorial](https://www.learnopencv.com/barcode-and-qr-code-scanner-using-zbar-and-opencv/)
		- If we use QR codes as identification, version 1 QR codes or Micro QR codes will be used


## General Vision techniques

- HSV and RGB color space (**NOTE:** the default color space for OpenCV is ```BGR``` which is literally ```RGB``` backwards, because [reasons](https://www.learnopencv.com/why-does-opencv-use-bgr-color-format/))
- [Dynamic threshholding](https://docs.opencv.org/3.4.0/d7/d4d/tutorial_py_thresholding.html) and [K-means](https://en.wikipedia.org/wiki/K-means_clustering)

## Miscallaneous Algorithms

- [PID controller](https://en.wikipedia.org/wiki/PID_controller)
- [Markov chains](https://en.wikipedia.org/wiki/Markov_chain) and the (more useful for robotics) [Markov decision process](https://en.wikipedia.org/wiki/Markov_decision_process)
- [Monte Carlo Tree Search](https://en.wikipedia.org/wiki/Monte_Carlo_tree_search)

## Control Algorithms
- [SLAM](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping) (Simultaneous Localization and Mapping)
- Combinatorial Filters
- [Application of Kalman Filters to SLAM](http://web.eecs.utk.edu/~leparker/Courses/CS594-fall08/Lectures/Nov-20-Localization-Mapping-III.pdf) / [Extended Kalman Filters for SLAM](http://www.iri.upc.edu/people/jsola/JoanSola/objectes/curs_SLAM/SLAM2D/SLAM%20course.pdf)
- [Range-only SLAM with indistinguishable landmarks](https://link.springer.com/article/10.1007/s10601-015-9231-9)
- [Bearing-only SLAM with indistinguishable landmarks](https://pdfs.semanticscholar.org/36a3/c728f1e5b2fb7f7fb88e2ab246def9b68f09.pdf)