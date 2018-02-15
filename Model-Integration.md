### Model integration

This page outlines how integration of the model in Optima TB is carried out

### Nodes and Links

The model is assembled as a series of compartments and transitions between them, which maps directly onto a graph structure of nodes and links, which are used to store the actual objects in memory. 

##### Nodes

A node is the (abstract) base class for compartments and populations 

    self.label = label   
    self.index = index   
    self.num_outlinks = 0
    self.outlink_ids = [] - Tuple
    self.inlink_ids = [] - Tuple

Note that the second element of each tuple is the storage id of the link. The first element of each tuple is the storage ID of the superset container (e.g. `ModelPopulation`)

    makeLinkTo(self, other_node, link_index, link_label, is_transfer=False) - RETURNS a link

Note that the `outlink_ids` and `inlink_ids` are supplied by the user as `link_label` in the above function, and thus in principle could be anything. In practice these are numerical indices, and the `ModelPopulation` maintains a dict `link_ids` that maps these indices to parameter names. 

The `outlink_ids` refer to links that remove people from the node, and the `inlink_ids` refer to links that populate this node.

##### Variables

These represent raw values and are used to store dependencies, such as characteristics, or parameters that are not linked to transitions

    self.vals = np.array([float(val)]) 
    self.val_format = 'number'
    self.val_format = 'fraction'

##### Links

These are used to represent interactions between compartments. Links inherit from `Variable` and additionally contain

    index_from
    index_to
    label_from
    label_to
    scale_factor
    is_transfer

The `is_transfer` flag would be `True` if the `to` and `from` compartments were contained in different `ModelPopulation` nodes.

##### Compartments

The `Compartment` inherits from `Node` and incorporates several extra properties

    self.popsize = np.array([float(popsize)])   # Number of people in compartment.
    self.popsize_old = None                     # An array that stores old popsize values in the case of junctions (and perhaps other overwriting).
    self.tag_birth = False                      # Tag for whether this compartment contains unborn people.
    self.tag_dead = False                       # Tag for whether this compartment contains dead people.
    self.junction = False

##### Population

Population also inherits from `Node` and wraps up the cascade for a single population. Note that since a population contains a copy of the cascade, it has associated with it a set of compartments and a set of links corresponding to those compartments. 

    self.comps = list()         # List of cascade compartments that this model population subdivides into.
    self.links = list()         # List of intra-population cascade transitions within this model population.
    self.deps = list()          # List of value arrays for link-dependencies (both characteristic and untagged parameters) required by model.
    self.comp_ids = dict()      # Maps label of a compartment to its position index within compartments list.
    self.link_ids = dict()      # Maps cascade transition tag to indices for all relevant transitions within links list.
    self.dep_ids = dict()       # Maps label of a relevant characteristic/parameter to its position index within dependencies list.
    self.t_index = 0            # Keeps track of array index for current timepoint data within all compartments.
    self.id = index             # A numerical id of the Population. Ideally corresponds to its storage index within Model container.

The population object contains `genCascade` which is the function that constructs a set of `compartments` and `links` corresponding to a cascade. 

`link_ids` is a dict where the keys are the name of tags, like `vrate` and the value is an array of links. This captures the case where a single tag is used for multiple links e.g. `doth` for death from other causes may appear in several populations. In which case, there would be a separate `link` object for each of them. These links would all have the same `link_label` but would have different input and output compartments.

Similarly, some characteristics exist only as outputs, and some parameters exist as dependencies that are only used for outputs or when computing transitions. These are stored in a single dict `dep_ids` noting that this does also imply that `ids` need to be unique across both characteristics and parameters. 

It's worth keeping in mind then that everything constructed at the population level is bound to the parent population - specifically, dependencies are variables that aren't attached to any node internally, but by virtue of appearing in a `ModelPopulation`'s `dep_ids` dict, they are associated with that population. Certainly, the notion that every population has its own cascade is reflected in the compartments, links, and dependencies present in the `ModelPopulation`. It's also important to be aware how the fields in `cascade.xlsx` are reflected in the computational graph used for integration. Specifically, a cascade is _specified_ as

