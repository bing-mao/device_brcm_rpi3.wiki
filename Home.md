This is a fork of https://github.com/peyo-hd/device_brcm_rpi3, for the purpose
of supporting a 5 inch LCD panel with touch I bought from Amazon. 

Here is the info of the LCD panel http://www.waveshare.com/wiki/5inch_HDMI_LCD

##Usage
Screen resolution : 800x480
Keymap with generic PC keyboard
* F1 : Home
* F2 : Back
* F3 : Menu
* F11 : Volume Down
* F12 : Volume Up
* ADB connection
Boot the android image and connect wifi or ethernet.
Check IP address of the board at Settings->About->Status
At host do 'adb connect [IP address]' 

If you don't have a keyboard, use following command to simulate Back key
adb shell input keyevent 4