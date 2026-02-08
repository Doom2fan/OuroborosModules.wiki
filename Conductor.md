![An image of Conductor's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/Conductor.png)

## Description
Conductor is a performance controller for switching and performing sequencer patterns automatically, on beat.

## Features
  * Modular controls
  * Configurable for different sequencers
  * Up to 128 patterns

## Usage
Conductor must be used with either one of its expanders, Conductor External or Conductor Grids. (You may also use both, or multiple instances of the same expander)

Please refer to the expander modules' respective manual pages for information on how to use them.

The expander modules queue pattern changes for the next Advance trigger, at which point the module will switch to the queued pattern.

The "Sequencer's pattern count" ("PTN MAX") knob must be set to the maximum number of patterns supported by the sequencer. This is used to correctly set the CV output for the sequencer.  
The "Sequencer's max pattern CV" ("CV RANGE") knob specifies the sequencer's pattern CV range. This must be correctly set for the module to work.  
The "Max pattern count" ("PTN COUNT") knob controls the maximum range of the patterns that may be switched to.

A trigger source must be connected to the Advance ("ADVANCE") input for the module to work, such as a clock division or sequencer EOC output. When Conductor receives a trigger on the Advance input, the currently-queued pattern will be switched to.  
The Reset ("RESET") output will output a trigger when a trigger is received on the Reset input, and when the pattern is changed.

The CLOCK input serves to ensure the correct timing for the sequencer's clock. This helps ensure there are no wrong notes played due to delays introduced by the modules. By default, Conductor delays the clock by two samples to help ensure the sequencer is correctly synchronized, this can be decreased or increased in the right click menu.  
Conductor will also ignore the first clock received within 1ms 

While Conductor's default setup is for clocks, it can be also used with phasor-controlled sequencers. To do so, connect the phasor directly to the sequencer.  
Although not necessary, you may also insert a module that can reset the phasor on trigger between Conductor and the sequencer, and use Conductor's Reset ("RESET") output to reset the phasor.

The Reset ("RESET") input triggers the module to reset, outputting a trigger to the Reset ("RESET") output. When the Reset Pattern ("RESET PTN") option is enabled, the module will switch to the pattern specified by the associated Reset Pattern knob.

The Reset ("RESET") output should normally be connected to the sequencer to ensure it is correctly synchronized. However, if the Clock input is a multiple of the Advance input, this may not be necessary.  
It is also not necessary to connect the Reset output to the sequencer when using phasor-controlled sequencers.  
Some sequencers may behave incorrectly with the Reset output connected, in which case you will need to follow the troubleshooting instructions below.

The "PTN CV" output contains the CV required to switch the sequencer's pattern.

The current pattern may be switched manually with the "Set pattern" ("SET PTN") knob and button. This is necessary for the "Note Map" mode of Conductor External.

## Troubleshooting
While Conductor is designed to work with any sequencer, some sequencers may need tweaks to work correctly with Conductor.

### Sequencer skips or repeats notes on the first pattern change
This is caused by the sequencer falling out of sync with the Advance signal. Conductor attempts to avoid this by ignoring the first clock within 1 ms after it receives a reset signal, which can be disabled in the right click menu.

As this is a general issue with modular sequencers, many sequencers also ignore clocks for 1 ms after being reset. This can cause problems with Conductor if the Reset output is patched to the sequencer, so you may need to check the sequencer's manual to determine if there is a way to disable this behaviour.

In some cases you may also need to increase the "Clock delay" option in Conductor's right click menu to ensure the clocks always come after the resets.

If there are still issues, try using another clock module. If it fixes the issue, this may indicate a timing issue with the clock module you are using.

### Sequencer behaves inconsistently on reset
Try increasing the "Clock delay" option in Conductor's right click menu. If this does not help, try following the previous instructions.

### The selected pattern in Conductor does not match the selected pattern in the sequencer
Make sure the sequencer's maximum pattern count and CV range are correctly set in Conductor. Some sequencers start at zero, in which case the pattern count will be the highest pattern's number plus one.

Some sequencers may have controls for manually selecting the pattern. The pattern CV input may then be added over the manually-selected pattern, in which case you will need to make sure it is set to the first pattern.

Not all sequencers handle turning the pattern CV input into a sequence number in the same way, so you may need to change the "Pattern output offset" option in Conductor's right click menu.

## Right click menu options
  * Sequencer options
    * Pattern output offset
      * Voltage offset added to the sequencer pattern CV output. This helps ensure the correct pattern is selected.
      * Defaults to 50%
  * Clock options
    * Clock delay
      * Delays the clock signal by the specified number of samples
      * Defaults to 2 samples
    * Ignore first clock within 10ms after reset
      * Needed by many sequencers to ensure the sequencer is correctly synchronized
      * Defaults to true