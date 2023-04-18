## Challenge One
First I tried to ping Skiff laptop from the Foster laptop to ensure the problem was there. Then I tried the opposite, and it still didn't go through. After that, I tried pinging the router from each system both of which worked so I know that the problem is with layer 3. So I checked the router configuration and everything looks good. Then I checked the switches to see if there was a VLAN config problem, which there wasn't. Finally, I checked the default gateway settings on the hosts and found that there was no default gateway set on the Skiff laptop. After setting the default gateway it worked. 

## Challenge Two
Upon first look, there are red triangles between the router and the Skiff switch. When I looked at the router settings, there wasn't an IP address on the router and the interface wasn't on. After assigning the correct IP address and turning on the interface, everything worked.

## Challenge Three
I first tried pinging PC4 from each other PC to verify that there was a problem. Then I pinged the router from each PC including PC4 and saw that they couldn't ping the router either. The PCs on the 10.10.10.0 network could ping each other though. This tells me that there is probably a problem with the router configuration, however, there isn't any immediate evidence that it is misconfigured. So I looked into the VLAN configuration with the switches and found that all of the ports were set to trunk all VLANs. After switching them all over to access it still didn't work. Then I went and checked all of the interfaces that each system was using and saw that the cables on the router were swapped. After reverting to the original save again I swapped the cables and everything worked perfectly. 

## Challenge Four
First I tried pinging the PC2 from both PC0 and PC1 and the other way around. Then I did a tracert between PC0 and PC2 and the packet got stuck at Router 2.