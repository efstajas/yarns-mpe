# yarns-mpe

Play Yarns from an MPE controller. One voice follows the bend, pressure and slide of the finger you’re playing with, and a bent note stays at its pitch while the release fades out.

This is firmware for the Yarns Eurorack module, based on version 1.5. MPE is off until you turn it on, and it works in the single-voice layout (**1M**).

## Setting it up

1. Set **LA** (layout) to **1M**.
2. Turn **MP** (MPE) on.
3. Set **BR** (bend range) to the bend range of your controller, usually 48. Many controllers send this to Yarns by themselves.
4. To get slide and pressure out of the module, set **3>** (CV out 3) to **SLIDE** and **4>** (CV out 4) to **AT**.
5. Hold the encoder for a second, pick **\*SAVE\***, then **P1**. Yarns loads P1 every time you turn it on.

CV out 1 is pitch and CV out 2 is velocity, as usual for this layout.

## Playing

Channel 1 is the master channel and channels 2 to 16 carry the notes. The **CH** setting does nothing while MPE is on.

When you hold two notes, you hear the one picked by **NP** (note priority), normally the last. Let go of it and Yarns returns to the note you’re still holding, with the bend that finger has now. With **PO** (portamento) up, it glides there from the pitch you were hearing.

**MB** (master bend range) sets how far the pitch bend on channel 1 goes, up to 24 semitones. It moves notes that are still releasing too.

**HR** (hold on release) picks what freezes when you lift your finger. Pitch always does.

| HR | Slide | Pressure |
| --- | --- | --- |
| **SLIDE** | held | follows the controller |
| **NONE** | follows the controller | follows the controller |
| **AT** | follows the controller | held |
| **BOTH** | held | held |

Many controllers send pressure down to zero before the note ends, so there may be little left to hold.

If your controller sends its bend range, it replaces what you set in **BR** and **MB**. Your saved programs only change when you save. **BR** stops at 48, so set your controller to 48 or less.

## What changes with MPE off

- **BR** goes up to 48 semitones in every layout. The original stops at 24.
- **SLIDE** is a new source for the assignable CV outputs, and follows CC 74.
- If you change **BR** or the CV sources over MIDI CC, the same CC value can land on a different setting, because there are more to choose from.

## Firmware update procedure

Download `yarns-mpe.syx` or `yarns-mpe.mid` from the [latest release](https://github.com/efstajas/yarns-mpe/releases/latest).

Power on your modular system with Yarns’ encoder pressed. The first character of the display will show a “snake” pattern. Yarns is now waiting for a SysEx data transfer on its MIDI input port.

The SysEx data needs to be sent with a delay of at least 100ms between packets. As packets are received, the number on the screen is updated, indicating the total amount of data, in kilobytes, received. The firmware contains 62 packets.

Once the last packet has been received, **OK** is displayed, and the unit restarts after one second.

In case of a transmission error, the display shows **Er** and you have to restart the transmission. Try increasing the delay between bytes and/or the delay between packets. Some MIDI interfaces have rather small buffers and choke on large blocks of SysEx data. We recommend Elektron’s C6 tool (available for both Windows and OS X) or [Snoize SysEx Librarian](https://www.snoize.com/SysExLibrarian/).

*These instructions are adapted from the [Yarns manual](https://pichenettes.github.io/mutable-instruments-documentation/modules/yarns/manual/#firmware) by Emilie Gillet, [cc-by-sa 3.0](https://creativecommons.org/licenses/by-sa/3.0/).*

### On a Mac

Open the app you’re sending from first, wait a few seconds, and then power on Yarns with the encoder pressed. macOS sends a short message to every MIDI output when the first MIDI app opens, and Yarns answers it with **Er**.

### With the .mid file

Play it once from start to finish at its own tempo of 120 BPM, with nothing else going to that MIDI output and MIDI clock turned off. It takes about a minute, and the pauses between packets are already in the file.

### Going back

Install the [original firmware](https://pichenettes.github.io/mutable-instruments-documentation/modules/yarns/firmware/) the same way. If an update stops halfway, power on with the encoder pressed and send it again. Your saved programs and calibration stay on the module.

## Building

You need GCC 4.8.3 for ARM ([4.8-2014-q1](https://launchpad.net/gcc-arm-embedded/4.8/4.8-2014-q1-update)) and Python 2.

```
git clone --recurse-submodules https://github.com/efstajas/yarns-mpe.git
cd yarns-mpe
touch yarns/resources.cc
make -f yarns/makefile TOOLCHAIN_PATH=/path/to/gcc-arm-none-eabi-4_8-2014q1/ syx mid
```

The files end up in `build/yarns/`. The `touch` stops make from regenerating the lookup tables, which are already in the repository and need numpy to rebuild.

## License

The code is under the [MIT license](LICENSE). Yarns and its firmware were designed and written by Emilie Gillet. Mutable Instruments is a registered trademark, and this project isn’t affiliated with it.
