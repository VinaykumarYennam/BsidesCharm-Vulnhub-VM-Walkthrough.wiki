Welcome to the BSides Vancouver 2018 Vulnhub-VM Walkthrough!

Download and import the VM into your favorite Virtualization software. In this walkthrough, I used VMware Workstation.
Let's get started!!
I will be using Kali Linux as attacking VM and BSides VM as a target.
1. We will scan the subnet created by VMware to find the IP address of the target VM.
      The command is **_nmap -sP <subnet IP range>_ **.
   The screenshot is attached for the above Ping sweep by nmap.
   ![Nmap Ping Sweep](https://ibb.co/gWLVko)
The highlighted IP address is the target IP address.
2. Now, after getting the IP address, we will version scan the target by probing all ports so that we don't miss out any running service.
      The command for the same is **_nmap -sV -p- <target-IP>_**
   The image below shows the services running on the target machine along with the version number.
   ![Nmap Version scan](https://ibb.co/ftUjBT)
   There are three services running that are exposed to the outside world. This is our attack surface. Any vulnerability in these three services might give us access to the system. Let's explore the services.
3. X As soon as Web server was spotted, Web browser was pointed to the target-IP to find any web related vulnerabilities. Unfortunately, the webpage only displayed a welcome message saying it works. The third step failed.
3. X SSH service was exposed but we cannot exploit/brute force ssh credentials unless we know the users on the system. 
3. It 