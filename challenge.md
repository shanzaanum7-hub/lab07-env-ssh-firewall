# Challenge answers

## Job 1
Commands: printenv | grep PATH, printenv | grep LANG, printenv | grep PWD
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/shanzaanum7-hub
LANG=en_US.UTF-8
PWD=/home/shanzaanum7-hub/lab07-env-ssh-firewall

## Job 2
Commands: export STUDENT_NAME, export STUDENT_ROLL_NUMBER, export STUDENT_SEMESTER, printenv | grep '^STUDENT_'
After logout and login the grep printed nothing, so the variables were temporary.

## Job 3
Added the three export lines to ~/.bashrc, then source ~/.bashrc. After a new login, printenv | grep '^STUDENT_' still shows all three.

## Job 4
Backup: sudo cp /etc/ufw/before.rules ~/before.rules.backup
Block: changed ACCEPT to DROP on the first echo-request line, then sudo ufw reload. ping -n 4 gave Request timed out.
Undo: changed DROP back to ACCEPT, sudo ufw reload. ping works again (4/4 replies).
