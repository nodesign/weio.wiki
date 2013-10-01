## digitalWrite(pin, value)
Sets voltage to +3.3V or Ground on corresponding pin. This function takes two parameters : pin number and it's state that can be HIGH = +3.3V or LOW = Ground.
```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach, HIGH, LOW
import time

def setup() :
    attach.process(blinky)

def blinky() :
    
    cadence = 0.1
    weio = WeioGpio()
    while True:
        weio.digitalWrite(20, HIGH)
        time.sleep(cadence)
        weio.digitalWrite(20, LOW)
        time.sleep(cadence)
```
***
## digitalRead(pin)
Reads actual voltage on corresponding pin. There are two possible answers : 0 if pin is connected to the Ground or 1 if positive voltage is detected. If only digitalRead function is provided, pin will be in HIGH Z state. See [inputMode(pin,mode)](https://github.com/nodesign/weio/wiki/Weio-GPIO-API-using-UPER-board#inputmodepin-mode) function for more options. 
```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach
import time

def setup() :
    attach.process(loop)
    
def loop() :
    weio = WeioGpio()
    cadence = 0.1
    while True:
        val =  weio.digitalRead(13)
        print (val)
        time.sleep(cadence)
```
***
## inputMode(pin, mode)
Sets input mode for digitalRead purpose. Available modes are : INPUT_HIGHZ, INPUT_PULLDOWN, INPUT_PULLUP
This function activates pullups, pulldowns or high Z state on declared pins. If inputMode function is not called and digitalRead is performed pin state will be in high Z by default
```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach, INPUT_PULLDOWN
import time

def setup() :
    attach.process(loop)
    
def loop() :
    weio = WeioGpio()
    cadence = 0.1
    weio.inputMode(13,INPUT_PULLDOWN)
    while True:
        val =  weio.digitalRead(13)
        print (val)
        time.sleep(cadence)
```
## analogRead(pin)
Reads input on specified Analog to Digital Convertor. ADC is available on pins from 25 to 32 Output is 10bits resolution or from 0-1023
```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach
import time

def setup() :
    attach.process(loop)
    
def loop() :
    weio = WeioGpio()
    cadence = 0.1
    while True:
        val = weio.analogRead(30)
        print val
        time.sleep(cadence)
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

   
