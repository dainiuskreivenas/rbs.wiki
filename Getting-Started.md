# Installation

The required dependencies are:
1. [pyNN](http://neuralensemble.org/docs/PyNN/installation.html)
2. [Nest](https://nest-simulator.readthedocs.io/en/latest/installation/index.html) or [SpyNNaker8](http://spinnakermanchester.github.io/spynnaker/3.0.0/PyNNOnSpinnakerInstall.html)
3. Clone the Repository

# Add First Rule

Add new file 'firstRule.py' to the root directory

```
# if using SpyNNaker8:
import pyNN.spiNNaker as sim
# if using Nest:
import pyNN.nest as sim
from rbs import RBS

# required for the pyNN simluation to work
sim.setup(timestep=1.0,min_delay=1.0,max_delay=1.0)

var rbs = RBS()

rbs.addRule(
   (
      "grab-fruit",
      (
         [
            (True, "monkey-can-reach", ("banana",), "a")
         ],
         [
            ("assert", ("monkey-has", ("banana",))),
            ("retract", "a")
         ]
      )
   )
)

# required to clean up the simulation
sim.end()
```

# First Fact

# Run