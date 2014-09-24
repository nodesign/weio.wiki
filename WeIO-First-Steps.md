# Power up WeIO
![plug first time](http://www.we-io.net/downloads/doc/img/plugFirstTime.jpg)
First thing to do is to power up WeIO board. There are two ways to bring electricity to the board : using wires from DC transformer (5V only) or using micro USB cable. If you want to start fast use micro USB cable and plug the board into your computer. When using wires make attention to plug them with correct polarity. Powering up the board will result turning on LED power diode. Wait a few moments (about 1 minute) while LED AP stay steady. That means that Linux finished boot process, server is started and you board created AP - Access Point WiFi network that will permit you to enter to IDE Web Interface for the first time.

# Connect to WeIO and First Time Setup
![connect first time](http://www.we-io.net/downloads/doc/img/connectFirstTime.jpg)
After WeIO has been plugged to electricity and AP LED diode is lit up it's possible to connect to it's own WiFi. Choose from available networks on your computer "WeIO rescue" and type inside your web browser http://weio.local:8080 address. This will prompt you the signup screen. If this address don't work it's possible that you don't have support for Bonjour on your machine. However you can always type http://10.0.0.1:8080 and get in WeIO. If this problem persists, just click on the button "Soft Reset" on the board.
![connect first time](http://www.we-io.net/downloads/doc/img/firstTimeSetup.jpg)
Please fill in all fields. After setting up root password two additional services will be created : SSH access and SAMBA access. (note that ssh will be accessible by `ssh root@weio.local` but SAMBA will use `weio` username and the same password as root, these settings can be changed later)
As the default DNS name is weio.local by choosing a new one WeIO will be accessible by somename.local.
Finally choosing correct country will affect WiFi regional settings and channel settings for radio.
![connect first time](http://www.we-io.net/downloads/doc/img/IDE.jpg)
WeIO IDE environnement is now present on the screen. The next thing to do is to connect WeIO to your local WiFi network or so called STA network.
![connect first time](http://www.we-io.net/downloads/doc/img/wifiChoose.jpg)
Feel free to explore WeIO WiFi configurator and try to create your own networks or to connect to existants. Once WeIO connected to Internet it will update it's local time and date, updates will be accessibles and other objects or services on the network can be directly accessed.
# Hello World, Python with WeIO”
This example shows how to blink white light (by turning on RED, GREEN and BLUE LEDs at the same time). This is usual hello world program for electronics as they don't have screen to write "hello world".
Create new project in WeIO IDE
//////PHOTO//////
In files tree you there are “main.py” and “index.html” files. As this exemple covers only Python language we will be interested in writing our example in main.py file. Click to open main.py
////PHOTO////
main.py is already created with a minimum code to start the programmation. Here is this code:
```python
from weioLib.weioIO import *  ###weio library###
from weioLib.weioUserApi import attach ###weio library###

def setup():
    attach.process(myProcess)
    
def myProcess(): ###myProcess is call by setup function###
    print("Hello world")
```
This exemple show how to blink the LED on the board.The syntax of the function to do this is digitalWrite(PIN,Value). It's possible to have white color with control blue, green and red color on the LED.
The pins 18,19 and 20 is directly connect with LED on the board.
In the programme, "while True" allows to loop and delay allows to break during the time set in millisecond. 
```python
from weioLib.weioIO import *
from weioLib.weioUserApi import attach

def setup():
    attach.process(myProcess)
    
def myProcess():
    while True:
	    digitalWrite(18,0)
	    digitalWrite(19,0)
	    digitalWrite(20,0)
	    delay(1000)
	    digitalWrite(18,1)
	    digitalWrite(19,1)
	    digitalWrite(20,1)
            delay(1000)
```
/////PHOTO/////

# My first project in Javascript with WeIO”
We will see, how to create our first project. You need to create a new project on WeIo IDE environnement. Choose the name of your project, for exemple “LEDJAVASCRIPT”, select to stock this project in FLASH flies. Now your are created your second project, you can see tow different files “main.py” and “index.html”. On this exemple, we will write only in index.html file. You can clicks on this file to open and write inside.
We will create a script in javascript to command the LED on the board. For this we need onWeioReady function, setInterval function and digitalWrite function. The syntax it’s HTML and Javascript. 
onWeioReady function is called when the DOM is fully loaded and websocket to WeIO is fully opened. Main difference between .ready() function from jQuery is that jQuery don't open websockets as they are not part of it's architecture. When using onWeioReady function, websocket communication with WeIO board is guaranteed, otherwise is possible to send messages to server before it fully opens it's websockets. setInterval function do something every 1000ms on our exemple. the syntax is :
```html  
<!DOCTYPE html>
<script data-main="www/libs/weioLibs" src="www/libs/require.js"></script>
<html lang="en">
    
  <head >
    <title>My first Web app</title>
    
    <script>
        var led = 0;
        function onWeioReady() {
            setInterval(function() {
                digitalWrite(20,led);
                if(led==0){
                    led = 1;
                }
                else{
                    led=0;
                }
                }, 1000);
        }
    </script>
  </head>

  <body>

    <p>Hello world!</p>

  </body>
</html>
```

This algorithm switch on and switch off the blue LED every 1s. Look the picture to correctly implement this algorithm on index.html.
////PHOTO//////
After click on the play button. You can open a html page with http://weio.local/ address or you can also visualise if you click on the button Preview.
/////PHOTO/////