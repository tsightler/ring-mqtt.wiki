While ring-mqtt is primarily designed to integrate Ring devices into home automation platforms via MQTT to allow driving automations from those devices, there was high demand to provide video streaming integration as well, especially for Home Assistant users, but also to provide features such as on-demand recording via automations.  With the release of version 4.8.0 video streaming and recording automation is now fully integrated into this project.

The goal of this document is to provide enough information to allow configuration of your camera platform of choice for use with ring-mqtt.  

**!!!! Important note regarding camera support !!!!**    
The ring-mqtt project does not turn Ring cameras into 24x7/continuous streaming CCTV cameras.  Ring cameras are designed to work with Ring cloud servers for on-demand streaming based on detected events (motion/ding) or short term (10 minute) interactive viewing/recording.  Even when using ring-mqtt, all streaming still goes through Ring cloud servers and is not local.  Attempting to leverage this project for continuous streaming is not a supported use case and attempts to do so will almost certainly end in disappointment, this includes use with NVR tools like Frigate, Zoneminder or others and there are significant functional side effects to doing so, most notably loss of motion/ding events while streaming (Ring cameras only send alerts when they are not actively streaming/recording).

### Overview
Ring video streaming support is implemented by running a local RTSP server provided by the excellent [rtsp-simple-server](https://github.com/aler9/rtsp-simple-server) project.  Each discovered camera creates two RTSP paths that allow viewing the live camera stream and also to play back recorded streams saved on Ring servers.  These streams use the following format:

Live Stream:  rtsp://<ip_or_hostname>/<camera_id>_live  
Event Stream: rtsp://<ip_or_hostname>/<camera_id>_event

Optionally, users can define the livestream_user and livestream_pass configuration options and those values will be used to require authentication to the RTSP server, changing the paths as follows:

Live Stream:  rtsp://<livestream_user>:<livestream_password>@<ip_or_hostname>/<camera_id>_live  
Event Stream: rtsp://<livestream_user>:<livestream_password>@<ip_or_hostname>/<camera_id>_event

To make the camera setup as simple as possible, ring-mqtt attempts to "guess" the required RTSP and publishes these values as attributes of the camera info sensor.  Note that these values aren't always 100% correct, and you may need to tweak the hostname/IP or port numbers in some cases.  These values can be viewed using a MQTT client or, when using ring-mqtt with Home Assistant, they can be accessed in the UI via the following these steps:

1. Find and select the desired camera from the Home Assistant **Devices** list view
2. In the **Sensors** section of the device view select the **Info** sensor and, in the pop-up window, click the **Control** icon in the upper right corner
3. Select **Attributes** to expand the available attribute properties
4. View and make a copy of the **Stream Source** value which is the guessed RTSP URL

Once you have the RTSP URL starting a stream is simply a matter of using any media client that support the RTSP protocol (VLC for example) to connect to the RTSP server using the URL.  The path ending in "_live" starts a live stream for the camera, while the path ending in "_event" starts a stream of the selected event recording.  By default, the event stream plays back the most recently recorded motion event by streaming the recording directly from Ring servers, however the event select feature allows selecting any of the five most recent motion, ding (doorbells only), or on-demand recording events.  For more details see the event stream section below.

### Home Assistant quick configuration
The live and event streams use RTSP for streaming and, as there is no automatic discovery support for Generic Cameras, the cameras must be configured in Home Assistant manually.  Home Assistant provides a significant number of camera platforms that can work with RTSP streams, but this document will focus on the setup of the [Generic Camera](https://www.home-assistant.io/integrations/generic/) integration. Starting with Home Assistant version 2022.4.0, Generic Cameras is performed via the Home Assistant UI.

Note that, in additional to the stream source URL, Home Assistant also supports an alternate URL for retrieving a still image from the camera.  This image will be displayed in the UI rather than starting a live stream immediate to pull an image.  This is ideal for Ring cameras since they are not intended for continuous viewing as there will always be an image available by using the snapshot camera.  The still_image_url attribute provides the addons "best guess" as to the correct template to acquire this image but, if you've changed your default entity names, use a reverse proxy to access HA, or perhaps have other tweaks to your network setup, the URL may need manual tweaks.  If your HA URL is different from the guessed URL, replace the Home Assistant base URL with the value template on the end and make sure there is no slash after the hostname or port.

**Example:**
**Home Assistant UI:** https://myha.mydomain.local/
**Guessed URL:** http://localhost:8123/{{ states.camera.front_porch_snapshot.attributes.entity_picture }}
**Correct URL:** https://myha.mydomain.local{{ states.camera.front_porch_snapshot.attributes.entity_picture }}.

If HTTPS is in use with self-signed certificates or where the URL does not match the hostname of the certificate, then you will need to uncheck the `Verify SSL certificate` option in the UI, however, this should not be required if you use the correct hostname with an "real" certificate (for example from Let's Encrypt).

Once you have the stream source and still image URL then configuration for Ring cameras via ring-mqtt is simply use the UI to add a Gneric Camera device and provide the required information to the configuration wizard.  General steps are as follows:

1. From the Home Assistant **Devices** list select the Camera to be added
2. Select the **Info** sensor and, on the pop-up window click the **Control** icon in the upper right corner
3. Click **Attributes** to expand the available attribute properties
4. Copy the **Stream Source** and **Still Image URL** values to a temporary location
5. In the Home Assistant UI select **Configuration** and then **Devices & Services**
6. Select **Add Integration** search for Generic Camera and click to open **Options** window
7. Use the copied **Stream Source** and **Still Image URL** to add the settings, tweaking as required for the specific environment
8. Note that the username/password fields in the wizard are for HTTP only and should not be used.  If you have configured a livestream username/password you should include them as part of the Stream Source URL.
9. Complete the workflow to add the camera, enter **video/mp4** if prompted for media type
10. If desired, select the **Devices** tab, find the camera and enter a user friendly **Name/Entity ID**
11. Use the camera!

Most of the other options can be left blank or as-is and they will be automatically detected, but, if desired, the RTSP protocol can be forced to TCP (the only option currently supported by the addon) and the framerate set to 20Hz (most Ring cameras will do between 15-25Hz, but a few higher end models support 30Hz and I've been unable to tell that this setting makes any actual difference).  In some cases Home Assistant may prompt for media type (I have no idea why this happens sometimes but not others) but, if you get this prompt, simply enter `video/mp4`.

The following example uses a camera with the name "Front Porch" in the Ring app.  The MQTT discovered snapshot camera has a Home Assistant entity ID of **camera.front_porch_snapshot** and the camera device ID is **3452b19184fa** so the attributes for the example info sensor are as follows:
```
Still Image URL: http://<MY_HA_HOSTNAME>:8123{{ states.camera.front_porch_snapshot.attributes.entity_picture }}  
Stream Source URL: rtsp://03cabcc9-ring-mqtt:8554/3452b19184fa_live
```
Technically, the above are all that are required, however, the entity names/IDs generated by Home Assistant when adding generic cameras via the UI can be overly complex and quite frustrating, thus it may be desirable to edit the automatically generated values to something more user friendly.  To do this, either select the newly added camera from the Generic Camera integrations panel and then click the entity link to go directly to the camera entity, or select the entities tab in the UI and search for the newly added camera (just typing "Generic" into the search field will quickly filter to devices with generic in the ).  Once you see the camera simply click it and edit the display name and entity ID into something easier to remember and recognize.

Once the configuration steps are complete the camera can be added to the dashboard via a Picture Glance card or any other card that supports cameras. The card will automatically display the current image from the still image URL and a click will open a window that starts the associated live/event stream.

The picture glance card is quite flexible and it's possible to add the additional camera entities to this card as well, like the motion, light and siren switches (for devices with those features) and the stream switch.  With this setup it's possible to see at a glance if any motion/ding event is active, see the latest snapshot from that event, see the light/siren/stream state, and a simple click opens the live stream.

### Event Stream
**Please note that use of this feature requires a Ring Protect plan that supports video storage**

As mentioned above, this addon provides two separate paths for video streams, one that always provides a live stream, and a second that can stream a selected, previously recorded stream.  Camera setup for this feature is the same as above but uses the "<camera_id>_event" path vs the live path in the previous example.

On initial setup the default event is set to the most recent motion (Motion 1) but the play back event can be selected using the Event Selector entity in Home Assistant or the equivalent MQTT command topic and this setting is saved as part of the device state so it will be persistent across restarts of ring-mqtt.  Each camera allows selecting from any of the last five motion, ding, or on-demand events (ding events are available only for doorbells).  For example, selecting "Ding 1" will cause the event stream to play back the recording of the most recent doorbell ding event, while selecting "Motion 3" would play back the 3rd most recently recorded motion event.  On-demand recording events occur any time a video stream is started for on-demand viewing without a motion/ding event.

When a recorded stream is playing it is streamed only a single time for each RTSP client request and then the stream shuts down until the next request for a stream.  Stream playback can be manually stopped via the event stream switch, although note that, unlike live streams, playback of recorded events can only be started via on-demand viewing.

If a recorded stream is actively playing, changing the event selector immediately cancels playback of the existing event stream and the stream will not start again until a new client makes an RTSP request (for example, just closing and re-opening the playback window in Home Assistant).

### Authentication
By default, the addon/docker images does not expose the RTSP server to external devices so only Home Assistant can actually access the streams, thus using a non-authenticated stream isn't generally to risky as the stream stays completely internal to the Home Assistant server.  This assumes that the addon is running on the same server as Home Assistant.

However, it is completely possible to access the live stream via external media clients like VLC or running your own FFmpeg process, for example if you want to trigger a local recording or push an MJPEG stream to a TV.  However, if it is desired to expose the RTSP server, setting the **livestream_user/livestream_pass** configuration options (**LIVESTREAMUSER/LIVESTREAMPASSWORD** environment variables for standard Docker installs) is HIGHLY recommended prior to doing so.  Note that currently, even with a username and password, the stream is not encrypted, so using the stream over an untrusted network without a VPN is not recommended as is not a good idea.  Note that both username and password must be defined before this feature is enabled.

8. Note that the username/password fields in the wizard are for HTTP only and should not be used.  If you have configured a livestream username/password you should include them as part of the Stream Source URL.

If a username and password is defined, then both publishers and streamers will require this password to access the RTSP server.  This is handled automatically for the stream publishing and the Stream Source URL will include the username/password so that they can be included in the Stream Source URL in the UI.  A sample RTSP URL with username and password is as follows:
```
rtsp://streaming_user:let_me_stream!@3ba32cf2-ring-mqtt-dev:8554/3452b19184fa_live
```
### External RTSP Access
Streaming to external media clients requires the RTSP server to be exposed either via the addon configuration settings or via the Docker -p port forwarding option.  It's recommended to use TCP port 8554, but you can actually forward any external TCP port to the 8554 on the RTSP server in the container.  Note that streams will start automatically on-demand, and end ~5-10 seconds after the last client disconnects.  Multiple clients can connect to the same stream concurrently.  No MQTT access is needed for this to work, simply enter the RTSP URL into your media player.  If you defined a livestream username and password this will need to be included as well, most players will prompt for a username/password, but some require them to be included in the URL, for example:

`rtsp://streaming_user:let_me_stream!@3ba32cf2-ring-mqtt:8554/3452b19184fa_live`

### Manually Starting a Live Stream
When a media client connects to the live stream server the stream is started automatically, however, there may be cases where starting a stream without a media client is desired.  When used with a Ring Protect plan all live streams also create a recording so being able to manually start a stream allows an automation to effectively manually start and stop a recording.  This is possible utilizing the "live stream" switch, which is exposed as an entity to Home Assistant and can be accessed by MQTT as well.  It performs like any switch, accepting "ON" and "OFF" to start and stop a stream respectively.

Note that turning the stream off ALWAYS stops the local live stream immediately, no matter how many clients are connected to the local RTSP server, and those clients will be disconnected, however, if the clients automatically reconnect, the stream will start back on its own and thus the switch will "turn back on".  This is expected behavior as any client connect will always start a stream.

### Downloading recorded videos using the Event Stream
If this addon is used with an account that includes a Ring Protect Plan that supports saving videos to the Ring Cloud service, it is possible to leverage this to automatically download recordings once they have been processed.  To assist with this, the "Select Event Stream" entity includes attributes for both the current eventId and the recordingUrl.

Note that recordingUrls are only valid for 15 minutes so the addon automatically requests a new URL around the 10 minute mark prior to the old URL expiring.  Also, any time a new event stream is selected the eventId and recordingUrl are immediately updated with the information for the selected event.  This means it's not a good idea to trigger downloads specifically on eventId changes.

As an alternative, the best method is to use an automation that triggers on the desire event type (motion or ding event for example), and then use a wait for trigger to perform the download as soon as the eventId changes.  This way arbitrary changes of the event select will not trigger downloads of already downloaded recordings.  The following is a simple example automation using this technique (note that the below automation assumes the Home Assistant downloader service has been enabled):

```yaml
alias: Download Ring Video (Front Porch)
trigger:
  - platform: state
    entity_id: binary_sensor.front_porch_motion
    to: 'on'
action:
  - wait_for_trigger:
      - platform: state
        entity_id: select.front_porch_event_select
        attribute: eventId
    timeout: '00:05'
  - service: downloader.download_file
    data_template:
      url: '{{ states.select.front_porch_event_select.attributes.recordingUrl }}'
      subdir: front_porch
      filename: '{{ now().strftime( ''%Y%m%dT%H%M%S_motion.mp4'' ) }}'
      overwrite: false
```

This automation is initially triggered any time a motion event starts.  Once triggered, it waits for the eventId attribute to change, which indicates that the recording of the new event is ready. At that point it uses the Home Assistant downloader service with the recordingUrl attribute to download the file to a subdirectory with a date based filename.

Of course there are other possible automation options as well, and, even without a Ring Protect Plan, you can do things like start an FFmpeg stream on a motion event to record a video, however, the Ring Protect Plan still offers a significant value in that it pulls the seconds just before the event, while triggering a recording of the stream will always miss the first few seconds at least since it won't know to start recording until after the motion event is received.  Of course, if you are using other devices or events as the start trigger, this might be good enough for you.

### FAQ

**Q) Why do streams keep running for ~5 minutes after viewing them in Home Assistant?**  
**A)** Home Assistant keeps streams running in the background for ~5 minutes even when they are no longer viewed and, even if you stop the stream, Home Assistant will continue to reconnect until the 5 minute timeout.  You can work around this by using the RTSPtoWebRTC component which has a 30 second timeout, but has other negative side effects like being difficult to use when outside of your network.

**Q) Streams keep starting all the time even when I'm not viewing anything**  
**A)** In Home Assistant, do not use the "Preload Stream" option and make sure the Camera View setting in the Picture Glance card is set to "auto" instead of "live".  If you use the "live" setting, the card will attempt to start streams in the background for faster startup when you bring up the card.  This is fine for local cameras but, because Ring cameras do not send motion events during streams, having streams running all the time will cause motion events to be missed and, since all streaming goes through Ring servers on the Internet, you will use a lot of bandwidth as well.

