**Q** : Why don't you use interrupts to detect the signal-pulses and their flanks ?
**A** : Because there is no need for 'low latency'. In fact the DCF77 signal is only a 1 bps signal, and it is simpler to just sample it eg. every 5 or 10ms.

