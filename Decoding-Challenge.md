The challenge in decoding the DCF77 is simple : 
1. you want to achieve time-sync as fast as possible
2. you want to avoid false sync due to atmosferic signal-noise

Knowing that the time-signal requires 1 minute to send all its information, the theoretical fastest sync would be like.. 1 minute. But typically a decoder takes a bit more time:
1. first search for 'steady' pulses : they should be ~100 or ~200ms wide, and spaced ~1000ms 
2. then search for the 'begin-of-minute' gap in second 59
3. then reading all 59 bits, checking some of the parities, etc
4. then reading all 59 bits a second time and comparing this time with the previous time..

Doing it this way requires 2..3 minutes sync time (with a perfect signal) and has a low probability of false sync (in case of a pure random noise signal)