## digitalWrite(pin, value)
Sets voltage to +3.3V or Ground on corresponding pin. This function takes two parameters : pin number and it's state that can be HIGH = +3.3V or LOW = Ground.
```python
from weioLib.weioGpio import WeioGpio
from weioLib.weioUserApi import attach, OUTPUT, INPUT, HIGH, LOW

import time

def setup() :
    attach.process(blinky)

def blinky() :
    
    cadence = 0.1
    weio = WeioGpio()
    while True:
        print "HIGH"
        weio.digitalWrite(20, HIGH)
        weio.digitalWrite(0, HIGH)
        weio.digitalWrite(3, HIGH)
        time.sleep(cadence)
        print "LOW"
        weio.digitalWrite(20, LOW)
        weio.digitalWrite(0, LOW)
        weio.digitalWrite(3, LOW)
        time.sleep(cadence)
```