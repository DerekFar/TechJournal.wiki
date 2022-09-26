The first script we created in this lab was an updated version of the [port scanner](https://github.com/DerekFar/TechJournal/blob/master/portscanner.sh) we created in last weeks lab. We then pushed all of our previous scripts to git through the terminal with the following commands:
```bash
git init -b master
git add . && git commit -m "Description"
git add . 
git commit -m "Description"
```
Then go to github and get the SSH key and copy the URL and follow the commands:
```bash
git remote add origin  <REMOTE_URL> 
git remote -v
git push origin master
```
Now it is easy for me to upload my source code directly to github in just a few commands!

I also created a [DNS resolver shell script](https://github.com/DerekFar/TechJournal/blob/master/dns-resolver.sh) that takes a network prefix and a DNS server in which to do a nslookup in a /24 network. 

Next I used nmap to find my DNS servers while also skipping host discovery, greping the output to save into a file, scanning only for a single port and only listing unique IP addresses that respond to the DNS lookup. The command I came up with was:
```bash
sudo nmap -Pn --open -p53 10.0.5.0-254 -oG dns-servers2.txt
```
The -Pn flag skips host discovery and the -oG flag saves the grepable output to a file!

The last part of this lab was pretty difficult where I had to parse a text file with information from the zone transfer we did prior to pull just the hostname and IP address from the text file. I accomplished this by using grep and awk. This [article](https://www.putorius.net/grep-an-ip-address-from-a-file.html#:~:text=In%20Linux%20you%20can%20use,as%20a%20extended%20regular%20expression.) was extremely helpful in pulling out the IP address. 