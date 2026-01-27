![An image of Reset Helper's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/ResetHelper.png)

## Description
Reset Helper is an utility that makes it easier to reset sequencers from multiple sources. It converts gates to triggers, with a configurable \"merge window\" for incoming triggers.

## Features
  * Gate to trigger conversion with length control (default 10ms)
  * Merge window with length control (default 25ms)
  * Polyphonic

## Usage
Takes in gates and triggers and outputs them as triggers, with a controllable trigger length ("TRG LEN") and "Merge window" ("WINDOW").

After a trigger is output, new incoming triggers will be ignored for the length of time specified by the "Merge window" knob. New incoming triggers received while a trigger is already being output will not lengthen the trigger pulse.

The trigger output's channel count will match the highest channel count of the inputs. When polyphony is being used, inputs with only a single channel will trigger all output channels.

The input and output indicator lights will become blue when polyphonic.