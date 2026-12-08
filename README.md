[![Import](https://cdn.infobeamer.com/s/img/import.png)](https://info-beamer.com/use?url=https://github.com/gridstorm/instore-radio-with-images)

# Gridstorm Customized - An In-Store Radio Player with Image Slideshow for the Raspberry Pi

This package turns your info-beamer powered Raspberry Pi into an in-store radio
player with a screen. It plays one or more internet radio stations, rotating
between them on a timer, while showing a slideshow of your own images on the
connected display. If the internet connection or a station fails, it switches
to another station or to local fallback files, so the music never stops.
Scheduled overlays let you play ads, announcements or jingles on top.

While this package supports HDMI and analog output, using a
[HiFiBerry hat](https://www.hifiberry.com/dacs) for the Raspberry Pi is
highly recommended for the best audio quality.

This package is based on the [In-store Radio](https://github.com/info-beamer/package-instore-radio)
package by info-beamer.com.

## Features

**Radio**

 * Play one or more internet radio stations (MP3 or AAC streams, or M3U playlists) non-stop
 * Rotate between stations, each with its own optional play time in minutes
 * Smooth switching: the next station is buffered before its turn and crossfades in
 * If a station drops or goes silent, the next station is tried automatically
 * Optional local fallback files in case of internet problems
 * Automatic silence detection
 * Overlay additional audio files (ads, announcements) at scheduled times

**Screen**

 * Image slideshow, with a display time in seconds for each image
 * Crossfade or instant-cut transitions between images
 * Fit (keep aspect ratio) or stretch-to-fill scaling
 * Change images and timings from the info-beamer dashboard without interrupting the audio
 * Optional status/debug screen for troubleshooting

## Changes compared to the original In-store Radio package

| Original package | This package |
|---|---|
| One stream URL | A list of stations, each with a name, URL and optional play time |
| A failed stream switches straight to the fallback playlist | A failed or silent station switches to the next station first. The fallback is only used for long once every station has failed |
| Coloured status screen only | Image slideshow. The status screen is still available as an option |

## Quick start

1. Install info-beamer on your Raspberry Pi by following the [device installation instructions](https://info-beamer.com/doc/installing-hosted)
   and connect the device to your [info-beamer account](https://info-beamer.com/auth/signup).
2. Choose the audio output (HDMI, analog or HiFiBerry). See [Selecting a playback method](#selecting-a-playback-method) below.
3. Import this package by clicking the "Import" button at the top of this page, or by importing
   `https://github.com/gridstorm/instore-radio-with-images` on info-beamer.com.
4. Create a new setup based on this package by clicking the "Create setup" button.
5. In the setup, add at least one station under **Stations** and your images under **Images**.
6. Assign the setup to your Pi.

## Setting up the info-beamer device

* If you use a HiFiBerry, attach it to your Raspberry Pi. Follow the instructions included with the hardware.
* Install info-beamer on your Raspberry Pi by following the [device installation instructions](https://info-beamer.com/doc/installing-hosted).
* Connect the device to your [info-beamer account](https://info-beamer.com/auth/signup).
* Import this package by clicking the "Import package" button.
* Create a new setup based on this package by clicking the "Create setup" button.
* Assign this setup to your Pi.

## Supported HiFiBerry DACs include

 * [DAC+ LIGHT](https://www.hifiberry.com/shop/boards/hifiberry-dac-light/)
 * [DAC+ STANDARD](https://www.hifiberry.com/shop/boards/hifiberry-dacplus-rca-version/)
 * [DAC+ PRO](https://www.hifiberry.com/shop/boards/hifiberry-dac-pro/)
 * While you're checking out their site: [A nice case](https://www.hifiberry.com/shop/#cases).

## Selecting a playback method

The audio output must be enabled for the device, otherwise the screen only shows the message
**"audio not enabled"** and nothing plays. You can set the audio output in the device configuration
on info-beamer.com, or manually: shut down your Pi, take out the SD card and make the following changes:

* HiFiBerry output (recommended)
  * Add the line `dtoverlay=hifiberry-dacplus` or `dtoverlay=hifiberry-dac` to `/config/userconfig.txt`
  * Set the content of the file `/config/alsa` to `hifiberry`
* Pi analog output (3.5 mm jack)
  * Add `hdmi_ignore_edid_audio=1` to `/config/userconfig.txt` to force analog output
  * Set the content of the file `/config/alsa` to `rpi`
* Pi HDMI output
  * Add `hdmi_force_edid_audio=1` to `/config/userconfig.txt` to force HDMI output
  * Set the content of the file `/config/alsa` to `rpi`

## Playback configuration

### Stream settings

* **Stream buffer**: How many seconds of audio are buffered before a station starts playing. A longer buffer takes
longer to fill but copes better with brief network outages. This setting applies to all stations.
* **Stations**: Add one or more stations. Each station has:
  * **Name**: Shown on the status/debug screen and in the device log, e.g. `93.3 The Bus`.
  * **Stream URL**: An http/https stream of MP3 or AAC content, or an M3U playlist.
  * **Play for (minutes)**: How long the station plays before the next station takes over. Use `0` for no time limit.

#### How station rotation works

* Stations play in list order. After the last station, the list starts again from the top.
* When a station's play time is up, the next station takes over. It starts buffering shortly before its turn, so
  the switch is a short crossfade with no silence.
* A station with a play time of `0` keeps playing until it fails, so the rotation stays on that station.
  With a single station and no play time, the player behaves like a normal single-station radio.
* Play times start counting when a station actually starts playing. After a reboot or a configuration change
  the rotation starts again from the first station. A station that is already playing keeps playing if it
  is still in the list after a change.
* If no stations are configured, the local fallback playlist plays all the time.

Example:

| Name | Stream URL | Play for (minutes) | Result |
|---|---|---|---|
| Morning Station | `https://example.com/station-a.mp3` | 60 | Plays for an hour, then... |
| Second Station | `https://example.com/station-b.aac` | 30 | ...plays for 30 minutes, then back to the first station |

#### When a station fails

* If a station stops working (connection lost, stream ended) or goes silent for longer than the silence
  detector threshold, the next station in the list is tried immediately.
* While the next station buffers, the local fallback playlist fills the gap in short 5-second steps.
* A station that doesn't start within the buffer time plus 25 seconds is skipped.
* Only when every station in the list has failed does the fallback play for the full "Fallback switching" time.
  The player keeps retrying the stations in the background and returns to the radio as soon as one works.
* Changing the station list on info-beamer.com ends an automatic fallback right away, so a corrected URL is tried
  immediately. A fallback forced from the control page (see below) is not affected.

#### Finding a station's stream URL

The stream URL is the direct address of the audio stream, not the address of the station's website. Many station
websites load the stream through their own player, so the URL is not visible on the page. Places to look:

* The station's website or app, often under "Listen live", "Stream links" or "Smart speaker / other players".
* Radio directories such as [radio-browser.info](https://www.radio-browser.info/) list direct stream URLs.
* For stations on iHeartRadio, the stream usually has the form `https://stream.revma.ihrhls.com/zcNNNN`, where
  `NNNN` is the station's iHeart ID. For example, 93.3 The Bus in Columbus is
  `https://stream.revma.ihrhls.com/zc1761`.

Use the plain stream URL. If you open a stream in a browser, it may redirect to a longer address with a temporary
token in it. Don't use that one, because it stops working after a while.

Playing commercial radio in a shop or other business usually requires a public performance music license.
Check what applies where you are.

### Local fallback playlist

If no station can be played, a local fallback playlist takes over playback until network streaming is resumed.
Additionally this package includes a silence detector: if a stream is working but sends a mostly silent stream,
the next station is tried and the fallback fills in while it buffers.

* **Silence detector threshold**: After how many seconds of silence a station counts as failed. Set this high enough
that it doesn't trigger during expected pauses in the audio.
* **Fallback switching**: How long the fallback stays active before the player considers switching back to the
stations, once every station has failed. A high value avoids flapping between the stations and local content
during unreliable internet connections.
* **Playlist**: Any number of local fallback audio files. They are played in the given order. The position
within the fallback playlist is saved. If the player switches between the stations and the local playlist, the local
playback resumes where it previously stopped. If the playlist is empty, a built-in idle file is used.

### Overlay settings

Overlays allow you to play locally cached audio snippets on top of the normal station/local playback. This can
be used for regular announcements or other repeating content that is not part of the stream itself. Overlays work
with whichever station is playing.

Each overlay item can be configured individually. The following options are available:

* Start and end hour. This allows you to specify the hours the item will be scheduled.
* The interval and minute settings allow you to specify when this item will be scheduled within the given hour constraint.
If you specify "Between 08:00 and 19:59 at xx:30", the overlay will be triggered at 08:30, 09:30 and so on until 19:30.
* The volume option allows you to control how much the normal station/local playback is turned down during overlay playback.
* The combination option allows you to specify how the individual overlay will be scheduled in case other overlays occupy the
same slot. If you have multiple overlays playing at xx:30, each will be triggered in the order within the overlay
configuration. The combination option allows you to specify how they will each behave in regards to all other overlays
triggered.

### Display

* **Images**: Add one or more images, each with its own **Display time (seconds)**.
  * Images are shown in list order. After the last image, the list starts again from the top.
  * With a single image, it simply stays on screen.
  * If the list is empty, a placeholder image is shown.
  * To change what's on screen, upload new images as assets on info-beamer.com and update the list. The device
    switches to the new images without restarting and without interrupting the audio.
  * Only the image on screen and the next one are loaded at a time. The next image is loaded a few seconds before
    it's due, so the screen never goes blank. An image that can't be loaded is skipped.
  * JPEG images of up to 1920x1080 are recommended. Very large images load slowly on older Pis such as the Pi 3.
* **Transition**: A 1-second crossfade or an instant cut between images.
* **Image scaling**: "Fit" keeps the aspect ratio and adds black bars if needed. "Stretch" fills the whole screen.
* **Show status/debug screen**: Shows a status screen with details instead of the images, which is useful for
  troubleshooting. The background colour shows what's playing: green for a station, red for the fallback playlist,
  yellow for an overlay. The text shows:
  * the number of stations, the station playing now, the next station and the time until the next switch
  * how many stations have failed in a row
  * the buffer state, errors and metadata of each stream
  * the fallback and overlay state
  * the silence detector values and a live audio level graph
  * the number of images, the image on screen and the time until the next image

### General settings

* **Timezone**: The timezone used for scheduling overlays.
* **Base volume**: Sets the base output volume. Usually it's recommended to keep the volume at 100% and use the hardware
volume controls of your playback system to adjust the volume. If that's not possible, you can lower the volume
with this setting.

## Control page

The setup's control page on info-beamer.com lets you:

* Play any configured overlay immediately, or stop overlay playback.
* **Force Fallback**: Switch to the local fallback playlist until you click **Auto Mode**.
* **Auto Mode**: Return to normal operation (stations, with automatic fallback when needed).

## Troubleshooting

| Problem | What to check |
|---|---|
| Screen shows "audio not enabled" | The device has no audio output enabled. See [Selecting a playback method](#selecting-a-playback-method). |
| No sound, but images show | Turn on **Show status/debug screen** and check the stream state and errors. Check that the TV/monitor isn't muted and that the right output (HDMI/analog/HiFiBerry) is selected. Some monitors or HDMI-to-DVI adapters don't carry audio. |
| Only the fallback music plays | Every station is failing. Check the stream URLs. Use the direct stream URL, not the station's website (see [Finding a station's stream URL](#finding-a-stations-stream-url)). |
| A station is skipped | It didn't start within the buffer time plus 25 seconds, or it stopped or went silent. The status screen shows the last error. |
| An image doesn't show | It failed to load and was skipped. Try a smaller JPEG. |
| Rotation starts over | Play times restart after a reboot or a configuration change. This is expected. |

# Changelog

## Version beta2

* Multiple stations, each with an optional play time in minutes, rotating in list order
* The next station buffers before its turn and crossfades in
* A failed or silent station now switches to the next station before using the fallback playlist
* Changing the station list ends an automatic fallback right away
* Image slideshow with a display time in seconds per image, plus crossfade or cut transitions
* The status/debug screen shows station rotation and slideshow details
* The single "Stream source" setting is replaced by the station list. Re-enter your stream URL after updating.
* The single "Background image" setting is replaced by the image list. Re-add your image after updating.

## Version beta1

* Configurable background image, image scaling and status/debug screen toggle (Gridstorm customization)
* Based on the initial public release of the info-beamer In-store Radio package
