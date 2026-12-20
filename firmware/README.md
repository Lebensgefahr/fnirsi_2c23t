> [!WARNING]
> **Only HW3 hardware is supported.**
If you have original version which can be updated by 2.0.2 than you can use this one.

# F2C23T-EN-V2.2.3.bin

sha256 57c9f855d72c2435d948902b800fae3ff1b31ecd4b47e8df8c3fc3abd5519189

## Changes

- Optimized text rendering and pixel drawing.
- Accelerated waveform area clearing.
- Optimized ADC sample processing and waveform calculations.
- Improved minimum and maximum value calculations.
- Implemented a 16-bit integer lookup table (LUT).
- Improved trigger level adjustment precision.
- Reduced main loop execution time by approximately 15%.
- Increased waveform refresh rate from 85 to 100 FPS.


# F2C23T-EN-V2.2.1.bin

sha256 56e64518ef7c463da3a8ae9ba2d4501a196cf37da878e610a0b51387c12790c3

### Improvements
- Synchronized LCD transfers in ROLL mode when LCDQ is enabled.
- Reduced cursor movement step to one pixel.

### Bug Fixes
- Fixed PRM panel refresh in NORMAL mode while waiting for a trigger.
- Fixed waveform history scaling in ROLL mode when changing vertical sensitivity.
- Fixed PRM calculations for ROLL history containing samples from different vertical ranges.


# F2C23T-EN-V2.2.0.bin

sha256 b85bde6157f2ecccefef3437d2e2460099638cfcaa16900c7262ea6f10732775

## What's Changed

- Added LCD Quiet (LCDQ) mode to suppress display-induced interference in waveform acquisition.
- Added automatic vertical offset (DAC) calibration.
- Added automatic gain calibration using a single DC reference voltage.
- Added DAC calibration coefficient reporting and deviation warnings.
- Improved voltage, frequency, and duty cycle measurement stability.
- Improved Vavg and Vrms response through adaptive averaging.
- Improved cursor persistence and controls.
- Fixed vertical waveform positioning in STOP mode.
- Improved waveform history and vertical positioning in ROLL mode.
- Optimized YT and ROLL processing loops.
- Removed unnecessary display rendering operations.
- Improved user interface responsiveness.
- Fixed startup logo rendering.

## Automatic Gain Calibration

### Before calibration

- Disconnect all external signals.
- Connect both probe tips to GND and perform **ZERO CAL** by holding the AUTO button.
- Set both physical probe switches to **X1**.
- Prepare a stable positive DC reference voltage between **2 and 7 V**. Measure its actual voltage using an accurate multimeter.

### DAC Slope

When entering automatic Gain Adjust, the device displays the DAC slope coefficients for both channels across all nine voltage ranges.

These coefficients represent the DAC adjustment required to shift the waveform vertically by one pixel, expressed in hundredths of a DAC step per pixel.

**Spread** indicates the relative variation of these coefficients across voltage ranges for each channel.

Example of actual DAC slope values obtained from the device used for firmware testing:

| mV/div | CH1 | CH2 |
|-------:|----:|----:|
| 20     | 530 | 492 |
| 50     | 530 | 492 |
| 100    | 530 | 492 |
| 200    | 530 | 492 |
| 500    | 529 | 492 |
| 1000   | 530 | 491 |
| 2000   | 530 | 491 |
| 5000   | 530 | 491 |
| 10000  | 530 | 492 |
| Spread | 0.19% | 0.20% |

DAC slope values may differ between individual devices and channels. Consistency across voltage ranges within each channel is more important than identical values between channels.

If the spread exceeds 1%, or the calibration data is invalid, a warning is displayed. Repeat **ZERO CAL** before proceeding. A large spread may indicate that gain accuracy varies between voltage ranges.

### Calibration procedure

1. Open **Gain Adjust** and select **Auto**.
2. Review the DAC slope table and press **RUN** to continue.
3. Enter the measured DC reference voltage.
4. Connect both probe tips to GND and press **RUN**.
5. Connect both probe tips to the DC reference voltage and press **RUN**.
6. Review the calculated gain coefficients and press **RUN** to save them.

The required oscilloscope settings are applied automatically during calibration and restored afterwards.

### Tested reference source

During firmware testing, an **Arduino Uno** digital output pin was used as the DC reference source. Its actual HIGH-state voltage, measured with a multimeter, was **4.840 V**.

Ensure that the reference source and oscilloscope share a common ground.

> **Important:** Always measure the actual reference voltage rather than assuming a nominal 5 V output.

## LCDQ (LCD Quiet Mode) Interference Mitigation

As previously reported in the issues, interference occurs on channel 2 when transferring data from the framebuffer to the display.
It is visible on 1 channel but amplitude is 10 times lower.
It can be seen on the left side of the image. The right side shows the same signal with LCDQ mode enabled.

![LCDQ mode OFF/ON](pictures/26_27.bmp)

### How it works.

LCDQ mode can be turned on via the Trigger menu.

![Cycles](pictures/cycles.png)

#### LCDQ OFF

After reading the captured data from the FPGA, the MCU immediately arms the next acquisition and proceeds with calculations, waveform rendering, and LCD transfer.
The FPGA acquisition runs in parallel with MCU processing and LCD transfer. This minimizes acquisition dead time but allows LCD-induced 
interference to affect the captured signal and potentially cause false triggers.

#### LCDQ ON

Before starting the LCD transfer, the MCU temporarily blocks new trigger events and checks whether the FPGA has already accepted a trigger.

- If no trigger has been accepted, the MCU updates the LCD, discards the potentially contaminated acquisition, and rearms the FPGA.
- If a trigger has already been accepted, the LCD transfer is postponed until the acquisition is complete, preserving the captured signal.