- A set of compartments - these map to `ModelPopulation.comps[id]` where the `id` is the 'Code Label' in the 'Compartments' sheet
- A set of transitions - these map to `ModelPopulation.links[id]` where the `id` is the 'Transition Tag' in the 'Parameters' sheet (also used in the 'Transitions' sheet)
- A set of characteristics - these map to the initial value of the compartment `ModelPopulation.comps[id]` if an entry point is specified, and to `ModelPopulation.dep_ids[id]` otherwise where `id` is the 'Code Label' in the 'Characteristics' sheet
- A set of parameters - these map to `ModelPopulation.links[id]` if the parameter is associated with a 'Transition Tag' and to a dependency otherwise. 

##### Potential changes

- The `ModelPopulation` doesn't have any links directly, so this suggests that member variables like `outlink_ids` could be moved from `Node` to `ModelCompartment`
- Similarly, `Variable` could inherit from `Node` and therefore have an ID associated with it (it already does, in `dep_ids`)
- At the moment, node IDs are reused across populations - what if they were globally unique?
- Could consider 
- While the cascade/population split facilitates constructing the network, a single graph might be simpler for integrating the network. Disaggregating transfers might still be tricky but perhaps this could be done in a unified way?

### Model 

The `Model` class is the highest level in the hierarchy and stores an array of populations. Thus, it contains the graph for the entire network (although the populations are only implicitly connected because the inter-population connections are stored within the populations themselves). As the `Model` is the highest level in the hierarchy, it also contains the methods for integrating the system as a whole. Integration is divided into two key steps

- `build()` - perform one-off initialization including converting the cascade (`settings`) into a set of nodes, links, and variables, and precomputing the program impact values
- `process()` - performs the integration

### `build()`

Building the model proceeds in the following stages

1. `preCalculateProgsetVals()` is used to precompute program coverage and impact (but not accounting for actual population sizes)
2. Initialize `self.pops.append(ModelPopulation(settings=settings, label=pop_label, index=k))` which constructs the model graph
3. Map initial characteristic values to initial compartment sizes
4. Map ParameterSet values onto Link objects and onto dependent variables
5. Make links at the `model` level corresponding to transfers

Again, note that the links corresponding to transfers are instantiated in `Model.Build()` but are stored in `ModelPopulation.links` (in the _source_ population).

## `process()`

This is the main simulation loop. Each integration step is divided into three stages

    self.stepForward(settings=settings, dt=settings.tvec_dt) - Move people based on link values
    self.processJunctions(settings=settings) - Move people in junctions
    self.updateValues(settings=settings, progset=progset) - Update link values based on updated population sizes

#### `stepForward`

Evolve model characteristics by one timestep (defaulting as 1 year).
Each application of this method writes calculated values to the next position in popsize arrays, regardless of dt.
Thus the corresponding time vector associated with variable dt steps must be tracked externally.

1. Calculate value changes based on the current values of the links
    
        dpopsize, dpop_out = self._calculateDPops(settings, ti, dt)

2. Perform validation

        dpopsize, dpop_out, reset_ids = checkNegativePopulation(self, settings, dpopsize, dpop_out, ti, dt, settings.validation)

3. Update population sizes

        self.pops[pid].comps[cid].popsize[ti + 1] += dpopsize[did]

4. Update time index

        self.t_index += 1
        pop.t_index = self.t_index 

##### `_calculateDPops`

For each population and each compartment that is NOT a junction

1. Initialize the next popsize

    comp.popsize[ti + 1] = comp.popsize[ti]

    _Note - this does not appear to be necessary at this stage of processing, and leads to `_calculateDPops` having side effects. It looks like it might be more appropriate to place this in `stepForward`_

2. The compartment has a list of links `comp.outlink_ids`. Iterate over the outgoing links and see how many people are supposed to be removed from each compartment. In the same step, add those people to the destination compartment. 

    - If the link has units of 'fraction' then first the fraction is rescaled to the timestep, and then the absolute number of people is calculated based on the compartment's _current_ size, without accounting for any inflows. However, as there could be multiple links whose fractions sum to greater than 1, it is still possible for there to be a net outflow greater than the current size of the population, which allows newly added people to be removed from the compartment in the same timestep.
    - If a link is a transfer, then it needs to be rescaled by the total number of people in the population. A transfer moves a fixed number of people from one population to another preserving their compartments. Each transfer has associated with it a set of links, one for each compartment. Each link has a copy of the transfer's parameter value. If a transfer is specified in units of people, then it needs to be rescaled so that people are moved from compartments proportionate to their size. 

