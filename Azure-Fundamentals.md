> ### Introduction
IT services have shifted dramatically over the last few years, with many organizations implementing a virtual first initiative that helps reduce the cost of hardware, HVAC, and many other cost factors to IT organizations. With the increased capability of cloud services, many IT organizations want to move more resources to the cloud. Microsoft is one of the only vendors that can provide an end-to-end solution with both public cloud services and private cloud servers.

> ### Purpose
The purpose of this workshop is to introduce organizations to Microsoft Azure services. This workshop is designed to expose organization to the subset of Azure services that focuses on infrastructure as a service (IAAS). 

> ### Workshop setup
The IaaS workshop will completely utilize Microsoft Azure services, and requires only an Internet-accessible device to connect to Azure and a validate Azure subscription.
Valid options are:
* Azure Pass
* Precreated Azure subscription and accounts to access the subscription
* Bring your own Azure subscription (requires owner/Admin rights)

> ### Target Architecture


> ### Creating and Managing a Resource Group
Resource Groups are ways to logically group various Azure resource.  They can provide a billing boundary, delegation boundary, and can be used in various ways.
**Purpose of lab:**
In this lab you will create a Resource Group that will be utilized throughout this workshop.
**Estimated time:  10 minutes**
1. Launch Internet Explorer.
1. In the URL box, type https://portal.azure.com/ .
1. Logon with your supplied credentials.
1. In the Azure Portal select Browse from the menu on the left "Scroll around and see the various options you can select"
1. In the context menu select Resource Group.
1. At the top of the Resource Group blade select Add.
1. In the Create an empty resource group blade type StudentX (where X is your assigned student number) in the Resource group name field.
1. In the Create an empty resource group blade select the drop down menu for Resource Group location and select South Central US.
1. At the bottom of the Create an empty resource group blade  select Pin to dashboard and  then select Create.
1. After creation the Resource Group properties blade and settings blade should be open on the screen.
1. In the Resource Group Settings blade select Access Control (IAM).
1. In the Access Control (IAM) blade select Roles at the top of the blade.
1. Review the roles available for delegation
1. Close the Roles blade by selecting the X in the top right hand corner.
1. Close the Access Control (IAM) blade by selecting the X in the top right hand corner.
1. In the Resource Group Settings blade select Tags. 
1. In the Resource Group Tags blade type StudentX (where X is your assigned student number) in left input box.
1. In the Resource Group Tags blade type SXProject1 (where X is your student number) in right input box.
1. In the Resource Group Tags blade select Save "Tags can be created for various reasons to classify assets within a Resource Group"
1. Close the Tags blade by selecting the X in the top right hand corner
1. In the Resource Group Settings blade select Locks


> ### Azure networking
With Azure, any user or organization can create a self-contained network and connect into those networks with these methods:
* Point-to-site : A tu casa u oficina (una vpn individual para cada usuario). Coneccion de un dispositivo mediante un tune de VPN encriptado.
* Site-to-site : Es una coneccion de dos sitios remotos (de una LAN con Azure mediante un túnel de VPN encriptado)
* Azure ExpressRoute Enlace físico dedicado que unen la LAN con el backbound (red interna) mediante un enlace dedicado). Se requiere Carrier autorizado.

> ### Creating a virtual network in Azure
**Purpose of lab:**
In this lab you will create a virtual network that will be used to host virtual machines
**Estimated time:  10 minutes**