There have also been reports of certain components connecting to live streams with when no password is set on the RTSP server, I've not personally seen this behavior but multiple users have sent log examples showing "something" connecting to the RTSP server which triggers the stream to start.  The simplest way to solve this is to set a livestream username/password so that services which automatically discover RTSP endpoints cannot connect and start streams.

**Q) Why does the live stream stop after ~10 minutes?**  
**A)** Ring enforces a time limit on active live streams and terminates them, typically after approximately 10 minutes, although sometimes significantly less and sometimes a little more.  Currently, you'll need to refresh to manually restart the stream but it is NOT recommended to attempt to stream 24 hours.  Ring has hinted that continuous live streaming is something they are working on, but, for now, the code honors the exiting limits and does not just immediately reconnect to the stream unless there is a new request from a frontend client.

**Q) Why is the stream delayed/lagged?**  
**A)** The code path for streaming is quite optimized and typically adds less than one second of latency, however, Home Assistant uses the LL-HLS protocol for streaming in the web browser which splits the existing stream into segments for delivery over HTTP/HTTPS.  While HLS streaming is extremely reliable and widely compatible with various web browsers and network setups, it typically adds 3-5 seconds of delay which is serviceable for live viewing in many cases, but not really ideal. Unfortunately, because of the way LL-HLS segments the stream for delivery over HTTP/HTTPS, it can lead to an increase in artifacts and video stuttering, see the question below on video artifact/stuttering for more details on possible mitigations for this behavior.

