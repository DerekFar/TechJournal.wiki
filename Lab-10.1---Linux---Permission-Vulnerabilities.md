Octal permissions

4 - Read (R)

2 - Write (W)

1 - Execute (X)

To change group and owner of file use command similar to following, where effective_user is file name
```bash
sudo chown root effective_user
sudo chgrp root effective_user
```

To find all SUID programs on kali 
```bash
find / -perm -u=s -type f 2>/dev/null
```

To find the hidden SUID program on rocky I used this command
```bash
find / -perm -u=s -type f 2>/dev/null
```

How to create world writeable file
```bash
sudo nano /etc/test.txt 
sudo chmod o+w /etc/test.txt
```

How to find world writable file 
```bash
find /etc -perm -o+w -name *.txt 2>/dev/null
```

To find world writeable hidden file on rocky
```bash
find / -type -f -writable 2>/dev/null | grep -v /proc | grep -v /sys
```

The grep are used to filter out results from the proc and sys directories. 

2>/dev/null hides all errors and does not display them into the command line. 

