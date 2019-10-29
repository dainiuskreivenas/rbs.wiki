## Installation

The required dependencies are:
1. [pyNN](http://neuralensemble.org/docs/PyNN/installation.html)
2. [Nest](https://nest-simulator.readthedocs.io/en/latest/installation/index.html) or [SpyNNaker8](http://spinnakermanchester.github.io/spynnaker/3.0.0/PyNNOnSpinnakerInstall.html)
3. Clone the Repository

## Add First Rule

Add new file 'firstRule.py' to the root directory

```
# if using SpyNNaker8:
import pyNN.spiNNaker as sim
# if using Nest:
import pyNN.nest as sim
# IMPORTANT: only one of the above can be imported.

from rbs import *

# required for the pyNN simluation to work
sim.setup(timestep=1.0,min_delay=1.0,max_delay=1.0)

simulationTime = 100

neal = NealCoverFunctions("nest", sim)
fsa = FSAHelperFunctions("nest", sim, neal)

narcBuilder = NeuralCognitiveArchitectureBuilder(sim, "nest", fsa, neal)
narc = narcBuilder.build()

narc.addRule(
   "grab-fruit",
   [
      (True, "monkey-can-reach", ("banana",), "a")
   ],
   [
      ("assert", ("monkey-has", ("banana",))),
      ("retract", "a")
   ]
)
```

More about [Rules](https://github.com/dainiuskreivenas/rbs/wiki/Rules)

More about [Rule Based System](https://github.com/dainiuskreivenas/rbs/wiki/Rule-Based-system)

## First Fact

After the rule line, add a Fact:

```
narc.addFact("monkey-can-reach", ("banana",))
```

At this point the system should be able to scaffold the rules and facts to neurons.

More about [Facts](https://github.com/dainiuskreivenas/rbs/wiki/Facts)

## Run

Finally lets add the following lines of code after adding the Fact

```
# This will apply necessary synapses for the simulation to run.
neal.nealApplyProjections()

# This will run the simulation for 500ms simulated time.
sim.run(simulationTime)

# This will print all the neuron spike times in a list (e.g. '1 6ms' - 1st Neuron spiked at 6ms)
rbs.printSpikes()

# required to clean up the simulation
sim.end()
```
After this just run the python file.



