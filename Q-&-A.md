**Q** : Why don't you use interrupts to detect the signal-pulses and their flanks ?

**A** : Because:
* There is no need for 'low latency', the DCF77 signal is only a 1 bps signal.
* It's also harder to work with HW-interrupts in Object Oriented Programming.
* An Interrupt-based version would be more difficult to test and debug, so unless there is a real need, I don't use them.
* I don't like to trigger interrupts from an 'unknown' signal. 

***

**Q** : Can I use several DCF77Decoder objects in one project / sketch ?

**A** : Yes, you can. You could eg. test different antenna-HW.

