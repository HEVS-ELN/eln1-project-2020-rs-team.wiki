Next week will be the last one, we have to wrap this up.

Let's process our data. The output is on a scale from 0 to 9, with 0 soaking wet and 9 desert dry. Here are the results for our 5 data samples.

![output img](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/output.png)

Color scale is on the right side. They are ranging from very dry to very wet (only 5 datapoints are displayed here, as rectangles, one for each data sample set).

Work continues on Altium, we don't know yet if we will finish this week.

## Measure procedure
* square wave generation : frequency = 2khz, time until stable = 50ms
* ADC acquisition : frequency = 100khz, 2 signals, 4000 measures, measure time = 80ms

![measure strategy](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/measure_strategy.png)

## Data Transfer
To transfer the data we would ideally wake up on BLE notification from the mobile device, but, as it is the Holy Grail of low consumption, it is impossible yet. So we have to settle for a set check interval.

![send strategy](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/send_strategy.png)

## Power Consumption

![power consumption](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/conso_roundup.png)


