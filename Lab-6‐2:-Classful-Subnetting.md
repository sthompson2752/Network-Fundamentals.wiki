This lab utilized Packet Tracer to introduce classful subnetting in a more complicated network.

<br>Classful subnetting configuration
<br>Classful subnetting is the practice of having a set of subnet masks in a network be a fixed length. For instance, if the CIDR is /24, it will be /24 for every device in a network.

<br>RIP configuration
<br>To set up RIP, click on the router. Under the config tab, click on RIP. Add the desired **network address** to advertise by typing it in at the top right and pressing add. No netmask is needed. Do this to the other router that is getting connected as well.

<br>Serial Connections configuration
<br>To configure the serial interface, turn the router's serial port on. Adjust the clock speed so both interfaces on the routers are at the same clock speed. Add the necessary IPv4 address and the corresponding subnet mask.

<br>IOS commands
<br>IOS commands can be seen at the bottom of the config tab in devices. This panel shows the IOS commands implemented when the user inputs data such as the IPv4 address. For instance, when the IPv4 address and/or subnet mask is added, the IOS command is "Router (config) #ip address 192.168.1.33 255.255.255.0".

<br>This lab was fairly simple to follow since the video had clear instructions. I appreciate adding the IP addresses and gateways to text boxes outside of the devices so I can remember better. I think I will try to continue to do this with future labs, especially when I begin to make larger networks that can be easily mixed up during the creation process.