For the lowest latency viewing possible, the best solution for Home Assistant is to use the [RTSPtoWebRTC](https://www.home-assistant.io/integrations/rtsp_to_webrtc/) integration.  This integration overrides the Home Assistant frontend default use of LL-HLS and instead uses WebRTC, which leverages the native streaming capability available in modern web browsers.  The RTSPtoWebRTC integration requires either the RTSPtoWebRTC or RTSPtoWeb addon to be installed as well.  The RTSPtoWebRTC addon supports audio, while the RTSPtoWeb component is considered more reliable and robust, but currently is video only.  Testing has shown the RTSPtoWebRTC integration in concert with the RTSPtoWebRTC addon to provide the best front-end streaming experience with fast startup, low latency (1-2 seconds) and smooth display, however, this comes with one big negative, current versions work only on when both client and server are on the same local network.  Hopefully this will be addressed in future versions.  

Other options that offer low-latency viewing are the use an external media player capable of RTSP playback.  VLC works well, but note that it buffers 1 second of video by default, although on fast networks you can tweak this to as low as 0 milliseconds to reduce the delay even further.

**Q) Why do I have video artifacts and/or stuttering in the stream?**   
**A)** There are three likely sources of artifacts/stuttering and I'll outline each of these below:
The first and most common issue is that Ring streams include a significant number of minor encoding anomalies, especially in the first 5-10 seconds of the stream. I initially thought this was a bug in stream handling pipeline but further investigation showed that the same anomalies exist in the video recording files downloaded directly from Ring servers, so it clearly indicates the error is in the initial stream encoding from the camera.  These anomalies are overall minor and go largely unnoticed in media players that decode the H264 stream directly, however, they are amplified by the Home Assistant stream component which uses specific markers to split the RTP stream into the required HLS segments and this is even more troublesome for LL-HLS, which further chunks the streams into even smaller parts.  The following settings have been found to minimize (not eliminate) the artifacts while keeping most of the benefit of the LL-HLS protocol (only a small increase in latency over the defaults):
```
stream:
  ll_hls: true
  segment_duration: 2.9
  part_duration: 1.45
```

