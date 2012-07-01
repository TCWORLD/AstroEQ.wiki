* [Back Home](https://github.com/TCWORLD/AstroEQ/wiki/Home)

## Setup the IDE
Once you have downloaded the [Arduino IDE](http://arduino.cc/en/Main/Software), there are a couple of steps required to set it up to allow AstroEQ to work. Please note that I am assuming you are using Windows, as currently EQMOD doesn't support Mac or Linux, except through a virtual machine such as Wine (Linux) or Bootcamp (Mac). If using a virtual copy of Windows, the following instructions *should* work, though I haven't tested them. 

**Step 1:** *Unpacking the Arduino IDE* 
 
 The IDE comes in a ZIP archive which just needs extracting as you normal. The extracted folder can be placed anywhere on your computer, but for the purposes of this Wiki I will assume that it is extracted to <Arduino Dir>, simply change any mention of this to be the actual place you extracted it to.
 
 Under <Arduino Dir> should be located a set of folders, such as 'drivers', 'hardware', 'libraries', etc. along with an executable called "arduino.exe". If you can see these folders, then you have successfully unpacked the IDE. You may wish to create a shortcut to the "arduino.exe" file on the desktop of your PC to make it easier to run the IDE.

**Step 2:** *Getting the IDE ready for AstroEQ*

 The AstroEQ5.zip download from the Downloads page contains two parts. Firstly there is the AstroEQ5 project, and secondly there is a folder called "Open Me First". To start with you need to extract the ZIP file. When you extract it, it is important that you put the extracted files in the following location: <My Documents>\Arduino\AstroEQ5\. Once it is extracted, navigate to "<My Documents>\Arduino\AstroEQ5\Open Me First".

![Open Me First folder](https://github.com/TCWORLD/AstroEQ/tree/master/WikiFiles/openMeFirst.jpg)

 In order for Arduino to work with AstroEQ there are a couple of fixes that need to be applied. This can be done very simply by copying the folder named "hardware" from "Open me First" to <Arduino Dir>. When you paste it, Windows will ask if you want to merge the folder with the existing one, select Yes to all folders. Also it may ask you if you want to replace some files, again just select Yes to all. Doing this will apply some patches I have made.

**Step 3:** *Opening the project*

 The IDE is now setup, so it is time to run it. Double click on "arduino.exe" or the shortcut to it if you made one in Step1. The IDE should appear. Once it loads, select File->Sketchbook->AstroEQ5. See the image below (the list of files shown will look different, but AstroEQ5 should be visible):

![Opening the project](https://github.com/TCWORLD/AstroEQ/tree/master/WikiFiles/sketchbook.jpg)

 Once open, you should see lots of code, along with 5 files in tabs near the top (AstroEQ5, commands.cpp, commands.h, synta.cpp, synta.h). If you see all the files, then everything has gone well. If you cant see them, or AstroEQ5 is not visible in the list of Sketchbooks, make sure you have extracted the files to the correct location in step 2).

 The last thing to check is to go to Tools -> Board. If all has gone well, the last entry in the list should be "AstroEQ w/ Atmega162". If you can see that, then everything has gone well. Congratulations! The IDE is now configured.


## Customisation

 Inside the "open me first" folder, there is an Excel file called "Initialisation Variable Calculator.xlsx". This will allow you to enter specifics about your mount an it will generate a line of code needed to customise AstroEQ5 to your mount. (If you dont have Excel 2007 or newer, you can use OpenOffice 3.0 or higher). Open up the calculator, you should see something like this:

![The Calculator](https://github.com/TCWORLD/AstroEQ/tree/master/WikiFiles/calculator.jpg)

 There is a dark green cell which has the code written in it [Synta synta(1281, ...);]. This is the initialisation code which is automatically customised based on the other cells. In order to set it up, you need to know the following:
* Total mount Gear ratio
* Number of teeth on Worm Gear
* Either the step angle of your motor, or the number of steps per rotation (e.g. some mounts have 1.8degree motors).

These numbers can be found online (such as [here](http://eq-mod.sourceforge.net/reqindex.html) for Skywatcher/Atlas mounts), or if you made your own mount, you will have to figure them out depending on your gearbox, etc. Please note that "Total Gear Ratio" is how many times the motor rotates for one rotation of the Axis. Furthermore, each axis should have the same ratio. If you have a mount for which the two axes are different, please open an Issue and I will send you a modified version which allows seperate control over each axis.

Enter the numbers for your mount in the three green boxes. If you don't know the step angle but do know the steps per rotation, the enter a number in the blue "steps per rotation" cell, and that will be used (the step angle cell wont change, but will be ignored). By steps per rotation, I am talking about only the MOTOR not the mount. For example, a 1.8 degree stepper motor has 360/1.8 = 200 steps per rotation.

(Side note: If the aVal number is too large, you will see that the purple "Scalar" box is increased from being 1. The number given is the smallest value the scalar can be. You can use that number without any issue, but should you want to overwrite it with your own, simply enter your own scaler in the "Overwrite Scalar" cell. You *shouldn't* need to do this.)


Once the numbers are entered, copy the cell containing the new initialisation code, the go back to the Arduino IDE. In the AstroEQ5 tab of the IDE sketchbook, there is a line (very near the to) which reads "#include "synta.h"". Below this line there is a long comment which explains how to configure the mount. This comment essentially explains how the excel calculator works, in case you want to do the calculations yourself.

If you scroll down through this comment, you will reach a line which is very similar to the one given to you in excel (There is a comment above it which says that it is the initialisation code). Replace this line with the copied cell from Excel.

![Setting the Initialisation Code](https://github.com/TCWORLD/AstroEQ/tree/master/WikiFiles/initCode.jpg)

About four lines below this line, there is another comment which describes a beta function to do with increasing motor torque. If you want to try this feature, remove the two "//" from the line "//#define USEHIGHSPEEDMODE 1" below. This will enable the feature. I am not sure how well it works yet, so if you are unsure, leave it turned off.


## How to Upload

Uploading the code is pretty simple. Once you have made the customisations above, save the project (File->Save), then select Tools->Board->"AstroEQ /w Atmega162".

![Selecting the correct board](https://github.com/TCWORLD/AstroEQ/tree/master/WikiFiles/selectBoard.jpg)

Then, plug in your AstroEQ board. Windows should then install the driver for it. If Windows says that it failed to install the driver, then it means it failed to find it through Windows Update. This does sometimes happen, but is not the end of the world. If it does happen, the you need to install it manually. Information on how to do this can be found [here](http://msdn.microsoft.com/en-us/library/windows/hardware/ff553639(v=vs.85).aspx). The driver is located at "<My Documents>\AstroEQ5\Open me first\Driver (Atmega162 Version)", and is called "mchpcdc.inf".

Once it is installed, go back to the Arduino IDE, and select Tools->Serial Port->COMXX. The COM port will depend on what port number Windows assigned it. If it is the only com port device attached, then use the only port available in the IDE. If there is more than one you will have to use device manager to find out which com port it is (or use trial and error).

Once the "Board" and "Serial Port" are selected, you simply need to press upload (File->Upload). You will then see at the bottom that is is compiling, and then that it is uploading. When it starts to upload, the Status light will blink quickly 3 times to signify that it has entered programming mode. Once it has finished the IDE will say Done, and the Status light will blink quickly 3 times again.

If you get any errors when trying to upload, please start an issue on the github page, and I will do my best to help.


## How to Modify (Advanced)
For those interested in more heavy customisation, this will explain how the code works.