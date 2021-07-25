# Introduction

Posim (short for Positioning Simulator) was created as a tool that can easily generate simualted GNSS data in any desired path, using real coordinate systems facilitated by [geographiclib](https://geographiclib.sourceforge.io/html/python/). It should however be trivial to modify the code to use a different geodesic routine library to calculate the coordinates.



***
# Installation

You can install the library via PyPI (https://pypi.org/project/posim/) using:

`pip install posim`

Posim depends on the following external packages:

- ``numpy``
- ``geographiclib``
- ``matplotlib``

However, matplotlib is only used for plotting and can therefore be considered optional.



***
# Examples

...



***
# API


## posim

Currently empty.


### posim.simulate

Defines the ``Simulation``, ``Character`` and ``Plot`` classes.

#### ``Simulation``

Attributes:
* **geo (geographiclib.geodesic.Geodesic):** Ellipsoid used to calculate the new coordinates at each timestep.
* **start_time (datetime.datetime / float / int):** Start time of the simulated data.
* **end_time (datetime.datetime / float / int):** End time of the simulated data.
* **timestep (float):** Time increment in seconds of the readings.
        
Methods:
* **__init__():** Constructs all the attributes for the Simulation object.
* **run_sim(char):** Runs a simulation instance.
* **run_threaded(chars):** Runs simulation instances in seperate threads for multiple Characters.

#### ``Character``

Attributes:
* **name (str):** Name of the character (for plotting legends etc.)
* **start_pos (tuple):** Tuple of latitude and longitude coordinates, indicating the start position from which travel begins.
* **velocity_func (function):** Function defining the travel velocity in metres per second (or whichever time unit is used).
* **lat_func (function):** Function defining the path to travel from the start_pos latitude ordinate until the end_time is reached. Takes total distance travelled and lat_func_params as inputs and outputs heading.
* **lon_func (function):** Function defining the path to travel from the start_pos longitude ordinate until the end_time is reached. Takes total distance travelled and lon_func_params as inputs and outputs heading.
* **lat_noise (function):** Noise function that takes lat_func output and lat_noise_params as input and outputs modified heading.
* **lon_noise (function):** Noise function that takes lon_func output and lon_noise_params as input and outputs modified heading.
* **velocity_func_params (dict):** Parameter dictionary for velocity function.
* **lat_func_params (dict):** Parameter dictionary for latitude path function.
* **lon_func_params (dict):** Parameter dictionary for longitude path function.
* **lat_noise_params (dict):** Parameter dictionary for latitude noise function.
* **lon_noise_params (dict):** Parameter dictionary for longitude noise function.
    
Methods:
* **__init__():** Constructs all the attributes for the Simulation object.

#### ``Plot``

Attributes:
* Pass.

Methods:
* **__init__():** Pass.
* **plot_coordinates_combined(results):** Plots latitude against longitude, latitude against time and longitude against time as separate axes in the same figure.
* **plot_coordinates(results):** Plots latitude against longitude.

### posim.paths

### posim.noise

### posim.velocities

### posim.convert

### posim.utils