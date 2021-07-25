# Wiki

## Introduction

Posim (short for Positioning Simulator) was created as a tool that can easily generate simualted GNSS data in any desired path, using real coordinate systems facilitated by [geographiclib](https://geographiclib.sourceforge.io/html/python/). It should however be trivial to modify the code to use a different geodesic routine library to calculate the coordinates.

***
## Installation

You can install the library via PyPI (https://pypi.org/project/posim/) using:

`pip install posim`

Posim depends on the following external packages:

- ``numpy``
- ``geographiclib``
- ``matplotlib``

However, matplotlib is only used for plotting and can therefore be considered optional.

***
## Examples

...

***
## API

### posim

Currently empty.

### posim.simulate

Defines the ``Simulation``, ``Character`` and ``Plot`` classes.

#### ``Simulation``

Attributes:
* **geo (geographiclib.geodesic.Geodesic):** Ellipsoid used to calculate the new coordinates at each timestep.
* **start_time (datetime.datetime / float / int):** Start time of the simulated data.
* **end_time (datetime.datetime / float / int):** End time of the simulated data.
* **timestep (float):** Time increment in seconds of the readings.
        
    Methods
    -------
    
    __init__():
        Constructs all the attributes for the Simulation object.
    
    run_sim(char):
        Runs a simulation instance.
    
    run_threaded(chars):
        Runs simulation instances in seperate threads for multiple Characters.


### posim.paths

### posim.noise

### posim.velocities

### posim.convert

### posim.utils