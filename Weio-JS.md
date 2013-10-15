## First steps - WeIO HTML & JS boilerplates
This is html boilerplate for WeIO. Minimal dependencies are jQuery, sockJS and weioApi.

```html
<!DOCTYPE html>
<html lang="en">
<script src="../../../libs/jquery/jquery-2.0.2.min.js"></script>
<script src="../../../libs/sockJS/sockjs-0.3.min.js"></script>
<script src="../../../libs/weio/weioApi.js"></script>

  <head >
    <title>My first Web app</title>
  </head>

  <body>

    <p>Hello world!</p>

  </body>
</html>
```

To test easily these examples create a new JS file (awesomeProject.js) and add line to html file just after other libraries :
```html
<script src="../../../libs/jquery/jquery-2.0.2.min.js"></script>
<script src="../../../libs/sockJS/sockjs-0.3.min.js"></script>
<script src="../../../libs/weio/weioApi.js"></script>

<script src="awesomeProject.js"></script>
```
All examples below are written in awesomeProject.js file. For example this is "Hello world" in JS
```javascript
function onWeioReady() {
 console.log("Hello world");
}
```
***
## onWeioReady()
This function is called when the DOM is fully loaded and websocket to WeIO is fully opened. Main difference between .ready() function from jQuery is that jQuery don't open websockets as they are not part of it's architecture. When using onWeioReady function, websocket communication with WeIO board is guaranteed, otherwise is possible to send messages to server before it fully opens it's websockets. It's recommended to use onWeioReady() instead .ready() from jQuery 
```javascript
function onWeioReady() {
 console.log("DOM is loaded, websocket is opened");
}
```


## digitalWrite(pin, value)
Sets voltage to +3.3V or Ground on corresponding pin. This function takes two parameters : pin number and it's state that can be HIGH = +3.3V or LOW = Ground.

In index.html add one button in the body section
```html
<button type="button" id="myButton">ON</button>
```
In Javascript we can bind one event to this button and then turn one pin HIGH or LOW. Pin 20 is connected to green LED on WeIO board. You will see green LED turning ON and OFF by clicking to button in your interface.
```javascript
// actual state of html button, true - ON, false - OFF
var buttonState = false;

function onWeioReady() {
  $( "#myButton" ).click(function() {
     if (buttonState) {
         digitalWrite(20,HIGH);
         $( "#myButton" ).html("ON");
     } else {
         digitalWrite(20,LOW);
         $( "#myButton" ).html("OFF");
     }
     buttonState = !buttonState;
    });
}
```

However you can make automatic blinking LED with calling setInterval JS function like this