This function then returns an array with as many entries as there are _compartments_ in the _graph_ (across all populations).

_Warning - while link IDs are actually tuples, this function maps them to single numbers based on the total number of compartments. That is, it assumes that the links are numbered sequentially and that every population has the same number of compartments_

##### `checkNegativePopulation`

After accounting for the outflows, it's possible that some of the compartments will have negative population counts. This cannot be known in advance because the net change in population is `inflow - outflow` and the negative population will only be detected after all of the links have been accounted for. Another reason this is an iterative process is because the graph is not generally acyclic (e.g., because reinfection is possible) so an individual compartment cannot be resolved by itself in the absence of the entire system. 

The validation options `error`, `warn`, `avert` and `ignore` end up here. Their meanings are

- `error` - Check for negative population sizes, halt the simulation if this occurs
- `warn` - Check for negative population sizes, display a warning, and continue (with negative population sizes)
- `ignore` - Do not check for negative population sizes, continue simulation (potentially with negative population sizes)
- `avert` - Adjust flows to compensate

Consider the following graph

    A -(1)-> B -(2)-> C

where `A=100`, `B=100`, and `C=100` are populations, and `(1)=30` and `(2)=120` are links with units of number. The populations at the next timestep will be

    A(t+1) = 100 - 30       = 70
    B(t+1) = 100 + 30 - 120 = 10
    C(t+1) = 100 + 120      = 220

So this is fine - note that although link `(2)` has a value greater than the current population in `B`, it is resolved because `B` also recieves new people from link `(1)` in the same timestep. However, now consider the case where link `(2)` has a value of `140`. For all populations, the update has been computed as

    A(t+1) = 100 - 30       = 70
    B(t+1) = 100 + 30 - 140 = -10
    C(t+1) = 100 + 140      = 240

Clearly 140 people cannot leave compartment `B` because there are simply not that many people present. Resolving this proceeds in the following way

- If the initial compartment size is zero and the net flow is negative, then the compartment is added to the `empty_compartment` list
- If the initial compartment size is already negative, the compartment is added to the `reset_compartment` list
- If the proposed compartment size is negative, then the initial (positive) compartment size is divided by the magnitude of the net flow and appended to `reduced_compartment`. For instance, the net flow here is `30-140=110` so the value appended to `reduced_compartment` would be `100/110`

Next, `_calculateDPops` is called again, with the `empty_compartment`, `reset_compartment` and `reduced_compartment` set. For each compartment, the net flow is computed summed over all links as before. However, before the net flow is added to the change in population size, the following operations are performed

- If the compartment is in the `empty_compartment` list, then the net flow is set to zero
- If the compartment is in the `reduced_compartment` list, then the flow is multiplied by the value stored in the array. So in this case, it would be `(+30-120)*100/110 = 1`. In other words, the net (out)flow is set to be the current number of people in the compartment. Because this is done on a per-link basis for the compartment, all of the outgoing flows will be rescaled by this proportion. That is, the excess outflow will be removed proportionately from all outgoing links. 
- If the compartment is in the `reset_compartment` list, then the net flow is set to zero

