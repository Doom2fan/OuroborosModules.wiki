![An image of Chroma's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/CableColorModule.png)

## Description
Chroma is a cable colour manager with labels and support for multiple colour collections.

## Features
  * Patch-stored cable colors
  * Labelling for cable colors
  * Key mappings for selecting colors
  * Global storage of multiple different collections
  * Replacing cable colors while hovering ports
  * Quick cable color replacement for the entire patch
  * User selectable default collection when adding to a patch

## Usage
Colors can be selected by clicking on the colors list on the panel, or through key mappings.  
There are also key mappings to cycle forwards and backwards through the color list, available in the global settings menu.

To modify a color or give it a key mapping, right click its entry in the colors list.


## Right click menu options
  * Replace patch cable colors
    * Allows for quick replacement of a color for the whole patch
    * Allows replacing all colors at once
    * Can randomize color selection from the list
  * Collections
    * Allows you to save and recall collections of cable colors.
    * Option to set your default collection when adding the module to a patch
    * Reset collections list
      * Resets your saved collections to the default that comes with the plugin
  * Add new color
  * Delete all colors

## Local style options
  * Emblem location [Default: "Default" (uses the global option)]
    * Overrides the global emblem location option
  * Color list glows in the dark [Default: "Default" (uses the global option)]
    * Overrides the global "color list glows in the dark" option

## Global settings
  * Visual
    * Display key mappings [Default: On]
      * Whether to show key mappings in the colors list
    * Center emblem [Default: On]
      * Whether to center the emblem in the module or place it on the bottom
    * Color list glows in the dark [Default: On]
      * Whether the color list glows in the dark when 
  * Behaviour
    * Latch color [Default: On]
      * When on, keep the last used color selected
      * When off, rotates through the list of colors
    * Port hover mode [Default: Off]
      * When on, allows you to change the colors of all cables connected to a port by hovering it and pressing a color's key mapping
  * Global key mappings
    * Toggle latch color
      * Toggles the latch color option
    * Cycle forwards
      * Cycles the color selection forwards, wrapping back to the start when reaching the end
    * Cycle backwards
      * Cycles the color selection backwards, wrapping back to the end when reaching the start