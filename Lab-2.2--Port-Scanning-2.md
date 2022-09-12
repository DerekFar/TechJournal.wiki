In this lab I setup RDP on a Windows 10 box using the command below 
```cmd
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
```
I then went onto my kali box and used the command below. The -sV flag tells us what version the port is.
```bash
sudo nmap 10.0.17.xxx -sV -p 3389 
```
to ensure the rdp tcp port (3389) was open. I used Remmina to RDP into the Windows box from the Kali VM. 
The -A flag is used to derive more information on the host and exposed service, however its important to note that the OS detection is not very good!
```bash
sudo nmap 10.0.17.xxx -A -p 3389 
```
I then opened more ports on the Windows machine by turning on network & printing discovery. After doing so the nmap scan showed more open ports like 139 which is for file/printer discovery