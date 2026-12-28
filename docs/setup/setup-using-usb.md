# Setup using USB
The device already comes with the firmware flashed, but needs to be connected to Wi-Fi (these instructions can also be used to change the Wi-Fi on an existing device).

_Note: When you first power on the device it's Led will be solid Red, this just means it is not connected to your Wi-Fi, once it is the Led will be off._

To setup via USB, Open a Chrome browser to this page:

<a href="https://smarthomeguys.github.io/Bluetooth-Proxy/Setup.html">https://smarthomeguys.github.io/Bluetooth-Proxy/Setup.html</a>

Connect the device to a USB-A port on your laptop (if you use a cable then it must support data not just be one for charging).

![](images/Setup-USB-Setup-page2.png)

Click the 'Connect' button, you should see a popup asking you to choose the device on the USB port you plugged it into.

![](images/Setup-USB-Serial-Connection-page.png)

Select it and click 'Connect', you should now see these options:

![](images/Setup-USB-Choose-Option-page.png)

_Note: You only need to choose the 'Install' option if you wanted to reset the devices firmware (which would be to the latest version)._

What you need to do now is just connect it to Wi-Fi since the device has the firmware installed already.  Choose 'Connect to Wi-Fi'. If you later want to change the Wi-Fi its on this option will say 'Change Wi-Fi' instead.

Select your Wi-Fi SSID and enter the password

![](images/Setup-USB-Connect-to-wifi.png)

Once connected to Wi-Fi the Red Led will turn off and you should be asked to Add the device to Home Assistant.


![](images/Setup-USB-Ask-to-add-to-homeassistant.png)

You can click that button and follow the wizard to add the device to Home Assistant.  

If the device isn't detected by Home Assistant it will ask you for the 'Host', just add the IP number of the device here, which you will find by looking on your router.

![](images/Setup-USB-Homeassistant-prompt-for-host.png)

 Or if you chose to click 'skip' on the previous screen then usually Home Assistant will already have detected the device and will be asking you to add the device to Home Assistant.

![](images/Setup-USB-Homeassistant-device-detected.png)

You can follow [this guide to add the device to Home Assistant](add-to-home-assistant.md).


## You shouldn't need to, but you can also manually Flash the latest firmware
If you ever need to reset the device's firmware and connect it back to Wi-Fi again just follow the instructions above but choose the 'Install Bluetooth Proxy' option instead.

This will flash the latest firmware and then prompt to connect it to Wi-Fi.

