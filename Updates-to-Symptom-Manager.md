Some changes have been made to the way to register Symptoms for use in the Symptom Manager. This is to allow information to be tied to the declaration of Symptom on how the symptom is related to healthcare-seeking behaviour.

But, it's still easy:
1) In read_parameters() section of the module, add this:
```
        # Register symptoms that this module will use:
        self.sim.modules['SymptomManager'].register_symptom(
                Symptom(
                    name='inappropriate_jokes',           # <-- the name of the symptom
                ),
                Symptom(                   # <-- multiple symptoms can be declared in one call
                    name='craving_sandwiches',
                    odds_ratio_health_seeking_in_children=1.5, # <-- specify if this symptom increases the likelihood of seeking care (above that of the 'average' symptom)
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

4) No need to edit healthseekingbehaviour.py: the influence of a system registered in this way on healthcare seeking behaviour is handled automatically.

