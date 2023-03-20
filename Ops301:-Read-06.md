# Readings: Network Address Translation
Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

# [Reading Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

### What is the main purpose for implementing NAT on a network?

NAT allow multiple devices to access the Internet through a single public address. 

NAT is a process in which one or more local IP address is translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts. 

### At what layer of the OSI model does NAT happen?
Network Layer

### What happens to packets when NAT runs out of addresses in the pool of available IPs?

The packets will be dropped and an ICMP host unreachable packet to the destination will be sent. 

### What disadvantage does using NAT pose for routers?

* Translation results in switching path delays
* Certain applications won't function while NAT is enabled
* Complicates tunneling protocols; e.g IPsec
* ***Router being a network layer device, should not tamper with port numbers (Transport layer) but it has to do so because of NAT***

