**Frequently Asked Questions**

Question: What is AtmoLight and AtmoWin, which do I need and why?

Answer: AtmoWin is a standalone software that analyses the content on you screen and then sends the colors to your Ambilight controller (Arduino, SEDU and so on). AtmoLight is a MediaPortal plugin that allows to send the screen content directly to AtmoWin, making this way more efficient and cpu friendly. AtmoLight also acts as a remote for AtmoWin, allowing the user to enable or disable the leds, aswell as change effects and lots more. While only AtmoWin is essential, it is highly recommended that you also use the AtmoLight plugin, mainly to ensure smooth video playback.


Question: My video playback stutters/I have a lot of dropped frames. How can i fix this?

Answer: Make sure that AtmoLight uses the "MediaPortal Liveview Mode". This way AtmoLight handles the capturing of the screen and not AtmoWin. As AtmoLight can work directly with MediaPortal rendering assets this is way faster. Open the MediaPortal Configuration, navigate to Plugins and open the AtmoLight configuration. For Video/TV/Recordings choose "MediaPortal Liveview Mode". Click Save and exit MediaPortal Configuration with OK.


Question: AtmoLight cant connect to AtmoWin, what can i do?

Answer: AtmoWin needs to register its COM interface first. To achieve this, open the command prompt (Win+R and type cmd), navigate to the AtmoWin directory (C:\ProgramData\Team MediaPortal\MediaPortal\Atmowin) and then execute "AtmoWinA.exe /register".

If you have connection issues after resume, you should take a look at this thread:
http://forum.team-mediaportal.com/threads/solution-for-auto-com-reconnect-on-sleep-resume-beta4.126160/


Question: I can't open the context menu/toggle leds/switch profile with the color buttons. What is wrong?

Answer: You will need to add some new actions to the remote buttons. Open MediaPortal Configuration and navigate to Remotes. In the tab for you remote press on Mapping (for some remotes press Learn and then Mapping). Navigate to "Teletext specific buttons", here you can see the 4 color buttons. Open the button you want to use (e.g. red). Under "No Condition" you will have to add the action "Remote Red Button". This way everytime you press red, no matter where you are in MediaPortal, the "Remote Red Button" action gets triggered and AtmoLight gets informed. Repeat this for all the buttons you want to use.

attachFull151019


Question: I choose "MediaPortal Liveview Mode" for Music, Radio or GUI/Menu, but its not working. Why?

Answer: To use the MediaPortal Liveview Mode outside of video playback you will need a patched MediaPortal.exe. You can find the exe here: https://ambilight-4-mediaportal.googlecode.com/git/MediaPortal/MediaPortal.exe/
If you use a version that has no patch yet, please let me know and i will generate one for you.


Question: What does the frequency mean for the delay feature?

Answer: During implementation of the delay feature we discovered that the delay depends on the refresh rate of your monitor/tv. For example, on the same system a video played with 50hz needs more delay than a video played with 24hz. AtmoLight can calculate the delay for every refreshrate, if you define one delay at one refresh rate. To set this up, simply start a video, figure out the needed delay and then note the refresh rate the video was playing at.