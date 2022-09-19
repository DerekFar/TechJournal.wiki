## [Activity 3.1 - DNS Enumeration](https://github.com/DerekFar/TechJournal/wiki/Class-Activity-3.1---DNS-Enumeration) Reflection

## [Lab 2.2 - Port Scanning 2](https://github.com/DerekFar/TechJournal/wiki/Lab-2.2--Port-Scanning-2) Reflection 

I had a little trouble downloading Remmina because I thought it would be a simple sudo apt install command but it wasn't. I needed to go to the official site and check the Ubuntu instructions:
```bash
sudo apt-add-repository ppa:remmina-ppa-team/remmina-next
sudo apt update
sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret
```
To look at specific ports with nmap use -p135,111,222,etc
To look at a range of ports with nmap use -p1-6000  

## [Activity 2.1 - Host Discovery](https://github.com/DerekFar/TechJournal/wiki/Activity-2.1-Host-Discovery) Reflection 

This lab was a struggle for me especially deliverable 2 where we had to write the first one liner for a port scanner. I struggled because I was pretty rusty with bash but by the end of the lab I was feeling much more comfortable with it and starting to feel good. It took me a while to figure out how to pull out just the IPs but I did get it in the end by using cut and tr. I found the one liner with fping was much easier than the classic ping one.
