![An image of Warp's panel](https://github.com/Doom2fan/OuroborosModules/blob/develop/docs/images/modules/PhaseDistortion.png)

## Description
Warp is a phase distortion waveshaper.

Unlike more common types of distortion, which work by applying gain to a signal and clipping or folding it, phase distortion works by modulating the phase of the audio signal. This means the amplitude of the signal is largely unaffected, while still generating new overtones.  
Phase distortion is closely related to "frequency modulation" in oscillators, except applied to audio.

## Features
  * Separate signal and modulator inputs.
  * Amount and bias CV control
  * Linear-phase oversampling (default 4x)
  * Polyphonic

## Demo video (Volume warning!)
https://www.youtube.com/watch?v=-L7V-aQ4DtQ  
[![Warp demo video](https://img.youtube.com/vi/-L7V-aQ4DtQ/0.jpg)](https://www.youtube.com/watch?v=-L7V-aQ4DtQ)

## Usage
Takes in an audio signal ("IN"), with an optional input to use a different modulator ("MOD"), and performs phase distortion waveshaping on the signal.

When unpatched, the modulator input ("MOD") is normalled to the signal input ("IN").

When using more harmonically complex signals as input, it can be useful to filter the modulator signal before sending it to the modulator input.  
This can help tame the distortion and prevent it from turning into a wall of noise.

## Right click menu options
  * Oversampling
    * Off, 2x, 4x, 8x and 16x
    * Defaults to 4x
    * Linear-phase oversampling (worth noting this introduces a few dozen samples of delay)