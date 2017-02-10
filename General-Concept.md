This page describes the general concepts of how ParaTAXIS works.

ParaTAXIS consists of 3 parts.
* Laser Initialization
* Propagation & Interaction
* Detection

***

### 1. Laser Initialization
- 1 "layer" of threads initializes laser photons during each time step
- group of 5 functors sets photon properties
    - direction (vector normalized to 1)
    - phase (omega * t MOD phi)   
      double precision on host side, modulo operation, then transfer to device with single precision
    - number / weighting of a macro photon
    - position
    - number of macro photons
- energy is set by flag (currently only monochromatic)

### 2. Propagation & Interaction 
- particle pusher similar to the ones used in PIConGPU
- 1 functor determines: scattering event? Yes / No
    - Yes: new propagation direction   
      policy for GUARD cells: 
        - inside simulation volume: pass to next GPU
        - outside ~ : call detector
    - No: linear propagation

### 3. Detection
- in which cell does the photon arrive? 
    - each GPU works on a copy of the whole detector
    - in a later reduce operation all detector signals are combined to one detector
    - saves complex values in cartesian form
- calculate phase
- create HDF5 output or TIFF images (intensity distribution)
    - a) event count
    - b) wave front

