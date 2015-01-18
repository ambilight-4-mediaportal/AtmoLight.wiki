# AtmoLight Configuration

This page will give an overview over the AtmoLight settings. Please note that the screenshots have been taken from the MediaPortal 1 version. The MediaPortal 2 version has a similar configuration with the same settings, but you have to access it through MediaPortal 2 directly and it looks a bit different.


## General settings

![](http://i.imgur.com/V9twj2v.png)

### Select target software
Here you can select with which software you want AtmoLight to connect. At the point of writing AmbiBox, AtmoOrb, AtmoWin, Boblight, Hue and Hyperion are available.
You can select more than just one target software. This is usefull if you for example want to use AtmoWin for your ambilight behind your tv and Hue for your Phlips Hue lamps.

### Effect settings
You can setup what effect should be activated in which situation. Please note that not every target software supports every effect. AtmoLight will only show you the effects that are support by atleast one of your choosen target softwares. If you select an effect that is only supported by one target software then the others will show black instead.

The available effects are:<br>
**LEDs disabled**: All leds and lamp become black<br>
**MediaPortal Live Mode**: AtmoLight will capture the screen and send the data to your target software<br>
**Static Color**: A predefined color is shown<br>
**GIF Reader**: A predefined gif file gets loaded in the background and will be played back on your leds<br>
**VU Meter**: The leds will react to the sound of your music<br>
**VU Meter Rainbow**: Like _VU Meter_ but more colorfull<br>
**External Live Mode**: Your target software should take care of the screen capturing<br>
**AtmoWin Colorchanger**: AtmoWin specific effect that changes the color of the leds randomly<br>
**AtmoWin Colorchanger LR**: Similar to _AtmoWin Colorchanger_ but only the side leds will change color<br>

### Static Color
This is where you can setup the color that should be displayed when you choose the effect _Static Color_.

### GIF Reader
This is where you can select a gif file that will be used be the _GIF Reader_ effect.

### VU Meter / VU Meter Rainbow
The _VU Meter_ works with dB values. With **Min. dB** you can select where on this dB scale you want to have the minimum (bottom of your ambilight). If you have the feeling that the _VU Meter_ effect is not dynamical enough for you, then you can try decreasing this value.
**Min hue** and **Max hue** represent the minimum and maximum color values for the _VU Meter Rainbow_. These values have to be set in the HSV or HSL color format.

![](http://i.imgur.com/hvb9Mux.png)

Please note that AtmoLight will use negative increments from the minimum value to the maximum.

### Remote buttons
AtmoLight can perform different tasks if you hit a specified remote button. It can toggle the leds (switch between active effect and _LEDs disabled_ effect), open up a context menu where you can change some settings within MediaPortal and change the profile of your target software.
To use these features you need to assign a remote button to the ones you want to use. You can choose one of the color buttons (Red, Green, Yellow and Blue). If you want to use another button or it doesnt work out of the box for you, have a look in the FAQs, we have explained how to map remote buttons there.

### LEDs off on media start (manual mode)
If you want your leds to be always off until you manually enable them, you can activate this option.

### Low CPU
This option is for users that experience performance issues. If this options is enabled AtmoLight will only allow a new frame capture every x miliseconds.

### LED Delay
In some setups the leds will actually change their color before the tv screen does. To get both in sync again, you can add a delay to your leds. Please also define the refresh rate with which you have tested the setup delay so AtmoLight can calculate the right delays for every other refresh rate aswell.

### Blackbar detection
If you are watching tv, a DVD/BluRay or badly encoded videos there is a chance that blackbars are actually encoded into the video. AtmoLight has the feature to detect these blackbars and remove them from the analysed picture. Please define how often the check should be run and the threshold for a color value being black.

### Auto-Reconnect on Error
Define if AtmoLight should attempt to reconnect to your target software if an error occurs.

### Delay after standby
If you resume your pc from standby or hibernation it can be necessary to wait a few seconds until AtmoLight can communicate with your target software again.

### Capture dimension
Here you can define how big the picture that AtmoLight takes of the screen shall be. Please note that if AtmoWin is enabled, these settings will be ignored, as AtmoWin has a fixed capture dimension.

### Disable LEDs between
AtmoLight is able to deactivate your leds in a specified timeframe. Commonly used to have leds not start automatically during daytime.













![](http://i.imgur.com/QGGfMGk.png)
![](http://i.imgur.com/tdcd412.png)
![](http://i.imgur.com/BuQsTL3.png)
![](http://i.imgur.com/UbWq7zn.png)
![](http://i.imgur.com/f7h91s6.png)
![](http://i.imgur.com/hJoizHj.png)