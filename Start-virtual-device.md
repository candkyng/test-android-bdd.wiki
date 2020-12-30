#### How to launch a virtual device in the emulator from Android Studio without creating a project:
1. Launch Android Studio
1. Select Configure at the bottom of the Welcome screen and then select AVD Manager from the dropdown list
1. Android Virtual Device (AVD) Manager is launched. This tool allows you to create Google virtual devices
1. After virtual device is created, click the play button under Actions column to launch the device.

#### How to mirror and control my Android device from my windows system using **scrcpy**
1. Unzip [scrcpy](https://github.com/Genymobile/scrcpy#windows) to my windows system. 
1. On my android device, go to settings -> About phone. 
1. Tap on build number multiple times to enable the developer options
1. Now go to System -> Developer Options. Under Debugging section, turn on USB debugging.
1. Click OK on the prompt "Allow USB debugging"
1. Connect the device to my computer by a USB cable
1. If the device prompts to transfer files or to charge only, select Transfer files
1. Double click on scrcpy.exe
1. "Allow USB debugging" prompt pops up on device
1. Click OK on "Allow USB debugging" prompt and the screen of my device should appear on the your computer.
1. Now I can run the automated test on my device! 

Reference: https://medium.com/@krishnivas/mirror-and-control-your-android-device-from-your-computer-using-scrcpy-5e3addf6006