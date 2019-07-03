**1. Install vscode**

**2. Install "Remote development" extension**

**3. Start sshd from the bash**

***

**0. sudo nano /etc/ssh/sshd_config**

change PasswordAuthentication no to PasswordAuthentication yes

sudo /usr/bin/ssh-keygen -A

sudo service ssh restart

**1. From bash start sshd**

sudo service ssh --full-restart

***

1. Go to /var/www/html and create there a symbolic link to a Windows folder:

cd /var/www/html

ln -sf /mnt/c/temp mod_harbour_examples

2. From the Windows browser go to localhost/mod_harbour_examples
