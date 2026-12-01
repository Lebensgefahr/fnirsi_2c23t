# F2C23T-EN-V2.1.3.bin

**HW3 version supported only.** 
If you have original version which can be updated by 2.0.2 than you can use this one.

## Firmware improvements

### Oscilloscope
- Added FPGA-based hardware triggering for both channels.
- Improved AUTO, NORMAL and SINGLE trigger modes.
- Added proper pre-trigger and post-trigger acquisition.
- Improved waveform stability and trigger alignment.
- Fixed intermittent timing shifts between CH1 and CH2.
- Improved waveform display at fast timebase settings.

### Measurements and calibration
- Improved average voltage and RMS measurements.
- Improved frequency, period and duty cycle measurements.
- Improved zero-offset calibration.
- Added manual gain adjustment for both channels.

### User interface
- Changed CH1 waveform and related indicators to yellow.
- Fixed graphical artifacts in the signal generator interface.

### USB and storage
- Improved USB reconnection after saving or deleting screenshots.
- Improved USB file transfer reliability.
- Added background flash writing to keep the oscilloscope responsive during file transfers.
- Improved stability when deleting multiple screenshots.

### Oscilloscope Gain Correction

1. Set both gain correction coefficients to `1.0000` in **Settings → Gain Adjust**.
2. Disconnect the probes and long-press **AUTO** to perform zero calibration.
3. Set the oscilloscope to **DC coupling, X1, 5 ms/div**.
4. Connect both channels to a stable DC voltage source and measure the actual voltage with an accurate multimeter.
5. Record the Vavg readings for both channels using the following voltage ranges:

   | Reference voltage | Vertical scale (V/div) |
   |------------------:|----------------------:|
   | 2 V               | 500 mV                |
   | 4 V               | 1 V                   |
   | 8 V               | 2 V                   |
   | 20 V              | 5 V                   |
   | 30 V              | 10 V                  |

6. Calculate the correction coefficient for each measurement:

   `Gain = Multimeter voltage / Oscilloscope Vavg`

7. Verify that the calculated coefficients are approximately consistent across all tested vertical ranges.
8. Average the coefficients separately for each channel and enter the results in **Settings → Gain Adjust**.


### Example

| Channel | Gain correction |
|---------|----------------:|
| CH1     | 1.0641          |
| CH2     | 0.9955          |

#### Notes

- Use a stable DC voltage source with minimal ripple.
- Exact reference voltages are not required. Use the actual multimeter readings.
- Average several Vavg readings if they fluctuate.
- A single gain coefficient per channel applies to all vertical ranges.
- Gain coefficients are automatically saved in non-volatile memory.
- Zero calibration does not reset gain coefficients.
- Restoring default settings resets both coefficients to `1.0000`.

