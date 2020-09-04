Some changes have been made to Symptom Manager:

1) We now define a Symptom as an instance of a class called `Symptom`. The class holds information about how that symptoms affects healthcare-seeking behaviour.

2) We must register that Symptom with the `SymptomManager` at the `read_parameters()` part of the module.

3) The `SymptomManager` generates "spurious" occurrences of generic symptoms. This are notionally being caused by disease that are not included in the TLO Model. They have no effect other than to perhaps cause someone to seek care and may contribute to a condition being misdiagnosed. This can be turned on/off when you make the SymptomManager: 
`symptommanager.SymptomManager(resourcefilepath=resourcefilepath, spurious_symptoms=True)`

4) The Disease Module must declare itself to be a disease module.

1) In read_parameters() section of the module, add this:
```
        # Register symptoms that this module will use:
        self.sim.modules['SymptomManager'].register_symptom(
                Symptom(
                    name='inappropriate_jokes',           # <-- the name of the symptom
                ),
                Symptom(                   # <-- multiple symptoms can be declared in one call
                    name='craving_sandwiches',
                    odds_ratio_health_seeking_in_children=1.5, # <-- specify if this symptom increases the likelihood of seeking care (in comparison to that of the 'average' symptom)
                    odds_ratio_health_seeking_in_adults=3.0
                )
                Symptom(
                    name='leg_has_fallen_off',           # <-- declare an emergency symptom like this:
                    emergency_in_adults=True,
                    emergency_in_children=True
                )
        )
```

2) Remove the SYMTOMS = {} declaration

3) No need to identify 'emergency symptoms' with the prefix 'em_'

4) No need to edit healthseekingbehaviour.py: the influence of a symptom registered in this way on healthcare seeking behaviour is handled automatically.

5) In the definition (up by `PARAMETERS` and `PROPERTIES` include this line:
```
METADATA = {Metadata.DISEASE_MODULE}
```


NB. The odds-ratio is giving information about the tendency to seek care in comparison to the 'average symptom', for someone with a particular set of demographic characteristics: the information about this is specified in the `HealthSeekingBehaviour` module.