# CONTENTS

* [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Literature-Review#abstract)
* [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Literature-Review#introduction)
* [Related Works](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Literature-Review#related-works)
* [Conclusion](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/wiki/Literature-Review#conclusion)




## Abstract


Safety plays a big role in industries like Aerospace. That is why the role of verification and validation are also as important. Display panels of the cockpit consist of multiple objects (symbols shown in the panel). Manual verification and tests are error-prone and time-consuming activities. Error rate calculations of the shown symbols and the characters on the cockpit panel are done manually. We aim to reduce the existing error rate by developing an AI Module for symbology and character identification (Optical Character Recognition, OCR) then integrate this module into the testing process so that the unnoticed errors and the sensitive values which can not be detected by the human eye could be detected and the needed cautions can be taken beforehand. Our approach includes the study on deep learning-based graphics symbol detection. We aim to reduce the error rate of identification of symbols in our project.


## Introduction

Aircrafts contain many types of sensors. Situational and navigational information and the current state of the sensors are all displayed on the display devices, panels, of the cockpit. Depending on these symbols many actions are taken and decisions get made, due to that, the correctness and the accuracy of the shown symbols are highly important. The tests for these display screens, should have a wide range and should be dependent on sensitive parameters in order to minimize the error rate. 
When the testing, identification and the validations of the shown symbols are done manually; the process gets complicated, time consuming and prone to have a higher error rate. The sensitivity of the values are critical and the symbols move and change rapidly due to the nature of the aircrafts. The human eye cannot detect multiple responses and might miss to detect an existing error/issue. Object detection could be highly beneficial in these cases. 
An AI Module that identifies the symbols and characters then labels them will be developed for this project. Detected symbols will be open to be identified, classified and be labeled. In order to identify the symbols and the characters, we plan to benefit from the algorithms such as R-CNN[1], Fast R-CNN[2], Faster R-CNN[3], SSD[4], YOLO[5] and techniques of Optical Character Recognition (OCR).



## Related Works


There are only a few works done/ongoing projects on the topic of identification and verification of the symbols which are displayed on the display devices, which we believe to be an important matter. We were able to examine the works which included similar technologies as the ones we mean to use. We were able to find a work which is highly similar to our project which is called “Cockpit Display Graphics Symbol Detection for Software Verification Using Deep Learning” [7]. This project has a similar goal but mainly focuses on  the dynamic changes of the symbols and to have a higher catch-rate of the changing objects. Authors of this project touched upon algorithms such as; R-CNN [1], Fast R-CNN [2] and Faster R-CNN [3] for identification, classification and the object detection of dynamic symbols with a region proposal method. They suggest using SSD [4] and YOLO [5] for regression based methods which are more suitable for their work, due to these methods being applicable to a real-time environment.  Authors of [7] proposed that SSD produces a higher accuracy over other algorithms with faster processing speed and in synchronization with the cockpit display device refresh rate. A dataset named “VOC 2007” was used for this project. Results were as such:

<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/fig1.png">
</p>

Other than this project, we were not able to find projects which were this similar to ours. So we also examined the algorithms that can be applicable to our project and other projects that used these algorithms. 
We examined the document “Traffic Sign Detection Method of Improved SSD Based on Deep Learning” [8] in order to have a better grasp on SSD. They touch upon how the deep learning is a richer and a more capable method over hand-crafted designs including the features SIFT[9], Haar[10], HOG[11] and the classifiers SVM[12] and Adaboost[13]. Deep learning methods that identify traffic signs can be categorized in two groups. First being the “Region-based Recommendation Model” and the other being the “Regression-based Recommendation Model”. Authors explain the Region-based Recommendation Model as, “The region-based recommendation model firstly selects the recommended region, and performs feature extraction and classification on the recommended region, such as R-CNN, Fast R-CNN, Faster R-CNN, SPP-NET and so on.”.[8]. Authors suggest that the advantage of the Region-based model is the higher accuracy that it provides while the disadvantage being the low success rate of real-time performance. Authors explain the  Regression-based Recommendation Model as, “The regression-based model is used to detect the relationship between the default box, the ground truth box, and the predicted box, such as YOLO and SSD.” [8]. They conclude that the SSD algorithm has a higher accuracy and real-time performance over YOLO, but the SSD fails to successfully detect small objects. Due to that, Authors aim to develop an improved version of the SSD algorithm. According to the feature of traffic signs, they adjusted the feature map scale and aspect ratio based on the SSD model, removing the high-layer abstract feature maps. Their dataset consists of 1532 images which include every weather condition (extreme ones as well). 1314 of these images belong to the training set and the rest belongs to the test set. There are a total of 2741 traffic signs in these pictures (turn right, turn left, no parking ,etc.). 
Success rates of the project are given as:

<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/fig2.jpg">
</p>

We examined the document “An End-to-End Deep Neural Architecture For Optical Character Verification and Recognition In Retail Food Packaging” [14]. Authors suggests that an end-to-end deep  neural network architecture for recognition of the use by date in food package photos. Authors also claim that  the architecture consists of two networks. Optical Character Verification is made by the first network for OCR. Pre-processing operations and selection of candidate photos are made by the first network. This network acts as a filter. Images that are pre-processed and selected by the first network, are used by the second network. Second network consists of Fully Convolutional Neural Network (FCN) which helps to recognize the use by date. Fully Convolutional Neural Network (FCN) is used to process the images locally. Multiple levels of attributes which are extracted from the image, are used to localise the use by date. Character recognition is made by the MSER algorithm. Stroke Width Transform (SWT) [15] and Maximally Stable Extremal Regions (MSER) [16] techniques are used to increase the detection of success. Dropout[17], data augmentation [18], and transfer learning (TL) [19] can be used to decrease overfitting.
Authors used two datasets that were taken from a food company. Datasets include  1404 and 6739 images with different colors and context. The images are categorized into five categories which are complete dates, missing day, missing month, no date and unreadable.
Accuracy of the project are given as:

Table 1. Global based experiment result with network 1.


<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/fig3.png">
</p>

Table 2. Local based experiment results with network 2.

<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/fig4.png">
</p>


Another work we thought might concern ours is “Optical Character Recognitionfor Alphanumerical CharacterVeriﬁcation in Video Frames” [20]. In this work they aim to identify and recognize texts from images via OCR method. Authors touch upon two different parts of the project being “Character Mapping” and “Character Verification”. OCR and OTE methods were used for this project. They followed 3 main steps in order to identify the text, the steps being; segregating the videos (images) into frames, detecting the frames that included text within and finally identifying and extracting the text. The frames which did not include a text were erased due to efficiency and a gain in performance. Authors used “Motion Analysis Method” to detect the frames which did not include text within. The frames with a text were labeled as “Character Candidate Region.” The detected frames were in RGB but due to a gain in efficiency they were converted into a gray-scaled frame.  The algorithm which took a video as an input gave an editable word file as an output at the end. Authors claim that the OCR methods other than this document are limited with different font-style and font-sizes. They also claim that these methods are only capable of processing stable images (no-motion), so the work [20] aims to develop a method which can process/identify non-stable images as well.
 The table below shows the success rates of a test-run that was done with 10 test subjects:


<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/fig5.png">
</p>


Another work which include similar technologies with ours is NN-based handwriting character definition system for optical character recognition OCR “Optical Character Recognition Technique Algorithms” [21]
In addition to optical character recognition, the handwriting character recognition system is also trying to provide a high accuracy value. In the article, systems consisting of existing technologies are examined, compared and systematically examined. In the article, the character recognition system is divided into offline character recognition systems and online character recognition systems. In the article, the character recognition system is divided into offline character recognition systems and online character recognition systems. In the online character recognition system, hand movements and movements at the end of the pen are examined at the moment when the character is written and these movements are trying to be defined.
The accuracy of the HCR system is said to be limited to 90%. In character recognition systems, some languages have been researched less because they are used less than local languages, so that more accuracy values are being taken with more work for other languages. In addition to these operations, image processing and pattern recognition play a very important role in handwriting character recognition. In addition, using statistical information in this system, the distribution of systems in the image is collected in three main headings as follows; Partitioning in regions, profile generation and projections, distances and crossing. In addition, structural features and the structure of the characters, as well as features such as the number of horizontal, vertical lines and the number of crossed points extracted from the geometric shapes of the characters, are used in this study. In addition, frequency domains like Discrete Fourier, Transformation (DFT), Discrete Cosine Transformation (DCT), Discrete Wavelet, Transformation (DWT), Gabor filtering, and Walsh-Hadamard transformation etc. Features such as features are used at a high or low level.
For different languages and different designs, different methods are used in this way. In addition, Matrix Matching, Fuzzy Logic, Feature Extraction, Structural Analysis, Neural Networks are used according to the OCR characteristics of various techniques used in design. In the Neural Network, MLP, which is the most common multi-layer neural network model, attracts attention. Here we are trying to get the desired output by using historical data. The components of the OCR system are as follows. First comes Location and Segmentation.  Segmentation finds the components of an image, prints the regions of the document in which it is located, and extracts the created graphics from the shapes. Pre-processing, on the other hand, is the elimination of noise ions caused by scanning processes and the conversion of digitized characters into smoother ones.
Another one is Post processing, which are two types of post processing, one of them Grouping, the other is Error-detection and correction. 
OCR is an abbreviation of the word optics for this system for the recognition of hand-written characters. The main purpose of the OCR system is to try to simulate human reading systems.
Moreover, the article describes the structure of the algorithm used in the neural network part of the proposed algorithm in the winter. As a result, 100% accuracy is achieved with OCR in the neural network proposed in the article


## Conclusion

Automated identification and verification of displayed symbols is a very promising and a needed field as it can provide a significant reduction in manual effort, needed time and error rate. The project we have proposed aims to detect symbols, label the state of the detected symbol and compare the label with the expected response to generate an error percentage with the studies of deep learning and image processing. In the scope of this project, we will mainly focus on the detection and the identification of symbols first. There are many technologies and projects that were done by using these technologies as touched upon in this literature review.  We believe removing the limitations of manual systems and having an automated identification/verification system, especially when the values are as sensitive as in aircrafts, is crucial. We aim to contribute to this automation process with our project.






