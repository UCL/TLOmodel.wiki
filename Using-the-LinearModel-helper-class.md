## When would you use the lm.LinearModel helper class?
A common situation in the model is that you want to determine the probability of an event happening for each person and that probability is to be based on characteristics of that person (e.g. their sex and age). Or, perhaps, that the time that a newly infected person is expected to survive with some condition is dependent on some characteristics of persons (e.g. their age at infection and their BMI). In these situations, you could create a lots of statement like this:

```
prob = 0.01
for person_id in df.loc[df.is_alive].index:
   if df.at[person_id,'age_years'] < 5:
       prob = prob * 10`
   elif df.at[person_id,'age_years'] < 10:
       prob = prob * 2
```

Or: 

```
prob = pd.Series(0.01, index = df.index)
prob.loc[df['age_years']<5] = prob.loc[df['age_years']<5]*10
prob.loc[df['age_years']<10] = prob.loc[df['age_years']<5]*2
```

But, this gets messy for lots of conditions and this logic will often need to be used in several places (e.g. initialise_population and in the main module event). So, the LinearModel is a way of neatly containing all the information about how something is determined as a functional of individual characteristics. If you find yourself doing anything like the above, use a LinearModel instead! 


## When would you not use the helper class?

* LinearModel helpers are very much an alpha-feature of the framework!
* The way the class works is by abstracting over direct operations on the Pandas dataframe. We don't know whether this will have a significant performance cost.

## Where should I setup and store a LinearModel?

* A LinearModel can be created anywhere in your code and stored for future execution. They are not supported as `PARAMETERS` of the modules but can be saved as instance variables (i.e. `self.xxx`) of modules and events. If you do intend to store LMs in this way, we recommend setting up a dictionary in the module's or event's `__init__` method with `self.lm = dict()` and adding any LMs you create to the dictionary with `self.lm['tobacco usage'] = LinearModel(xxx)`. This is to avoid having to initialise many instance variables in your `__init__`.



## Setup a LinearModel

* A `LinearModel` is created by specifying its (i) type, (ii) intercept and (iii) one or more `Predictor`s
* See [test examples](/UCL/TLOmodel/blob/master/tests/test_lm.py), and how Panda ops in the Lifestyle module can use the LinearModel class: [test_logistic_application_low_ex](https://github.com/UCL/TLOmodel/blob/82758d07483c89015d66669b398505fb2126b5e0/tests/test_lm.py#L224) and [test_logistic_application_tob](https://github.com/UCL/TLOmodel/blob/82758d07483c89015d66669b398505fb2126b5e0/tests/test_lm.py#L256)
* Outline:
	```
	my_lm = LinearModel(
			    LinearModelType.ADDITIVE,   # or MULTIPLICATIVE or LOGISTIC
			    0.0,  # INTERCEPT CAN BE FLOAT OR INTEGER
			    Predictor('property_1').when(..., 0.1).when(..., 0.2)
			    Predictor('property_2').when(True, 0.01).otherwise(0.02),
				...
			    Predictor('property_n').when(True, 0.00001).otherwise(0.00002)
			)
	```

Here is the canonical example:

```
    baseline_prob = 0.5
    baseline_odds = prob / (1 - prob)
    OR_X = 2   # Odds Ratio for Factor 'X'
    OR_Y = 5   # Odds Ratio for Factor 'Y'

    eq = LinearModel(
        LinearModelType.LOGISTIC,                # We specify the Logistic model
        baseline_odds,                           # The intercept term is the baseline_odds 
        Predictor('FactorX').when(True, OR_X),   # We declare that 'FactorX' is a predictor. Anyone that has 'FactorX' as True, will have a higher odds, as given by OR_X
        Predictor('FactorY').when(True, OR_Y)   # We declare that 'FactorY' is a predictor. Anyone that has 'FactorY' as True, will have a higher odds, as given by OR_Y
    )

    df = pd.DataFrame(data={
        'FactorX': [False, True, False, True],
        'FactorY': [False, False, True, True]
    })

    pred = eq.predict(df)       # We provide the dataframe as an argument to the LinearModel's predict method.
    
    # The result will be as expected.
    assert all(pred.values == [
        prob,
        (odds * OR_X) / (1 + odds * OR_X),
        (odds * OR_Y) / (1 + odds * OR_Y),
        (odds * OR_X * OR_Y) / (1 + odds * OR_X * OR_Y)
    ])

```
## Calling a LinearModel
Pass in a dataframe as an argument to the LinearModel's .predict() method. Note that the dataframe must contain columns that are named exactly as any (non-external) Predictor name. It will return a series with an index equal to index of the dataframe that is passed Thus:
	```
        result = my_lm.predict(df)
	```

Common use cases would be:
* Passing in a subset of the main data frame:
```
result = my_lm.predict(df.loc[(df['is_alive']) & (df['age_years']<5)])
```

* Getting the result for one person and extracting the prediction as a value (not a series):
```
result = my_lm.predict(df.at[[person_id]]).values[0]
```


## Which LinearModelType do I want?
Let y be the output of the model, x_i be indicator variables for a particular condition, beta_0 be the intercept term and beta_i the 'effects' then: 
* The ADDITIVE model will provide: 

   ``` y = beta_0 + beta_1 * x_1 + beta_2 * x_2 + ... ```

* The MULTIPLICATIVE model will provide:

   ``` y = beta_0 * (beta_1 * x_1) * (beta_2 * x_2) * ... ```

The LOGISTIC model is different as it is designed to accept the outputs of standard logistic regression, which are based on 'odds'. Recall that the relationship between odds and probabilities are as follows:
odds = prob / (1 - prob); odds = prob / (1 + prob)
The intercept is the baseline odds and effects are the Odds Ratio. The model returns the *probability* that is implied by the model. 

## Handling Non-Straight-Forward Conditions

### Compound Conditions
alls

### Transformations
slsls

### External Variables

If you have specified an 'external' variable, you must pass it as an argument to the predict method.
	
```
        my_lm = LinearModel(0.0, 
			    Predictor('year', external=True).when(2010, 5).otherwise(1.0)
                           )
        result = my_lm.predict(df, year = 2010)
```


## Caveats

* Using the `external=True` flag on a `Predictor` currently has a performance penalty, which may be significant with a large population. We are currently monitoring real-world usage to determine how to modify the code to avoid this.