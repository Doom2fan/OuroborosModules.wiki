![An image of Bernoulli's panel](https://github.com/Doom2fan/OuroborosModules/blob/master/docs/images/modules/BernoulliGates.png)

## Features
  * Bank of 8 Bernoulli gates
  * CV control over probability with attenuverter
  * Output toggle mode
  * Latch versions of both normal and toggle modes (Outputs stay on without a gate in the trigger input)
  * Normalled trigger inputs

## Usage
Send gates or triggers to the trigger inputs. On every rising edge, the module randomly choose between the two outputs. The probability knob skews the odds of one output being chosen over the other, with 0% favoring output A and 100% favoring output B.  
In toggle mode, the module will randomly choose between switching outputs and doing nothing. With probability at 0%, the inputs will never switch, while at 100% they will switch at every rising edge.  
Latch mode makes the output stay on at all times, even when there is no gate or trigger at the trigger input.  
The trigger inputs are normalled from the top down.