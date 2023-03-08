In this lab we used packet tracer to make a network with varied subnet masks. The first thing that we did was make a table with all of the IP address ranges that we needed to make each network. Then we used those IP addresses to fill out the network in packet tracer. One thing that I learned about with this lab was using RIP V2. In each router you need to enable RIP V2 because V1 doesn't work with VLSM. To do that you go into the cisco CLI and type: <br>
en <br>
conf t <br>
router rip <br>
version 2 <br>
exit <br>
exit <br>
copy run start <br>
This changes RIP V1 to RIP V2 and saves the running config. After this you need to restart the router. 