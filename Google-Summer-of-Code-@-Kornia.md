# Welcome to the [Google Summer of Code](https://summerofcode.withgoogle.com) @ `Kornia`

![Google Summer of Code](http://drive.google.com/uc?export=view&id=1jVgPJ9qED-3syWATRJ04ZbPmpeN30-uf)

# Table of Contents  

- [What is Google Summer of Code](#What-is-Google-Summer-of-Code) :sun_with_face: :woman_technologist:
- [How to apply ?](#how-to-apply-) :student:
- [Project Ideas List](#Project-Ideas-List) :bulb: :bulb:
  - [Improve documentation and tutorials website](#idea-improve-documentation-tutorials-website)
  - [Camera calibration module](#idea-camera-calibration-module)
  - [Better ecosystem with modern Local Features](#idea-better-ecosystem-with-modern-local-features)
  - [SfM module](#idea-sfm-module)
  - [Probabilistic testing framework](#idea-probabilistic-testing-framework)
- [Timeline](#timeline) :calendar: 
- [How do I pass the GSoC evaluations ?](#how-do-i-pass-the-gsoc-evaluations-) :rocket:

## What is Google Summer of Code

![Google Summer of Code](http://drive.google.com/uc?export=view&id=1yo95UpVhn1hGnw0vX1hKOgFaUFoDpx9X)

_more info:_ https://developers.google.com/open-source/gsoc/resources/downloads/GSoC2021Presentation.pdf

## How to apply ?

1. **Are you a student at a university in an eligible country ? [ [READ](https://developers.google.com/open-source/gsoc/faq#what_are_the_eligibility_requirements_for_participation) ]** :student: :world_map: 
2. **GO** through the [Project Ideas List](#Project-Ideas-List) list below :page_facing_up: 
4. Pre-Apply to this [[ **FORM** ]](https://forms.gle/zqzuDuZywQJ3sH3L7) **AND** join Kornia Slack [[ **JOIN** ](https://join.slack.com/t/kornia/shared_invite/zt-csobk21g-CnydWe5fmvkcktIeRFGCEQ)]
5. **IF** you are contacted by a mentor **THEN** write the project proposal :writing_hand:
6. **ELSE** improve your skills and try next year :repeat:
7. **SUBMIT** your project proposal through [GSoC website](https://summerofcode.withgoogle.com/dashboard) !! **(VERY IMPORTANT)** :warning: :warning:
8. The project admins will balance the applications :shipit: :balance_scale:
9. **IF** you passed this process **THEN** Congratulations!! You're in !! :tada: :fireworks: 
10. **GO TO** [How do I pass the GSoC evaluations ?](#how-do-i-pass-the-gsoc-evaluations-) :arrow_right: :rocket:

**DISCLAIMERS:**
 - We won't consider any application from a student that hasn't been contacted by a mentor.
 - Projects without a detailed schedule won't be considered. :calendar: 
 - The GSoC is a full-time internship; do not expect being contacted or if you are already working.
 - A Project failure is not an option; we won't take that risk.
 - The final application is on the GSoC site; otherwise your are out.
 - Do not open useless pull requests to increase your git history; we know how to detect fake profiles.
 - Pre-selected students might expect a screen interview.
 - Google pays to the student; not kornia.org.
 - If you are not notified by Google; you are not in.
 - Read the GSoC student [**GUIDELINES**](https://google.github.io/gsocguides/student/) & [**FAQ**](https://developers.google.com/open-source/gsoc/faq)

## Project Ideas List

1. #### _IDEA:_ Improve documentation, tutorials website
    * ***Description:*** Review the documentation and the tutorials website. Re-organise existing tutorials, create new examples, improve testing on the tutorials, better link between functions and examples, benchmarks, etc.
    * ***Expected Outcomes:***
      * A new reformatted website for tutorials and examples.
      * Proper benchmarkin suite.
    * ***Resources:***
      * https://github.com/kornia/kornia-examples
      * https://github.com/kornia/tutorials
      * https://github.com/kornia/kornia-benchmark
    * ***Skills Required:*** PyTorch and basic knowledge about computer vision and Kornia
    * ***Possible Mentors:*** [Edgar Riba](https://github.com/edgarriba), GridAI || [Victor Vaquero](https://www.victorvaquero.me), IVEX.ai.
    * ***Difficulty:*** Easy

2. #### _IDEA:_ Camera calibration module
    * ***Description:*** Create an API with low level and possibly high level routines to perform camera calibration. Currently, OpenCV is one of the few libraries where this kind of algorithms can be found and easily used. This module can be oriented in two directions: intrinsic or extrinsic calibration. The goal is to have at least one of those algorithms implemented in a differentiable fashion, running in GPU and providing an easy way to develop new differentiable methods based on them.
    * ***Expected Outcomes:*** 
      * Regarding the intrinsic calibration:
        * Merge in Kornia one differentiable method to estimate the intrinsic and undistortion parameters.
      * Regarding the extrinsic calibration:
        * Merge in Kornia one differentiable method to estimate the camera position wrt a given reference object in terms of rotation and translation.
    * ***Resources:***
      * [Camera resectioning ](https://en.wikipedia.org/wiki/Camera_resectioning) in Wikipedia.
        * Intrinsics:
          * Opencv [tutorial](https://docs.opencv.org/master/dc/dbb/tutorial_py_calibration.html) about camera calibration.
          * [Zhang's camera calibration](http://staff.fh-hagenberg.at/burger/publications/reports/2016Calibration/Burger-CameraCalibration-20160516.pdf) method is one of the most well known and accurate camera calibration methods.
        * Extrinsics:
          * OpenCV tutorials ([one](https://docs.opencv.org/master/d7/d53/tutorial_py_pose.html), [two](https://learnopencv.com/head-pose-estimation-using-opencv-and-dlib/)) about pose estimation.
          * [PnP OpenCV function](https://docs.opencv.org/master/d9/d0c/group__calib3d.html#ga549c2075fac14829ff4a58bc931c033d) shows some different methods that could be implemented. The most basic method iteratively estimates the camera/object pose using Levenberg-Marquardt optimization.
    * ***Skills Required:*** Good geometry and linear algebra basis. Experience using PyTorch.
    * ***Possible Mentors:*** [Luis Ferraz](https://www.linkedin.com/in/luis-f/) (PhD, Kognia Sports), [Francesc Moreno](https://www.iri.upc.edu/people/fmoreno/) (PhD, IRI).
    * ***Difficulty:*** Medium/Hard

3. #### _IDEA:_ Better ecosystem with modern Local Features
   * ***Description:*** Add modern local features, e.g. R2D2, SuperPoint, DELF, D2Net, etc to the kornia.feature. Currently, there is no way practitioners could easily add learned local features to their code without cloning authors' implementation separately and spending time on code integration. Moreover, the official implementations of R2D2, SuperPoint have a restricted license, prohibiting its commercial usage. The student's goal is to adopt or re-implement the local feature and possibly re-train it from scratch following the description in the official paper.
   * ***Expected Outcomes:*** 
      * new modern local features with pre-trained weights are integrated into kornia.feature
      * re-implementation is evaluated on standard benchmarks and has similar performance to the official implementation
   * ***Resources:***
      * [From handcrafted to deep local features: survey](https://arxiv.org/abs/1807.10254)
      * [SuperPoint paper](https://arxiv.org/abs/1712.07629),
      * [SuperGlue](https://arxiv.org/abs/1911.11763), 
      * [R2D2](https://arxiv.org/abs/1906.06195)
      * [KeyNet](https://arxiv.org/abs/1904.00889), 
      * [KeyNet tensorflow implementation](https://github.com/axelBarroso/Key.Net)
      * [D2Net pytorch implementation](https://github.com/mihaidusmanu/d2-net).
      * [kornia.feature module documentation](https://kornia.readthedocs.io/en/latest/feature.html)
   * ***Skills Required:*** Experience with training deep neural networks in pytorch. Access to GPU (can be done with a Google Colab).
   * ***Possible Mentors:*** [Dmytro Mishkin](https://twitter.com/ducha_aiki), CTU in Prague
   * ***Difficulty:*** Medium/Hard.

4. #### _IDEA:_ SfM module
   * ***Description:*** Implement differentiable structure-from-motion frontends (triangulation, camera resectioning) and backends (bundle adjustment, motion averaging).
   * ***Expected Outcomes:*** 
      * An `epipolar` submodule implementing two-view epipolar geometry functionality.
      * A `frontend` submodule that scales existing feature matching routines to large image collections.
      * A `backend` submodule implementing routines for nonlinear least squares optimization (bundle adjustment).
   * ***Possible Mentors:*** [Krishna Murthy](https://krrish94.github.io/), [Mila](https://mila.quebec/en/) || [Edgar Riba](https://github.com/edgarriba), GridAI.
   * ***Difficulty:*** Hard.

5. #### _IDEA:_ Probabilistic testing framework
   * ***Description:*** Write probabilistic testing for non-deterministic augmentations. Monte Carlo based testing of functions allows for testing.
   * ***Expected Outcomes:*** 
      * Testable Reproducibility of random methods.
      * Testing Reproducibility across devices.
   * ***Possible Mentors:*** Anguelos, Jian.
   * ***Difficulty:*** Medium.

## How do I pass the GSoC evaluations ?

The program duration is ~2months; we will be flexible but there are some major [**RULES**](https://google.github.io/gsocguides/student/evaluations).

:bangbang: To **PASS** the mid-term and final evaluations you **MUST** have a **MERGED** pull-request :arrow_right: you'll get your cut :sunglasses: 

- Google pays you **IF ONLY IF** you pass the evaluations :godmode:
- The mentors will evaluate you based on the performance during the project.                                                                                                           

## Timeline

The Full Program Timeline: https://summerofcode.withgoogle.com/how-it-works/#timeline

- [x] **Organization Applications Open** - [ January 29, 2021 ] :clapper: :heavy_check_mark:
- [x] **Organization Application Deadline** - [ February 19, 2021 ] :date: 
- [ ] **Organizations Announced** - [ March 9, 2021 ] :pray: -> **WE ARE OUT** :(
- [ ] **Student Application Period** - [ March 29, 2021 - April 13, 2021 ] :student: 
- [ ] **Application Review Period** - [ April 13, 2021 - May 17, 2021 ] :date: 
- [ ] **Student Projects Announced** - [ May 17, 2021 ] :loudspeaker: 
- [ ] **Community Bonding** - [ May 17, 2021 - June 7, 2021 ] :busts_in_silhouette:
- [ ] **Coding** - [ June 7, 2021 - August 16, 2021 ] :woman_technologist: 
- [ ] **Evaluations** - [ July 12 - 16, 2021 ]
- [ ] **Students Submit Code and Final Evaluations** [ August 16 - 23, 2021 ] :octocat:
- [ ] **Mentors Submit Final Evaluations** [ August 23 - 30, 2021 ]
- [ ] **Results Announced** [ August 31, 2021 ] :bar_chart: