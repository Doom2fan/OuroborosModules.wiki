![An image of Automata's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/Automata.png)

## Description
Automata is a sequencer based on [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life), supporting trigger and CV outputs, with support for other [Life-like rules](https://en.wikipedia.org/wiki/Life-like_cellular_automaton).

## Features
  * 32x20 wrapping board
  * 8 trigger outputs
  * End of cycle output
  * Selectable rules
  * Auto-reset on length reached
  * Customizable trigger outputs

## Usage
When the STEP button is pressed, or the CLK input receives a trigger, the simulation will advance by one step.

Pressing the RST button or sending a trigger to the RST input will reset the simulation to the specified seed.  
Resets can be configured to automatically randomize the board instead of resetting to the seed in the right click menu.

When "Automatic reset" ("SEQ LEN") is enabled, the sequencer will automatically trigger a reset when reaching the selected number of steps.  
Automatic resets can be configured to automatically randomize the board in the right click menu.  
The "Automatic reset toggle" ("LEN TGL") input can be configured to be a momentary gate input instead of toggling the current state.  
The LEN CV input adds onto the selected sequence length.

The MODE knob allows you to enter the editing modes, to edit the seed and the trigger groups by clicking on the display.  
In "Play" mode, the display ignores input.

Pressing the RAND button or sending a trigger to the RAND input will randomize the board's current state. This new state will not be saved to the seed.  
The density of the random board can be selected with the "RND %" knob, and can be controlled via CV with the "RND % CV" input.

Trigger group outputs work through marking cells as "trigger locations". These cells will detect changes to the cell they've been placed on.
The following modes are available in the right click menu:
  * Outputting a trigger when any trigger location detects anything
  * Outputting a CV between 0-10V based on the percentage of trigger locations active in that group
Each individual trigger group output can be switched between detecting currently living cells or only newborn cells in the right click menu.

Automata supports arbitrary Life-like rules, which can be changed in the right click menu.

## Right click menu options
  * Rule options
    * Allows editing the simulation rules.
    * Includes a list of common preset Life-like rules.
  * Trigger set options
    * Allows configuring individual trigger sets.
    * Cell detection mode determines when trigger locations are considered "active"
      * Living cells: The trigger location is active if the cell is currently alive.
      * Newborn cells: The trigger location is only active if the cell has switched from dead to living on the current simulation step.
    * Output mode selects what the corresponding output jack outputs
      * Trigger on any cells active: If any trigger location is active, a trigger will be output.
      * Percentage of total cells active: A CV between 0-10V will be output based on the percentage of the total trigger locations in that group that are currently active.
    * Clear trigger locations option
  * Randomize on manual reset
    * When enabled, randomizes the board when the RST button is pressed or the RST input receives a trigger.
  * Randomize on automatic reset
    * When enabled, randomizes the board when the selected length ("SEQ LEN") is reached, if automatic reset is enabled.
  * Momentary length enable input
    * When enabled, the "LEN TGL" input will be a momentary gate input instead of toggling the current state when receiving a trigger.