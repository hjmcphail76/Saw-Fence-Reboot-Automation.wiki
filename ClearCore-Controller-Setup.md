### **ClearCore Controller/Code Setup**

* Open the main ClearCore sketch in Arduino IDE
  * Go into the extracted folder `Saw-Fence-Reboot-Automation-main/Main-Saw-Fence-ClearCore` and open the top `Main-Saw-Fence-ClearCore.ino` file. Arduino IDE will open the project and its respective .h and .cpp files.

* Select and configure code parameters respective to your setup.
  * Default units for the system to boot with:
    * If you want the system to always boot with inches selected, leave as is.
    * If you want the system to always boot with millimeters selected, then comment out line 23 (insert `//` at the start of the line) and uncomment line 24. Do NOT leave them both commented out.

  * Define what mechanism type you are using:
    * Uncomment ONE of the following lines of code: `28`, `31`, `34`.
    * Above your uncommented selected mechanism object, a description of an example will help you configure the correct parameters. Make sure these values are correct to maximize accuracy and prevent you from having to press the E-Stop button!
    * Do NOT leave multiple mechanism definitions uncommented.
  * Define which screen setup you are using:
    * Uncomment line `38` and comment out line `39` if you are using a 4D Systems Screen.
    * If using the Giga + Giga Shield Screen, leave the defaults as is.

  * Define what motor type you are using:
    * Uncomment line `44` and comment out line `43` if 



* Connect your ClearPath motor to port `M-0`.

