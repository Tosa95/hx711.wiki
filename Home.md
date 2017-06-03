# HX711 on Raspberry Pi

Welcome to the wiki of the HX711 on Raspberry Pi library.
The reasons for which this project started is that I didn't find an already written and good enough library for this purpose.

The goals are the following (ordered by relevance):
1. Have good data readings from the sensor with nearly 0% of CPU usage.
2. Python porting
3. Have an easy way to calibrate the sensor ([Future] deal with non-linearities)
4. Be sure that the code works on every Raspberry Pi. Testers are well accepted ;)
5. Capability of averaging on arbitrary number of samples with low overhead
6. [Future, maybe] Add support for external temperature sensor so we can adjust readings using also thermal data (you know, resistors are affected by heating...)

## Where we are now

The base module has been written. WiringPi interrupts were used to reach goal 1.

Python porting is now at 100% of functionalities, at least of master branch.

A python script (calibrate.py) has been written in order to have a rather good calibration of the sensor. Heating and non-linearities has not taken in account.

For Pi compatibility, the results are the following:
* Works well on Rpi2. No bad samples passes through the time filter.
* Bad news for Rpi0W: surprisingly, the bad samples filter does not work on that device, or the difference in the hardware configuration used for testing are not giving us way to see where problems are hiding. On the filter-averaging-tare branch a new filter has been used, but it involves buffering and averaging over some samples, so a delay is added.
* No other Rpi has been tested as of now, but I guess that it should work pretty good on the Rpi 3. Not sure on Rpi 1 because it has an hardware really similar to the zero.

Now we have no support for secondary channel on HX711 module nor for more than one module. I do not need these features, so probably I won't implement them (at least multiple module, the secondary channel is easy to add). If you want to contribute I'll add you to contributors.

Adding usage examples asap.
