This lab used Packet Tracer to introduce the concept of VLANs and how they affect pinging devices.

<br>Useful Instructions:
<br>Use crossover cables when connecting switches.
<br>Devices on the same VLANs have connected IPs, not the ones connected to the same switch.
<br>VLANs are on differing LAN but act like they are on the same wire.
<br>VLANs work in layer 2 network (routers determine broadcast domain)
<br>Access ports only assigned one VLAN, trunk uses all

<br>Creating VLANs on a switch:
<br>Navigate to the config tab of the switch that is being used to create VLANs. Click on the VLAN database.
<br>Input the VLAN number (can be any number except 0 and numbers already used).
<br>Input the VLAN name (make this a name that makes the VLAN easily recognizable). Click add.
<br>Do the same as above for the remaining switches.

<br>Configuring an interface as an Access port:
<br>Make sure the interface is set as Access.
<br>Go to the interfaces that are to be used on the switch and click the VLAN number that is needed (the device that will be connected to that interface will use that VLAN).
<br>Access ports will be used for interfaces connecting to end devices (at least for this lab).

<br>Configuring an interface as a Trunk port:
<br>Change the interface to be set as Trunk.
<br>Check that all of the VLANs are clicked on.
<br>Trunk ports will be used for interfaces connecting to other switches (at least for this lab).

<br>The concept of VLANs makes sense to me so far, although I know as I deepen my learning I may come across some confusion. At first I tried to use the wrong cables when connecting the switches. I then read further down in the instructions that crossover cables needed to be used. Other than this small bump, the lab was very easy for me.