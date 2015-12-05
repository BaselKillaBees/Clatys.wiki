**How to make an automatic water pump with an onion Arduino ? **


**Step 1** : Download Arduino IDE in http://www.arduino.cc/en/Main/Donate

**Step 2** : update the file _boards.txt_ in your Arduino IDE installation. Add the following link into the boards.txt file with any text editor : 
uno.upload.via_ssh=true

To help you, you can check information in https://wiki.onion.io/Tutorials/Arduino-Dock/Initial-Setup

**Step 3** : Clone git repository to use the library you need : https://github.com/OnionIoT/Onion-Arduino-Library
Then to install the library open the Arduino IDE and open the Sketch Menu and then Include Library -> Add .zip Library.
Thus you can include the Library by opening the Sketch menu -> Include Library -> Onion.

**Step 4** : Setting up using GUI
First, connect to the Omega's Access Point. Then you have to browse to http://omega-ABCD.local where ABCD are the same characters from the network name above. (Alternatively, you can browse to http://192.168.3.1).
Then follow the instruction in https://wiki.onion.io/get-started.

**Step 5** : flash the Arduino using the Omega + Mini Dock as a Programmer's step : https://wiki.onion.io/Tutorials/Arduino-Dock/Initial-Setup

**Step 6** : To use the device, go to http://omega-ABCD.local/ (where ABCD are the sae characters from the network name above) to access at the menu. You also can use the onion terminal now. 

![](https://photos.google.com/share/AF1QipOs0dLs0mX6LslHVr9Lbl07AM6Rve7U3mQ-BXjn_8ilJ1-ubGLWmRenkWrLaixXug/photo/AF1QipNyu2AauOno3aQ3oCa1756769cx6az35i5h49ts?key=dFhlb0lGUGJ6QWd0R3VQOEtMT1JjY3BJeTIzUDBB)




