Resource group created in East Us and Central India regions
Virtual network and subnets created under the same region and resource group.
Deployed two Virtual machines in East Us and Central India Regions (respective Vnet and subnets)
NSG associated at subnet level for each VM in different regions
Virtual network peering completed the two VM (east US to Central India <-> central India to East US)
Perring status shows connected.
Testing
Testing Lab purpose used public IP and Connected to machine using RDP connection
Connectivity tested using Test-NetConnection 10.10.1.4 -Port 3389 viceversa Test-NetConnection 10.20.1.4 -Port 3389
results shows TcpTestConnection : True
Using RDP access connectivity tested
Using Networkwatcher from azure portal connection troubleshoot
Using Networkwatcher from azure portal IPflow verify


Source Details:
VM Name: TestVM1 - East Us - East Us- DB Subnet-TestVM1-NSG
Region: East US
Vnet - Vnet-East Us
Subnet - DBSubnet
Public IP: 172.212.106.15
Private IP: 10.20.1.4	
	
TESTVM2- centralindia-Vnet-centralindia-websibnet- TESTVM2
VM Name: TestVM2
Region Central India
Vnet- Vnet/Central India
Public IP: 40.80.92.8
Private IP: 10.10.1.4
