In this lab I had to organize a network and then install static routing into the routers using commands.

***
* Static routing doesn't have to be configured with commands; there is a section where you can input the network address, subnet, and router path

* Example of a route would be 192.268.2.0 (network) 255.255.255.0 (subnet), 154.103.19.129 (router path using serial)


***

I mainly had trouble figuring out the correct addresses and masks for the packet to reach its intended destination.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-11ffd5b2-7fff-4ffe-04f7-af8799b263f2"><div dir="ltr" style="margin-left:-3pt;" align="left">
Name | Network Address | Subnet Mask | Lowest Useable IP | Highest Useable IP | IP for Default Router
-- | -- | -- | -- | -- | --
SalesWest | 154.103.16.0 | 255.255.254.0 | 154.103.16.1 | 154.103.16.254 | 154.103.16.1
FinanceWest | 154.103.18.0 | 255.255.255.0 | 154.103.18.1 | 154.103.18.254 | 154.103.18.1
SalesEast | 154.103.19.0 | 255.255.255.128 | 154.103.19.1 | 154.103.19.126 | 154.103.19.1
FinanceEast | 154.103.19.128 | 255.255.255.192 | 154.103.19.129 | 154.103.19.190 | 154.103.19.129
EAST-WEST | 154.103.19.192 | 255.255.255.252 | 154.103.19.193 | 192.168.19.254 | N/A

</div></b><!--EndFragment-->
</body>
</html>