This prevents LCD-induced interference from affecting normal waveform acquisition while preserving previously accepted trigger events.

### Trade-off

- **LCDQ OFF:** Minimum acquisition dead time and maximum probability of capturing rare events.
- **LCDQ ON:** Cleaner waveforms, more reliable triggering, and improved measurement accuracy at the 
cost of increased acquisition dead time during LCD transfers (approximately 3.5 ms per full-screen update).

LCDQ is disabled by default.

### Trigger Modes and LCDQ

#### AUTO
After ARM, the FPGA starts filling the acquisition buffer. If no trigger is detected, the capture completes when the buffer is full. 
If a valid trigger is accepted, triggered acquisition takes priority.
With LCDQ enabled, an LCD transfer may invalidate and restart the acquisition. 
To prevent continuous restarts, the next acquisition is allowed to complete before another regular LCD update.

#### NORMAL / SINGLE
After ARM, the FPGA continuously records samples into a circular buffer, overwriting the oldest samples while waiting for a valid trigger.
Once a trigger is accepted, the FPGA records the post-trigger samples, freezes the buffer, and asserts READY.
NORMAL repeats the acquisition cycle, while SINGLE stops after one completed capture.
With LCDQ enabled, new triggers are temporarily blocked during LCD transfers, followed by rearming. 
If a trigger has already been accepted, regular LCD updates are postponed until the acquisition is complete.

#### MCU Processing
After READY, the MCU reads the captured data and immediately rearms the FPGA (except in SINGLE mode), then performs calculations, waveform rendering, and LCD transfer.
LCDQ OFF allows acquisition and LCD transfer to overlap. LCDQ ON coordinates LCD transfers with the FPGA trigger state to suppress display-induced interference.

### Measurement Cursors

- Press **CURSOR** to cycle between normal controls, trigger level adjustment, and cursor mode.
- Use **LEFT/RIGHT** to activate and move time cursors (Δt).
- Use **UP/DOWN** to activate and move voltage cursors (ΔV).
- Briefly press **RUN** to switch between cursors A and B.
- Press **CURSOR** or **MOVE** to exit cursor control. Once adjusted, the cursors remain visible while using other oscilloscope functions.
- Re-enter cursor mode to adjust the existing cursors.
- Hold **RUN** while in cursor mode to hide the cursors completely.

Cursor positions are preserved when switching between time and voltage measurements. Opening a menu temporarily hides the cursors.

# F2C23T-EN-V2.1.7.bin

### New features and usability improvements

- Added two independent measurement cursors for measuring time intervals and voltage differences directly on the waveform.
- Added separate TIME and VOLT cursor modes with individual cursor selection and positioning.
- Measurement cursors remain visible when switching to waveform navigation or trigger adjustment.
- Cursor positions are preserved when switching between oscilloscope, multimeter, and signal generator modes.

### Performance improvements

- Reduced average waveform processing time by approximately 32% compared to v2.1.3.
- Reduced acquisition dead time, improving the ability to capture short and infrequent signals.
- Implemented DMA-based data transfer from the FPGA to the microcontroller.
- Implemented DMA-based LCD updates and optimized display communication timings.
- Optimized waveform rendering, vertical line drawing, grid drawing, and screen clearing.
- Optimized ADC data conversion, voltage calculations, and waveform coordinate calculations.
- Removed unnecessary delays from the acquisition cycle.

### ROLL mode improvements

- Fixed incorrect CH2 waveforms when CH1 is disconnected or disabled.
- Fixed waveform acquisition and display across all ROLL timebases, from 100 ms/div to 10 s/div.
- Implemented proper NORMAL and SINGLE trigger operation in ROLL mode.
- Added pre-trigger and post-trigger waveform capture in ROLL mode.
- Fixed false SINGLE triggering on constant input signals.
- Fixed STOP/RUN behavior to preserve the captured waveform.
- Fixed unwanted waveform resets when opening menus, adjusting cursors, selecting channels, or changing other interface settings.
- Fixed incorrect waveform display when switching between ROLL and standard acquisition modes.

### Measurement accuracy

- Corrected the FPGA sampling frequency divider to improve horizontal timebase accuracy.
- Corrected sampling intervals across all ROLL timebases.
- Improved time measurements using the measurement cursors.
- Improved automatic frequency, period, and duty cycle measurements in ROLL mode.
- Fixed measurement calculations when waveform data wraps around the acquisition buffer.
- Fixed disappearing automatic measurements while waiting for the next triggered acquisition.
- Fixed outdated frequency and duty cycle readings after signal or timebase changes.
- Fixed incorrect formatting of measured periods expressed in seconds.

### User interface fixes

- Restored the original long-press CURSOR functionality while measurement cursors are active.
- Fixed incorrect trigger marker visibility when entering measurement cursor mode.
- Fixed stale waveform display after changing the timebase while acquisition is stopped.


# F2C23T-EN-V2.1.3.bin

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

### Issues:
- Interference caused by LCD data transmission during FPGA acquisition is visible at timebase settings of 500, 200, 
  and 100 µs (test signal generated by Arduino: HIGH = 100.0000 µs, LOW = 3900.0000 µs, T = 4000.0000 µs, F = 250.00 Hz, Duty = 2.50%).
  And can be catched by hardware trigger with low level on other fast timebase settings.
  The developers introduced a delay between LCD data transmission and FPGA acquisition to prevent this interference from appearing on the screen.
  This interference is visible when moving the waveform using the MOVE function.
  The interference frequency is affected by the value stored in the XMC_EXT1 register (0xA0000220).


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

