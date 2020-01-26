## When would you use the `LinearModel` helper?

## When would you not use the `LinearModel` helper?

* LinearModel helpers are very much an alpha-feature of the framework!
* The way the class worked is by abstracting the underlying features of Pandas. This comes with a performance cost but we don't know whether this performance cost will be acceptable.

## Where should I setup and store a LinearModel?

* A LinearModel can be created anywhere in your code and stored for future execution. They are not supported as `PARAMETERS` of the modules but can be saved as instance variables (i.e. `self.xxx`) of modules and events. If you do intend to store LMs in this way, we recommend setting up a dictionary in the module's or event's `__init__` method with `self.lm = dict()` and adding any LMs you create to the dictionary with `self.lm['tobacco usage'] = LinearModel(xxx)`. This is to avoid having to initialise many instance variables in your `__init__`.

## Setup a LinearModel

## Calling a LinearModel

## Caveats

* Using the `external=True` flag on a `Predictor` currently has a performance penalty, which may be significant with a large population. We are currently monitoring real-world usage to determine how to modify the code to avoid this.