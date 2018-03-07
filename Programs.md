### Programs

Transitions between compartments are governed by parameters (whether directly, or indirectly via parameter dependencies). The role of Programs is to provide a function that computes parameter values as a function of spending. A program has the following features

- A set of parameters in the cascade that the program will provide values for
- A set of attributes that are effectively dependent parameters internal to the program, that are used to compute the cascade parameter values
- For each target parameter, a function that maps the attributes onto the parameter value

For example, consider the program below

**Name: DS Targeted Diagnosis Program**

Attribute ID | Attribute Name
--- | ---
`sens` | Sensitivity (Detection Probability)                  		
`lat_ident` | Latents Identified (Per DS-TB Case)                  
`effic    ` | Latent Treatment Efficacy (After Completed Treatment)
`adher    ` | Latent Treatment Adherence Probability (Yearly)      
`dur      ` | Latent Treatment Duration (Months)     

Impact parameter | Function
--- | ---
`lteyes_rate ` | `lat_ident`
`lteno_rate  ` | `lat_ident*(1-adher)`
`ltesuc_rate ` | `lat_ident*(1-(1-effic)^(12.0/dur))`
`spddiag_rate` | `sens`
`snddiag_rate` | `sens`

This program has 5 attributes, and a set of 5 impact parameters (target parameters) some of which directly correspond to attributes, and some of which are derived from the attributes. Each attribute gets a time-varying entry in the databook for the user to supply values. The impact parameters can only depend on attributes of the program (i.e., they _cannot_ refer to attributes in other programs, cascade parameters, or characteristics).

A program can also supply parameters for only some populations. These are specified in the databook, where the user specifies which populations each program targets. 

Finally, all programs have a **unit cost** which is used to calculate coverage on the assumption that the number of people covered is given by dividing spending on the program by the unit cost. In this case, the program's coverage will be a number of people. Alternatively, the unit cost can be interpreted as the cost required to increase the fraction of the population covered by 1 percent. Then the program's coverage will be a fraction. 

Keep in mind for the follow section, that the impact parameter has the same units as the transition parameter, which is either a number of people, or a probability, and the impact parameter is given by multiplying the coverage by the impact function.

### Computing coverage

Coverage of a program is assumed to be aggregated. That is, the number of people covered are uniformly distributed across the populations that it reaches, in proportion to their relative sizes. So for example, if a program is allocated $500 and the unit cost is $2, then 250 people will be covered. Suppose it reaches populations `A` and `B`. Then the program will reach `A/(A+B)` people in population `A`, and `B/(A+B)` people in population B. So if there were 2000 people in population `A` and 500 people in population `B`, then the program would reach 200 people in population and 50 people in population B.

Recall that a population contains a copy of the entire cascade, so when we say that 200 people were reached in population `A`, this number is _global_ to the entire cascade in that population. In cases where programs have multiple effects that are not mutually exclusive, the entire coverage can be applied to every parameter. For example, if a program affects both treatment uptake and treatment success, it may make sense to use the entire coverage of 200 people to compute the impact for each parameter. On the other hand, if the transitions are mutually exclusive (e.g. a person can be smear-positive (SP) and have treatment uptake, or smear-negative (SN) and have treatment uptake, but they cannot be both SP and SN) then the coverage may need to be distributed across the transitions. This is done by disaggregating parameters across their source compartments. In the case of SP and SN, the relevant compartments might be diagnosed SP (SPD) and diagnosed SN (SND). Of the 2000 people in population `A`, suppose 400 were SPD and 100 were SND. Then, the 200 people covered by the program would be further disaggregated into 160 SPD and 40 SND. 

To control this disaggregation process, the target parameters are further classified into 'treatment groups'. Transitions are considered to be mutually exclusive within the same treatment group. For example,

Impact parameter | Function | Impact group
--- | --- | ---
`lteyes_rate ` | `lat_ident` | `a`
`lteno_rate  ` | `lat_ident*(1-adher)` | `b`
`ltesuc_rate ` | `lat_ident*(1-(1-effic)^(12.0/dur))` | `c`
`spddiag_rate` | `sens` | `d`
`snddiag_rate` | `sens` | `d`

This indicates that the first three parameters each use the entire coverage of the program (within a given population) while the last two parameters split their coverage across their source compartments. To identify the source compartments, it is necessary to

