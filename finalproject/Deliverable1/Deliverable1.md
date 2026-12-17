# Deliverable 1

## Questions

### What is a webserver?
A web server is a hardware or software that stores , processes and delivers website file such as HTML pages or HTTPS. The web server is a like a librarian living inside the computer that actually know how to find and send the information you want.This is how is work when you request and type a website address , your computer sends a note across the internet to the web server saying "Please me this page". The webserver act like the librarian who looks at the note and finds the file that mak up that website. Finally the delivery stage is when the server sends those files back to your screen so you can see the website.

 **Example:** Nginx

## 2. What are some different web server applications? 

Application 1: Apache HTTP Server
<img src="apa.png" alt="Images" width="300px; height: auto;">
Apache Http Server has decades of community support. It focuses heavily on being a flexible reliable traditional web server. It allows computer to host website and deliver web content.

- **Webite:** [apache website](https://httpd.apache.org/)
- **Available for:** Linux,Windows, macOs,Unix-like systems
- - **Latest version:** 2.4.72 (released December 9, 2026)

#### Application 2: NGINX
<img src="nginx.png" alt="Images" width="100px; height: auto;">

NGINX handles a massive crowd of users in one go. It is the industry standard for high-traffic site such as Netflix because it keeps the server responsive even when traffic spikes using ver little RAM. It's great at being a reverse Proxy and load balancer meaning it acts like the front door for your website.

| Website | Availability |Latest Version | 
|---|---|---|
|[NGINX](https://nginx.org/en/)| Free & open-source (BSD-like license) for Unix/Linux & Windows; paid enterprise version (NGINX Plus) via F5| 1.30.9 (Stable) / 1.31.11 (Mainline) (both released December 9, 2026)|

#### Application 3: Microsoft IIS
<img src="Microsoft.png" alt="Images" width="200px; height: auto;">

ISS is created by Microsoft built specifically to run on the Windows ecosystem for hosting websites and applications. It heavily relies on Windows Server and Microsoft software stack . IIS used in corporate environments as well .

- **Webite:** [Microsoft IIS website](https://www.iis.net/downloads)
- **Available for:** Proprietary; built into Windows and Windows Server as an optional OS feature
- - **Latest version:** IIS 10.0 (updated via Windows/Windows Server cumulative patches, including the December 10, 2026 security update; IIS 10.0 Express is at 10.0.2002)

### 3. What is virtualization?

Virtualization is a technology that abstracts hardware resources from the physical machine. It allows one physical computer to run multiple virtual computers.The technology that acts as a divider.

### 4. What is VirtualBox?
A specific software tool called a hypervisor that allows you to easily create and run virtual machines on your current computer. VirtualBox is a virtualization software developed by Oracle.

### 5. What is a virtual machine?
A virtual machine is a software-only computer that behaves exactly like a real one , complete with its own "fake"hardware and operating system that operates inside a physical computer.You can create a snapshot of a VM,test something risky such as a virus or new software. You can delete it if things go wrong without hurting your actual computer.

### 6. What do host machine and guest machine mean?

- **Host Machine:** A physical computer running virtualization software.
- **Guest Machine:** The virtual computer running inside the host machine.
### 7. What is Debian?
Debian is a highly stable , free and open source operating system built based on the Linux Kernel. It functions as the "brain" of a computer , managing hardware resources and running software.

### 8. What is a firewall?
A firewall is a digital security guard for your computer or network. It constantly inspects incoming and outgoing traffic to decide what gets through which also blocks unauthorized connections.

### 9. What is SSH?
SSH stands for Secure Shell. It allows to securely connect and used to remotely access and manage another computer over an unsecured network. It protects your connection by encrypting all the data sent so that even if someone intercepts the traffic , no one cannot read or steal your sensitive information.

### 10.What is an IP Address?
IP stands for Internet Protocol. It is a digital home address for your device on a network. A device needs a numerical unique identifier so it can send and receive data without getting lost.

### 11.What is a network mask?

A network mask is also know as a subnet mask. It is a tool tat tells a network which part of an IP address identifies the specific device and which part identifies the entire network it belongs to. I like to think about such as a mailing address .The ip address is the the full house address and the mask determine which part is the City/zipcode (Network) and the house number is the device.

### 12. What is port?
A numbered logical endpoint used by applications and services to communicate over a network. It is used to keep different types of data organized so the computer does not get confused. 
**Example** 
* Port 22
* Port 80/443
* Port 25.

### 13. What is port forwarding?
Port forwarding redirects network traffic from one port to another device.Without port forwarding your router acts like a one-way-street.You can go out to the internet but the internet can not "see" your internal device.Basically hosting your own services such as a game server web server from a private home network.

### 14.What is a localhost?
Localhost is the standard hostname used to refer to your own **computer** that is being used. Since it stay on your machine machine , traffic to localhost never leaves your computer which makes it invisible to the outside world and even your firewall.

### 15.What does this IP address represent 127.0.0.1?
It is a universal LoopbackAddress which refers to the local computer. It used to test network services or software running on your own machine. You can compare it to a mirror , it just reflects your own connection back to you. No matter what is always available even if your computer is not connected to the internet.

### 16.What is Git?
A free version control system that tracks changes to files and projects allowing you to experiment and collaborate without the risk of breaking your own work. It saves snapshot of your files so you can revert it to a  previous state if something goes wrong.

### 17.What is Github?
Github is a cloud-based platform that host Git repositories. GitHub is the place where you upload and share those changes with other in order edit code together from different locations.
