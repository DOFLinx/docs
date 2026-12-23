# Enabling PinMusic

PinMusic is an optional Windows application for Pinball FX.
It lets you play your own music while browsing the menus and playing a table. You can use a simple playlist for a whole game, or choose specific music for individual scenes and missions. DOFLinx sends the game events to PinMusic while continuing to operate your cabinet toys and backglasses.

Getting started

1. Install PinMusic

   Download the ZIP from the PinMusic GitHub repository [https://github.com/DOFLinx/PinMusic/releases](https://github.com/DOFLinx/PinMusic/releases) and extract the
   entire package to a writable folder on your PC.  Don't forget to unblock it before extracting from the zip. For example:

   C:\vPinball\PinMusic\

   Keep the PinMusic executable, configuration and music folders together.

   Included are two complete custom table soundtracks for Sorcerer's Lair and Wild West Rampage, along with a refreshed global MENU playlist, so you have something to try right away.

   Also configured are several other tables, with their music folders already set up. Simply copy your own MP3 or WAV files into the appropriate empty playlist folders and refresh the tracks in PinMusic.

2. Enable PinMusic in DOFLinx

   Make sure DOFLinx is already working with Pinball FX.

   Open DOFLinx.ini and add or update the following line, using the actual location where you installed PinMusic:

   PATH_PINMUSIC=C:\vPinball\PinMusic\

3. Configure PinMusic

   Open PinMusic.exe and select the Settings & logs tab. Use the Forwarded feed option with DOFLinx, keeping the default pipe name PinMusicFeed and Decoded format. Select the audio output for your music and click Save & Reload Settings.

   Important: Do not use Direct mode while DOFLinx is running.

   Once configured, DOFLinx can start PinMusic automatically. You do not need to enable PinMusic's separate Windows sign-in option if DOFLinx is already launching it.

4. Choose your music

   Use Tables & scenes to select one of the supplied configurations or create a soundtrack for another table. Add music to the appropriate folders and refresh tracks if you've made changes.  You can also enable global MENU music and table-specific ATTRACT music independently on the MENU & ATTRACT tab.

   Test playback in PinMusic before launching Pinball FX, and stop the test when finished.

5. Native music volume

   To prevent the original game music and your soundtrack from playing at the same time, you can adjust the music settings in Pinball FX or use DOFLinx's automatic native music volume control.

   The two guidance buttons on PinMusic's MENU & ATTRACT tab provide the appropriate DOFLinx.ini and table FX settings based on your choices.
   Back up your original FX files and add the volume override to your existing files if you have customized backglasses or cabinet effects.

   If either MENU or ATTRACT music is enabled, set native Menu Music Volume to 0 in Pinball FX.

6. Start playing

   Restart DOFLinx with the new settings, launch Pinball FX and try Sorcerer's Lair or Wild West Rampage. PinMusic normally runs in the system tray when launched automatically.

More information

Included are detailed Getting Started guide and a Building Table Soundtracks guide with PinMusic, including examples and screenshots. These explain how to create your own soundtracks, configure the optional Mini Player and get the most out of the application.

Questions, feedback or soundtrack ideas are always welcome:
pinmusicvault@gmail.com
