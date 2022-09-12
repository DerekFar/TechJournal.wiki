In this lab I enumerated the hosts in a target network 10.0.5.0/24 using various techniques beginning with "living off the land (LOFL) techniques" and then by adding tools to the mix (nmap,fping).

Collaborated with classmates to create a one liner to ping IPs in the range of 10.0.5.2 to 10.0.5.50 and output a list of reachable/"up" hosts into a file called sweep.txt
```bash
for ip in $(seq 2 50); do ping -c 1 -w 0.3 10.0.5.$ip | cut -d " " -f 4 | tr -d ":" | tee -a sweep.txt; done
```
Also created a script utilizing fping to do the same thing as above and save the results into a file called sweep2.txt
```bash
sudo fping -s -g 10.0.5.2 10.0.5.50 -r 1 | grep "is alive" | tr -d "is alive" >> sweep2.txt 
```

Ping and fping requests use ICMP protocol while nmap uses port 80 and 443 which is HTTP and HTTPS protocols respectfully 

Finally we created another script utilizing nmap for the purpose of port scanning which has the same use case as the previous two scripts
```bash
sudo nmap -n -vv -sn 10.0.5.2-50 -oG | awk '/Up$/{print $2}' > sweep3.txt
```
