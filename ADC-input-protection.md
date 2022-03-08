Because the stages, which create the input for the ADC run partially at 24V, a solid input protection is needed. Otherwise the input might get destroyed.

### First Version
using a 1kOhm + 3V3 Zener diode in series.

This causes a strange behaviour in current measured by the Flow Meter itself. Also the voltage shows the same behaviour.

![](https://user-images.githubusercontent.com/16520698/157171519-6bdc3b5d-a85b-4edf-a350-d1723016bff8.png)

### Reason for this behaviour
The 3V3 Zener diode has some significant current before the voltage reaches 3V. 

![](https://github.com/JochiSt/OpenFlowMeter/blob/main/software/measurements/3V3_zener_voltage_current.png)

By this, it forms a voltage depended voltage divider, which causes the observed behaviour.

### Solution
Removing the 3V3 Zener diode and increasing the resistor to 56k. This is a bit more dangerous regarding ADC input protection, but on the other hand the non linearity is gone.

![](https://user-images.githubusercontent.com/16520698/157302441-33eee97e-1005-4eea-aac0-43679bf4f0f9.png)