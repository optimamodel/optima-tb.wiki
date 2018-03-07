## Integration

Integration in the new `model.py` follows the same general processes as before, but introduces a suite of objects to help simplify the workflow and facilitate handling references across objects. 

First, there are four types of fundamental building blocks for the model. Each of these is implemented as a class. Where applicable, member variables store references to other objects - these are Python variables passed by reference, and can thus be interacted with directly.

Note that the primary role of these objects is to facilitate fast and correct integration of the system. A secondary role is to facilitate access to relevant quantities for plotting. It is expected that user input is provided in other, more convenient forms, and will be mapped onto these objects as required. Indeed, **currently these objects are invisible to the user**, because they are automatically built within `model.py` and are accessed indirectly via methods of the `ResultSet` object. **So this documentation is presently purely a technical note**.

### Variable (base class)

All of the 4 fundamental units are derived from the `Variable` object. A variable contains

- A `uid` which is an instance of a UUID object. This provides a unique identifier for all of the objects within a single model/result
- A `label` which is a human-readable name to identify the variable
- A `vals` array, which is an array of numbers with as many entries as there are time points in the simulation. The quantity that these values correspond to depends on the type of object
- An `is_fraction` flag that indicates whether the quantity is in fractional units or not. 

### Compartment

[[graphics/Compartment.png]]

A `Compartment`  represents one of the compartments specified in the 'Compartments' sheet of the cascade workbook. For each population, there is one `Compartment` for every entry in that sheet. `Compartments` have the following key features:

- The `vals` attribute for the compartment object represents its population size (i.e. `popsize`)
- The `label` attribute matches the 'Code Label' in the cascade workbook.
- Boolean flags for birth, death, and junction compartments (`tag_birth`,`tag_dead`, and `is_junction`, respectively)
- A list of Link objects, `inlinks`, that represents flows into the compartment
- A list of Link objects, `outlinks`, that represents flows into the compartment

### Link

[[graphics/Link.png]]

A link represents one of the transitions specified in the 'Transitions' sheet of the cascade workbook. For each population, there is one `Link` for every entry in the transition matrix - note that this means there are separate instances of a `Link` object for any repeated tags. There is also an instance of a `Link` object between corresponding pairs of compartments between any two populations that have transfers between them. The transfer links are stored in the source population. A `Link` draws its value from a `Parameter` object. A `Link` has the following key features:

- The `vals` attribute for the link represents how many people are being moved from one compartment to another at a given time. The rule is `popsize[ti+1]=popsize[t]+link_value[t]`. To apply a link, the link value is subtracted from the source compartment, and added to the destination compartment. These values correspond to the actual number of people moved at each time step (after incorporation of any constraints to prevent negative compartment sizes)
- The `label` attribute of the `Link` corresponds to the `label` of the `Parameter` object that the `Link` obtains its value from - this is not really necessary, but is present to improve backwards compatibility
- The `source` attribute is an instance of a `Compartment` object, corresponding to the source compartment
- The `dest` attribute is an instance of a `Compartment` object, corresponding to the destination compartment
- The `parameter` attribute is an instance of a `Parameter` object, corresponding to the `Parameter` supplying values for the link
- The `target_flow` variable stores the calculated flow rate before any constraints to prevent negative compartment sizes. The `target_flow` differs from the Link's `Parameter` value in that the `target_flow` is always in units of number of people. If a `Parameter` has units of `fraction`, then the conversion into number of people depends on the source compartment's size. If there are multiple links deriving from the same `Parameter`, then even though they all start with the same fraction value from the `Parameter`, their `target_flow` values will be different because their source popsizes are different, even before they are constrained to prevent negative compartment sizes. 
- The `is_transfer` flag identifies whether the `source` and `dest` compartments belong to different populations. If a `Link` represents a transfer, then some additional rescaling is performed when the link values are computed. 

### Characteristic

[[graphics/Characteristic.png]]

A characteristic represents a grouping of population sizes, with optional normalization. In each population, there is one `Characteristic` object for every entry in the 'Characteristics' sheet in the cascade workbook. A characteristic may be used within other characteristics and in parameter computation. A `Characteristic` has the following key features:

- The `vals` attribute represents either a number of people, or a fraction of people (depending on whether the denominator is set or not)
- The `includes` attribute is a list whose elements are either `Characteristic` or `Compartment` objects. At each timepoint, the `vals` attribute of the objects in the `includes` list are summed together to calculate the value of the current `Characteristic`
- The `denominator` attribute is optionally provided as a `Characteristic` or `Compartment` object. If provided, at each timepoint the sum of the `includes` objects will be divided by the `vals` attribute of the `denominator`. The most common usage scenario for this is to define a characteristic corresponding to a prevalance (e.g., where the `includes` list sums up the number of infector people, and the denominator is a characteristic including all people in the population). If a `denominator` is supplied, then the `is_fraction` flag is `True` for the `Characteristic`
- The `update(ti)` method is called during integration, and computes the `vals` attribute at time index `ti` based on the `includes` and `denominator` objects
- The `dependency` flag indicates whether the value of the characteristic needs to be computed during integration or not. A `Characteristic` is dependent if it is used in a `Parameter` function. If `False`, then the value of the characteristic will be computed at the end of integration using vectorized operations for efficiency.

