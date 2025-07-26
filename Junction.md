![An image of Junction's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/Junction.png)

## Description
Junction is a switched mult with 8 inputs and 2 outputs. Counterpart to [Branch](Branch).

## Features
  * 8-in 2-out signal router
  * Polyphony support

## Usage
Inspired by switched multiples modules, Junction takes eight inputs and distributes them to two outputs based on three-state switches. It is the 8-in 2-out counterpart to [Branch](Branch).

When its corresponding knob is turned to the left, the input will be sent to output A. To the right, it'll be sent to output B. When centered, it'll not be routed anywhere.

When multiple inputs are routed to the same output, they are added together, clamping at -10V and 10V.  
If an output has no inputs routed to it, it will output 0V. Disconnected inputs are ignored.

By default, the polyphony count of the outputs is based on the highest channel count of all connected inputs. This may be changed in the right click menu so that the outputs determine their channel counts based only on the inputs routed to them.

## Right click menu options
  * Determine polyphony from selected inputs
    * When enabled, the polyphony count of the outputs is determined based on the inputs routed to them.