## Q1
##### **a) Assume that you are working for a large corporation that uses the private IPv4 address range 10.0.0.0/8 for its internal network. The company management wants to provision 8 separate sites in Ireland with a subnet for each site, with at least 8000 IPv4 host addresses available per subnet. The company has allocated the IPv4 range 10.16.0.0/16 for its network in Ireland. You are requested to design the network layout. Answer the following questions and fully explain the logic behind each answer:**

**(i) What subnet mask will need to be used for the company’s subnets in Ireland? Fully explain the logic behind your answer. 5 MARKS** 

The subnet mask should be /19.

8 sites, 8000 host addresses
2^n -2 >= 8000, n = 13

32 - 13 = 19

This leaves 13 host bits, which is enough for 8190 unique host addresses, exceeding the 8000 requirement.
19 - 16 = 3 bits are for the subnet identifier, which 2^3 = 8 supports 8 sites.

**(ii) What are the valid host addresses and the broadcast addresses for the first and second subnets in Ireland? 5 MARKS** 

Sub 1
10.16.0.0/19, broadcast = 10.16.31.255, valid ranges = 10.16.0.1 - 10.16.31.254

Sub 2
10.16.32.0/19, broadcast = 10.16.63.255, valid ranges = 10.16.32.1 - 10.16.63.254

**(iii) The company has operations in 15 other European countries and the company has allocated a /16 address range to each of these countries. These individual /16 address ranges are contiguous and Ireland has been allocated the first of these ranges. What route summary or supernet could be used to define a single routing entry for all of the European address ranges? 3 MARKS** 

10.16.x.x = ireland
17-31 =  other
16-31 = 16 combos, 2^4 = 16, n = 4
/16 - 4 = /12 mask
10.16.0.0/12


##### **b) Write a short essay, approximately 300 words, on one of the following topics. The essay should include a description of the relevant technical details and also discuss advantages, disadvantages and possible evolution (if applicable):** 

**(i) Comparison of IPv4 and IPv6** 
**(ii) The Domain Name System (DNS)** -- this one
**(iii) Routing between Internet Autonomous Systems**

The Domain Name System, or DNS, translates human readable domain names, like google.com, into ip addresses usable by routers.

⭐ It is a distributed. hierarchical database, not a central server. Any DNS server has a database of resource records mapping names to addresses in the server's zone of authority.
It is organized by levels:
1. root servers (.)
2. Top-level domains (.ie, .com, .org)
3. Second-Level domains (registered names like 'google')
4. Subdomains - optional divisions to the left of second level domains, like shop.example.com instead of example.com)

DNS does domain to ip mapping via a process called resolution. A client asks its recursive resolver, usually belonging to their ISP or a public one like 8.8.8.8. 

The resolver walks the hierarchy iteratively:
Root to TLD to Second Level Domain - Subdomain
It then returns the answer to the client.

The resolver also has a massive, convenient cache of popular websites to check through for a quick search before climbing the hierarchy.

A client queries a DNS server by using DNS resolver software.
For querying and replying, UDP Port 53 is used.
TCP 53 is used for zone transfers.
Clients cache resolved IP addresses locally for the record's Time To Live.
DNS servers cache recent lookups as well for that TTL.

DNS Servers can recursively ask other servers for the domain information, as they are configured with the IP address of other root DNS servers.

💯 In terms of advantages, DNS offers Redundancy, human-readability, and speed via caching.

⭐ Because DNS distributes data across many servers worldwide, with copies of records, we do not have to rely on one central bottleneck server. The current system allows for servers to be down without noticeably affecting users.

⭐ DNS makes the internet convenient and easy to use for people, because we remember and can easily type domain names like www.google.com, but memorizing an up to 12 digit number (for IPv4) to get to a site you want to visit would be difficult.

⭐ By caching frequently visited websites, DNS servers can save substantial time in responding to queries to those websites. For example, if YouTube is frequently visited, the server keeps its record in a quickly accessible cache instead of having to iterate through the hierarchy.

💯Its disadvantages include unencrypted queries and security vulnerabilities.

