# [What is SMB & What Relevance Do Ports 445 + 139 Have?](https://www.upguard.com/blog/smb-port)



## What is SMB?
-  Server Message Block Protocol 
- Client- Server Communication protocol used for sharing access to files, printers, serial ports, and data on a network. 
Bonus: Also carry transaction protocols for authenticated inter-process communication. 

SMB protocol is a way for computers to communicate with each other. 

I can understand the relevance of the topic for today's learning because we will be applying the same concept when we are in lab or working on the Ops Challenge. 

I also find this topic important because there are already ports that are open when operating on a Windows system. So when you're a System Admin, you're responsible for overlooking the functionality of the network and operating system software and hardware. 

SMB founded by Barry Feigenbaum at IBM 1983:
    - turning DOS INT 21h local file access into a networked file system 
    - orginally designed to run on top of NetBIOS over TCP/IP (NBT) using IP port 139 and UDP ports 137,138. 

    Microsoft merged the SMB protocol with their LAN Manager product in 1990. 

    In 96' Microsoft launched an intiative to rename SMB to Common Internet File System (CIFS)
# SMB Dialects 
### SMB 2.1 (2010): INtrodced large maximum transmission unit support and improved energy efficiency; enables clients to open files from an SMB server to enter sleep mode. 

### SMB 3.0 (2012): Introduced significant improvements to availability, performance, back, security, and management. 

# What are Ports 139 and 445

SMB requires and open port on a computer or server to communicate with other systems. 
## SMB Ports are gnerally port numbers 139 and 445.

# Are Open Ports Dangerous? 

Wormable ports are dangerous; SMB ports are an example of a wormable port. 

# How to Keep Ports 139 and 445 Secure:
### Avoid Exposing SMB Ports
Patch Everything
No Single Point of Failure 
Use A FireWall or Endpoint Protectoing
Use a Virtual Private Network (VPN)
Implement Virtual Local Area Networks (VLAN)
Use a MAC Address Filtering

