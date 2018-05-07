**Please enter your pros/cons in the appropriate section.**

# Python

## Pyroomacoustics
[2017 Paper](https://arxiv.org/abs/1710.04196)

### Dependencies
 * numpy
 * matplotlib
 * scipy
### Good
 * Simple interface for room acoustics simulation
 * Multiple receiver positions / array processing support
 * Claims arbitrary polygons, but which supported formats?
    - @fakufaku : this is a good point. At this point we don't support any standard format. I just learned about them. Provided time, it would be nice to add support. I'm open to suggestions
 * Plotting capabilities included
 * Impressive and exemplary notebook demo
### Bad
 * Supports only image source model

# Non-Python

## ITA-Toolbox
### Dependencies
 * DSP Toolbox
### Good
 * Audio data type with appropriate methods
 * Meta data in audio data type (coordinates, processing information)
 * Extensive recording and steady-state measurement capabilities
### Bad
* Lots of overhead when working with signals