1. Identify the cascade parameter with the same 'Code Label' as the program's 'Impact Parameter' 
2. Find the corresponding 'Transition Tag' for the cascade parameter
3. Use the 'Transitions' matrix to find the 'Code Label' of the source compartment (the row in the matrix)
4. Use the 'Compartments' sheet to find the corresponding name of the compartment

Note that while a program can target any parameter, disaggregation is only performed when targeting a transition parameter. That is, any non-transition parameters which are targeted (such as the number of people on ART, `num_art`) are implicitly considered to be in their own impact group. 

To summarize, disaggregation is performed by first adding together all of the compartments with the same impact group that are reached by a program, across all populations, and then dividing an individual link's source compartment size by that number. This normalization constant is used to scale both the coverage and the impact (see below). In code, the `source_element_size` corresponds to the source compartment for the individual link, and the `source_set_size` is the sum over all relevant compartments.

Finally, note that disaggregation is _only_ required when the coverage is specified as an absolute number of people - if the coverage is specified as a fraction, then this same fraction is used in every population and source compartment.

### Computing impact

The baseline impact value for a program is given by multiplying the program's coverage (in number of people) by the program's impact functions. That is

1. The program's net coverage is computed based on the budget and unit cost
2. The program's impact functions are evaluated to compute initial values for each parameter
3. The final net parameter values are computed by multiplying the initial values by the net coverage. Note that the net coverage could be specified either as a fraction or a number of people, so the impact functions need to be in the corresponding units as well. This responsibility is delegated to the `Program` object - that is, it is expected that a program's coverage can be multiplied by the program's impact function, without any unit conversion. 

Since this calculation can be performed independently of the population sizes, it is precomputed prior to integration in `model.py:preCalculateProgsetVals()`. 

During integration, the net coverage and net input undergo several scalings. The impact is computed one transition parameter at a time. For each program that reaches that transition parameter

1. The program's net coverage and net impact are converted into timestep-based values. It is assumed that fraction values are NOT probabilities, and that population values are uniformly distributed. So fractions per timestep remain the same (e.g. if 50% of the population is covered, then this is true every quarter). This works because the fractional coverage is dimensionless, whereas a fractional _rate_ is not. But if 10000 people are covered, this is assumed to be per year e.g. 2500 people per quarter. This is a subtle difference - in theory, time-independent coverage could also be specified as a number of people. But this mapping is currently assumed by the code. _Check with Kedz why this is assumed?_
2. If the program's coverage is an absolute number of people, both the net coverage and the net impact are disaggregated as described above. Otherwise, the values are considered to have been disaggregated already and are passed on to the next step
3. The disaggregated fractional coverage and impact are added to a list. The fractional coverage is the fraction of the source compartment for the current transition that is covered by the program. That is, suppose a program has a net coverage of 100, it reaches 500 people, and the link in question has a source compartment with 200 people. The number of people reached by the program is 100*(200/500)=40, and the fractional coverage is 100/500 = 0.2 = 40/200, which means that 20% of the source compartment has been reached by the program. 
4. After iterating over all of the programs reaching the transition parameter in question, we have a list of fractional coverages of each program, and a list of disaggregated impact values in the appropriate units for the parameter. If the sum of the fractional coverages is greater than 1, then the impact list is normalized by the sum of fractional coverages. **Note that this step assumes that the coverages do not overlap i.e. only one program can reach any given subset of the source compartment**.
5. The impact list is assumed to have the same units as the transition parameter (as stored in the `link` object). However, the link object is expected to be in annualized units. Therefore, the impact list is rescaled accordingly. If the link has a fractional rate (this is _not_ the same as fractional coverage in the `Program`) then the impact list is rescaled probabilistically, but if it has a number of people, then it is rescaled linearly. 
6. Finally, the impact list is summed to provide the value for the parameter

If a program reaches a parameter that is _not_ a transition parameter (e.g., `num_art`) then its net impact value will be added to the impact list. As there is no source compartment, there is no concept of coverage. If multiple programs target the same non-transition parameter, their impacts will be added to provide the parameter value without any normalization.

##### Maximum impact coverage

Note that this implies for a single program, the value of the impact parameter computed based on the cascade formula and databook values corresponds exactly to the transition parameter value _for complete coverage_. To have complete coverage, the program must either 

