Welcome to the LNS88iso wiki!

Setup the fuses:
-U lfuse:w:0xa2:m -U hfuse:w:0xdf:m -U efuse:w:0xff:m

This enables the internal oscillator at 8 MHz with no /8 divisor and outputs the clock on PB2 for calibration. Calibration can be set in the firmware at compile time (-DOSCCAL=xxx) and overruled with LNCV setting (TBI).