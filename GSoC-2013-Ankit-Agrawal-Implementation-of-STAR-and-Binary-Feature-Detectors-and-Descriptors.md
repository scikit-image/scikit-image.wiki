##### This proposal is still in progress.

## Contact and Username info:
Name : Ankit Agrawal  
Email : aaaagrawal@iitb.ac.in  
github : [ankit-maverick](https://github.com/ankit-maverick)  
IRC nick : AnkitAgrawal  
Skype : aaaagrawal  
Blog :  
University : Indian Institute of Technology(IIT), Bombay  
Major : Electrical Engineering with Masters in Communication and Signal Processing  
Current Year : Third year  
Expected Graduation date : June 2015  
Degree : Dual Degree(B.Tech + Masters in 5 yrs)   

## Proposal Title :
### scikit-image : Implementation of STAR and Binary Feature Detectors and Descriptors

## Personal Bio :
I am Ankit Agrawal, a third year student enrolled in a 5 year Dual Degree Program(B.Tech and Masters) in Electrical Engineering at IIT Bombay. My Masters specialization is in Communication and Signal Processing. I want to work on the idea of 'Implementation of STAR and Binary Feature Detectors and Descriptors'. The relevant coursework that I have done in the past related to this project are Linear Algebra, Image Processing, Machine Learning and Computer Vision. Python is the programming language I am most confident with. I also know C++, Java, Matlab and R and have used them in various projects.  

I have been using many open source softwares for my daily programming purposes and have always felt the desire to contribute back to the open source community. The last few weeks have been very satisfying to me because of the learning curve I have ascended by writing good quality test-driven code in a collaborative environment while contributing to some open source projects in Python. Becoming a part of development team of such open source projects requires time to gain trust in the code you write and the decisions you make. Google Summer of Code provides a perfect platform for someone like me to become a part of well established open source project.

## Proposal Abstract :
Feature Detectors and Descriptors are at the center of many tasks of Image Processing and Computer Vision. Good Feature Detectors extract out the keypoints that are robust to image transformations like scaling, different viewpoints, change in intensity etc. Good Feature Descriptors extract a compact description of a keypoint which can be used to accurately match or correspond keypoints in multiple images and hence are widely for tasks like Image Registration, Object Recognition and Tracking, Stereo Vision etc. This project focuses on implementing STAR(CenSurE) and Binary feature detectors and descriptors like BRIEF, BRISK and FREAK in scikit-image.

## Project Experience in Image Processing and Computer Vision :

* Image Processing course : [Mini-project 1](http://home.iitb.ac.in/~aaaagrawal/projects/ip_project1.pdf) and [Mini-project 2](http://home.iitb.ac.in/~aaaagrawal/projects/ip_project2.pdf) based on the paper '[Undersampled Radial MRI with Multiple Coils. Iterative Image Reconstruction Using a Total Variation Constraint](http://www-mrsrl.stanford.edu/studygroup/2/Files/Block_2007_Undersampled.pdf)'
* Computer Vision Course Project(WIP) : [Parallel Tracking and Mapping in 3D](https://github.com/ankit-maverick/ComputerVisionProject) using Kinect based on [Parallel Tracking and Mapping for Small AR Workspaces](http://www.robots.ox.ac.uk/~lav/Papers/klein_murray_ismar2007/klein_murray_ismar2007.pdf)
* Machine Learning competitions on [Kaggle](http://www.kaggle.com/users/43981/ankit-agrawal)

## Contributions to scikit-image :
* Basic Pixelwise Image Transforms(WIP) https://github.com/scikit-image/scikit-image/pull/505
* Resampling of nD arrays(WIP) https://github.com/scikit-image/scikit-image/pull/511  
* Deprecating is_rgb and is_gray(WIP) https://github.com/scikit-image/scikit-image/pull/532


## Proposal Detailed Description :

### Deliverables :
By the end of the summer, I intend to have completed the implementations of the following functions:
* STAR(CenSurE) feature detector
* BRIEF feature point descriptor
* FREAK feature point descriptor
* BRISK feature point detector and descriptor
* (If time remains) Descriptor Matcher

### Commitment and Communication :
I don't have any other commitment during summer hence I will work the normal 40 hr/week throughout the summer. I will commit at least four times a week to ensure that my code is reviewed regularly by the mentors and I can work on the received feedback immediately. I will reply to mails within 12 hrs of their reception. I will report my weekly progress on this blog.

### Implementation Timeline :

#### Community Bonding period(27th May - 16th June):
Discussing the minor implementation details with the community. 

## Reference :
[(1)](http://link.springer.com/content/pdf/10.1007%2F978-3-540-88693-8_8.pdf) CenSurE: Center Surround Extremas for Realtime Feature Detection and Matching

[(2)](http://cvlabwww.epfl.ch/~lepetit/papers/calonder_eccv10.pdf) BRIEF: Binary Robust Independent
Elementary Features

[(3)](http://infoscience.epfl.ch/record/175537/files/2069.pdf) FREAK: Fast Retina Keypoint

[(4)](http://www.robots.ox.ac.uk/~vgg/rg/papers/brisk.pdf) BRISK: Binary Robust Invariant Scalable Keypoints

[(5)](http://szeliski.org/Book/drafts/SzeliskiBook_20100903_draft.pdf) Computer Vision by Richard Szeliski, Page no. 205, Chapter 4, Feature detection and matching