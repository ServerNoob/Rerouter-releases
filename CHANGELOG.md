# Changelog

## 1.0.0

The first release of Rerouter: choose where every app's sound plays and which microphone it hears, with a full volume mixer built in.

**Routing**
- Pick an output device for any app, and Rerouter remembers it. Routes are applied the moment the app starts playing, even when Rerouter's window is closed, and come back when a device reconnects
- Pick which microphone each app hears, for example your headset mic for Discord and a studio mic for OBS
- Uses Windows' own per-app routing, so there are no extra drivers and no added latency
- Apps that only switch devices when they restart are marked "restart app to apply" instead of failing silently

**Profiles**
- Save every app's output, microphone and volume as a profile, like Gaming or Streaming, and switch with one click, from the tray, or with Ctrl+Alt+P
- A profile can also switch the Windows default output and input

**Mixer**
- Volume, mute and live level meters for every output, input and app
- Scroll over any slider to adjust it
- Make any device the Windows default with the star, or right-click a device to hide it
- Apps using your microphone show "using mic"

**Hotkeys**
- Mute or change the volume of the app you're using, even in full-screen games
- Send the app you're using to the next output, cycle the default output, mute your microphone, or switch profile
- A small popup confirms each hotkey, and every hotkey can be changed in Settings

**Updates**
- Rerouter checks for new versions once a day and installs them with one click
