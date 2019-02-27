# Prerequesits
1. Code Composer Studio. http://www.ti.com/tool/CCSTUDIO


Download and install CodeComposer, please note during installation mark the MSP430 MCU family. 


## Importing the code
* Go to View -> Resource explorer, Window with installed libraries should open. <br>
* Navigate to: Software -> MSP430Ware -> Libraries -> USB developer's package -> Example Projects -> CDC... <br>
* Import the C1_LedOnOff Project (Click on the top right button 'Import to IDE') 
* Download the Github repository to the computer.
* Copy the project files from the repository to the project in CodeComposer
* Overwrite all the conflict files.
* Remove hal.c & hal.h files. 
* Remove the include in UsbMscScsi.c file 

The project should build successfully.

