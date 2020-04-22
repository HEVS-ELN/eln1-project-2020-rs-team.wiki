We then want to reamp the signal for our GPIO, so we add another opamp before the GPIO.

We now have to balance the signal, because it's between [-Vref ; Vbatt - Vref] which is asymmetrical. So we add the right capacitor in series with the input signal.