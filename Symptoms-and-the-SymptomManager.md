# Symptoms and the `SymptomManager`

## Symptoms

We define a symptom as an instance of a class called `Symptom`. The class holds information about how that symptoms affects healthcare-seeking behaviour. Symptoms must be registered with the `SymptomManager` in the `read_parameters` method of a `Module` subclass.

## Spurious symptoms

The `SymptomManager` generates "spurious" occurrences of generic symptoms. These are notionally being caused by diseases that are not included in the TLO model. They have no effect other than to perhaps cause someone to seek care and may contribute to a condition being misdiagnosed. This can be turned on/off when you instantiate the `SymptomManager`, for example
```Python
symptommanager.SymptomManager(resourcefilepath=resourcefilepath, spurious_symptoms=True)
```

## Registering symptoms in a disease module

Each disease module must declare itself to be a disease module and register all the required symptoms.

1) In the `read_parameters` method of the module, add (an adaptation of) the following:
```Python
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

2) If present remove the `SYMPTOMS = {}` declaration (an older now deprecated method of declaring symptoms)

3) There is no need to identify 'emergency symptoms' with the prefix `em_`. Symptoms can instead be indicated as emergencies by setting the `emergency_in_adults` and `emergency_in_children` arguments in the `Symptom` class initialiser.

4) There should be no need to edit `healthseekingbehaviour.py`: the influence of a symptom registered in this way on healthcare seeking behaviour is handled automatically.

5) In the class definition (near to where the `PARAMETERS` and `PROPERTIES` class attributes are defined) include this line:
```Python
METADATA = {Metadata.DISEASE_MODULE}
```

NB. The odds-ratio is giving information about the tendency to seek care in comparison to the 'average symptom', for someone with a particular set of demographic characteristics: the information about this is specified in the `HealthSeekingBehaviour` module.

## Using `SymptomManager` in a disease module

The `SymptomManager` class provides two main methods for changing the symptoms associated with one or more persons

### `SymptomManager.change_symptom`

Used to add or remove a disease module as the cause for one or more symptoms from one or more persons.

#### Arguments

  * `person_id`: Integer index or sequence of integer indices, for person or persons to change symptom state for.
  * `symptom_string`: String containing name for symptom (as registered with `SymptomManager`) to change, or if multiple symptoms are to be changed, a sequence of strings corresponding to the names of all symptoms to change.
  * `add_or_remove`: Either `"+"` to add the symptom(s) for the specified person(s) or `"-"` to remove.
  * `disease_module`: The disease module (`Module` subclass) responsible for the symptom change.
  * `duration_in_days`: Integer defining number of days after which symptom should be removed if self-resolving. If set to `None` (the default), the symptom will not self-resolve.
  * `date_of_onset`: The simulation date for symptoms to start. If set to `None` (the default) the symptom change occurs immediately. This should only be set to a non-`None` value if `add_or_remove` is set to `"+"`.

#### Examples

In the below we assume `symptom_manager` corresponds to an initialised instance of `SymptomManager`, `disease_module` to the disease module responsible for the symptom changes, `person_ids` to a list of integer indices for persons in the population dataframe and `symptom_strings` to a list of symptom names associated with the disease module.

_Adding then removing a single symptom for an individual_

```Python
symptom_manager.change_symptom(person_ids[0], symptom_strings[0], '+', disease_module)
symptom_manager.change_symptom(person_ids[0], symptom_strings[0], '-', disease_module)
```

_Adding then removing a single symptom for multiple persons_

```Python
symptom_manager.change_symptom(person_ids, symptom_strings[0], '+', disease_module)
symptom_manager.change_symptom(person_ids, symptom_strings[0], '-', disease_module)
```

_Adding then removing multiple symptoms for a single person_

```Python
symptom_manager.change_symptom(person_ids[0], symptom_strings, '+', disease_module)
symptom_manager.change_symptom(person_ids[0], symptom_strings, '-', disease_module)
```

_Adding then removing multiple symptoms for multiple persons_

```Python
symptom_manager.change_symptom(person_ids, symptom_strings, '+', disease_module)
symptom_manager.change_symptom(person_ids, symptom_strings, '-', disease_module)
```

### `SymptomManager.clear_symptoms`

Used to remove a disease module as the cause for any symptoms currently set.

#### Arguments

  * `person_id`: Integer index or sequence of integer indices, for person or persons to clear symptoms for.
  * `disease_module`: The disease module (`Module` subclass) responsible for the symptom change.

#### Examples

In the below we assume `symptom_manager` corresponds to an initialised instance of `SymptomManager`, `disease_module` to the disease module responsible for the symptom changes and `person_ids` to a list of integer indices for persons in the population dataframe.

_Removing all symptoms for a single person_

```Python
symptom_manager.clear_symptoms(person_ids[0], disease_module)
```

_Removing all symptoms for multiple persons_

```Python
symptom_manager.clear_symptoms(person_ids, disease_module)
```