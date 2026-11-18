## Initialize the ACOPF with a DC load flow solved in Java- #151⁠

The constructor of OpenReacAmplIOFiles takes the id of the slack bus as an additional argument: OpenReacAmplIOFiles(params, amplExportConfig, network, slackBusId, debug, reportNode). Callers instantiating it directly must pass the id of the bus to use as angle reference, e.g. the one returned by AcopfInitializer.initialize.  

Running the AMPL code without the Java interface requires slack_bus_id in param_algo.txt, the id of a bus of the main synchronous component; the run stops otherwise.  

A failure of the initialization (main synchronous component without generator, load flow failure) raises a PowsyblException where the DCOPF used to return a NOT_OK result.  

In reactiveopf_results_indic.txt: `dcopf_status` and `slack_bus_origin` are removed; `max_teta_dc`, `min_teta_dc`, `max_delta_teta_dc`, `min_delta_teta_dc` become `*_teta_init`; `objective_value_first` and `objective_value_last` are added at debug log level.

## Remove the objective types of the ACOPF- #154⁠

`OpenReacOptimisationObjective` and `OpenReacParameters.get/setObjective()` are removed; a former type is obtained with `setPenaltyActivePower(0.01)` and the weight of its term set to 1 (`setPenaltyVoltageTargetRatio` for `BETWEEN_HIGH_AND_LOW_VOLTAGE_LIMIT`, `setPenaltyVoltageTargetData` for `SPECIFIC_VOLTAGE_PROFILE`).  

The three penalty setters take a double and no longer accept `null`.

JSON files up to version 1.3 are still read (objective ignored with a warning); from 1.4, objective is rejected.
`objective_choice` is removed from `param_algo.txt` and `reactiveopf_results_indic.txt`.