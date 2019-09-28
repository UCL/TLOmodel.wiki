### Phase I
1.	Confirm the definition of the disease the sequalae and associated interventions that are within scope for the TLO Model, with reference to the Malawi EHP and the DCP3.
2.	Identify others who are working in related or adjacent areas and confirm the slack channel that will be used for all discussion and documents regarding this module.
3.	Search for and review research articles relating to the disease generally, internationally (preferable original publications of major findings, ‘review articles’ and the DCP3 chapters as a backup) and in the context of Malawi and the region more broadly (typically research articles).
4.	Discussion with team (especially Wingston) about data that is available in Malawi on this topic. Identify and list data sources which are likely to include information on one or more of prevalence, incidence and risk factors for the disease.
5.	Design how this disease will be represented in the model. Consider:
a.	Stages of disease and progression between these, if appropriate.
b.	Symptoms, and these will maps to QALY weights and propensity to seek care
c.	Proximal Causal Factors and the level of evidence for these (remember that we set a high bar) – distinguishing between which factors are already included in the model by modules and which would be new.
d.	Any underlying factors that have been found to be associated with this disease: will the model capture such indirect effects and if not is it important ?
e.	Strategies for parameterisation of each parameter value.
f.	Is this going to be arguably consistent with the [Malawi Treatment Guidelines](https://www.dropbox.com/s/qzmk8fnp07yxf06/malawi%20standard%20treatment%20guidelines%202015.pdf?dl=0), or failing that, international treatment guidelines. 
6.	Consult the high level design decisions [document](https://github.com/UCL/TLOmodel/wiki/Disease-Module-Design) and pose any questions.
7.	Propose this model design the TLO MODEL TEAM. Be prepared for the following questions:
a.	Is the evidence strong enough to assume a causal association between X and Y?
b.	Why is intervention X not included?
c.	I have heard that X causes Y but it’s not shown here: why not?
d.	Is every intervention in the EHP and DCP3 included here?
e.	Is this consistent with the Malawi Treatment guidelines document?
8.	Once agreed, proceed to Phase II.

### Phase II
9.	As feasible and appropriate, conduct data analyses, collate data and/or review literature in order to fully specify and parameterise the model. 
10.	Format the input data/parameters into a format will be suitable for direct read-in by the Model Code. (Typically this will be a ‘long list’ format or table format inside the excel workbook.)
11.	Assemble the model diagram, all the parameters values in the excel workbook, following the ‘Method Template’ file ([template download here](https://www.dropbox.com/s/x91eg5ukqr7d6i9/Method%20Template%2020180705.xlsx?dl=0)).
12.	Confirm how this will relate to other modules; study their formats and discuss with TLO team members how this interaction can work.
13.	Propose the property names that this module will ‘address’ (created by others and read by this module) and ‘own’ (created and managed by this module):
a.	Record properties this module will ‘own’ in the Master Directory of Methods.
14.	Include a draft narrative description of the method (the completeness and formal tone of which would be suitable to be included in a final technical appendix of the whole model). This must:
b.	be fully referenced;
c.	include a reflection on what the biggest limitations are in the module;
d.	list out any modifications that will need to made in the future when any other modules have been completed.
15.	Arrange (via colleagues in York) for an expert in Malawi to review what you have proposed
a.	Look for an expert (See [this list](https://docs.google.com/spreadsheets/d/1n4hkHMTw3-tccxr6EH19kUYxnFdwyFCCRA7FmQvuhok/edit#gid=0) of proposed persons so far).
b.	Edit [this](https://www.dropbox.com/s/m4n0sqdozh6lme1/TLO%20Malawi%20clinical%20specialists%20letter.docx?dl=0) template letter accordingly.
c.	Arrange for TLO PI’s to send out invitation letter on our behalf.
d.	Arrange a meeting (TC) with the expert (with help of York admin team if helpful) and talk them through the design. Ask questions about your proposed abstraction of the disease and the interventions as they relate to the Malawian context.
e.	Log their contact details as part of the Methods template.
16.	Review by TLO TEAM. Be prepared for the following questions:
a.	Is this what really happens in Malawi?
b.	Is there duplication of a property with other modules?
c.	Is the understanding/use of each shared property  the same in your module as in other modules?  (ie. make sure you have resolved any inconsistencies directly with the developer of the other relevant module).
d.	Have you determined how your properties will be populated at on_birth()?
e.	How will this module initiate its properties  at the beginning of the simulation?
17.	Once agreed:
f.	File your methods documents in the dropbox in ‘\04 – Methods Repository’ (NB. This is for final and clean methods documents, not for general working files)
g.	Proceed to Phase III.


### Phase III
18.	Decide how this module will be coded in the python framework. Consult with team members and look and what others have done.
19.	Start a new branch off master and develop your code:
a.	Following the latest version of [skeleton.py](https://github.com/UCL/TLOmodel/blob/master/src/tlo/methods/skeleton.py) and refer to the Wiki for how to interact with other parts of the framework and stylistic conventions 
b.	Invite others to review what you are doing.
c.	Adhere to conventions in terms of file placement, naming etc.
d.	Any files that need to be run are passed into the repository and are labelled as ‘ResourceFile_Module_X’
20.	Test the code of the model
a.	Build-in confirmatory on-the-fly checks using ‘assert’ (refer to Wiki)
b.	Build-in overall test for the performance of the module using ‘pytests’ (refer to Wiki).
21.	Test the epidemiological sense of the model
a.	Produce outputs of key epidemiological indicators
b.	Demonstrate agreement between model output and input data or independent data, as appropriate.
c.	Demonstrate that interventions have the right effect
d.	Test that null scenarios make sense.
22.	Consider having a further consultation with the technical expert in Malawi that will focus on examining the model outputs.
23.	Confirm that methods write up and the content of the methods template exactly reflect the final version of the code.

### Finalisation
24.   Prepare the code for the pull request (see [Pre-PR Checklist](https://github.com/UCL/TLOmodel/wiki/Pre-PR-Checklist))
24.	Ask PI’s to review the code.
25.	Submit a PULL REQUEST
26.	Conduct any follow-up (e.g. if coding style needs to be changed, or some checks fails). 
27.	Inform all persons involved that the module has been completed.