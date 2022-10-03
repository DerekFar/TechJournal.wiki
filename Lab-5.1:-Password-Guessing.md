CEWL is a custom wordlist generator that comes pre-installed with Kali which crawls websites and creates a custom wordlist from the specified URL. In the lab I used CEWL to create a custom wordlist from the bio pages of 4 different people on the URL. The command I used for this was:
```bash
cewl -d 1 <URL> -w frodo.txt
```
The -d flag is set to one so the command knows to crawl the full page opposed to the shortened version, so the depth was set to 1. The -w flag is so I can save the output of the command into a text file. 

After crawling all the pages I further shortened the list for unique proper nouns that have the possibility of being a password. Then with this shortened list I mangled the wordlist using rsmangler a tool that takes wordlists and mangles them by adding, leet speaking, numbers, years, mix cases, special characters and other items. In this specific lab the password sizes ranged from 9 to 12 characters. 
```bash
rsmangler --file frodosmall.txt -x 12 -m 9 -l -s -e -i -p -u -a --output frodomangled.txt
```

HTTP-AUTH
```bash
hydra -l frodo -P frodomangled.txt -s 80 -f 10.0.5.21 http-get /admin/
```

The biggest issue I ran into was how long hydra was taking to complete the password guessing for the SSH guesses. It was taking anywhere from 30 to 40 minutes to complete a list that had ~1,500 entries. The reason for this was that in my command I was using a thread count of 4 which was entirely to small. I was unaware but after reading a few threads I figured out I could increase the thread count to 64 which greatly improved the process speed from 40 minutes to about 5 minutes which made it much easier to cycle through the different possible passwords!

Brute forcing the http web logins was much quicker than the SSH ones because the tear-down sessions after 3 failed logins which made the process of password guessing take longer even when the thread count was set to 64. 