The second issue mostly impacts the live stream which uses WebRTC to stream encrypted RTP over UDP. WebRTC is normally handled natively by the web browser, however, ring-mqtt and ring-client-api (the API layer that makes ring-mqtt possible) is written in Javascript and runs in NodeJS, which, unfortunately, has no native WebRTC implementation.  Instead, ring-client-api uses WeRIFT (WebRTC Implementation for TypeScript) which means that the entire RTP stream is processed in Javascript code before being piped via FFmpeg to the RTSP server.  While NodeJS is quite fast for running an interpreted language like JavaScript, it's still not exactly the most efficient for real-time stream processing that requires per-packet decryption meaning significant amount of CPU is used per-stream.

While Intel CPUs seem to be able to keep up fairly easily, the story is not as good for low-power ARM CPUs, like those in devices such as the RaspberryPi, which generally run NodeJS at 25% of the speed of even lower end Intel CPUs.  Because of this, these systems really struggle to process the stream without dropping packets, especially during stream initialization.  While I have put significant effort into optimizing the processing pipeline, including implementation a thread pool model that attempst to balancing the load of mulitple streams across the available CPU cores, it's still very difficult for these lower end CPUs to keep up with the data rates.

Having a good CPU and a solid networking setup that does not drop UDP packets is critical to reliable and artifact free function of the live stream.  If you have multiple cameras, or a system with limited CPU/RAM (RPi3 for example) then it will be difficult to support more than a handful of streams concurrently.  Testing shows that an RPi3 struggles to support more than 2-3 concurrent streams without significant artifacts while an RPi4 can handle 4-5 concurrent streams before artifacts become a major issue. Intel based machines can handle ~3-4 live streams per-core, although this can vary significantly based on the processor type.  These numbers assume that the load on the CPU from other components is minimal.  Another way to look at it, once CPU load approaches 70%, artifacts begin to appear more frequently.

