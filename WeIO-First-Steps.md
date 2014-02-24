# Power up WeIO
![plug first time](http://www.we-io.net/downloads/doc/img/plugFirstTime.jpg)
First thing to do is to power up WeIO board. There are two ways to bring electricity to the board : using wires from DC transformer (6V-15V) or using micro USB cable. If you want to start fast use micro USB cable and plug the board into your computer. When using wires you can plug them regardless of polarity. Powering up the board will result turning on LED power diode (like on image 2). Wait a few moments while LED AP lit up (image 3). That means that Linux finished boot process, server is started and you board created AP - Access Point WiFi network that will permit you to enter to IDE Web Interface for the first time.
# Connect to WeIO and First Time Setup
![connect first time](http://www.we-io.net/downloads/doc/img/connectFirstTime.jpg)
After WeIO has been plugged to electricity and AP LED diode is lit up it's possible to connect to it's own WiFi. Choose from available networks on your computer "WeIO rescue" (as on the image 1) and type inside your web browser http://weio.local/editor address (a on the image 2). This will prompt you the screen below for the first time configuration. If this address don't work it's possible that you don't have support for Bonjour on your machine. However you can always type http://10.0.0.1/editor and run WeIO. 
![connect first time](http://www.we-io.net/downloads/doc/img/firstTimeSetup.jpg)
Please fill in all fields. After setting up root password two additional services will be created : SSH access and SAMBA access. (note that ssh will be accessible by `ssh root@weio.local` but SAMBA will use `weio` username and the same password as root, these settings can be changed later)
As the default DNS name is weio.local by choosing a new one WeIO will be accessible by somename.local.
Finally choosing correct country will affect WiFi regional settings and channel settings for radio.
![connect first time](http://www.we-io.net/downloads/doc/img/IDE.jpg)
WeIO IDE environnement is now present on the screen. The next thing to do is to connect WeIO to your local WiFi network or so called STA network.
![connect first time](http://www.we-io.net/downloads/doc/img/wifiChoose.jpg)
Feel free to explore WeIO WiFi configurator and try to create your own networks or to connect to existants. Once WeIO connected to Internet it will update it's local time and date, updates will be accessibles and other objects or services on the network can be directly accessed.