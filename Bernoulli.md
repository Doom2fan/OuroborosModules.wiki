![An image of Bernoulli's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/BernoulliGates.png)

## Description
Bernoulli is a bank of 8 bernoulli gates with selectable modes and CV control.

## Features
  * Bank of 8 Bernoulli gates
  * CV control over probability with attenuverter
  * Output toggle mode
  * Latch versions of both normal and toggle modes (Outputs stay on without a gate in the trigger input)
  * Normalled trigger inputs

## Usage
Send gates or triggers to the trigger inputs. When the module receives a trigger or gate, it will randomly choose between the two outputs. The probability knob skews the odds of one output being chosen over the other, with 0% favouring output A and 100% favouring output B.  
The selected output will stay on for as long the trigger input is high.

In toggle mode, the module will randomly choose between alternating to the opposite output or staying at the current one. With probability at 0%, the inputs will never switch, while at 100% they will switch every time a trigger or gate is received.

In Latch mode, the selected output stays on at all times, even when there is no gate or trigger at the trigger input.  
The trigger inputs are normalled from the top down.

## Right click menu options
  * Randomize probabilities
    * When enabled, probabilities will be randomized when Rack's "Randomize" option is used.
  * Randomize probabilities CV attenuators
    * When enabled, the probability CV attenuators will be randomized when Rack's "Randomize" option is used.
  * Randomize modes
    * When enabled, the mode selectors will be randomized when Rack's "Randomize" option is used.