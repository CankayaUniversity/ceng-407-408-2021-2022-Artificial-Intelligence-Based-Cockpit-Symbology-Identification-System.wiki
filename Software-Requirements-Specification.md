# Contents

1. [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#1-introduction-) <p>
   1.1. [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#11-purpose) <p>
   1.2. [Scope](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#scope) <p>
   1.3. [Definitions](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#definitions) <p>
   1.4. [Overview of Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#overview-of-documents) <p>
2. [Overall Description](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#overall-description) <p> 
   2.1. [Product Perspective](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#product-perspective) <p>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.1. [Development Methodology](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#development-methodology) <p>
   2.2. [User Characteristic](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#user-characteristic) <p>
3. [Requirements Specifications](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#requirements-specifications) <p>
   3.1. [External Interface Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#external-interface-requirements) <p>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1. [User Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#user-interface) <p>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.2. [Hardware Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#hardware-interface) <p>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3. [Software Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#software-interface) <p>
   3.2 [Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#functional-requirements) <p>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.1. [Use Cases](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#use-cases) <p> 
   3.3 [Performance Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#performance-requirements) <p>
   3.4 [Software System Attributes](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#performance-requirements) <p>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.1. [Security Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#security-requirements) <p> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.2. [Usability Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#usability-requirements) <p>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.3. [Reliability Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#reliability-requirements) <p> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.4. [Maintainability Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#maintainability-requirements) <p>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.5. [Availability Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Software-Requirements-Specification#availability-requirements) <p> 





## 1. Introduction <p>

## 1.1. Purpose


 &nbsp;&nbsp;&nbsp;&nbsp;The purpose of this document is to present a detailed description of the Artificial Intelligence Based Cockpit Symbology Identification System, which we are willing to develop. We intend this document to explain the overall aspects of the project, explain the features that are going to be used in the system and what the system will do. This document is intended for both the stakeholders and the devlopers of the system and will be proposed to the Çankaya University.



## 1.2. Scope

&nbsp;&nbsp;&nbsp;&nbsp;This software system will be an Artificial Intelligence based identification system that aims to detect, identify and label the symbols on the given panel. This system will be designed to be used in the test processes that are done on the cockpit display screens. By detecting minor changes that the human eye can not detect and calculating an error rate. 
&nbsp;&nbsp;&nbsp;&nbsp;More specifically, the Artficial Intelligence module will compare the wanted symbol depending on the given test case with the symbol that is being shown on the panel after identifying and labeling it. Then it will produce an error rate depending on the overall accuracy. We aim to have a significantly less error percentage due to given values on the cockpit panels being very sensitive  and the possibility of the human eye not detecting minor changes being higher. Our purpose is to automate the testing process. The system will contain a database of various panels and will identify the parametes as Airspeed Indicator, Altimeter, Vertical Speed Indicator and etc.  

