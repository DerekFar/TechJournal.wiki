First you need to restart the machine and press space bar while the system is loading back up which will bring up a screen with two options. Either "Kali GNU/Linux" or "Advanced options for Kali GNU/Linux" select the first option by pressing 'e'. While in the new file click shift to allow editing, locate the line which starts with "linux" and go the end of that line which should end in "quiet splash" and add "single init=/bin/bash". Then do ctrl + X to save and quit the changes just made.

Now you will be in a cmd and the first step is mounting the root directory from read only to read/write. You do this with the command:
```bash
mount -rw -o remount /
```
Now you can use the passwd command to update the password to access and break into a machine. 