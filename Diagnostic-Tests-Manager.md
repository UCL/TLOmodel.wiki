NB. This is a work in progress. See test file here: https://github.com/UCL/TLOmodel/blob/hallett-DiagnosisManager/tests/test_dxmanager.py

## What is the _Diagnostics Test Manager_ and when I use it?
During a Health System Interaction Event, you will often need to simulate the process of a clinician using a diagnostic test to determine some hidden status of the patient that is not readily apparent (e.g. their blood pressure, urine glucose concentration or even very complex things like the drug-sensitivity of bacterial infection). There is quite a lot to consider:
* Which tests to use?
* Which consumable codes do these correspond to?
* What if the preferred test is not available?
* Do the test report the true status of the person with perfect accuracy or is there any error?

It will also be the case that the results of many investigations will not be compiled and considered systematically in a 'diagnostic algorithm'. All of this could be very fiddly! 

It therefore will often make sense to use the Diagnostic Tests Manager. 

## Basic Concepts
* The principle is that there is some __'property'__ of the individual that is not "visible" to the clinician [unlike a symptom, which is] but which is, nevertheless, potentially subject to investigation.

* A particular __'test'__ is something that can be used to examine that property. This may or may not entail the use consumables, and the reporting of the test may be subject to error. This information is stored in a helper class called a `DxTest`. Thus, for example:

```
    # Declare a DxTest
    my_test = DxTest(
        property='mi_status',               # it will return the value of the property 'mi_status
        cons_req_as_item_code=item_code,    # it requires and consumes a particular item
        sensitivity=0.95,                   # it has a 95% chance of returning a positive when the true value is positive
        specificity=0.80,                   # it has an 80% chance of returning a negative when the true value is negative
    )
```

* 'Tests' can be 

## Basic Syntax 


## Examples



