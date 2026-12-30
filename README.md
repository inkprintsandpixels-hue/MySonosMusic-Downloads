# My Sonos Music for Android

Play music files stored on your phone through a Sonos room or group. Your phone serves the track over your home Wi-Fi, so you can leave your computer switched off. No subscription or account is needed for local playback.

**[Get the Android beta](https://github.com/inkprintsandpixels-hue/MySonosMusic-Downloads/releases)** · Android 8 or newer · Independent project, unaffiliated with Sonos.

## Play your first song

1. Open the release and tap the **.apk** under **Assets**. The source code archives contain only this downloads page.
2. Open the APK on your Android phone. If Android asks, allow installation from the app you used to open it. You can turn that permission off again afterwards.
3. Connect your phone and Sonos to the same trusted home network. Open **My Sonos Music** and allow music access. Enable notifications for playback controls.
4. Tap **Choose room** and select your Sonos room. If discovery fails, enter the local IP address of a Sonos speaker.
5. Pick a song from your library. Keep your phone connected to Wi-Fi while it plays. You can lock the screen.

## What to expect

- Browse artists and albums, queue tracks and adjust group volume. The app remembers your last room.
- Start with an MP3 if you're troubleshooting. Format support varies by speaker and file. Opus support is experimental and uses temporary storage.
- Only ordinary audio files accessible to Android are supported for local playback. Offline downloads locked inside subscription apps won't appear.
- If a new file is missing, tap **Refresh library**. If speakers are missing, check whether your guest Wi-Fi isolates devices.

## Privacy and feedback

The speaker retrieves the selected track from your phone using a temporary HTTP link. Use a trusted network. Online features such as metadata searches and internet radio contact third-party services. Back up your music before using tag editing.

[Report a problem](https://github.com/inkprintsandpixels-hue/MySonosMusic-Downloads/issues) with your Android version, speaker model, file format and what happened. Issues are public. Remove personal information, IP addresses and private links before posting.

This repository hosts downloads and setup instructions. The app uses [jaudiotagger 3.0.1](https://central.sonatype.com/artifact/net.jthink/jaudiotagger/3.0.1) for metadata editing ([source archive](https://repo.maven.apache.org/maven2/net/jthink/jaudiotagger/3.0.1/jaudiotagger-3.0.1-sources.jar)).

