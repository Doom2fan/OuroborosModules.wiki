![An image of Conductor - External's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/ConductorExternal.png)

## Description
Conductor - External is an external controller expander for [[Conductor]], a performance controller for switching and performing sequencer patterns automatically, on beat.

## Features
  * "Knob indexing", "Scroll" and "Note map" input modes

## Usage
Conductor - External must be used with the main Conductor module. Multiple instances of Conductor - External can be used simultaneously. It can also be used simultaneously with [[Conductor ‐ Grid]].

To use it, place it directly to the right of the Conductor module or one of the Conductor expanders, touching the other module.

There are three input modes, selectable by the Mode selector ("MODE") knob:
  * Index: The CV1 input takes in a voltage in the 0-10V range, spanning from the first pattern to the maximum pattern.
  * Scroll: The CV1 and CV2 inputs take in triggers, incrementing and decrementing the currently selected pattern by one when a trigger is received, respectively.
  * Note map: The CV1 input takes in V/Oct notes as input, which are manually mapped to patterns by the user using the MAP button.
In all modes, the GATE input queues the selected pattern in Conductor. If the selected pattern is already queued, it is dequeued.

The SELECTION display shows the pattern currently selected in Conductor - External, according to the selected mode, while the QUEUE display shows the pattern currently queued in Conductor.

### Index mode
This mode is designed for use with knobs and faders, in combination with a button, pad, or key.

The CV1 input takes in a voltage in the 0-10V range, which is mapped from the first pattern to the last.

The CV2 input and the MAP button are inactive in this mode.

### Scroll mode
This mode is designed for use with relative modes of endless knobs in combination with a module such as stoermelder's MIDI-STEP, or with buttons, pads, or keys.

The CV1 input increments the selection on receiving a trigger or gate, while the CV2 input decrements the selection.

The MAP button is inactive in this mode.

### Note map mode
This mode is designed for use with pads or keys outputting V/Oct.

The CV1 input takes in arbitrary V/Oct values, which are then quantized to 24 values per octave, which can then mapped by the user to arbitrary patterns.

Pressing the MAP button enters mapping mode. In mapping mode, the pattern currently selected in Conductor will be mapped to the current note in CV1 when a gate or trigger is received in the GATE input.  
The MAP button lights up blue while in mapping mode.

Pressing the MAP button while in mapping mode enters unmapping mode. Unmapping mode functions in the same way as mapping mode.  
The MAP button lights up red while in unmapping mode.

Pressing the MAP button while in unmapping mode returns to "playing" mode.

All mappings can be cleared at once in the right click menu.

The CV2 input is inactive in this mode.

## Right click menu options
  * Clear mapping
    * Clears the "Note map" mode's mappings.