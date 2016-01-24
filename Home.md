Welcome to the Pulse-Sensor-ESP8266-ADC0 wiki!

This will allow the use of a pulse sensor to measure, store and act on the results from the device.
The device should be powered by 3.3v (ESP Vcc).
The ESP8266 ADC has a 1V Peak to Peak Max, a Voltage divider is required.
The Signal pin should be connected to ADC0 via a 2.2K, place a 1K from the ADC0 pin to GND.


The addition of an OLED display and/or MPU6050.
The device capability can be expanded by adding a display to liberate this from the need for a PC.
Using a 0.96" Micro OLED on pins 4+5 allow the BPM amongst other things to be displayed.
The addition of an MPU6050 will allow this to detect "Free-fall" and generate a hardware interrupt on the detection of a person falling.
The example shows the output to Twitter of Heart rate, IBI, Body Temp and attitude angle.