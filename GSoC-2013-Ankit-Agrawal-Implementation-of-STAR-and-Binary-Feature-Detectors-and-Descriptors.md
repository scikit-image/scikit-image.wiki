##### This proposal is still in progress.

## Contact and Username info:
Name : Ankit Agrawal  
Email : aaaagrawal@iitb.ac.in  
github : [ankit-maverick](https://github.com/ankit-maverick)  
IRC nick : AnkitAgrawal  
Skype : aaaagrawal  
Blog : http://skimager.blogspot.com  
University : Indian Institute of Technology(IIT), Bombay  
Major : Electrical Engineering with Masters in Communication and Signal Processing  
Current Year : Third year  
Expected Graduation date : June 2015  
Degree : Dual Degree(B.Tech + Masters in 5 yrs)   

## Proposal Title :
### scikit-image : Implementation of STAR and Binary Feature Detectors and Descriptors

## Personal Bio :
I am Ankit Agrawal, a third year student enrolled in a 5 year Dual Degree Program(B.Tech and Masters) in Electrical Engineering at IIT Bombay. My Masters specialization is in Communication and Signal Processing and I intend to pursue my Master's project in Computer Vision during the next two years at my university. I want to work on the idea of 'Implementation of STAR and Binary Feature Detectors and Descriptors'. The relevant coursework that I have done in the past related to this project are Linear Algebra, Probability and  Stochastic Processes, Digital Signal Processing, Image Processing, Machine Learning and Computer Vision. Python is the programming language I am most confident with. I also know C++, Java, Matlab and R and have used them in various projects.  

I have been using many open source softwares for my daily programming purposes and have always felt the desire to contribute back to the open source community. The last few weeks have been very satisfying to me because of the learning curve I have ascended by writing good quality test-driven code in a collaborative environment while contributing to some open source projects in Python. Becoming a part of development team of such open source projects requires time to gain trust in the code you write and the decisions you make. Google Summer of Code provides a perfect platform for someone like me to become a part of well established open source project.

## Proposal Abstract :
Feature Detectors and Descriptors are at the center of many tasks in Image Processing and Computer Vision. Good Feature Detectors extract out the keypoints that are robust to image transformations like scaling, different viewpoints, change in intensity etc. Good Feature Descriptors extract a compact description of a keypoint which can be used to accurately match or correspond keypoints in multiple images and hence are widely used for tasks like Image Registration, Object Recognition and Tracking, Stereo Vision etc. This project focuses on implementing STAR(CenSurE) and Binary feature detectors and descriptors like BRIEF, ORB(Oriented BRIEF) and FREAK to extend the features module in scikit-image.

## Related Project Experience :

* Image Processing course project: [Mini-project 1](http://home.iitb.ac.in/~aaaagrawal/projects/ip_project1.pdf) and [Mini-project 2](http://home.iitb.ac.in/~aaaagrawal/projects/ip_project2.pdf) based on the paper '[Undersampled Radial MRI with Multiple Coils. Iterative Image Reconstruction Using a Total Variation Constraint](http://www-mrsrl.stanford.edu/studygroup/2/Files/Block_2007_Undersampled.pdf)' in MATLAB
* Computer Vision Project(WIP) : [Parallel Tracking and Mapping in 3D](https://github.com/ankit-maverick/ComputerVisionProject) using Kinect based on the paper '[Parallel Tracking and Mapping for Small AR Workspaces](http://www.robots.ox.ac.uk/~lav/Papers/klein_murray_ismar2007/klein_murray_ismar2007.pdf)' using OpenCV and Point Cloud Library
* Implementation of [Search Engine features](https://github.com/ankit-maverick/InformationRetrievalassignment) : Predicting Similar Queries, Query Auto-completion, Spell checker using 20M query data from AOL
* Machine Learning competitions on [Kaggle](http://www.kaggle.com/users/43981/ankit-agrawal)

## Contributions to scikit-image :
* Basic Pixelwise Image Transforms(WIP) https://github.com/scikit-image/scikit-image/pull/505
* Resampling of nD arrays(WIP) https://github.com/scikit-image/scikit-image/pull/511  
* Deprecating is_rgb and is_gray(WIP) https://github.com/scikit-image/scikit-image/pull/532


## Proposal Detailed Description :

### Deliverables :
By the end of the summer, I intend to have completed the implementations of the following feature detectors and descriptors :
* BRIEF feature point descriptor and descriptor Matcher
* STAR(CenSurE) feature detector
* ORB(Oriented BRIEF) feature descriptor
* FREAK feature descriptor

### Commitment and Communication :

I don't have any other commitment during summer hence I will work the normal 40 hr/week throughout the summer. I will commit at least four times a week to ensure that my code is reviewed regularly by the mentors and I can work on the received feedback immediately. I will reply to mails within 12 hrs of their reception. I will report my weekly progress on [this blog](http://skimager.blogspot.com).

### Implementation Timeline :

I have allotted relatively more time for the first task as compared to the others as I feel that I would have gained more familiarity and fluency with the implementation framework after implementing BRIEF descriptor in the first three weeks.

#### Community Bonding period (27th May - 16th June):

* Reading the papers in the reference section more thoroughly.
* Discussing implementation details with mentors and the community.
* Start working on implementing BRIEF descriptor to get a head-start.

#### Week 1, 2 and 3 (17th June - 7th July):

* Implementing the BRIEF Descriptor and Matcher[1] in the first two weeks.
   * Image Smoothing
   * Sampling Binary tests
   * Hamming Distance based Matching  
* Improving the implementation, adding tests and documentation in the third week.

#### Week 4, 5 and 6 (8th July - 28th July):

* Adding the STAR feature detector[2] in the first two weeks.
   * Difference of Boxes
   * Line Suppression
   * Non Maximal Suppression
* Third week for improving the implementation, adding tests and documentation.

#### Midterm Evaluation (29th July - 2nd Aug):
* Buffer period to finish off any previous incomplete work
* Code Optimization
* Adding Examples  

#### Week 7 and 8 (3rd Aug - 16th Aug):
* Implementing ORB(Oriented BRIEF) descriptor[3] in the first week.
   * Steered BRIEF
   * Greedy search to obtain rBRIEF
* Second week for improving the implementation, adding tests and documentation.

#### Week 9, 10, 11 and 12(17th Aug - 13th Sep):
* Implementing the FREAK descriptor[4] in the first three weeks.
   * Coarse to Fine Ordering of Difference of Gaussians
   * Saccadic Search
   * Rotation Estimation of Keypoint
* Fourth week for improving the implementation, adding tests and documentation.

#### Endterm Evaluation Preparation (14th Sep - 23rd Sep):
* Buffer period to finish off any previous incomplete work
* Code Optimization
* Adding Examples  

#### Post GSoC:
* Implementing FAST feature detector[9], BRISK feature detector and descriptor[10]
* Implementing Machine Learning based Computer Vision algorithms like face detection in scikit-image
* Implementing Descriptor Matchers[7] like FLANN, Brute Force Matcher that can be used for Image Registration, Object Recognition etc.

## Reference :

[(1)](http://cvlabwww.epfl.ch/~lepetit/papers/calonder_eccv10.pdf) BRIEF: Binary Robust Independent
Elementary Features

[(2)](http://link.springer.com/content/pdf/10.1007%2F978-3-540-88693-8_8.pdf) CenSurE: Center Surround Extremas for Realtime Feature Detection and Matching

[(3)](http://www.vision.cs.chubu.ac.jp/CV-R/pdf/Rublee_iccv2011.pdf) ORB: an efﬁcient alternative to SIFT or SURF

[(4)](http://infoscience.epfl.ch/record/175537/files/2069.pdf) FREAK: Fast Retina Keypoint

[(5)](http://www.cs.unc.edu/~jheinly/publications/eccv2012-heinly.pdf) Comparative Evaluation of Binary Features 

[(6)](http://szeliski.org/Book/drafts/SzeliskiBook_20100903_draft.pdf) Computer Vision by Richard Szeliski, Page no. 205, Chapter 4, Feature detection and matching

[(7)](http://docs.opencv.org/modules/features2d/doc/features2d.html), [(8)](https://github.com/Itseez/opencv/tree/master/modules/features2d/src) OpenCV features2D module

[(9)](http://web.eecs.umich.edu/~silvio/teaching/EECS598_2010/slides/11_16_Hao.pdf) FAST Corner Detection

[(10)](http://www.robots.ox.ac.uk/~vgg/rg/papers/brisk.pdf) BRISK: Binary Robust Invariant Scalable Keypoints