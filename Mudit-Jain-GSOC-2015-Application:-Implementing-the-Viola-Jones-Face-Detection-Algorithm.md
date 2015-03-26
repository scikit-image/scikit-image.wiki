# GSOC 2015 Application:

### Personal Information: 

### Background: 
I’m currently a 3rd year undergraduate student at Birla Institute of Technology & Sciences, India. I am very interested in the field of Computer Vision and Image Processing. This semester I’m pursuing a project in collaboration with MIT Media Labs which involves computer vision and image processing. Further details regarding the project can be found in the CV link that I have provided below: 
https://www.dropbox.com/home?preview=Mudit_resume.pdf
I was introduced to the concept of open source programming by my friend and ever since I haven’t looked back.  It not only is a good way to collaborate and share, but on a personal level it improves your understanding of a lot of topics. I have been using scikit-image for implementation of various techniques for my projects and would like to contribute to the library. 


### Project Proposal Information

### Proposal Title: 
Implementing Viola Jones Face detection Algorithm

### Proposal Abstract: 
Face Detection using haar features in accordance with the following paper:
 
[Viola Jones Paper](https://www.cs.cmu.edu/~efros/courses/LBMV07/Papers/viola-cvpr-01.pdf)

The framework will take an image as an input and detect the faces present in it using the concepts of haar features, integral image and cascade classifiers. The basic idea is to design a framework for detection of faces and generate coefficients for already existing cascaded classifiers by giving it a dataset of registered images. Once implemented for faces, we can then implement the same for detecting various objects.

### Proposal Detailed Description/Timeline (*):

Reference:
 https://www.cs.cmu.edu/~efros/courses/LBMV07/Papers/viola-cvpr-01.pdf
I have thoroughly read the paper and I have given a brief explanation of the 

### Basic Idea:
  
There are four parts for the given algorithm
1. Haar features
2. Integral Image
3. Adaboost
4. Cascaded Classifiers

### Haar Features: 
These features are employed by the detection framework universally involve the sums of image pixels within rectangular areas. The image describes the classifiers used in the Voila Jones paper.
The sum of pixels in the white portion is then subtracted from the sum of pixels in the dark portion.
I have started to implement the function to calculate the haar features. Developments regarding that can be seen on this given pull request. 
https://github.com/scikit-image/scikit-image/pull/1444	

### Integral Image: 
To reduce the computation involved in computing haar features, a method has been suggested in the paper. The idea is to use integral images to directly calculate the sum of pixels in the dark and the white regions. The sum of all the pixels in a rectangular area can directly be computed by doing a minimum amount of lookups in the integral image.
The computation of the integral image is already done in scikit image. Thus we will be using the “integral_image” function from the skimage.transform

### Adaboost: 
The face detection framework employs a variant of the learning algorithm AdaBoost to both select the best features and to train classifiers that use them. This algorithm constructs a “strong” classifier as a linear combination of weighted simple “weak” classifiers.
A weak classifier is one haar feature that is evaluated inside the 24*24 pixel window.
For this project we will be using the cascaded structure of classifiers that have already been found and implemented. However we will be training new threshold values for the cascaded classifiers over a wide dataset of input images.

Link for the xml files: https://github.com/Itseez/opencv/tree/master/data/haarcascades

 
### Cascade Classifier: 
The strong classifiers are arranged in a cascade in order of complexity, where each successive classifier is trained only on those selected samples which pass through the preceding classifiers. If at any stage in the cascade a classifier rejects the sub-window under inspection, no further processing is performed and continue on searching the next sub-window (see figure at right). The cascade therefore has the form of a degenerate tree.
The implementation of this will use the threshold values of both the weak and strong classifiers from the xml data that we will be providing.  

A total of 5000 positive examples should be sufficient to train the individual stages of the staged
Classifier, but these examples should be chosen with care. The final detector will only detect faces similar to those in the training set so the training set should represent the most common facial variation.

## Implementation & Work Flow: 

### Calculating Haar Features: 
The best place to start off is implementing a utility function that calculates the haar features given the following parameters: 

1. Image indices- x, y 
2. type of haar_feature – One out of the four haar features
3. Scale factor of the haar feature

![](http://i.imgur.com/6dOFVBJ.png)

I have already started working on the code for computing haar features. My developments can be seen in the link below.
https://github.com/spark1729/scikit-image/blob/haar_feature/skimage/transform/haar_feature.py

Haar features are evaluated inside a 24*24 pixel window which travels over the entire image. 
Generating the XML data for the detection of faces: 

For detecting faces we have to read an xml file which will store the cascaded classifiers and threshold values for the strong and the weak classifiers. 
To not be patent encumbered in any way we will be training the cascaded classifiers over a given dataset to find the classifier thresholds, coefficients of weak classifiers for every stage of the cascaded classifier. We will however be using the already existing set of cascaded classifiers that can be found below. This will thus generate the xml data that is required.

### Reading the XML data:
This can be done using the SAX (Simple API for XML) or the DOM (Document Object Model) API in python.

### Sliding window function:

Once we have those values we can then implement a function that will have window size and scale attribute as parameters and will be responsible for sliding the window over the entire image.

### Cascaded Classifiers: 
In the above function, another function will be called that will evaluate haar features in the sub-window.
This function will use the cascade classifier data that we derived from the xml file to reject or accept a particular window. As mentioned in the theory, a window will be accepted as containing a face only when it satisfies all the stages

 


![](http://i.imgur.com/d9pm1xb.png?1)




## Resolution of the detector and the scale factor:

The base resolution of the detector is 24*24 pixels, but using a starting scale of e.g. 2 the first detector sub-window will have a size of 48*48 pixels. The starting delta is also multiplied with the starting scale and the result equals the step size used to move the detector sub-window through the input image.

Once the first pass is completed both the size of the sub-window and the step size is incremented by a factor equal to scale increment. This procedure is repeated until the size of the detector sub-window exceeds the least dimension of the input image.

Thus you will be able to finally detect all the faces in the image. 

This program can then be extended to include additional functionalities of detecting parts like the nose, mouth, eyes and so on. 

###Future Work: Future work would be generalizing the process for object detection and generating various cascaded classifiers for other object types. 

### Timeline:

1. **Week 1(May 25th to June 1st):**compute all the haar features including the extended haar features using the concept of integral image.

1. **Week 2(June 1st to June 8th):** Devise the initial framework of having the image as an input, computing the integral image and implementing a moving window of 24*24 pixels

1. **Week 3 & 4 (June 8th to June 22th):** Understanding the XML structure .Cascaded Classifiers will then be trained over a given dataset to find the classifier thresholds, coefficients of weak classifiers for every stage. However, we will be using the already existing set of cascaded classifiers that can be found from the XML file mentioned before. This will thus generate the xml data that is required.
Extracting various values that will be required in the further implementation of the algorithm like the threshold values of the strong and weak classifiers and information regarding various stages. XML parsing, selecting one of the APIs after discussion with mentor

1. **Week 5(June 22nd to June 29th):**	Implementing the Cascade classifier function that uses the extracted data from the xml file to reject or accept a window. 

1. **Week 6(June 29th to July 6th):**	Combining all the discretely defined functions so as to implement the Face detection. Also implement the functionality of scale factor in the moving window. The final output will have the co-ordinates of the box that contains the face.

1. **Week 7 & 8(July 6th to July 27th ) :** Implementing the above given method to derive specific objects like upper body, full body, eyes, left and the right eye, lower body from the xml files that were present in the link mentioned before.

1. **Week 9 (July 27th to August 3rd):**Optimizing the previous code by finding performance bottlenecks with cProfile (with the visualization tool such as SnakeViz) and rewriting the portions in C.

1. **Week 10(August 3rd to August 17th):**This week is a buffer week in-case the deadlines are not met. Will everything works out, Documentation will be completed, tests will be added and further functionality can be discussed.

1.** Week 11(August 17th to August 25th):**Review the entire process. Finish the documentation for the entire project. Add tests. Fix potential bugs.


Resources that I have read through for the proposal:

1. http://www.vision.caltech.edu/html-files/EE148-2005-Spring/pprs/viola04ijcv.pdf\
2. http://etd.dtu.dk/thesis/223656/ep08_93.pdf
3. http://en.wikipedia.org/wiki/Viola%E2%80%93Jones_object_detection_framework


### Link to a patch/code sample, preferably one you have submitted to your sub-org (*):

https://github.com/scikit-image/scikit-image/pull/1444

https://github.com/scikit-image/scikit-image/pull/1422

### Links to additional information 
In the TARDIS library: 

https://github.com/tardis-sn/tardis/pull/277

https://github.com/wkerzendorf/tardis/pull/11

### Eigen eyes project: 
https://github.com/spark1729/srujana_ml/blob/master/Eigeneyes.py


