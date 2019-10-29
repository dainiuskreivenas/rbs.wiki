# Neural Cognitive Architecture

Neural cognitive architecture is a builder type of module.

### Example

```
from rbs import *

neal = NealCoverFunctions("nest", sim)
fsa = FSAHelperFunctions("nest", sim, neal)
narc = NeuralCognitiveArchitectureBuilder(sim, "nest", fsa, neal).build()
```

### useBasesFile(basesFile)
Loads IsA rules from a base file. 
```
rbs = NeuralCognitiveArchitectureBuilder(sim, "nest", fsa, neal).useBasesFile("bases").build()
```
Bases File example:
```
animal
mammal
bird
monkey
canary
@@@@@@@
canary isA bird
monkey isA mammal
bird isA animal
mammal isA animal
@@@@@@@
```

