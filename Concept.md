# Paradigm

1. The project haiopy should be lightweight and powerful at the same time.
2. Usage should leave import control, invoked dependencies and complexity at user's discretion.
3. Community projects should be integrated seemingless and extend haiopy in a meaningful way.
4. Use case driven design should be applied (see [haiopy use cases](Use-Cases))
5. The decision to use haiopy should be motivated by the expression 'hey cool, I can do this with haiopy'.

# Concept Outline [ draft #1 ]

1. Base module (data types; no dependencies)
2. Core module (main functionality goes here; limited dependencies available for all platforms)
3. Audio I/O module (includes frontend / backend measurement module, includes other projects, platform dependend)
4. DSP module (includes other projects)
5. File import/export module (includes other projects, ideally platform independend)
6. Utility module (all other stuff, functions only, may get messy)
7. Simulation module (sound propagation, includes other projects)

Remaining points from initial draft:
* Additional functionality module (or in core?)
* All other functionality in separate modules (community)

### Base module
* Audio data
* Coordinates/Orientation
* Geometry meshes
* ...

### Core module
* Data transforms (domains)
* Sophisticated data manipulation (operators, windowing)
* Audio signal funktion Generators (swept sines, etc)
* Plots for base data (or in separate visualization module?)
* Psychoacoustics
* Grids
* Calibration support

### File Import/Export module
* wav
* flac
* sofa
* daff
* itaAudio
* OpenMAT
* Geometry formats

### Audio I/O module
* Backends according to system
* Frontend (control functions, platform independent)
* Network support?

### DSP module
* FFT/IFFT
* Window
* Filter
* Beamforming
* Spherical Harmonics

### Simulation I/O
* Geometrical Acoustics
* FEM
* BEM
* FDTD
