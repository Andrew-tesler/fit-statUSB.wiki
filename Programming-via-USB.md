The Code is programmed to the device using TI bootloader (BSL Bootloader) via USB

- In order to be able to do that the project needs to be able to compile the needed file for the bootloader. 

# Open Terminal emulation program for fitStatUSB Serial port.
# Issue the P command to force the device into programming mode.

The following is true if the project is imported via the project import method

# Open Command Line tool(Win10) 
# navigate to project dir -> Debug 
In the Debug Folder, there should be BSL-Scripter.exe, fit-statUSB.txt, file 
# Run the following command .\BSL-Scripter.exe .\testScript.txt
# The fit-statUSB device should update 
# remove the device and plug again so the update will take effect. 