⭐ DNS queries are unencrypted, meaning ISP's have direct access to seeing the domains a user is visiting. This can affect a user's right to privacy, especially if that data is sold.

⭐ DNS systems can be targeted by attackers to redirect traffic to malicious sites. For example, attackers could reconfigure a router to use a custom, malicious DNS server, or trick a recursive resolver into caching a forged DNS record. This opens the possibility to a user accidentally revealing sensitive information or being hacked.

------------------------------------------------------------------------
## Q2

**The office building has three floors and each floor has two network switches that are used to interconnect with other switches and to connect end user devices e.g. PCs. The company is organised into three departments i.e. Sales, Support and Accounts, each department has its own VLAN. There is also a Mikrotik router connected to one of the switches on the ground floor, this router also provides internet access via an ethernet connection provided by an ISP. Answer the following questions in relation to the design and configuration of this network. 

**a) What are the advantages of using a VLAN for each department? Suggest a suitable VLAN id and IP subnet for each VLAN. 5 MARKS** 

**b) What port configuration would be required for Switch1-Floor3? In this context explain the purpose of the 802.1q protocol. 5 MARKS** 

**c) What steps and additional configuration would be needed on the router and on the switches to add another new VLAN to the existing setup? 5 MARKS** 

**d) What is the difference between a port based VLAN and a MAC address based VLAN? Which type would be most useful in a shared hot-desk type office setup where each user plugs their laptop into a docking station as required? 5 MARKS** 

**e) What is meant by the term broadcast storm and could this be possible in the topology shown? What mechanism or protocol could be used to ensure that a broadcast storm could not occur? Explain the basic operation of this mechanism. 5 MARKS**

## Q3
![[Screenshot 2026-12-03 221330.png]]

**a) Describe the operation and purpose of the OSPF protocol in the network shown. How is Dijkstra’s Algorithm used by OSPF in this context and what would the sink tree look like from the Galway router? 5 MARKS 

**b) Describe the format and purpose of an OSPF Link State Announcement.

**c) What route will a PC attached to the Galway router normally take to get to the Dublin PC? What exactly would happen with OSPF if the link between the Galway and Athlone became unavailable for some reason? How would the resulting topology change be propagated throughout the network? 

**d) Suppose a company was using the RIP dynamic routing protocol on its routers, what reasons would you give to persuade them to change to OSPF instead? In this context explain the difference between Distance Vector and Link State routing. 

**e) Assume that the routers are running Mikrotik RouterOS. The Galway, Cork and Dublin routers need to be setup as DHCP Servers for the local network with the host device. What configuration commands are required to enable this feature on a Mikrotik router?**

## Q4
a) Explain the purpose of the mtr utility and what it typically shows. 

b) Describe briefly each of the following: Private Network Interconnect, IP Transit Provider, Default Free Zone.

c) Explain what a Route Server is, what function it performs and why it is necessary.  

d) What are the key parameters that are required for a Border Gateway Protocol (BGP) peering session?  

e) What is the Interface Identifier in IPv6 and how is this typically determined? Briefly explain each of the three transition methods commonly used to ease the transition from IPv4 to IPv6.

## Question 5 

a) What types of Sockets are supported in the Java networking package and which type of Socket would you recommend for a VOIP type application and a File Transfer type application? 5 MARKS 

b) Write a network Server program in Java where the Server waits for incoming client connections using stream type sockets. Once a Client connects it sends a String object to the server with a simple query – the server then responds with a text based response. The connection is then terminated. The server should use a separate thread of execution for each new client connection and all interaction between the Server and the Client should be done within this thread. The answer only needs to include source code for the server side application. 10 MARKS 

c) Write another Java application with the same functionality as outlined above, in part b of this question, but this time using Datagram type sockets. Hint: you can use ByteArrayOutputStream and ByteArrayInputStream to populate and read the array associated with the DatagramPacket object. This application does not need to implement a reliable data transfer protocol or use multiple threads at the server for each new client. The answer only needs to include source code for the server side application.