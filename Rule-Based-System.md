# Rule Based System

Rule based system is a builder type of module.

### Example

```
from rbs.rbs import RuleBasedSystem

rbs = RuleBasedSystem(sim, "nest").build()
```

## API's

### useRuleGenerator(generator) 
Change the generator to be used for building rule networks available at rbs.network.generators namespace. Default generator used is: SequentialRuleGenerator.

### useStorageFile(file)
Saves and loads generated network topology in the specified file using dill module.

### useBases(baseFile)
Loads IsA rules from a base file. [TODO]
