CEWL is a custom wordlist generator that comes pre-installed with Kali which crawls websites and creates a custom wordlist from the specified URL. In the lab I used CEWL to create a custom wordlist from the bio pages of 4 different people on the URL. The command I used for this was:
```bash
cewl -d 1 <URL> -w frodo.txt
```
The -d flag is set to one so the command knows to crawl the full page opposed to the shortened version, so the depth was set to 1. The -w flag is so I can save the output of the command into a text file. 

After crawling all the pages I further shortened the list for unique proper nouns that have the possibility of being a password. Then with this shortened list I mangled the wordlist using rsmangler a tool that takes wordlists and mangles them by adding, leet speaking, numbers, years, mix cases, special characters and other items. In this specific lab the password sizes ranged from 9 to 12 characters. The command below is what I used to mangle the short list. 
```bash
rsmangler --file frodosmall.txt -x 12 -m 9 -l -s -e -i -p -u -a --output frodomangled.txt
```
The -x flag is the maximum length (12), -m flag is the minimum length (9), -l flag lowercase the word, -s flag swaps the case of the word, -e flag adds "ed" to the end of the word, -i adds "ing" to the end of the word, -p flag permutates all the words, -u flag uppercases the word and -a flag creates an acronym based on the words entered in order and adds them to a word list. All of the mangled words are then saved into a text file. 

I also used dirb to look for hidden directories on the webserver and found an admin directory which when navigated to promoted me with a login window. This is where I will target the HTTP login. The dirb command I used was:
 ```bash
dirb http://<webserverIP> /usr/share/wordlists/dirb/common.txt -r
```
The -r flag simply turns of recursion.

Now that we have a master list with the words mangled and a login point I can now use Hydra to test all of the possible passwords on the admin sign in popup.

HTTP-AUTH hydra script
```bash
hydra -l frodo -P frodomangled.txt -s 80 -f <webserverIP> http-get /admin/
```
The -P flag is used to tell hydra the passwords are stored within a list, the -s flag allows use to specific a port and the -f flag stops the search once a valid password is found. 

After finding 3 HTTP passwords we had to also find 3 SSH passwords. I again used Hydra to do this. 
```bash
hydra -l bilbo.baggins-P bilbomangled.txt <webserverIP> -t 64 ssh
```

The biggest issue I ran into was how long hydra was taking to complete the password guessing for the SSH guesses. It was taking anywhere from 30 to 40 minutes to complete a list that had ~1,500 entries. The reason for this was that in my command I was using a thread count of 4 which was entirely to small. I was unaware but after reading a few threads I figured out I could increase the thread count to 64 which greatly improved the process speed from 40 minutes to about 5 minutes which made it much easier to cycle through the different possible passwords!

Brute forcing the http web logins was much quicker than the SSH ones because the tear-down sessions after 3 failed logins which made the process of password guessing take longer even when the thread count was set to 64. 