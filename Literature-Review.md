# CONTENTS

* [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Literature-Review#abstract)
* [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Literature-Review#introduction)
* [Related Works](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Literature-Review#related-works)





## Abstract


Safety plays a big role in industries like Aerospace. That is why the role of verification and validation are also as important. Display panels of the cockpit consist of multiple objects (symbols shown in the panel). Manual verification and tests are error-prone and time-consuming activities. Error rate calculations of the shown symbols and the characters on the cockpit panel are done manually. We aim to reduce the existing error rate by developing an AI Module for symbology and character identification (Optical Character Recognition, OCR) then integrate this module into the testing process so that the unnoticed errors and the sensitive values which can not be detected by the human eye could be detected and the needed cautions can be taken beforehand. Our approach includes the study on deep learning-based graphics symbol detection. We aim to reduce the error rate of identification of symbols in our project.


## Introduction

Aircrafts contain many types of sensors. Situational and navigational information and the current state of the sensors are all displayed on the display devices, panels, of the cockpit. Depending on these symbols many actions are taken and decisions get made, due to that, the correctness and the accuracy of the shown symbols are highly important. The tests for these display screens, should have a wide range and should be dependent on sensitive parameters in order to minimize the error rate. 
When the testing, identification and the validations of the shown symbols are done manually; the process gets complicated, time consuming and prone to have a higher error rate. The sensitivity of the values are critical and the symbols move and change rapidly due to the nature of the aircrafts. The human eye cannot detect multiple responses and might miss to detect an existing error/issue. Object detection could be highly beneficial in these cases. 
An AI Module that identifies the symbols and characters then labels them will be developed for this project. Detected symbols will be open to be identified, classified and be labeled. In order to identify the symbols and the characters, we plan to benefit from the algorithms such as R-CNN[1], Fast R-CNN[2], Faster R-CNN[3], SSD[4], YOLO[5] and techniques of Optical Character Recognition (OCR).



## Related Works


There are only a few works done/ongoing projects on the topic of identification and verification of the symbols which are displayed on the display devices, which we believe to be an important matter. We were able to examine the works which included similar technologies as the ones we mean to use. We were able to find a work which is highly similar to our project which is called “Cockpit Display Graphics Symbol Detection for Software Verification Using Deep Learning” [7]. This project has a similar goal but mainly focuses on  the dynamic changes of the symbols and to have a higher catch-rate of the changing objects. Authors of this project touched upon algorithms such as; R-CNN [1], Fast R-CNN [2] and Faster R-CNN [3] for identification, classification and the object detection of dynamic symbols with a region proposal method. They suggest using SSD [4] and YOLO [5] for regression based methods which are more suitable for their work, due to these methods being applicable to a real-time environment.  Authors of [7] proposed that SSD produces a higher accuracy over other algorithms with faster processing speed and in synchronization with the cockpit display device refresh rate. A dataset named “VOC 2007” was used for this project. Results were as such:











