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

Defines useful path functions that can be assigned to ``simulate.Character`` attributes ``lat_func`` and ``lon_func`` 

* **stationary:** A stationary path.
* **power(d, params):** Character moves in a power

def random(d, params):
    """ Random path """
    import random
    import math
    if params == None:
        b_min = 0.
        b_max = 2*math.pi
    else:
        b_min = params['min']
        b_max = params['max']
    d_noise = random.uniform(b_min, b_max)
    return d_noise


# LINEAR PATH
def linear_lon(d, params):
    import math
    if params == None:
        aziDeg = 45
    else:
        aziDeg = params['aziDeg']
    return d*math.sin(aziDeg*math.pi/180)

def linear_lat(d, params):
    import math
    if params == None:
        aziDeg = 45
    else:
        aziDeg = params['aziDeg']
    return d*math.cos(aziDeg*math.pi/180)

def linear(d, params):
    """ Linear wrapper """
    if params['ordinate'] == 'lat':
        func = linear_lat
    elif params['ordinate'] == 'lon':
        func = linear_lon
    return func(d, params)

def meandering(d, params):
    """ A path that changes direction in increments based on defined input
    lists of distance increments and azimuth angles. Moves linearly."""
    
    splits = params['splits']
    linear_params = {'aziDeg': 45}
    
    for i in range(0, len(splits)-1):
        
        if d >= splits[i] and d < splits[i+1]:
            linear_params['aziDeg'] = params['aziDegs'][i]
            
    if params['ordinate'] == 'lat':
        func = linear_lat
    elif params['ordinate'] == 'lon':
        func = linear_lon
    
    return func(d, linear_params)

def meandering_lat(d, params):
    params['ordinate'] = 'lat'
    return meandering(d, params)

def meandering_lon(d, params):
    params['ordinate'] = 'lon'
    return meandering(d, params)


# TRIGONOMETRIC PATHS
def sine(d, _):
    import math
    return math.sin(d)

def cosine(d, _):
    import math
    return math.sin(d)

def tan(d, _):
    import math
    return math.tan(d)


# CIRCULAR PATH
def circle_sin(d, params):
    """ Sin axis of circle """
    import math
    r = params['radius']
    theta = d/r
    return r*math.sin(theta)

def circle_cos(d, params):
    """ Cos axis of circle """
    import math
    r = params['radius']
    theta = d/r
    return r*math.cos(theta)


# ELLIPTICAL PATH
def ellipse_perimeter(maj_ax, min_ax):
    """ Returns an estimate for the perimeter of an ellipse of semi-major axis
    maj_ax and semi-minor axis min_ax"""
    # https://www.universoformulas.com/matematicas/geometria/perimetro-elipse/
    import math
    H = ((maj_ax - min_ax)/(maj_ax + min_ax))**2
    return math.pi*(maj_ax + min_ax)*(1 + 3*H/(10 + (4 - 3*H)**.5))
    
def ellipse_maj(d, params):
    """ Axis of ellipse aligned with semi-major axis """
    # https://www.mathopenref.com/coordparamellipse.html
    import math
    maj_ax = params['maj_ax']
    min_ax = params['min_ax']
    circ = ellipse_perimeter(maj_ax, min_ax)
    theta = 2*math.pi*d/circ
    return maj_ax*math.sin(theta)

def ellipse_min(d, params):
    """ Axis of ellipse aligned with semi-minor axis """
    # https://www.mathopenref.com/coordparamellipse.html
    import math
    maj_ax = params['maj_ax']
    min_ax = params['min_ax']
    circ = ellipse_perimeter(maj_ax, min_ax)
    theta = 2*math.pi*d/circ
    return min_ax*math.cos(theta)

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