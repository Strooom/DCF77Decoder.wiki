The challenge in decoding the DCF77 is simple : 
1. you want to achieve time-sync as fast as possible
2. you want to avoid false sync due to atmosferic signal-noise

Knowing that the time-signal requires 1 minute to send all its information, the theoretical fastest sync would be like.. 1 minute. But typically a decoder takes a bit more time:
* first hunting for the 'begin-of-minute' gap in second 59
* then reading all 59 bits, checking some of the parities, etc
* then reading all 59 bits a second time and comparing this time with the previous time..

Doing it this way requires 2..3 minutes sync time (with a perfect signal) and has a low probability of false sync (in case of a pure random noise signal):
* there are 2 fixed bits (0 and 20) and 3 parity bits (28, 35 and 58). Chance that they are all matching, two times is 1/1024
* furthermore, for 2 consecutive minutes to have an exact difference of 1 minute, from a pure random signal is a change of 1 / (60 x 24 x 31 x 7 x 12 x 100)^2
So total chance of a false sync is about 7E-21