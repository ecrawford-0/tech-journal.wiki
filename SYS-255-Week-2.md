# Overview:
In this week the main focus was on everything related DNS and Active Directory. There For the lab, a domain name server was set up on one of the machines, ad01. 

## Lab notes:
In the lab the computer ad01 was configured as the server which would run Active directory. First ad01 had its ip addres, gateway, dns, and subnet mask configured it was connected to the LAN. Next ad01 could enable Active Directory Domain Services via the Server Manager app, which came installed on the machine by default. Once that was setup and ready to go, ad01 needed to be promoted so that it would become the primary domain controller for my domain, which was \EMILY for my case. The first forest is created at this point, and some DNS records are created. The reverse primary lookup for all ip addresses on the 10.0.4.0/24 network is set, which returns the name of a device's ip address. Then the forward lookup zone can be created which returns the ip address of a device's name. Next two accounts were created under the \EMILY domain an admin account, and a basic user account without admin privileges. Lastly wk0s was added to the /EMILY.local domain after changing its DNS to ad01's ip address, and changing wks01s domain from local to EMILY. The end product of this entire lab is the EMILY.local domain was created with two accounts, wks01 was added to the domain and can log in with either accounts. 
   
 

**New Virtual Machine Interface Configuration changes**
| Virtual machine name  | Network Adapter 1 |   IP address |  Gateway   | DNS          | Subnet mask |
| --------------------  | ----------------- |-----------   | -----------|------------- | ----------  |
|     ad01              |   LAN             | 10.0.5.**5**     |  10.0.5.2  |  10.0.5.2    | 255.255.255.0 |
|     wks01              |   LAN             | 10.0.5.100   |  10.0.5.2  |  10.0.0.**5**    | 255.255.255.0 |


***
## Interesting tech terms and more:

**Active Directory Domain Services:** Active directory is a hierarchical structure that stores info on objects on the network. Active Directory Domain Services has methods to store the directory data and have it available for network users and administrators. Thus allowing names, passwords, phone numbers to be stored under a user account and allow authorized user to access this information. In active directory there is the schema, a global catalog, query and index mechanism, and a replication service. The schema is a set of rules that defines classes of objects and attributes in the directory. The global catalog has info on every object in the directory. The query and index mechanism allows objects and their properties to be published to the network and found when queried. Finally the replication service distributes diractory data all over the network. \([ianfoulds](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)\).


**DNS forests**: In active directory there are domain trees and forests. A domain tree is a collection of one or more domains that share a common namespace such as .edu. So playing.cards.edu and cards.edu would be part of the cards.edu domain tree. A DNS forest is a collection of one or more DNS trees. The trees in the forest do not need to share a common namespace and there can be the cards.edu tree along with the branch.com tree. DNS forests are named after the first tree created, meaning if cards.edu was the first tree, then the entire forest will be called the card.edu forest. Another important fact about DNS forests is that all domains in a forest trust each other in terms of authentication and authorization\([Liu](https://learning.oreilly.com/library/view/dns-on-windows/0596005628/ch08s01s01.html)\).

**Forward Lookup Zone vs Reverse Lookup Zone:** In the DNS server on Windows there are two zones the forward lookup zone and reverse lookup zones. The forward lookup zone is most common and translates a hostname into an ip address. On the other hand the Reverse Lookup Zone translates an ip address into a hostname\([Saputra](mustbegeek.com/understanding-forward-and-reverse-lookup-zones-in-dns)\). 



***

Sources:

ianfoulds. _Active Directory Domain Services Overview._
            
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview. Accessed 14 Sept. 2020.

Liu,Cricket. _8.1.1. Domains, Domain Trees, and Forests - DNS on Windows Server 2003, 3rd_ 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Edition [Book]._ 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.oreilly.com/library/view/dns-on-windows/0596005628/ch08s01s01.html. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Accessed 17 Sept. 2020.

Saputra, Arranda. “Understanding Forward and Reverse Lookup Zones in DNS.”_MustBeGeek_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 10 Fed. 2019,

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.mustbegeek.com/understanding-forward-and-reverse-lookup-zones-in-dns/.

<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-1">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-3"> next ➡️  </a>
</p>


