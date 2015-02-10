# Hardware fixes
## on development hardware to be compatible to HW_VERSION 10
### Temperature Measure Low Pass
add a ```1k``` resistor **TODO more details**

### Capacitor to AREF
add ```100nF``` between AREF and GND. The pins at the ATmega328 are 20 and 21. A 0402 capacitor has the size to fit on the controler pins.