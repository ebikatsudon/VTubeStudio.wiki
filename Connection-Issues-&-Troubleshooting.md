Under normal circumstances, you should have no problem connecting to VTube Studio. There also should be no delay, lag, or hiccups/spikes. The streaming should be smooth and should have at most around 10 milliseconds of delay.

However, depending on your local network setup, you may encounter some issues.


## Connection Issues Troubleshooting

If you're having trouble connecting your smartphone to the PC app (the mobile app is stuck on "Connecting…" or the server scan doesn't find anything), try going through these common solutions:

### Firewall & Antivirus Issues

* **Check if your firewall is blocking the connection.** In 90% of cases, this is what causes connectivity problems.
  * To test this, temporarily turn off your built-in firewall (Windows Defender) and any additional network security software you have. If this fixes the issue, turn them back on and add an exception for `VTube Studio.exe`.
    * On PC, you may have to re-add VTube Studio to the firewall exceptions after downloading an update.

### Network Issues
* Check that both devices (PC/Mac and smartphone) are on the same network. If your PC and/or smartphone are connected to your router via cable, that's fine too.
  * If your router has multiple WiFi networks available, make sure you're using the same one for your PC and smartphone. Also, try each network.
* On Windows, make sure the network you're using is set to Private.
* Turn off mobile data on your smartphone. If it's on, VTube Studio may report the wrong IP.
* If you're using a VPN, see if there's an option related to "Invisible to Devices" switched on.
* Check your router settings. Sometimes there are privacy settings activated that prevent devices from discovering each other.
* Network extending devices and access points like Google Nest may cause problems.

### Other Issues
* Make sure iOS/Android and the app are up to date.
* If "Updates" are shown as 0, restart the app once.
* If your smartphone can't detect your PC at all, there are issues with your network setup. To test this, use a network discovery/ping app and let them run a discovery on your network.
  * Any "Network Scanner" app available on your smartphone's app store should work.
* The Steam version of VTube Studio may sometimes report the wrong server IP. To check this, run either `ipconfig` in your Windows command terminal or `ifconfig en0` in your macOS terminal. If the terminal shows IPs not listed in VTube Studio, try all of them in the smartphone app.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/firewall_config.png]]

## Network Lag Troubleshooting

If you experience lag or short breaks/freezes when streaming to PC, try the following solutions:
* Restart your router.
* If you're on a WiFi connection, make sure you're using 5GHz WiFi and not 2.4 GHz. Depending on your environment, 2.4 GHz WiFi can have wildly unstable latency.
  * On WiFi, the latency still shouldn’t be higher than 10 milliseconds.
* If possible, use a wired LAN connection instead of WiFi. This will give you a lag-free, 1-ms latency connection. You can use a LAN connection on your smartphone by plugging in an Ethernet adapter such as [this one for Android (USB-C)](https://www.amazon.com/dp/B0823CB5MT/) or [this one for iPhone/iPad](https://www.amazon.com/Lighting-Ethernet-Adapter-Network-100Mbps/dp/B07VK8Q36S/).
* Try changing the WiFi channel your router is using. When there are routers nearby sending on the same channel, this will cause lag/packet drop issues.
* If the above solutions don't work, try out ping/network analyzer apps from your smartphone app store to analyze the network connection between your smartphone and PC. This can help you understand when/why the freezing occurs.

### macOS/iOS-specific Network Issues

macOS and iOS users can also try the following solutions to fix lag issues:
* Turn off location services. These may cause lag spikes periodically when your Mac scans your environment for WiFi networks. [This guide](https://osxdaily.com/2018/08/20/disable-location-services-mac/) explains how to turn location services off. 
  * https://osxdaily.com/2018/08/20/disable-location-services-mac/ 
* If you're on WiFi, remove all unused WiFi networks from your list of known networks on both iPhone and Mac to prevent them from scanning for them constantly. [This guide](https://9to5mac.com/2018/07/20/mac-how-to-forget-wireless-networks/) explains how to do so.
* Turn off AirDrop on the Macbook. AirDrop will cause massive lag spikes whenever the iPhone is close to the Mac.
  * To turn off AirDrop, open your console and run the following: `sudo ifconfig awdl0 down`
  * To turn AirDrop back on after you're done streaming, run the following: `sudo ifconfig awdl0 up`
* Turning off Bluetooth on your Mac and iPhone may also help. You can follow [this guide](https://support.apple.com/en-ca/guide/mac-help/blth1008/mac) to turn off Bluetooth on your Mac.





