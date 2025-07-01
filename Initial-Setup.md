### Welcome to the Neo7CNC Saw Fence Reboot Automation Documentation!

This will hold info on the software setup of the project. These step by step instructions are for a Windows machine but can be replicated on other systems.

***

This project supports the following hardware and mechanisms:
* ClearCore Controller
* Screen options:
  * 4D Systems `Gen4-uLCD-43D-CLB` Screen paired with the `4D ClearCore Adaptor`
  * `Arduino Giga` paired with `Arduino® GIGA Display Shield`
* Motor options:
  * ClearPath MC Motor type
  * Clearpath SD Motor type
* Mechanism options:
  * Belted pulley system
  * Leadscrew system
  * Rack and pinion system


***

## Initial Setup
* Install the Arduino IDE from [here](https://www.arduino.cc/en/software/) with a base configuration to your `Documents` folder

* Download the latest zipped project from the main GitHub page:
  * Click on "Code" and then "Download ZIP"
  * Once done, extract the files to your "Documents" folder or somewhere accessible.

* Add the required libraries to your local Arduino IDE workspace:
  * Navigate to the extracted folder `Saw-Fence-Reboot-Automation-main/replacement-libs` and copy the contents.
  * Navigate to your `Documents/Arduino/libraries` and delete the current contents. Now paste the copied contents in this folder.

***