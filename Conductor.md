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

The CLOCK input serves as a passthrough input to ensure the correct timing for the sequencer's clock. This helps ensure there are no wrong notes played due to delays introduced by the modules.  
The Reset ("RESET") input triggers the module to reset, outputting a trigger to the Reset ("RESET") output. When the Reset Pattern ("RESET PTN") option is enabled, the module will switch to the pattern specified by the associated Reset Pattern knob.

The "PTN CV" output contains the CV required to switch the sequencer's pattern.

The current pattern may be switched manually with the "Set pattern" ("SET PTN") knob and button. This is necessary for the "Note Map" mode of Conductor External.

## Right click menu options
  * Pattern output offset
    * Voltage offset added to the sequencer pattern CV output. This helps ensure the correct pattern is selected.
    * Defaults to 50%