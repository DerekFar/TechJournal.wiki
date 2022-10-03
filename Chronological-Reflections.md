## [Lab 5.1: Password Guessing](https://github.com/DerekFar/TechJournal/wiki/Lab-5.1:-Password-Guessing) Reflection


## [Activity 4.1 Exploiting Cupcake](https://github.com/DerekFar/TechJournal/wiki/Activity-4.1---Exploiting-Cupcake) Reflection
I found this activity to be very enjoyable because it is something I have never done before. I have never exploited or even looked for vulnerabilities in a system before so it was interesting to see how it is done. Now clearly this system was pretty easy to infiltrate but it was a nice exercise to get my feet wet in what this class has to offer. Searchsploit was a useful tool to narrow down the different types of attacks possible however if I did this by myself I would find it extremely difficult to know which exploits are possible and how to use them. I know you look for a local exploit but can you choose any one that is local? Will they all work in the same way as the 'Dirty COW' one we used?  
## [Activity 3.1 - DNS Enumeration](https://github.com/DerekFar/TechJournal/wiki/Class-Activity-3.1---DNS-Enumeration) Reflection

This class activity took a lot of time to get going mostly due to the [updated port scanner script](https://github.com/DerekFar/TechJournal/blob/master/portscanner2.sh) we had to write. My bash skills are not very great so its takes me awhile to get a hang of how the language works. The biggest struggle was getting the loop to work to run through hosts 1 through 254. It ended up being much easier in the end but its something I know how to do now! It was very challenging to parse through and get the correct outputs for the final two deliverables but google helped me out a ton in the end. Using grep went from being super easy to now being difficult because the level of parsing required is increasing. I am getting used to the grep flags like -e which searches for patterns (i.e. something that looks like an IP) and -v which shows all results that dont contain that specific letter/phrase. 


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