- Have a fraction coverage value of `1.0`
- Have a numerical coverage value equal to the sum of source compartments for a given transition parameter (i.e. reach the maximum aggregated number of people it could possibly reach)

##### Interactions between programs

Note that because coverages do not overlap within a compartment, programs compete to control the transition parameter value, and the final parameter value is a weighted sum of all of the programs that contribute. 

### Implementation

A `Program` is the fundamental unit for the Programs system in OptimaTB. It contains

	self.t = Time index for data
	self.cost = Spending data
	self.cov = Coverage data
	self.cost_format = cost_format
	self.cov_format = whether coverage is a fraction or a number
	self.attributes = attributes local to the program
	self.target_pops = labels for target populations
	self.target_pars = labels for target parameters
	self.func_specs = functions for computing impact

The `Program` also supplies key methods

- `getCoverage` - return coverage as a function of spending
- `getImpact` - return impact as a function of coverage
- `getBudget` - return budget as a function of coverage (i.e. inverse of the cost-coverage function)
- `interpolate` - program attributes are time-varying but may contain missing data, this function fills missing values
- `getDefaultBudget` - returns the interpolated spending on the program based on stored data

Recall that the impact parameter is the impact function multiplied by the coverage. This calculation is implemented in `getImpact`. 

Typically, `Program` object are instantiated from within a `ProgramSet`. The `ProgramSet` is quite lightweight, its main role is to construct an array of programs given `data` and `settings`. This in turn is generated by `project.makeProgset`. 

### Connection to `model.py`

At a high level, to run a simulation with programs requires calling `project.runSim` with

- a `parset`
- a `progset` 
- some `options` from `defaultOptimOptions()` specifying among other things the program start and end year and initial budget allocation

Then, between the program start and end years, the program impact values will be used as transition parameters, while for years outside this range, the standard parameter values will be used.

Interally, the program calculation is split into two parts

- Computing the budget, net coverage and net impact (irrespective of actual population sizes) which is done as part of building the model in `model.py:preCalculateProgsetVals()`
- Computing the dynamic coverage disaggregation, and computing parameter values accounting for multiple programs reaching the same parameter, which is done during integration in `model.py:updateValues()`

##### Precomputation

The dynamic disaggregation and mapping impact to transition parameter is described in detail above. The precomputation before integration starts is described here. First, the budget is passed in via `init_alloc` in the options. 

- If `alloc_is_coverage` is `True` then this indicates that the 'budget' has been supplied as a coverage rather than spending. In that case, `prog.getBudget(coverage=alloc)` is used to convert the coverage back to an equivalent spending value

_Warning - `model.py:259` suggests that `alloc_is_coverage` is overwritten?_

Init alloc comes from 

	init_alloc = self.sim_settings['init_alloc']

Next, the dict `prog_vals` is initialized as follows

    self.prog_vals[prog.label] = {'cost':prog.getBudget(coverage=alloc), 'cov':alloc, 'impact':{}}
    self.prog_vals[prog.label] = {'cost':alloc, 'cov':prog.getCoverage(budget=alloc), 'impact':{}}

Finally, the impact value is computed via

	prog.getImpact(cov, impact_label=par_label, parser=self.parser, years=years, budget_is_coverage=True)

Note that program attributes (in `prog.attributes`) could vary over time. Thus impact values could be

- full arrays if the attributes vary over time
- single-element arrays if the attributes are constant
- scalars in the case that an impact function has no attributes.

The impact is stored on a program label/parameter label key (i.e. without reference to population)

	self.prog_vals[prog.label]['impact'][par_label] = prog.getImpact(cov, impact_label=par_label, parser=self.parser, years=years, budget_is_coverage=True)


### Spending calculation


### Program definition

Two level process

- Cascade defines a program template in terms of attributes and parameters reached. Example might be 'Strain diagnosis program'
- Databook defines actual programs as instances of program templates, reaching particular populations and with independently set parameter values and unit costs. Examples might be 'Enhanced Mass Screening at PHC facilities' and 'Mass Screening/Outreach in High Risk Areas' (both instances of strain diagnosis programs)

The `prog_label` refers to the databook label e.g. 'Enhanced Mass Screening at PHC facilities' has `ENH-MS-PHC`. The program type refers to the cascade code label e.g. 'Strain Diag Program' is `pt_str_diag`. The link between the two is made in the Databook program details section where the program full name is matched with a template full name. 

