[Requests](https://docs.google.com/document/d/1FxeeI0c2DxVfTq4MWaOaGTxx7t8N1rJTL010zcjYJH0/edit?usp=sharing)

## A regular event for individual in population

An event scheduled to run every day on a given person. Note the order of the mixin & superclass:

```
class MyRegularEventOnIndividual(IndividualScopeEventMixin, RegularEvent):
    def __init__(self, module, person):
        super().__init__(module=module, person=person, frequency=DateOffset(days=1))

    def apply(self, person):
        print('do something on person', person.index, 'on', self.sim.date)
```

Add to simulation e.g. in `initialise_simulation()`:

```
sim.schedule_event(MyRegularEventOnIndividual(module=self, person=an_individual),
                   sim.date + DateOffset(days=1)
```

## Assign values to population with specified probability

### Assigning True or False at given probability

Assign `True` to all individuals at probability `p_true` (otherwise `False`)

```python
df = population.prop
random_draw = self.rng.random_sample(size=len(df))  # random sample for each person between 0 and 1
df.loc['my_property'] = (p_true < random_draw)
```

or randomly sample a set of rows at the given probability:

```python
df = population.prop
df.loc['my_property'] = False
sampled_indices = np.random.choice(df.index.values, int(len(df) * p_true))
df.iloc[sample_indices, 'my_property'] = True
```