Note that `_calculateDPops` is only re-run once, and the new adjusted change in compartment size is immediately used to update the compartment sizes. Because the new flows are not re-validated, it is possible that there are still negative compartment sizes. To see why this is possible, note that negative populations are obtained when the net flow is negative. If a compartment has a positive proposed compartment size, then its outputs are not downscaled. But if one of its inflow links is downscaled (because that link's source compartment became negative) then it is possible that the downscaled inflow is no longer sufficient to produce a positive proposed compartment size. In this case, the compartment's outflow should now be downscaled as well, but this is not performed. Thus the compartment size will become negative and the compartment will appear in the `reset_compartment` list at the next iteration. 

Consider walking through an example where a cycle is present:

    A -(1)-> B -(2)-> A

and suppose the compartment sizes are `A=20`, `B=20` and the requested flow sizes are `(1)=200` and `(2)=100`. To resolve the flows, at the first iteration we would find (note that the order of execution can be important - in OptimaTB, iteration is first over populations, then over outgoing links, because it is the outgoing links that are downscaled)

    A(t+1) = 20
    B(t+1) = 20
    # Resolve link (1) - value = 200
    A(t+1) -= 200 = -180
    B(t+1) += 200 = 220
    # Resolve link (2) - value = 100
    B(t+1) -= 100 = 120
    A(t+1) += 100 = -80

    A - net flow -100
    B - net flow +100

Next, because `A` is negative, the downscaling factor for link `(1)` will be `20/100` (`A(t)/abs(net_flow(A))`). As `B` is positive, no rescaling will be performed. So the computation after validation proceeds as

    A(t+1) = 20
    B(t+1) = 20
    # Resolve link (1) - value = 200*20/100 = 40
    A(t+1) -= 40 = -20
    B(t+1) += 40 = 60
    # Resolve link (2) - value = 100
    B(t+1) -= 100 = -40
    A(t+1) += 100 = 80

    A - net flow +60
    B - net flow -60

So here, compartment `A` is no longer negative, but `B` has become negative. As noted in the code comments, this validation step should be performed iteratively. 

Alternatively, consider the case where people must spend at least one time step in a compartment before exiting it. Then, the compartment inflow cannot contribute to the outflow, and the outflow is always capped at the compartment's initial population size. Then, both links will be downscaled to 20 at each timestep, and the population in each compartment will always remain at 20. Intuitively, this makes sense because if we are asking for a ridiculously large number of people to move from `A` to `B` and back in each time step, we would expect to have the entire population shuttling back and forth between the two populations (i.e. at each timestep, there would be a complete exchange). Part of the question is whether the relative values matter given that the links are saturated (i.e. does it matter that link `(1)` has a value twice that of link `(2)` even though both are much bigger than the available population sizes)? Although it is probably true that this would be desirable, it is difficult to see how this could be implemented consistently because if link `(1)` is saturated but link `(2)` isn't, should link `(2)` be downscaled in proportion even though there are enough people to satisfy the number of transitions requested by the user? It is clearer to communicate (as well as to implement) that the outflow is capped to the compartment's size at each time step. 

_This framework also deals with an interesting situation where at the moment - even though junctions specify that they do not hold people, they **do** hold people for the purpose of validating flows. That is, inflow to a compartment directly can contribute to an outflow, while inflow via a junction cannot. This inconsistency would also be resolved by not including inflows in outflow at the same time step._

### processJunctions

Next, a junction is a compartment that does not store people. Thus, they fill up with inflows in `stepForward()` but they need to be emptied immediately so that people are included in the necessary non-junction compartments when the next values for the links are computed. The actual split is

    denom_val = sum(pop.links[lid_tuple[-1]].vals[ti_link] for lid_tuple in comp.outlink_ids)
    pop.getComp(link.label_to).popsize[ti] += popsize * link.vals[ti_link] / denom_val

Since junctions might feed into other junctions, they need to be iterated over multiple times to ensure they are flushed. If a cycle occurs between junctions without a compartment in between, then an infinite loop will occur. 

### updateValues

Finally, all of the parameters and output characteristics need to be updated. This update occurs in stages

1. Update dependent characteristics e.g.

    val = pop.getComp(inc_label).popsize[ti]
    dep.vals[ti] += val
    dep.vals[ti] /= val # If a denominator was specified

2. Update parameters that are a function of others (i.e. of previously calculated dependencies).
3. Update parameters that are overwritten by a program-based cost-coverage-impact transformation. See [Programs](Programs) for details of how the parameter values are calculated using the Programs system
4. Update parameters that are overwritten by a special rule, e.g. averaging across populations. The only rule implemented by default is `avg_contacts_in`. The parameter overwrite is based on the original values of the parameters computed in steps (1)-(3)
5. Update parameters that are restricted within a range of values, i.e. by min/max values.

##### Potential improvements

- The ordering could perhaps be resolved if the cascade was more formally turned into a graph which was then evaluated i.e. the order of operations could be computed directly from the computational graph


