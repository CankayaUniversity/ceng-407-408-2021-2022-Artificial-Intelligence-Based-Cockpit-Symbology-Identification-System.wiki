
## User Manual<p>

### User Manual For “Artificial Intelligence Based Cockpit Symbology Identification System”

 The identification system takes a still image of the PFD (Primary Flight Display) and gives it to the model that has been pre-trained with an AI algorithm as an input. The model detects the locations of the indicators and identifies them (Airspeed, Attitude, Altimeter, Vertical Speed and Horizontal Speed). Afterward, the values given in these indicators get displayed on the screen with the help of OCR.

#### Figure 1
<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/ScenarioView.png">
</p>

The interface has been developed with the Windows Forms Application using C#. To give a still image from a certain point of a flight, the user first needs to open the interface. The user will see the given interface after running the application:



#### Figure 2

<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/userManuel_2.jpg">
</p>


After opening the interface, to upload an image of the PFD the user needs to press the “Select Image” button:

#### Figure 3
<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/userManuel_3.jpg">
</p>

After pressing the button, the file explorer will be opened as such. The user will be expected to select an image afterward:

#### Figure 4
<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/userManuel_4.jpg">
</p>

After selecting the image, the user will see the following interface:

#### Figure 5
<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/userManuel_5.jpg">
</p>

To start the identification and send the image to the model, the user needs to press the “Start Identification” button:

#### Figure 6
<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/userManuel_6.jpg">
</p>

After the user presses the button, the image will be sent to the model. The model will identify the locations of the indicators. These locations will be passed to OCR so that the values of the indicators can be read. When the identification gets completed successfully, the interface is expected to show the following interface to the user which includes the locations of the indicators, the accuracy percentages of these locations that have been guessed by the model, and finally the OCR values.

#### Figure 7
<p align="center">
  <img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Artificial-Intelligence-Based-Cockpit-Symbology-Identification-System/blob/main/wiki_images/userManuel_7.jpg">
</p>