A third issue, which really is part of the second issue, is the limited size of the default UDP buffers in Linux which are usually only about 200K.  Even when WeRIFT can mostly keep up, bursts of CPU activity can cause a delay in processing which normally wouldn't be an issue, but 200K is so small that packets will be dropped before they are processed because there is no room in the buffer.  On lower end processors increasing the buffer size to something more reasonable like 2-4MB can make dramatic difference in stream reliability, especially with mulitple streams, however, since this code is commonly run in a container it's not possible for the code to automatically increase these buffers as they must be increased on the host OS.

For a standard OS you can simply increase net.core.rmem_max/rmem_default values using sysctl.conf (or any other supported means), however, for those running Home Assistant OS, making such a change is extremely difficult since the default behavior of HAOS doesn't even allow SSH access to the actual host OS.  However, if you want to improve your video quality in this case you can follow [these instructions](https://developers.home-assistant.io/docs/operating-system/debugging/) to enable full SSH access to the host.  Once full access to the host OS is established it's possible to login as root (must be the real debug/developer console root, not the SSH console provided by some addons) and perform the following steps:
```
# cd /etc/udev/rules.d
# vi 99-local.rules
```
Copy and paste the following:
```
ACTION=="add", SUBSYSTEM=="net", RUN+="/bin/sh -c 'sysctl -w net.core.rmem_max=2097152'"
ACTION=="add", SUBSYSTEM=="net", RUN+="/bin/sh -c 'sysctl -w net.core.rmem_default=2097152'"
```

