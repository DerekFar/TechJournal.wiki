## [Lab 6.1 Password Cracking Linux](https://github.com/DerekFar/TechJournal/wiki/Lab-6.1-Password-Cracking---Linux) Reflection 
Reflect on this lab and any challenges or areas you are not clear on.  What do you think about password generators and managers now?
## [Lab 5.1: Password Guessing](https://github.com/DerekFar/TechJournal/wiki/Lab-5.1:-Password-Guessing) Reflection
First off, it took me a long time to get the SSH passwords. My biggest issue with the SSH passwords was that I had the thread count set to 4 for hours which made it take 30-40 minutes just to test 3-4 different mangled words. I finally figured out to up this to 64 so it would only take a fraction of the time which was super nice because I was getting frustrated and having no luck in getting the passwords and it was demotivating to having to wait 30 minutes to try a new set of passwords just for none of them to work! 

I believe a do a pretty good job at making my own passwords hard to guess. My passwords are obscure and typically I use randomly generated passwords from LastPass which are very long and hard to crack. Frankly I do have a few accounts which share a similar password because they are accounts which I need to access on multiple mediums so it makes it difficult to have a differing password for these sorts of accounts in my opinion. Especially when the password manager I use LastPass doesn't have cross compatibility anymore so I can only store my passwords on my computer and not my phone, unless I pay for the service. I should look into getting a different password manager because LastPass recently changed to this system and it makes it very hard to know your passwords on your phone for example. I did check if the password I use across multiple accounts was in the rockyou list and it wasnt! I can improve my password tradecraft by using unique passwords across all of my accounts. That will require me migrating to a new password manager that allows access from both computer and phone because I cannot possibly remember 50 unique passwords! Currently I am doing well with using a password manager, using complex passwords and not using passwords that are very simple to guess. I try to use my password manager whenever possible!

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
