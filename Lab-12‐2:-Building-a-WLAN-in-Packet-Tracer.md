This lab involved using Packet Tracer to introduce wireless connections between end devices, routers, and servers.

<br>Useful Instructions:
<br>Settings must be saved in the Wireless Router every time a tab is changed.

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

<br>Troubleshooting:
<br>When I tried to first get Laptop1 to connect wirelessly to the Wireless Router, I was not having any success. I tried refreshing a few times thinking that it may just take a little bit to establish a connection since Packet Tracer is known for being slow in that aspect. This was not working either. I went back into my configurations and noticed that I set the method of encryption as WPA-Personal instead of WPA2-Personal on Laptop1. Since this did not match the method of encryption on the Wireless Router, I changed it to WPA2-Personal and then the wireless connection was established. usually when something is not working in Packet Tracer, it is something small that was looked over and a quick review is only needed to fix everything.