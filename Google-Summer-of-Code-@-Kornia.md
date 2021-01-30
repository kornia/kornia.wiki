# Welcome to the [Google Summer of Code](https://summerofcode.withgoogle.com) @ `Kornia`

![Google Summer of Code](http://drive.google.com/uc?export=view&id=1jVgPJ9qED-3syWATRJ04ZbPmpeN30-uf)


# Table of Contents  

- [What is Google Summer of Code](#What-is-Google-Summer-of-Code) :sun_with_face: :woman_technologist: 
- [Project Ideas List](#Project-Ideas-List) :bulb: :bulb: 
  - [Camera calibration module](#idea-camera-calibration-module)
- [How to apply ?](#how-to-apply-) :student: 


## What is Google Summer of Code

![Google Summer of Code](http://drive.google.com/uc?export=view&id=1yo95UpVhn1hGnw0vX1hKOgFaUFoDpx9X)

_more info:_ https://developers.google.com/open-source/gsoc/resources/downloads/GSoC2021Presentation.pdf

## Project Ideas List

1. #### _IDEA:_ Camera calibration module
    * ***Description:*** Create an API with low level and possibly high level routines to perform camera calibration.  Currently, OpenCV is one of the few libraries where this kind of algorithms can be found and easily used. 
This module can be oriented in two directions: intrinsic or extrinsic calibration. The goal is to have one of them in a differentiable fashion, running in GPU and simplify the process of developing new differentiable methods based on them.*
    * ***Expected Outcomes:*** 
      * Regarding the intrinsic calibration:
        * Integrate in Kornia one differentiable method to estimate the intrinsic and undistortion parameters.
      * Regarding the extrinsic calibration:
        * Integrate in Kornia one differentiable method to estimate the camera position wrt a given reference object in terms of rotation and translation.
    * ***Resources:***
      * [Camera resectioning ](https://en.wikipedia.org/wiki/Camera_resectioning) in Wikipedia.
        * Intrinsics:
          * Opencv tutorial about camera calibration.
          * Zhang’s camera calibration method is one of the most well known and accurate camera calibration methods.
        * Extrinsics:
          * OpenCV tutorials (one, two) about pose estimation.
          * PnP OpenCV function show some different methods that could be implemented. The most basic method iteratively estimates the camera/object pose using Levenberg-Marquardt optimization.
    * ***Skills Required:*** Good geometry and linear algebra basis.
    * ***Possible Mentors:*** Luis Ferraz (PhD, Kognia Sports), Francesc Moreno (PhD, IRI).
    * ***Difficulty:*** Medium

***
**Idea Template:**
```
1. #### _IDEA:_ <Descriptive Title>
   * ***Description:*** 3-7 sentences describing the task
   * ***Expected Outcomes:*** 
      * < Short bullet list describing what is to be accomplished >
      * <i.e. create a new module called "bla bla">
      * < Has method to accomplish X >
      * <...>
  * ***Resources:***
         * [For example a paper citation](https://arxiv.org/pdf/1802.08091.pdf)
         * [For example an existing feature request](https://github.com/opencv/opencv/issues/11013)
         * [Possibly an existing related module](https://github.com/opencv/opencv_contrib/tree/master/modules/optflow) that includes some new optical flow algorithms.
   * ***Skills Required:*** < for example: mastery plus experience coding in C++, college course work in vision that covers optical flow, python. Best if you have also worked with deep neural networks. >
   * ***Possible Mentors:*** < your name goes here >
   * ***Difficulty:*** <Easy, Medium, Hard> 
```
***

## How to apply ?