### **ClearCore Controller/Code Setup**

* Open the main ClearCore sketch in Arduino IDE
  * Go into the extracted folder `Saw-Fence-Reboot-Automation-main/Main-Saw-Fence-ClearCore` and open the top `Main-Saw-Fence-ClearCore.ino` file. Arduino IDE will open the project and its respective .h and .cpp files.

* Select and configure code parameters respective to your setup.
  * Default units for the system to boot with:
    * If you want the system to always boot with inches selected, leave as is.
    * If you want the system to always boot with millimeters selected, then comment out line 23 (insert `//` at the start of the line) and uncomment line 24. Do NOT leave them both commented out.
  * Define what mechanism type you are using.



* Connect your ClearPath motor to port `M-0`.