### Parameter

[[graphics/Parameter.png]]

A parameter object provides a way to compute variables based on the value of other variables, either for use as simulation outputs, or to dynamically compute transition rates (i.e. `Link` values) during integration. There is one `Parameter` object for every entry listed in the 'Parameters' sheet of the cascade workbook, plus an additional `Parameter` for every pair of populations that has a transfer between them. Note that there is only one transfer `Parameter` for every pair of populations, but there is a `Link` between every corresponding compartment within those populations - so for example, aging from `0-4` to `5-14` will have a single `Parameter` representing the total number of people changing populations, and there would be links between `[0-4 Sus]->[5-14 Sus]` and `[0-4 Vac]->[5-14 Vac]`. The `Link.is_transfer` property enables the appropriate disaggregation of the net transfer rate to be carried out in these cases. 

A `Parameter` has the following key features:

- The `links` attribute stores a list of `Links` that derive their value from the `Parameter` object. If this list is empty, then the `Parameter` is either a dependency for another `Parameter`, or an `Output` object.
- The `vals` attribute represents either a transition rate (in units of fraction/probability or number of people) or otherwise a quantity with unknown units. If a parameter represents a transition rate, its units are assumed to be annualized, and will be converted to timestep-based values during integration (the method for conversion depends on the `is_fraction` attribute of the `Parameter`)
- At construction, the `Parameter` is loaded in with values supplied from the `parset` if values are available. The `f_stack` attribute optionally specifies a function that is used to compute the value of the `Parameter` based on other variables. This corresponds to 
- The `f_stack` optionally specifies a formula that is used to compute the value of the `Parameter` dynamically
- If an `f_stack` is provided, the `deps` list contains a list of objects whose values are used in the `f_stack` formula. Allowed objects are `Compartments`, `Characteristics`, and `Parameters`. A `Characteristic` or `Parameter` that appears in a `deps` list is considered a dependency and the value of that object needs to be computed during integration. 
- The `dependency` flag indicates whether the value of the parameter needs to be computed during integration or not. A `Parameter` is dependent if it appears in the `deps` list of another `Parameter`, or if the `links` list is not empty (which indicates the parameter value is required during integration to supply the flow rates for the links).
- The `scale_factor` rescales the parameter value when computing transition rates (it is only used when the `Link` value is computed)
- The `limits` property optionally specifies lower and upper bounds for the parameter value. These are hard limits that are applied right before the `Link` values are computed, so they are implemented after any programs or special operations (i.e. interactions) are computed. However, the `scale_factor` is applied afterwards so the limits may be violated if the scale factor is not `1.0`
- The `update(ti)` method is called during integration, and computes the `vals` attribute at time index `ti` based on the `f_stack` if it is not `None`
- The `source_popsize(ti)` method is used to compute the number of people reached by this `Parameter` at time index `ti`, which is required when computing `Program` disaggregations if the `Parameter` is in number units. The `source_popsize` is defined as the sum of the source compartment sizes for every `Link` whose parameter is supplied by this `Parameter` i.e., it is `sum([Link.source.vals[ti] for Link in Parameter.links])`. As this value may be accessed multiple times when computing programs, it is internally cached for efficiency.

Note that transfer parameters currently do not support having a function - instead, they only draw their values directly from interpolated data. 

##### Planned further development

It is planned that `Links` will be allowed to be specified in the `deps` list at some point in the future, which will help compute relevant quantities for applications - as the `Links` derive their values from `Parameters`, a `Parameter` that has a `Link` in its `deps` list cannot be a `dependency` because its value can only be computed after integration is finished.

### ModelPopulation

[[graphics/Population.png]]

A `ModelPopulation` stores the cascade consisting of the base objects listed above, all associated with a single population. It has the following key features:

- `comps` is a list of `Compartment` objects
- `characs` is a list of `Characteristic` objects
- `links` is a list of `Link` objects
- `pars` is a list of `Parameter` objects
- The `getComp(label)`,  `getLinks(label)`, `getCharac(label)`, and `getPar(label)` methods return their respective objects based on the `label` attribute, which allows objects to be located within a population based on their name. This is implemented as a dictionary lookup to improve performance
- The `popsize(ti)` method returns the number of people in all compartments (except birth and death) at timepoint `ti`. However, typically this value is accessed via a `Characteristic` which improves efficiency (such a `Characteristic` is typically defined anyway, so that it can be used as an output or in a `Parameter` function). 
- The `genCascade` function takes in a `settings` object, and constructs and wires together all of the compartments, characteristics, links, and parameters required. It is called automatically by the `ModelPopulation` constructor. 

##### Planned further development

