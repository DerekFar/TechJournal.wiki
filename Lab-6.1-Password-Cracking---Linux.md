

•	Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program.Find a good reference that relates the code in the shadow file ($6$ or other) to the algorithm.  Link to that.

To grab password hashes on unix systems the password hashes are stored in the /etc/shadow location. You can use cat to read the /etc/shadow location and save those to a file. Also cat the /etc/passwd file and save to a file which will be saved for later.

Below is what the format of a shadow file hash looks like
```bash
smithj:$hashnumber$password:1304:0:9999:7:::
```
smithj -- username

hashnumber -- will always be between two $ signs and will signal to the user which encryption method is being used.
$1$ -- MD5 

$2$ -- Blowfish 

$5$ -- SHA256

$6$ -- SHA512 

After the encryption type is the hashed password. 

After the colon it signals the end of the password and the date of the last password change expressed as the number of days since Jan 1, 1970. 

The next field is the minimum dats required between passwords changes

The next field is the maximum number of days the password is valid before needing to be changed

For more information about the format of the etc/shadow file see these resources:

[Resource 1](https://linuxize.com/post/etc-shadow-file/)
[Resource 2](https://www.cyberciti.biz/faq/understanding-etcshadow-file/)

Unshadow is used to combine the /etc/passwd and the /etc/shadow files to make them readable and useable for john the ripper. It is a simple step but a necessary one! The command is very simple:
```bash
unshadow passwrd.txt shadow.txt
```

Cracking passwords is very hardware dependent so its important that when using tools like JtR and hashcat to be using a beefy machine so you arent waiting an eternity for results.

After running the unshadow command, you will have a unshadow.txt file needed for using JtR. JtR is a free and open sourced unix based password cracking software tool. The command used to run john the ripper is below:
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt unshadow.txt
```

We also used hashcat in this lab which is similar to john the ripper but arguably recognized as being better than JtR by many professionals.The syntax used for hashcat was: 
```bash
hashcat -m 1800 -a -o cracked.txt unshadowed.txt small.txt
``` 
The -m flag indicates the method/algorithm that is being produced the hash in this case 1800 represents SHA512. The cracked.txt is the file where the results of the cracking will be saved while the unshadowed.txt is the same file from above and the small.txt is the word list that is being used to test password combinations. 

With hashcat it is very important to indicate the correct value of the -m field.
For example SHA256 $5$ uses a value of 7400

SHA512 $6$ uses 1800 

bcyrpt/blowfish $2$ uses 3200

MD5 $1$ uses 500
Below is a resource for hashcat algorithm field:
  
[hashcat manual ](https://hashcat.net/wiki/doku.php?id=hashcat)

John the ripper will try to guess which hash is being used but to increases the chances of success it is always best to specify which hash type is being used. This is done by using the --format flag 
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt unshadow.txt --format=md5crypt
```
for example, other format options are: bcrypt, dummy, LM, AFS

Read more about the JtR format options here:
[format JtR](https://www.openwall.com/john/doc/OPTIONS.shtml#:~:text=As%20of%20John%20the%20Ripper,%22%2D%2Dmake%2Dcharset%22.) 