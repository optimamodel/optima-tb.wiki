This page provides an overview of the high-level steps involved in performing an analysis using OptimaTB

### Contextual overview

OptimaTB is a simulation engine developed to model TB, but extendable to other frameworks (e.g., malaria). The general workflow for using OptimaTB is as follows:

1. Define a **cascade** for the disease, specifying the different states an individual may go through when experiencing a disease e.g. susceptible, infected, recovered. The cascade also specifies the transitions that exist between states, which encodes diseases progression as well as factors like whether reinfection is possible. Each state (also referred to as a compartment) may have additional attributes such as whether it is a birth or death compartment. Effectively, the cascade is a Markov chain and can be thought of as a graph where disease states are nodes and the dynamics of the disease are represented as directed edges. The birth and death compartments serve as sources and sinks respectively. 

	The cascade is specified in `**cascade.xlsx**`, which defines
		- Which disease states exist
		- Which transitions exist between them
		- How to compute the transition rates based on parameters that the user provides i.e., `cascade.xlsx` contains the definitions for the parameters the user needs to provide in the next step

2. The cascade represents the progression of a disease (or more generally, the dynamics of transitions between states) for a single population e.g. 'Age 15-64'. Typically, many populations are simulated. These **populations** correspond to different, mutually exclusive groups of people and an individual can only belong to one population. As individuals within each population go through the disease cascade independently, on the backend one copy of the cascade graph is generated for each population. Because the populations and the data values are separate to the cascade and are different for each application, they are specified by the user in `**databook.xlsx**`. The databook is specific to both the cascade (because it contains parameters that are specific to the cascade) and the application (because the data values are unique to the application). The typical workflow is

	- Choose a cascade and generate an empty databook corresponding to this cascade
	- Fill out the databook specifying the populations to be simulated, and the initial population sizes, and the values for parameters
	- Load both the cascade and databook, and run a simulation

3. In general, empirical data is not available to completely specify all of the model's parameters. Assumptions need to be made for times when data is missing, or for parameters that were not measured. The outcome of the simulation depends on the selected values. Thus, the first step in performing an application is [**calibration**](Calibration) where the parameters in the model are adjusted such that given the initial conditions (e.g., population sizes and parameter values in the first year that data was available), the simulation accurately replicates the data gathered over subsequent years. For example, the model parameters are fitted to data from 2000-2016 and these parameter values are subsequently used when computing projections from 2016-2030. 

4. Calibration is performed in the absence of any programs. A program is effectively a function that maps from spending to parameter value, which enables the amount of money allocated to a program to affect the progression rates of individuals through the cascade (or movement between populations). In general, this mapping may not be known and therefore there are parameters associated with the program that also need to be fitted to available data. Aside from empirical data, [**reconciliation**](Reconcilation) is often required when programs are added to the simulation. When programs are added, depending on the amount of spending and the program's effect on parameters, there may be discontinuities introduced in the dynamics at the time when programs are first introduced into the simulation. This manifests itself as a sharp jump in the output time series from the simulation. The goal of reconciliation is to update the programs to reduce/eliminate this discontinuity.

5. Finally, after both [calibration](Calibration) and [reconciliation](Reconcilation), the model can be used for analysis via scenarios and optimizations