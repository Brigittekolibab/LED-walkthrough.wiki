1.Project objective.

The objective of this project is to successfully set up tusecurewireless for your raspberry Pi. You will expect to see the IP address, and you should able to type the username and the password.

2.Components.

-Serial to USB cable

-Raspberry Pi

-SD card

Software:

Windows XP or Mac OS PL2303 drivers (www.adafriut.com/product/954)

3.Setup procedure.

Setting up tusecurewireless for your raspberry Pi:

-The first step is go to www.adafriut.com/product/954, 

-download driver, which is called MacOS PL2303 drivers. 

-Then, click on the black apple, so you can check your Mac machine system that makes sure you have 10.9 to 10.11. 

-Once you click on this file that in your folder, you will see the PKG file, and double click this file.

-The next step is you need to do administration password allow the system to install the software and do the installation that you have to restart the machine. 

-After that, it shows that registering updated components that take a little while. For check whether your driver is installed correctly, you can plug the USB driver into the port on your Mac machine and you can click the black apple and then click on about this Mac. 

-Next, click the system report, and click the USB on the hardware section. 
You will see a category of USB 2.0, which means you have successfully installed the drivers for USB to serial cable. 

The next thing you need to do is to make sure you do the connection correctly:
that red wire connect the first peg, black wire connect with the third peg, white wire connect with the fourth peg, and green wire connect with the fifth peg. After this is set up, connect your raspberry pi to your computer.

 Then, type terminal in the search window, type “screen /dev/cu.”, and click return. Typing “screen /dev/cu.usbserial 115200”, and hit on return twice. Finally, the username is Pi, and the password is raspberry. 

Secondly, after log in the raspberry pi, you need get into the Wi-Fi configurations that you can type “CD /etc/wp”, and hit on return to auto completion. 
Click on return again, you will be able to see the entire file. 
Next, open a new terminal window that looks to be colorful. Then type “sudo nano wpa” at the previous terminal window, hit on return twice, and you will see the SSID and the passcode at the top, which is you use to connect home wireless.
 For temple network, you can see the SSID of securewireless at the bottom. However, the password is hashed, so the command to create hash is very simple that on the new terminal window, you need type “echo –n password | iconv –t UTF-16LE | openssl md4”, and hit on return. 
Then, you will see the hash, and what you need to do is copy paste into your configuration file.
The next step is change your tuid according to your tu access net. 
Once you get this, then you will do control X and click yes to save this file for this particular one.
After you have done that, you will do “sudo reboot”, and hit on return.
If you do this correctly, you should be able to see the new IP address, and type pi as login name, raspberry as the password. Now, you will getting in, then just type “ifconfig”, and hit on return. Finally, you are successfully set up tusecurewireless for your raspberry Pi.

4.Summary.

To sum up, the objective of this project is to successfully set up tusecurewireless for your raspberry Pi. Also, this progress is a little bit completed that you need to type many code, so you need to type it carefully. If you type code in wrong way, the raspberry pi will not connect to tusecurewireless successfully.   