1. In the Azure portal, click New  > Networking  > Virtual Network
1. In the Create virtual network blade type StudentX-Vnet1 (where X is your student number).
1. In the Create virtual network blade type 10.X.0.0/16 is listed in the Address Space field (where X is your student number).
1. Select the radius button use existing  below the Resource Group field.
1. Select the  drop down menu and select StudentX (where X is your student number).
1. In the Create virtual network blade type StudentX-sub1 (where X is your student number) in the Subnet name field.
1. In the Create virtual network blade type 10.X.X.0/24 (where X is your student number)  in the Subnet address range field.
1. In the Create virtual network blade select Create.
1. In the Azure Dashboard select your Resource Group StudentX (where X is your assigned. student number)
1. In the Resource Group blade select Add from the top menu
1. In the Everything Blade  select Virtual Network (Note you may need to search for Virtual Network in the search box at the top)
1. In the Virtual network blade select Create
1. In the Create virtual network blade type StudentX-Vnet2 (where X is your student number).
1. In the Address space field input 172.X.0.0/16 
1. Select the radius button use existing  below the Resource Group field.
1. Select the  drop down menu and select StudentX  (where X is your student number).
1. In the Subnet Name field input StudentX-sub2 (where X is your student number).
1. In the Subnet address range input 172.X.X.0/24  Create
1. Close any open blades
1. In the Azure Dashboard select your Resource Group StudentX  (where X is your assigned. student number)
1. In the Resource Group from the Overview menu select StudentX-Vnet2 (where X is your assigned number).
1. In the virtual network blade select DNS server
1. In the DNS Server blade select Custom DNS  Custom radius button
`*Note if you place Domain controllers in Azure or want to use an alternate DNS server this is where the change is. Azure only uses DHCP to assign IPs you do not change the IP settings directly on a VM`
1. In the DNS Server blade select Discard
1. In the virtual network blade select Activity Logs
1. In the Activity Log select Write VirtualNetwork
1. Select the JSON tab in the lower portion of the browser
1. Close all blades

> ### Virtual Network Peering

Virtual network peering allows for a low latent connection between two or more virtual networks in the same Azure Region. If you wish to connect virtual network between regions you must use Express route or a site to site vpn.

**Purpose of lab**
In this lab, is to connect the 2 newly created networks via peering.
**Estimated time: 15 minutes**
1. In the Azure Dashboard select your Resource Group StudentX  (where X is your assigned. student number)
1. In the Resource Group blade select Studentx-Vnet1 
1. In the Virtual network blade select Peerings
1. In the Virtual network Peerings blade select Add
1. In the Add peering blade input “PeerV1-V2” in the Name field
1. In the Add peering blade select Virtual network 
1. In the Choose virtual network blade select StudentX-Vnet2 (where X is your assigned student number).
1. In the Add peering blade check the box “Allow forwarded traffic”  Ok
1. In the Virtual network Peerings blade close the peering properties by select X in the top corner
1. Close all open blade

> ### Network Security Groups
Organizations have various methods that they use to secure IT resources, Azure provides a number of capabilities like Network Security Groups (NSGs).  NSGs can be used to create firewall rules on subnets, virtual machines, and resource groups.
**Purpose of lab**
In this lab, you will configure NSG policies to allow port 80 inbound to your virtual machines.
**Estimated time: 30 minutes**
1. In the Azure Portal select More services > from the menu on the left
1. CREAR EL NETWORK SECURITY GROUP previo a este paso.
1. In the browse menu select Network Security Groups.
1. In the Network Security Group blade select StudentWXA-nsg (where X is your student number).
1. In the Settings blade select Inbound security rules.
1. In the Inbound security rules blade select Add from the top of the blade.
“Source” use drop down list and select Any.
 “Destination port ranges” 80.
 “Protocol” TCP.`
“Action”  select “Allow”
in the “Name” field write AllowTCP

7. Insertar Imagen
1. In the Inbound security rules blade validate the new rule has been created.
1. Close the Inbound security rules blade selecting the X in the top right.
1. Close the Settings blade selecting the X in the top right.
1. SE DEBE DE CREAR OTRO SECURITY GROUP “B”
1. In the Network Security Group blade select StudentWXB-nsg (where X is your student number).
1. In the Settings blade select Inbound security rules.
1. In the Inbound security rules blade select Add from the top of the blade.

 “Source” use drop down list and select Any.
 “Destination port ranges” 80.
 “Protocol” TCP.
“Action”  select “Allow” 
in the “Name” field write AllowTCP 

15.	close all the blades





