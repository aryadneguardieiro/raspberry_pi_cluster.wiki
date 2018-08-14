In this initial setup we will install the Raspbian OS to the raspberrypi, install docker, kubeadm, and change some network settings.

1. Install on the raspberrypi the raspbian version: Raspbian Stretch Lite ([from here](https://www.raspberrypi.org/downloads/raspbian/)). You can use [Etcher](https://etcher.io/) to do it. 

2. After burn the OS to the SD card, create a file called ssh on the /boot directory. It will allow us to connect to the raspberrypi over ssh.

3. Connect the raspberrypi to the local network.

4. Access the raspberrypi using ssh, user pi and password _raspberry_  (you may need to run `ssh-keygen -f "/home/aryadne/.ssh/known_hosts" -R raspberrypi.local` if you have use ssh this way with another raspberrypi before):

    `$ ssh pi@raspberrypi.local`
   
5. Create the [makepi.sh](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/raspberrypi-configuration-files/makepi.sh) file using nano:

    `$ nano makepi.sh`

6. Copy and past the content from the file: raspberry_pi_cluster/makepi.sh to the makepi.sh created before.

7. Run the file using sh using the parameters: hostname, static ip, gateway ip, and password. Ex.: 

    `$ sh makepi.sh cloud10 192.168.0.10 192.168.0.1 yourPassword`

    What this scrip is going to do is: first configure proxy for UFU. Then, it will install docker and kubeadm, and change the password. After this, it will reboot to finish the network configuration. After this, **the raspberry can be accessed using ssh only on the network configured before**. Before it run the network configuration you can log into the raspberrypi with ssh and the new password and follow along the process with the log.txt file:

    `$ ssh pi@raspberrypi.local` _(new password)_

    `$ tail -f log.txt`

8. After the reboots, if you can not reach the raspberrypi using the ssh like before, it probably has finished to be configured. Now, you can only access it in a networking using the same configuration. 