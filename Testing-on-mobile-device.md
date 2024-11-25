
Mobile browser testing can be done using a USB cable, Android Debug Bridge (ADB), and Chrome settings.<br>
This setup allows forwarding development port 5173 to a local mobile device.<br>
You can also easily monitor the mobile device’s console through Chrome settings.

## Steps:

1.Install ADB:
* Download from [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools). (ADB is included in the Android SDK Platform Tools package.)
* Unzip the package anywhere you want.


2.Enable USB debugging on the mobile device:
* Go to your device’s developer settings and turn on USB debugging.
* Use google to see how it's done on your personal device.


3.Connect your device to your PC/laptop via USB:
* Accept the debugging connection prompt on the device.

4.Verify the ADB connection:
* Run the following command in the console in the unzipped platform-tools folder:
`adb devices`
* If the connection is successful, the command should list the connected device.
* If debugging is not turned on your personal device, it may list the device as `unauthorized`.
* If `unauthorized`, allow the debugging on your mobile device and run the command again. 

5.Open Chrome and navigate to:
* `chrome://inspect/#devices`
* Ensure that “Discover USB devices” is enabled.
* Click the “Port forwarding” button and select “Enable port forwarding.”
* Add the development port and its IP address for forwarding:<br>

`Port: 5173, IP address and port: localhost:5173`<br>

It should look something like:<br>
![image](https://github.com/user-attachments/assets/15f9f11b-7a95-43aa-bbcf-2d84835c7369)


6.Check the connection:
* Once connected, Chrome settings should list the device and its open tabs.
* To inspect the mobile device’s console, click the “inspect” button next to the appropriate tab.
* On your mobile device, open localhost:5173 to test the application with your mobile device browser.