The challenge in decoding the DCF77 is simple : 
1. you want to achieve time-sync as fast as possible
2. you want to avoid false sync due to atmosferic signal-noise

Knowing that the time-signal requires 1 minute to send all its information, the theoretical fastest sync would be like.. 1 minute. But typically a decoder takes a bit more time:
1. first search for 'steady' pulses : they should be ~100 or ~200ms wide, and spaced ~1000ms 
2. then search for the 'begin-of-minute' gap in second 59
3. then reading all 59 bits, checking some of the parities, etc
4. then reading all 59 bits a second time and comparing this time with the previous time..

Doing it this way requires 2..3 minutes sync time (with a perfect signal) and has a low probability of false sync (in case of a pure random noise signal)

## Steady Pulses
The DCF77 transmits a long-wave radio-signal (77.5 KHz), susceptible to all kinds of (atmosferic) disturbance. For a human being it's easy to tell from a randomly flickering antenna-led. Fortunately, at night, the signal is usually much better. So our approach will be to accurately distinguish a 'good' signal from a 'bad' one, and only try to achieve sync on a good signal.

By its specification, the pulses are 100ms or 200ms, and appear every 1s. (except for no pulse the last second of a minute-cycle). The way I do it is to measure the width of the pulses, measure the width of the 'gap' between the pulses and compare those pulse-widths and pulse-gaps to minimum and maximum values. Everytime there is a valid pulse or gap, a **signalQuality** variable is incremented. Everytime there is an invalid pulse or gap, it is decremented.
Between minimum and maximum signalQuality here is a **threshold**, and above this threshold we consider the signal to be good.
A sporadic (not systematic) signal glitch amid a perfect signal, will decrement the signalQuality, but not below the threshold, so we keep going... (so does the gap in the last second of the minute-cycle).
A bad antenna-signal shows usually many odd shaped pulses, so signalQuality gets decremented more/faster than being incremented by an occasionaly false good pulse, so we never reach the threshold.

This algorythm is simple and effective - I've tested this over years with real antennas.
You can tune it by adjusting the parameters for minimum and maximum pulse/gap, and signalQuality threshold and range.

When signalQualty is OK, we can move on to the next step

## Begin-of-Minute-cycle
The beginning of a cycle is marked with a missing pulse the last second of the previous cycle.
So whenever we detect a rising edge, and the gap was a 'long' gap (because the previous pulse was missing), we decide this is 'time zero'.

## Reading all bits during one minute cycle
Assuming signalQuality is fine, and we know the start of the cycle, we will now sample every second _somewhere_ around 150ms **after** each second. If the pulse was short, the signal will be low, if the pulse is long, it will still be high. We don't care about a sporadic odd-shaped pulse or gap. If it gets too bad, a low signalQuality will reset the whole sync process.

I wrote 'somewhere' around 150ms after each second-start, it's because this is a bot more difficult than it seems. In theory all pulses are clean 100ms or 200ms, and so sampling at 150ms is optimal to distinguish between 0 and 1. However in real life, actual received pulses are not so clean, and optimal sampling requires a bit more effort. The way I do it is to keep track of the timings of the actual falling egde, and to derive an optimal sampling point from there. So even when your HW resolves pulses a bit shorter or longer, the algorythm should adapt and sample at an optimal time to minimize bit-errors.

After collecting all bits during 1 minute, there are some checks we can do to validate the 'time' we have received:
* some bits are defined having a fixed value
* there are 3 parity checks
* the values for minutes, hours, day, month should not exceed 59, 23, 31, 12.
If all these checks pass, we assume we have received a **valid** time.

## Final Check
With all of the above, I found that it's still too early to decide we have decoded the **correct** time. Some sporadic glitches can flip 2 (or more) bits and still yield a valid check. So for more reliability, we require 2 consecutive valid time-checks, and additionaly time2 should be time1 + 1 minute.

In my tests, this has proven to be a sufficiently reliable way of validating the decoded time-signal. 
