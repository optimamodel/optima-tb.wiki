### Junction outflow rate

Error:

	optima_tb.utils.OptimaException: ERROR: Proportions for junction “acj” outflows sum to zero, resulting in a nonsensical ratio. There may even be (invalidly) no outgoing transitions for this junction.

Cause:

A junction is emptied at every timestep, and people are distributed according to the ratios of all of the terms that appear in the junction's row of the transition matrix. For example, here it the `acj` junction has outflows into `spm` and `snj` with rates `pdiv` and `ndiv`, respectively. This means that at each step, `[acj]*pdiv/ndiv` people are moved to `spm` and `[acj]*(1-pdiv/ndiv)` people are moved to `snj`, where `[acj]` is the size of the `acj` compartment. This error was encountered when both `pdiv` and `ndiv` had been left empty in the databook and were therefore zero - making it impossible to allocate the outflow from the junction. The solution was to enter the missing values into the databook.