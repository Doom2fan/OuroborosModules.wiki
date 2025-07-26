![An image of Branch's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/Branch.png)

## Description
Branch is a switched mult/router with 2 inputs and 8 outputs. Counterpart to [Junction](Junction).

## Features
  * 2-in 8-out signal router
  * Polyphony support

## Usage
Inspired by switched multiples modules, Branch takes two inputs and distributes them to eight outputs based on three-state switches. It is the 2-in 8-out counterpart to [Junction](Junction).

When its corresponding knob is turned to the left, a destination will output the voltages from input A. To the right, it'll output the voltages from B. When centered, it will output 0V.

By default, the polyphony count of the destinations is based on the highest channel count of the two inputs. This may be changed in the right click menu so that the destinations determine their channel counts based only on the inputs routed to them.

## Right click menu options
  * Determine polyphony from selected source
    * When enabled, the polyphony count of the destinations is determined based on the inputs routed to them.