## Support


## Troubleshooting
While ring-mqtt is fairly reliable, we don't know everything about the Ring API and everything that has been implemented has been reverse engineered based on observation.  One of the most difficult issues to deal with is recovery from various unexpected events, since we have no way of testing those events ourselves, thus various outage conditions and can lead to cases where ring-client-api does not automatically recover.  If ring-mqtt was previously running fine and you suddenly lose all entities the following troubleshooting steps will resolve the issue ~99.999% of the time:

1) **Restart the addon**\
This is all that is required ~90% of the time.  Restarting the addon seems obvious and I'm not sure why people don't just do this as a matter of course but I think the biggest reason is that, when using the UI to restart HA, this does not actually restart the addons unless the the advanced options are expanded and "Reboot System" is chosen.  Without this step, only the container running the HA core code is actually restarted while the addon containers just stay running.  Each addon has it's own restart button and can be restarted individually, or you can choose to reboot the host system entirely.  If an initial restart does not fix the problem, you may want to stop the addon for an hour or so before starting it back as there have been some cases where a token issue caused Ring to block the IP temporarily.  This is rare, but simply waiting an hour or so will usually be enough for the temporary IP block to be removed.

2) **Make sure all hub devices are online**\
This is the second most common issue reported.  During startup, ring-mqtt attempts to discover all devices the account has access to, including any devices on shared accounts.  Any offline hubs (alarms, smart lighting, etc) will cause this discovery process to hang and waiting for the devices to come online before continuing.  I try to make this very clear in the logs, but it seems many people do not read the logs.

3) **Stop addon/Remove authorized device(s) from Ring Control Center/Start addon/Re-authenticate**\
This works for almost all of the remaining cases and is basically the same steps Ring recommends when the Ring app malfunctions and can't view devices, etc.

4) **Remove and re-install addon**\
This is needed maybe .001% of the time, usually only if the container won't start for some reason or exits immediately.  This is brute force, it will work, because the new install gets a new hardware ID generated, which will create a new device registration with Ring, but in the vast majority of cases it would have been possibly to just follow step 3 and removed the old device from Ring Control Center to get the same effect.  The biggest down side of this approach is that you lose any device specific settings like snapshot frequency, bypass settings, etc.  If you just use 100% default settings for all devices, or you only have a few devices, well, no big deal I guess, but you do also leave old, unused devices registered in Ring, which can negatively impact notifications if you get too many of them.

If you follow these steps, you will generally always be able to recover from any issues without opening any issues.  Good luck!