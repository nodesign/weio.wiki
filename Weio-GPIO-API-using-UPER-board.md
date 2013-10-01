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
Reads actual voltage on corresponding pin. There are two possible answers : 0 if pin is connected to the Ground or 1 if positive voltage is detected. If only digitalRead function is provided, pin will be in HIGH Z state. See inputMode(pin, mode) function for more options. 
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