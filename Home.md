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

The following generates simulated data for a single character with the following:
* Straight-line path at 60deg azimuth
* Random noise applied to the movement data
* 10 minutes of data from 00:00 - 00:10 on 1st January 2021

Note that as the ``velocity_func`` Character and ``timestep`` Simulation attributes are not set they will default to 1 m/s and 1 s respectively. This means 'char1' will travel 1 m for each of the 1 s increments, leading to 600 rows of data in the ``results`` dictionary.

```
from posim import simulate, paths, noise
from datetime import datetime

# Create Character instance "char", set path functions to linear with noise
char1 = simulate.Character()
char1.name = 'char1'
char1.lat_func = paths.linear
char1.lat_func_params = {'ordinate': 'lat', 'aziDeg': 60}
char1.lon_func = paths.linear
char1.lon_func_params = {'ordinate': 'lon', 'aziDeg': 60}
char1.lat_noise = noise.random
char1.lon_noise = noise.random
char1_noise_params = {'min': -1., 'max': 3.} # Note that the noise multiplier is centred around 1, so this is a +/- 2 modifier in both directions.
char1.lat_noise_params = char1_noise_params
char1.lon_noise_params = char1_noise_params

# Create simulation instance
sim = simulate.Simulation()
sim.start_time = datetime.strptime('01/01/21 00:00:00', '%d/%m/%y %H:%M:%S')
sim.end_time = datetime.strptime('01/01/21 00:10:00', '%d/%m/%y %H:%M:%S')

# Run threaded
results = sim.run_sim(char1)

# Plot results
simulate.Plot().plot_combined(results)
```
![Image of combined plot with simulated positioning data from the example above.](https://github.com/zrowland885/posim/blob/main/examples/img/img1.png)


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