- One target for code cleanup is to implement `popsize` caching in the same way as a `Parameter` caches its `source_popsize`, which would allow `settings.charac_pop_count` to be removed.
- The `genCascade` function contents can be placed directly in the constructor

### Model

The `Model` object is a class that contains all of the `Populations` for a simulation, and has methods to perform integration. Its key attributes are:

- `pops` is a list of `ModelPopulations`
- `pset` is optionally a `ModelProgramSet` (see [New programs](New-Programs) for more information)
- `contacts` specifies weightings for interactions between populations
- `sim_settings` contains settings for integration e.g. start and end time, step size
- `programs_active` indicates whether programs should be used in the simulation

The key methods are

- `build` which constructs required populations. As noted above, the `ModelPopulation` constructor instantiates objects representing the cascade within a population. However, if transfers are present, then there are also `Parameters` and `Links` representing cross-population interactions. These are stored in the source `ModelPopulation` so that they can be treated the same as all other `Parameters` and `Links` during integration, but they are instantiated by `model.build()` because they are intrinsically properties that intrinsically span populations. 
- `process` which actually integrates the simulation
- `calculateOutputs` which generates a `dict` of output values for use in `ResultSet` objects
- `runModel` which wraps building, processing, and computing results. The input consists of settings, a `parset`, and optionally a `progset`, and the output is a `ResultSet`

#### Building

Building the model proceeds in the following stages

1. `ModelPopulation` objects are instantiated
2. Initial characteristic values are disaggregated and used to supply the initial compartment sizes, which are loaded into the `Compartment` objects
3. Populate the `Parameter` objects with interpolated data values, for all data that is present
4. Instantiate the `Parameter` and `Link` objects associated with transfers, and populate these `Parameter` objects with the transfer data values
5. Instantiate a `ModelProgramSet` based on the supplied `progset` if one was provided. Use `ModelProgramSet` methods to calculate the budget allocation and to perform necessary precomputations (see [New Programs](New-Programs))

#### Integrating

[[graphics/Integration_workflow.png]]

The integration workflow is essentially the same as before. It consists of an interative process, alternating between updating the compartment sizes, and updating the link values. The stages are as follows

- In the first stage, `model.stepForward()`, compartment values are updated using the `Links`. Each link reads the current value of its source `Parameter`, and then this value is rescaled to convert annualized units into timestep units, fractions into numbers of people, and to prevent the source compartment from having a negative size. The compartment sizes are then updated based on the link value. 
	- First, the proposed link values are computed. Then, if a compartment would become negative, all of the outgoing links for that compartment are rescaled such that the total number of people leaving matches the compartment's size. Note that only people currently in the compartment are eligible to leave the compartment, so it is not possible for new inflows to contribute to outflows.
	- If a link is a transfer, then it needs to be rescaled by the total number of people in the population. Each link first recieves a copy of the transfer's parameter value. This value is then rescaled by the ratio of the link's source compartment size to the number of people in the population. This means that the net flow from one population to another is fixed, and distributed across all of the cross-population links in proportion to the source compartment sizes. 
- After the first stage, people may have been moved into Junction compartments. These Junction compartments are used to distribute people, but they do not store people themselves. Thus, the Junctions are immediately flushed by using all of the Junction's outgoing links. This is implemented in `model.processJunctions()`. The calculation is similar to `stepForward()` but somewhat simpler because the `Parameter` objects supplying values for transitions out of junctions are assumed to have fractional units that are not probabilities, which limits the number of cases for rescaling. The junctions are flushed by first computing the total number of people that need to leave the junction, and then normalizing each outgoing link by that number, such that the number of people in the junction are distributed across all of the outgoing links in proportion to the link's value.
- Next, the parameter values are updated using `updateValues()`. First, all dependent characteristics are updated using the new compartment sizes computed in the first stage. These are updated in the order defined in the cascade workbook, so that any dependent characteristics are updated before being used by other characteristics. 
- Then, if programs are active, the program-supplied values for parameters are computed using the `ModelProgramSet`, but are stored separately and not applied yet - they are only applied in the next step so that the updates take place in dependency order
- Finally, the parameter values are updated. The parameters are updated one parameter at a time, in the order they appear in the cascade workbook. This allows dependent parameters to have any special calculations or programs applied to them before being used by other parameters. The sequence of updates is
	- First, if a program has a function, that function is evaluated
	- If programs are active, the current time is between the program start and stop years, and the `ModelProgramSet` returned a value for the parameter, then the parameter value is overwritten using the program-supplied value
	- If a special calculation is required (e.g. force of infection, which takes into account contacts/interactions across populations) then this is performed and the parameter values are again updated
	- If the program has limits, the value is clipped to the allowed range

These integration functions are looped over using `model.process()`. At the end of integration, the values for non-dependent characteristics and compartments need to be computed. This also performed in `model.process()` 

##### Planned further development

- Dependencies could be reordered as required, so that they could be defined out of order. This would also allow internal automatic transfer parameters and links to appear in parameter dependencies, because they would be reordered and resolved 


