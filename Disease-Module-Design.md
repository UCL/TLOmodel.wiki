Here are some agreed design principles for when constructing a disease module.

# Module Development

* Refer to the [checklist](https://github.com/UCL/TLOmodel/wiki/Checklist-For-Developing-A-Design-Module) for developing a disease module


# Basic Formatting and Management

* Format the file as per skeleton.py

* Follow all the naming conventions set out in skeleton.py

* Put all files that the module needs to run in the resources folder (and pass the resourcefilepath as an argument into the disease module)

* Note that skeleton.py, mockitis.py and chronicsyndrome.py are all examples of this being  done.

# Useful guides - overall design

* Typically a disease module will be driven by a regular recurring population-level event that will instigate transmission events, progression of disease etc. 
- This event can occur as regularly as you would like - but code the probabilities of events happening such that you can change this frequency later on.
- Make sure that not all the things are changing on the same date.

