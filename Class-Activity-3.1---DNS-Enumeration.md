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

https://www.putorius.net/grep-an-ip-address-from-a-file.html#:~:text=In%20Linux%20you%20can%20use,as%20a%20extended%20regular%20expression.