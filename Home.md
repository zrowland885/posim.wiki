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

Note that as the ``Character.velocity_func`` and ``Simulation.timestep`` attributes are not set they will default to 1 m/s and 1 s respectively. This means 'char1' will travel 1 m for each of the 1 s increments, leading to 600 rows of data in the ``results`` dictionary.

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
* No attributes.

Methods:
* **__init__()**
* **plot_coordinates_combined(results):** Plots latitude against longitude, latitude against time and longitude against time as separate axes in the same figure.
* **plot_coordinates(results):** Plots latitude against longitude.

### posim.paths

Defines useful path functions that can be assigned to ``simulate.Character`` attributes ``lat_func`` and ``lon_func``. Most functions have a ``params`` dict argument.

* **stationary:** A stationary path.
* **power(d, params):** A power path: params['power'] sets the power.
* **random(d, params):** A random path: params['min'] and params['max'] set the bounds of the randomisation.
* **linear_lon(d, params):** A linear path for the lon_func function: params['aziDeg'] sets the azimuth angle of the path.
* **linear_lat(d, params):** A linear path for the lat_func function: params['aziDeg'] sets the azimuth angle of the path.
* **linear(d, params):** A wrapper for the linear_lon and linear_lat functions: params['ordinate'] sets if the function is for lon_func or lat_func, params['aziDeg'] sets the azimuth angle of the path.
* **meandering(d, params):** A path that changes direction in increments based on defined input lists of distance increments and azimuth angles. Moves in linear increments: params['ordinate'] sets if the function is for lon_func or lat_func, params['splits'] is the input list of increments (i.e. when to change direction), params['aziDegs'] is the input list of azimuths (i.e. which direction to change to at each split increment).
* **meandering_lon(d, params):** A meandering path for the lon_func function. Uses the same params as meandering except for params['ordinate'] which is set.
* **meandering_lat(d, params):** A meandering path for the lat_func function. Uses the same params as meandering except for params['ordinate'] which is set.
* **sine(d, _):** A sinusoidal path.
* **cosine(d, _):** A cosinusoidal path.
* **tan(d, _):** A tangential path (note: uses the tan function to set the direction rather than creating a path that is tangential to anything).
* **circle_sin(d, params):** params['radius']
* **circle_cos(d, params):** params['radius']
* **ellipse_maj(d, params):** params['maj_ax'], params['min_ax']
* **ellipse_min(d, params):** params['maj_ax'], params['min_ax']
* **ellipse_rotate_maj(d, params):**
* **ellipse_rotate_min(d, params):**

* **ellipse_perimeter(maj_ax, min_ax):** Returns an estimate for the perimeter of an ellipse of semi-major axis maj_ax and semi-minor axis min_ax



def ellipse_rotate_maj(d, params):
    """ Axis of rotated ellipse aligned with semi-major axis prior to
    rotation """
    import math
    
    x0 = params['x0']
    y0 = params['y0']
    
    aziDeg = -params['aziDeg']
    aziRad = aziDeg*math.pi/180
    
    ellipse_params = {'maj_ax': params['maj_ax'], 'min_ax': params['min_ax']}
    
    x = ellipse_min(d, ellipse_params)
    y = ellipse_maj(d, ellipse_params)
    
    return math.sin(aziRad)*(x - x0) + math.cos(aziRad)*(y - y0) + x0

def ellipse_rotate_min(d, params):
    """ Axis of rotated ellipse aligned with semi-minor axis prior to
    rotation """
    import math
    
    x0 = params['x0']
    y0 = params['y0']
    
    aziDeg = -params['aziDeg']
    aziRad = aziDeg*math.pi/180
    
    ellipse_params = {'maj_ax': params['maj_ax'], 'min_ax': params['min_ax']}
    
    x = ellipse_min(d, ellipse_params)
    y = ellipse_maj(d, ellipse_params)
    
    return math.cos(aziRad)*(x - x0) - math.sin(aziRad)*(y - y0) + x0


# CUSTOM PATHS
def custom_1(d, _):
    """ Example of custom step path """
    if d < 10:
        return d
    elif d >= 10 and d < 20:
        return d
    elif d >= 20:
        return -d

def custom_2(d, _):
    """ Example of custom step path """
    if d < 10:
        return d**4
    elif d >= 10 and d < 20:
        return d
    elif d >= 20:
        return d
    



### posim.noise

### posim.velocities

### posim.convert

### posim.utils