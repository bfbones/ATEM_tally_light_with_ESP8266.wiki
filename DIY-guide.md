# Introduction to DIY guide.
Even though this is a DIY electronics project, no coding is required at all, and only a limited amount of soldering is needed. The D1 mini board (with the ESP8266 WiFi module) handles powering the chip via USB, and enables uploading the firmware over the same USB connection from PC or Mac.

## Parts Needed
As I bought my parts of a small Danish website those links would be invalid for most people. Instead, here are some Amazon links to similar components (__DISCLAIMER:__ I take no responsibility for the components you choose to buy, you do so at your own risk!).
- [D1 mini (ESP8266)](https://www.amazon.com/IZOKEE-NodeMcu-Internet-Development-Compatible/dp/B076F53B6S/ref=sr_1_4?dchild=1&keywords=d1+mini&qid=1593846640&sr=8-4) - Make sure to get one with 4M Bytes of flash (not D1 mini lite with only 1M Byte flash!)
- [WS2812 array](https://www.amazon.com/gp/product/B01N0GIHFG/) - I used a solid array and pieced them together, as this suited my setup better. Normal strips should work without any problem.
- [18650 batteries](https://www.amazon.com/-/de/dp/B0854G7VXF/) - I've bought some of those cheap led flashlights with includes batteries. Got a 20h battery time with those.
- [18650 holder](https://www.amazon.com/Antrader12pcs-Single-18650-Battery-Holder/)
- USB to Micro USB cable and a 5V power source (one per unit).
- And of cause solder and a soldering iron.

## Soldering the circuit

The circuit itself is quite simple, but the size of it can make the soldering process a bit tricky. Having something to hold the components in place while soldering is a great help.

Connect the the battery case of the 18650 to 5V+ and ground to ground of course. Connect the WS2812 with it's 5V PIN to your battery 5V, ground to ground and PIN D7 of your board to Din of your WS2812. Reminder: the last LED of your array/strip is the status LED.

If needed I will add a image which show the wiring.

## Driver
In order for the D1 mini to connect with your computer you need to install the following driver:
- https://www.wemos.cc/en/latest/ch340_driver.html

## Arduino IDE
The Arduino IDE is used to program the D1 mini. You can download it for free at https://www.arduino.cc/en/Main/Software

Once the Arduino IDE is installed two things needs to be done before we can program the D1 mini.

### 1. setup ESP board manager
In in order for the Arduino IDE to be able to program the D1 mini it needs a board manager to do so.

1. Open the __Arduino__ IDE you just installed
2. Open the __preferences__ window by selecting Files -> Preferences
3. Copy and paste the following link into the "__Additional Boards Manager URLs:__" field.

    `https://arduino.esp8266.com/stable/package_esp8266com_index.json`

    Then close the preferences window.

4. Open the __Boards Manager__ window in Tools -> Board:"_board name_" -> Boards Manager...
5. search for __esp8266__ and click install. Once done, close the Boards Manager window.
6. Select "__LOLIN(WEMOS) D1 R2 & mini__" in the list of boards through Tools -> Board:"_board name_" -> ...

### 2. Download Tally light program files
Now we need to download the the files containing the program for the tally light.

1. Download the latest release [here](https://github.com/AronHetLam/ATEM_tally_light_with_ESP8266/releases/latest). Select __Source code (zip)__ and extract the zip files once the download has completed.
2. Open the __Arduino__ sketch folder. By default created in __Documents/Arduino__ on your computer by the Arduino IDE.
3. Copy and paste the __libraries__ and __ATEM_tally_light__ folder from the download into the __Arduino__ folder (A libraries folder might be there, in that case the content should merge. If not, copy the content of the libraries folder into the Documents/Arduino/libraries folder)

### Programming the D1 mini
By now you should be all set to program the D1 mini by following these steps.

1. Open the __ATEM_tally_light.ino__ file with the Arduino IDE (placed in Documents/Arduino/ATEM_tally_light/ATEM_tally_light.ino)
2. Check which COM ports ports are currently available in the Arduino IDE in Tools -> port -> _list of COM ports_ (if none, don't worry)
3. Connect the D1 mini to your computer with a usb cable, and __select__ the new COM port that came up. You should now be connected to your board.
4. Hit the __upload__ button (2nd button, with an arrow pointing right) and wait for the upload to finish. This can take a few minutes and red text will be shown in the console at the bottom of the window. It might show a few warnings but this is normal. The important part is that a small LED on the D1 mini board should start blinking after a while, and the tally LED will flicker in red, while the console prints out how far it is with uploading the program. It will tell you when it's done in the blue bar above the console. If it fails the bar will turn orange and give an error message.

__Note:__ You can reset the WiFi settings of the chip by selecting "_Sketch + WiFi Settings_", and all settings by selecting "_All Flash Contents_" in the list under Tools -> Erase Flash: "_setting_" -> ...

Remember to select "_Only Sketch_" again, so that future uploads doesn't erase settings unintentionally.

## Initial setup
Once the program is uploaded to the ESP8266 the setup is done with a webpage it serves over WiFi where you are able to see status details, and perform the basic setup.

1. Wait for the LED to turn __white__ (if it turns __pink__ instead, see [Unable-to-access-setup-page?](#unable-to-access-setup-page))
2. Connect to the network named "__Tally light setup__" and open [192.168.4.1](HTTP://192.168.4.1) in a browser.
3. Set tally name, number & mode, WiFi name & password, IP addresses for the tally light, and the IP address of your switcher or another tally unit already connected.

    <img src="https://github.com/AronHetLam/ATEM_tally_light_with_ESP8266/blob/master/Wiki/DIY_guide/img/Setup_page.jpg" alt="Setup webpage" width="600px">

    __WARNING:__ Do NOT leave the tally lights IP addresses static with values 255. A fresh chip will result in tallyNo and IPs being set to 255, which gives for an invalid configuration resulting in you being unable to reach the setup page. __Preferably__ you set a valid static IP, which you also add in your router, so that it doesn't collide with other devices. Disabling static IP will make it harder for you to change settings later on, as you need to find the IP address via the router first.

4. Hit __Save Changes__. You should get a success message. Wait for 5-10 seconds whereafter it reboots with the new settings applied.

    You can now access the setup page by entering the IP address assigned to the tally light while connected to the same network.

Once set up correctly, it will automatically connect to your WiFi and swithcer when powered on.

To get around the ATEM switchers' connection limit of 5-8 clients, v2.0 introduced Tally Server functionality. This makes the system only require one connection from the switcher. An example setup is shown in the diagram below, where arrows indicate the direction of tally data from swtcher/tally unit to client tally unit.

<img src="https://github.com/AronHetLam/ATEM_tally_light_with_ESP8266/blob/master/Wiki/DIY_guide/img/Example_setup.jpg" alt="Example setup with tally server functionality">

NOTE: As this brings a lot of flexibility with how to connect the units, bear in mind that the ESP8266 isn't that powerful, and is limited to 5 clients each. (In some cases 5 might even be too many).

## Unable to access setup page?
The "Tally light setup" network will be available if the tally light is unable to connect to WiFi, which is signalled with the light being white. When it's connected to a network, you need to access the setup page through it's assigned IP address. There are multiple options if you don't know the IP address.
* Locate the IP address through you routers client list. See your routers manual for how to.
* Connect the tally light to your computer, and open the Arduino IDE. Select the correct COM port, and open the serial monitor (top right button). Select "115200 baud" bottom right in the window, and press the reset button on the tally light. Once connected to WiFi it will print the IP settings.
* Reset the WiFi settings.

### Reset WiFi settings
If the IP settings are invalid, you'd need to either move the tally light out of range of your network or reset the WiFi settings in order to access the "Tally light setup" network.

To reset the WiFi settings select "_Sketch + WiFi Settings_" in Tools -> Erase Flash: "_setting_" -> ... and reupload the program.
