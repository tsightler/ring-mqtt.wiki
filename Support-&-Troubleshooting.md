## Support
This is just a personal project that I started many years ago and was crazy enough to share publicly. When the project was small I tried to address every user issue but the project only supported a small number of devices and had only a few users and using the project required a fairly high technical competency. Now the Ring ecosystem is much larger, and this project supports dozens of device types and variations, including many I don't own myself. On top of this the project is now estimated to have >10,000 individual installs, most with the HA addon and many who have fairly limited understanding of how everything works under the covers. 

This success means that it is simply impossible for me to provide support for basic setup issues or problems; I simply do not have the time to individually answer questions about how to configure this project. However, over the course of the last 5+ years this project has become quite stable, and nearly every setup or configuration issue has already been reported, many times including a solution.

To take advantage of this existing knowledge please search for your issue using various methods prior to posting any new support related questions. If you are unable to find any solution via search, you are welcome to post about the issue in the [Support Q&A discussion group](https://github.com/tsightler/ring-mqtt/discussions/categories/support-q-a) and hopefully someone will either be able to share their experience, or I will have time to answer or offer suggestions. 

## Troubleshooting
While ring-mqtt is fairly reliable, it's still a reverse engineered solution. One of the most difficult issues to deal with is recovery from various unexpected events, since we have no way of testing those events ourselves, thus various outage conditions can lead to cases where the embedded Ring API client does not automatically recover. Below are some common issues and simple steps that can be used to resolve them.

### No motion/ding state updates for cameras, doorbells, and intercoms
Ring cameras, doorbells, and intercoms do not offer a real-time communications channel like Ring Alarm. Getting events from these devices requires either polling the Ring API every few seconds, which is slow and subject to throttling, or registering to receive push notifications (the same ones you get on your phone when using the Ring app). Push notifications are used by ring-mqtt as they are the fastest method to get state updates from these devices and the notification messages include useful metadata such as the UUID of the snapshot taken when the motion/ding was triggered, allowing ring-mqtt to provide the same snapshot available in the Ring app. If motion/ding states are not updating correctly, please follow these troubleshooting steps:

* **Motion/Ding state for some cameras/doorbells/intercoms, but not others** -- There is only a single push receiver instance from ring-mqtt. If you are receiving motion/ding notifications for some devices, but not others, it is very likely to be due to device specific settings vs an overall issue with receiving push messages. Ring features which suppress notifications at the individual device level, such as Smart Alerts, will suppress notifications for ring-mqtt as well. For proper state updates, ding/motion alerts must be fully enabled for all device events.

* **Just installed, no motion/ding states for any cameras/doorbells/intercoms** -- To receive push notifications, ring-mqtt must be able to establish and maintain a connection to `mtalk.google.com` on TCP port 5228. In some cases, various firewall rules, DNS adblock tools, DNS over HTTPS, or IPS/IDS have been known to block or interrupt these connections by preventing connections to the geographically correct servers. If there are no events for these devices after install, you should carefully check that these required domains and ports are not blocked. You can also check firewalls to determine if these connections are active.

* **Motion/Ding state was working, but now is not** -- First step is to restart ring-mqtt (not HA, but the ring-mqtt addon/container specifically, restarting HA does not restart addons or containers). The push receiver code should attempt to reconnect in all cases, but there can be cases where it gets stuck and is unable to automatically reconnect. Restarting is the best way to fix this.

* **Motion/Ding state was working, but now is not, and restarting didn't fix it** -- There are a few cases where push notifications will stop working and none of the above steps will fix it. Ring uses a push token to send push messages; this token is generated as part of the initial push registration and is sent to Ring servers and associated with the device. Once complete, it's not possible to update this token on the Ring side. If state updates were working for all devices, and are now not working for all devices, please use the following steps to force a re-registration with the push notification service and Ring API:
    1. Open the ring-mqtt web UI and note the device name
    2. Stop the ring-mqtt addon/container
    3. Navigate to the Ring Control Center using the Ring App or Ring Web console (Located in Account settings)
    4. Locate the device with the matching device name from step 1 in Authorized Client Devices and delete it
    5. It's also a good idea to clean up any old, unused devices here as well as this can sometimes cause issues
    6. Restart the addon and use the addon web UI to re-authenticate to the Ring API

* **None of the above steps worked** -- Carefully review these steps again. If the steps above do not solve your issue, it's unlikely that opening an issue will help as these are the only steps possible, unless you have development skills to prove that there is another issue. If push messages are arriving, ring-mqtt will process them; if messages aren't arriving, there's not much I as a developer can do other than offer suggestions on how to troubleshoot why they are not arriving.

### Video Streaming Issues (Stuttering, Freezes, Blank / Green Screen)
* **Client or Browser Cannot Decode H.265 / HEVC**: Starting in v6.0, ring-mqtt supports native H.265 video via the `Optimal` Video Mode setting on cameras with 2K/4K resolution. However, many web browsers and media players lack hardware HEVC decoders, resulting in blank screens, green blocks, or severe stutter. If you encounter video issues, check the camera's **Video Mode** entity in Home Assistant (or set `video_mode/command` via MQTT) and set it to **`Compatible`** (which forces standard H.264 AVC). Remember to restart any active stream for the mode change to take effect.
* **Home Assistant / go2rtc Stream Freezes or Shows Green Screen with H.265**: When Home Assistant wraps an RTSP stream with FFmpeg, FFmpeg produces RFC 7798 aggregation packets which stock go2rtc cannot depayload, causing H.265 streams to freeze after 1–2 seconds or show a green screen. See the [go2rtc HEVC Fix section](https://github.com/tsightler/ring-mqtt/wiki/Video-Streaming#low-latency-webrtc-with-go2rtc-and-the-hevc--ffmpeg-fix) on the Video Streaming page for instructions on using the patched `go2rtc-hevc-fix` add-on, or set the camera's Video Mode to `Compatible`.
* **Firewall / Network Ports**: Livestreams establish an RTSP connection on TCP port 8554 and negotiate WebRTC peer connections with Ring cloud servers over UDP. Ensure TCP port 8554 is accessible to your media players, and that outgoing UDP connections to Ring servers are not blocked or throttled by local firewalls or NAT traversal restrictions.

### All devices suddenly offline
If ring-mqtt was previously running fine and you suddenly lose all entities, follow these steps:
1. **Restart the addon**  
This is all that is required ~90% of the time. Restarting the addon seems obvious, but the UI to restart Home Assistant does not restart addons unless the advanced options are expanded and "Reboot System" is chosen. Each addon has its own restart button on its Info tab. If an initial restart does not fix the problem, you may want to stop the addon for several hours before starting it back, as in some cases repeatedly attempting to connect with an invalid token triggers Ring to block the IP temporarily. Simply waiting a few hours without login attempts is usually enough for the temporary IP block to expire.

2. **Make sure all hub devices are online**  
During startup, ring-mqtt attempts to discover all devices the account has access to, including any devices on shared accounts. Any offline hubs (alarms, smart lighting, etc.) will cause this discovery process to hang waiting for the devices to come online before continuing. Check the startup logs to see which hub or location is unreachable.

3. **Stop addon / Remove authorized device(s) from Ring Control Center / Start addon / Re-authenticate**  
This works for almost all of the remaining cases and is basically the same process Ring recommends when the official Ring app malfunctions.

4. **Remove and re-install addon**  
This is needed very rarely, usually only if the container or volume has been corrupted and will not start. Reinstalling generates a new hardware ID and new device registration with Ring.