Save the file (:wq) and reboot the host, log back in and verify that /proc/sys/net/core/rmem_max/default are set to 2097152 instead of the default. This implements the update of UDP buffers as a UDEV rule because `/etc/udev/rules.d` is one of the few mount points that is persistent within Home Assistant OS and thus the changes made this way should survive reboots and future OS updates as well.

**Q) Why do I see high memory usage?**  
**A)** Support for live streaming uses rtsp-simple-server, which is a binary process running in addition to the normal node process used by ring-mqtt.  When idle, this process uses minimal memory (typically <20MB).  However, each active stream has at least one FFmpeg process to read the incoming stream and publish it to the server.  Total memory usage is typically about 25-30MB per each active stream on top of the base memory usage of the addon.  Also, when using Home Assistant, the Home Assistant core memory usage will also increase somewhat for each stream.  The worker thread pool needed for WebRTC support in 5.x uses additional memory as well.  Typical memory usage should be between 250-350MB when running 5-6 streams.

**Q) Why are there no motion events while live streaming?**  
**A)** This is a limitation of Ring cameras as they do not detect/send motion events while a stream/recording is active.  The code itself has no limitations in this regard.

**Q) Why do I have so many recordings on my Ring App?**  
**A)** If you have a Ring Protect subscription then all "live streams" are actually recording sessions as well, so every time you start a live view of your camera you will see a recording in the Ring app.

### How it works - the gory details
The concept for streaming is quite simple and credit for the original idea must go to gilliginsisland's post on the [ring-hassio project](https://github.com/jeroenterheerdt/ring-hassio/issues/51).  While I was already working on a concept implementation for ring-mqtt, when I read that post I realized that it was a really strong model that could be married with ring-mqtt to support live streaming in a way that fit well within the project.  The post described a method to use rtsp-simple-server and its ability to run a script on demand to directly run a node instance that leveraged ring-client-api to connect to Ring and start the live stream.  Since ring-mqtt already ran in node and used ring-client-api, and already contained code for starting streams, I decided that instead of starting a separate node script, which had high startup delay and memory overhead, I could just have rtsp-simple-server run a simple shell script that used MQTT as the lightweight control channel to signal ring-mqtt to start/stop the stream on demand from streaming clients while also allowing streams/recording to be easily controlled manually via MQTT commands, which was also a commonly requested feature.

Digging more into rtsp-simple-server, I found that it not only had the ability to run a script on demand, but also included a simple REST API so that it could be easily configured and controlled dynamically from the parent ring-mqtt node instance meaning that it would require no additional manual setup.  Below is the general workflow:

1) During startup, ring-mqtt checks if camera support is enabled and, if so, spawns and monitors an rtsp-simple-server process.
2) After device discovery, ring-mqtt leverages the rtsp-simple-server REST API to register the RTSP paths with a configured on-demand script handler that will execute the shell script and pass the proper MQTT topic information for each path using environment variables.
3a) A stream is started by any media client connecting to the RTSP path for the camera (rtsp://hostname:8554/<camera_id>_live or hostname:8554/<camera_id>_event).
-- or --
3b) The command to manually start a stream is received via MQTT.  In this case ring-mqtt internally starts a small FFmpeg process that connects as an RTSP client to trigger the on-demand stream.  This process does nothing but copy the audio stream to null, just enough to keep the stream alive while keeping CPU usage extremely low.  
4a) If an existing stream is already active and publishing to the requested path, the client simply connects to the existing stream in progress
-- or --
4b) If there is not an active publisher for that stream, rtsp-simple-server runs the shell script to start and monitor the progress of the stream via MQTT.  Since this is just a simple script sending a single MQTT command to an already running process, the startup process is fast and lightweight as ring-mqtt already has a connection to the Ring API and the communication channel with MQTT is local and takes only a few ms.  Usually, the live stream starts in ~2-3 second although buffering by the media client usually means the stream takes a few additional seconds to actually appear in the UI or media client.  
5) The RTSP server continues to stream to the clients, once the stream times out on the Ring side, or the last client disconnects, rtsp-simple-server stops the on-demand script, which sends the MQTT command to stop the stream prior to exiting.

The overall process is fairly light on CPU and memory because the FFmpeg process that is receiving the stream is only copying the existing AVC video stream to the RTSP server with no modification/transcoding.  The only transcoding is of the audio stream because the primary stream is G.711 μ-law while the Home Assistant stream component is compatible with AAC so the FFmpeg process does create and stream a second AAC based audio channel for maximum compatibility (players can choose the stream with which they are compatible).