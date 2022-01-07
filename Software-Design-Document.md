# Contents

1. [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#1-introduction-)<p>
   1.1 [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#11-purpose)<p>
   1.2 [Project Scope](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#12-project-scope)<p>
   1.3 [Glossary](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#13-glossary)<p>
   1.4 [Overview](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#14-overview)<p>
   1.5 [Audience](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#15-audience)<p>

2. [Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#2-architecture-design)<p>
   2.1 [Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#21-design-approach)<p>
   2.2 [Used Technologies](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#22-used-technologies)<p>
   2.3 [Scenario View](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#23-scenario-view)<p>
   2.4 [Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#24-activity-diagram)<p>
   2.5 [Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#25-sequence-diagram)<p>
3. [User Interface Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#3-user-interface-design)<p>
4. [References](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Design-Document#4-references)<p>





## 1. Introduction <p>

## 1.1. Purpose


 &nbsp;&nbsp;&nbsp;&nbsp;This Software Design Document (SDD) provides the design details of the project “Artificial Intelligence Based Cockpit Symbology Identification System (AIBCSIS)”. Purpose of this document is serving as a guideline throughout development phase of the project for developers.


## 1.2. Project Scope


 &nbsp;&nbsp;&nbsp;&nbsp;This software system will be an Artificial Intelligence based identification system that aims to detect, identify and label the symbols on the given panel. This system will be designed to be used in the test processes that are done on the cockpit display screens. Main purpose is to detect the minor changes that the human eye can not detect and calculating an error rate. 
 &nbsp;&nbsp;&nbsp;&nbsp;More specifically, the Artificial Intelligence module will compare the wanted symbol depending on the given test case with the symbol that is being shown on the panel after identifying and labeling it. Then it will produce an error rate depending on the overall accuracy. We aim to have less error percentage due to given values on the cockpit panels being very sensitive  and the possibility of the human eye not detecting minor changes being higher and to automate the testing process. The system will contain a database of various panels and will identify the parameters as Airspeed Indicator, Altimeter, Vertical Speed Indicator and etc.  


## 1.3. Glossary


 &nbsp;&nbsp;&nbsp;&nbsp;* SDD     --> Software Design Description
 &nbsp;&nbsp;&nbsp;&nbsp;* AIBCSIS --> Artificial Intelligence Based Cockpit Symbology Identification System
 &nbsp;&nbsp;&nbsp;&nbsp;* OCR     --> Optical Character Recognition


## 1.4. Overview


 &nbsp;&nbsp;&nbsp;&nbsp;This Software Design Description (SDD) document provides necessary information about the project Artificial Intelligence Based Cockpit Symbology Identification System. This document includes the design approach, technologies to be used; class, activity and sequence diagrams and the interfaces of the project. These information is aimed to guide any programmer to understand our design and be an assistant in the development phase. 


## 1.5. Audience
 &nbsp;&nbsp;&nbsp;&nbsp;The main audience of this document includes the developers of this project and Çankaya University CENG407/CENG408 course management. Developers are supposed to use this document in the development phase of the structure and design of each component.


## 2. Architecture Design

## 2.1. Design Approach


 &nbsp;&nbsp;&nbsp;&nbsp;We plan to use the agile development method throughout our project. We chose scrum, which is an agile software development methodology, because it meets our demands. The Scrum method will give us the flexibility and speed we want. It will be possible for us to make some dynamic changes in line with the wishes of the company we work with within the framework of our project.
As a team, we have shared all the work to be done in order to complete the project on time. In addition, we hold frequent meetings in accordance with the Scrum and ensure that the problems are resolved quickly.



## 2.2. Used Technologies


 &nbsp;&nbsp;&nbsp;&nbsp;It is planned to develop the system using python on Google Colab infrastructure. Technologies such as SSD (Single Shot Detection), YOLO (You Only Look Once), Faster R-CNN, TensorFlow will be used for model training. We will work with up-to-date technologies that use the OCR method to extract information from the image. In order to provide user interaction of the system, the interface will be designed using python QT Designer. This interface will be developed to run on windows operating system.


## 2.3. Scenario View


<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/ScenarioView.png">
</p>

<br/><br/>


## 2.4. Activity Diagram


<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/activity_diagram.png">
</p>

<br/><br/>


## 2.4. Sequence Diagram


<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/sequenceDiagram.jpg">
</p>

<br/><br/>


## 3. User Interface Design


 &nbsp;&nbsp;&nbsp;&nbsp;* Main Menu

<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/menu-1.png">
</p>

<br/><br/>


 &nbsp;&nbsp;&nbsp;&nbsp;*  Image Identification Screen

<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/menu2.jpg">
</p>

<br/><br/>


 &nbsp;&nbsp;&nbsp;&nbsp;* Results Screen	

<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/menu3.jpg">
</p>

<br/><br/>


## 4. References

[1]https://www.alibabacloud.com/blog/how-to-create-an-effective-technical-architectural-diagram_596100 <p>

