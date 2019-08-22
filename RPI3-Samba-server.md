Installation:

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install samba `

`sudo mkdir -m 1777 /share`

`sudo nano /etc/samba/smb.conf`

Add

    [New Share]
      comment = A new share
      path = /home/pi/share
      browseable = yes
      read only = no
      guest ok = no
      valid users = pi

Save&exit

`sudo smbpasswd -a pi`

`sudo apt install samba-client cifs-utils`

`systemctl restart smbd`

Open your Windows file browser and navigate to the Network section. You'll see your server listed there, and below that, the share that you just set up.

***
References:

https://www.raspberrypi.org/magpi/samba-file-server/

https://linuxconfig.org/how-to-set-up-a-samba-server-on-debian-10-buster