```javascript
var led = false; // false LOW, true HIGH

function onWeioReady() {
  setInterval(function() {
    // Do something every half second
    if (led) 
        digitalWrite(20,HIGH);
    else
        digitalWrite(20,LOW);
    // inverts variable state
    led = !led;
    }, 500);
}
```
***
## digitalRead(pin, callback)
Reads actual voltage on corresponding pin. WeIO inputs are 5V TOLERANT. There are two possible answers : 0 if pin is connected to the Ground or 1 if positive voltage is detected. If only digitalRead function is provided, pin will be in HIGH Z state. See [inputMode(pin,mode)](http://github.com/nodesign/weio/wiki/Weio-GPIO-API-using-UPER-board#inputmodepin-mode) function for more options. 

DigitalRead asks to provide callback function that will be called when WeIO board finish reading state on the pin. Callback function arguments will be populated with dictionary that provides pin number and pin state as information. This example with setInterval pooling is useful to check time to time pin state, if immediate reaction is needed than see attachInterrupt function.
```javascript
function onWeioReady() {
  setInterval(function() {
    // Do something every 100ms
        //pinCallback will be called when data arrives from server
        digitalRead(13, pinCallback);
    }, 100);
}

function pinCallback(pinInput) {
    console.log("Pin number " + String(pinInput.pin) + " is in state " +  String(pinInput.data));
    if (pinInput.data===0) {
        $('body').css('background', 'black');
    } else {
        $('body').css('background', 'white');
    }
}
```
***
## inputMode(pin, mode)
Sets input mode for digitalRead purpose. Available modes are : INPUT_HIGHZ, INPUT_PULLDOWN, INPUT_PULLUP
This function activates pullups, pulldowns or high Z state on declared pins. If inputMode function is not called and digitalRead is performed pin state will be in high Z by default
```javascript
function onWeioReady() {
  // sets pulldown resistor on pin 13
  inputMode(13,INPUT_PULLDOWN);
  
  setInterval(function() {
    // Do something every 100ms
        //pinCallback will be called when data arrives from server
        digitalRead(13, pinCallback);
    }, 100);
}

function pinCallback(pinInput) {
    console.log("Pin number " + String(pinInput.pin) + " is in state " +  String(pinInput.data));
    if (pinInput.data===0) {
        $('body').css('background', 'black');
    } else {
        $('body').css('background', 'white');
    }
}
```
***
## analogRead(pin, callback)
Reads input on specified Analog to Digital Convertor. ADC is available on pins from 25 to 32 Output is 10bits resolution or from 0-1023.

AnalogRead asks to provide callback function that will be called when WeIO board finish reading state on the pin. Callback function arguments will be populated with dictionary that provides pin number and ADC value as information. 
```javascript
function onWeioReady() {
  analogRead(30, analogCallback);  
}

function analogCallback(pinInput) {
    console.log("Pin number " + String(pinInput.pin) + " ADC value " +  String(pinInput.data));
    if (pinInput.data > 512) {
        $('body').css('background', 'black');
    } else {
        $('body').css('background', 'white');
    }
}
```
***
## pwmWrite(pin)
Pulse with modulation is available at 6 pins from 19-24 and has 16bits of precision. By default WeIO sets PWM frequency at 20000ms and 8bit precision or from 0-255. This setup is well situated for driving LED lighting. Precision and frequency can be changed separately by calling additional functions for other uses : setPwmPeriod and setPwmLimit. PWM can also drive two different frequencies on two separate banks of 3 pins. For this feature look functions : setPwmPeriod0, setPwmPeriod1, setPwmLimit0 and setPwmLimit1.
```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach
import time

def setup() :
    attach.process(loop)
    
def loop() :
    weio = WeioGpio()
    while True:
        print "fade in"
        # count from 0 to 255 by 5
        for i in xrange(0,256,5):
            weio.pwmWrite(19,i)
            weio.pwmWrite(20,i)
            weio.pwmWrite(21,i)
            time.sleep(0.03)
        print "fade out"    
        for i in xrange(0,256,5):
            weio.pwmWrite(19,255-i)
            weio.pwmWrite(20,255-i)
            weio.pwmWrite(21,255-i)
            time.sleep(0.03)
```
***
## setPwmPeriod(period)
Overrides default value of 20000ms to set new period value for whole 6 PWM pins. Period value must be superior than 0 and inferior than 65535.
```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach
import time

def setup() :
    attach.process(loop)
    
def loop() :
    weio = WeioGpio()
    weio.setPwmPeriod(10000)
    while True:
        print "fade in"
        # count from 0 to 255 by 5
        for i in xrange(0,256,5):
            weio.pwmWrite(19,i)
            weio.pwmWrite(20,i)
            weio.pwmWrite(21,i)
            time.sleep(0.03)
        print "fade out"    
        for i in xrange(0,256,5):
            weio.pwmWrite(19,255-i)
            weio.pwmWrite(20,255-i)
            weio.pwmWrite(21,255-i)
            time.sleep(0.03)
```
***
## setPwmLimit(limit)
Overrides default limit of 8bits for PWM precision. This value sets PWM counting upper limit and it's expressed as decimal value. This limit will be applied to all 6 PWM pins.
```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach
import time

def setup() :
    attach.process(loop)
    
def loop() :
    weio = WeioGpio()
    weio.setPwmLimit(512)
    while True:
        print "fade in"
        # count from 0 to 512 by 5
        for i in xrange(0,512,5):
            weio.pwmWrite(19,i)
            weio.pwmWrite(20,i)
            weio.pwmWrite(21,i)
            time.sleep(0.03)
        print "fade out"    
        for i in xrange(0,512,5):
            weio.pwmWrite(19,255-i)
            weio.pwmWrite(20,255-i)
            weio.pwmWrite(21,255-i)
            time.sleep(0.03)
```
***
## setPwmPeriod0(period) and setPwmPeriod1(period)
Sets specific period frequencies on two different PWM banks. PWM0 bank refers to pins : 19,20,21 and PWM1 bank refers to pins : 22,23,24. See setPwmPeriod(period) function for more details.
***
## setPwmLimit0(limit) and setPwmLimit1(limit)
Sets specific PWM limit precision on two different PWM banks. PWM0 bank refers to pins : 19,20,21 and PWM1 bank refers to pins : 22,23,24. See setPwmLimit(limit) function for more details.
***
## attachInterrupt(pin, mode, callback) and detachInterrupt(pin)
Attaches signal interrupt on pin and calls given function each time when signal condition is fulfilled. Signal can fire interrupt on these conditions : signal is HIGH, signal is LOW, signal CHANGE, signal RISING and signal FALLING. There can be 8 interruptions declared. If you want to stop interruption on pin call detachInterruption(pin) function.
Callback function that is provided will be filled in option by integer type of signal change that occurred. Use interruptType[iType] to decode integer in human readable format : RISING, FALLING,...

```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach, FALLING, RISING, interruptType
import time

def setup() :
    attach.process(testInterruptions)
    
def testInterruptions():
    weio = WeioGpio()
    
    # attach interruption on pin 15, activate on Falling edge
    # attach interruption on pin 30, activate on Rising edge
    weio.attachInterrupt(15, FALLING, button0)
    weio.attachInterrupt(30, RISING, button1)
    
    # sleep 10 seconds and test during this time
    time.sleep(10)
    
    # detach interrupts
    weio.detachInterrupt(15)
    print ("interrupt on pin 15 detached")
    weio.detachInterrupt(30)
    print ("interrupt on pin 30 detached")
    
# This is attached callback to interrupt
def button0(iType):
    # callback receives "key", integer that can be decoded using
    # inetrruptKey(key) to know if signal was Rising, Falling, etc...
    print "Interruption    0 : " + interruptType[iType]
    
    
def button1(iType):
    # callback receives "key", integer that can be decoded using
    # inetrruptKey(key) to know if signal was Rising, Falling, etc...
    print "Interruption    1 : " + interruptType[iType]```
  
 
   
