This lab involved using Packet Tracer to introduce wireless connections between end devices, routers, and servers.

<br>Useful Instructions:
<br>Settings must be saved in the Wireless Router every time a tab is changed
<br>Use crossover cables between the routers and server
<br>Connect to the Web Server by going to the web browser of an end device and typing in the Web Server's IP address

<br>To configure the Wireless Router:
<br>Go to the GUI tab in the Wireless Router
<br>Set Internet Connection type to Static IP
<br>Set correct Internet IP address
<br>Below Network Setup, for Router IP, set it as the Wireless Router's LAN address/subnet mask
<br>Enable DHCP server
<br>Save settings at the bottom
<br>At the top, click Wireless
<br>Set Network Mode to Wireless-N Only, change SSID to network name
<br>Disable the SSID broadcast
<br>Save settings at the bottom
<br>Go to Wireless Security, change Security Mode to WPA2 Personal
<br>Set a passphrase and take note of it
<br>Save settings at the bottom

<br>To configure the Wireless end devices:
<br>Go to the device, Desktop, PC Wireless, Profiles tab, New
<br>Name the new profile (ex. Wireless Access)
<br>Go to Advanced Setup and leave Infrastructure Mode on
<br>Enter the SSID of the network in Wireless Network Name
<br>Set Obtain network settings automatically (DHCP)
<br>Choose the method of encryption as WPA2-Personal
<br>Enter the same passphrase that was taken note of
<br>Go to Save, Connect to Network
<br>To see all configurations, click More Information

<br>Troubleshooting:
<br>When I tried to first get Laptop1 to connect wirelessly to the Wireless Router, I was not having any success. I tried refreshing a few times thinking that it may just take a little bit to establish a connection since Packet Tracer is known for being slow in that aspect. This was not working either. I went back into my configurations and noticed that I set the method of encryption as WPA-Personal instead of WPA2-Personal on Laptop1. Since this did not match the method of encryption on the Wireless Router, I changed it to WPA2-Personal and then the wireless connection was established. usually when something is not working in Packet Tracer, it is something small that was looked over and a quick review is only needed to fix everything.