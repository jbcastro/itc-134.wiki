Container

ps aux

cd / (gets you to root)

la -la    



sudo adduser littlegod2



Permissions

drwxr-xr-x


cd /tmp

touch somefile

ls-l

chmod 666 somefile

ls -l

sudo addgroup littleusers

sudo addgroup -u test

sudo usermod -a -G littleusers ubuntu

sudo usermod -a -G littleusers littlegod2

groups littlegod2

groups ubuntu


Change Owner for somefile from ubuntu to littleusers

sudo chown ubuntu:littleusers somefile

ls -l

Change read/write from everyone to just owner and littleusers

chmod 660 somefile


Permissions-calculator.org or just google it




ping google.com

ctrl+c

apt-get update

apt install traceroute

df -h

Memory related problem = top

who  == to see what's running, only works not in a container

https://files.fosswire.com/2007/08/fwunixref.pdf