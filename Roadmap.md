# AMPL model
- Reactive voltage setpoint of VSC are in load convention in AMPL exporter ; this should be treated with this convention in AMPL model.  
- Ratio tap changer and phase tap changer in the same time modeling: the final characteristics should include both tap changers.  
- Transformers vs nominal voltage levels constraint must be removed or improved.  
- We have constraint in AMPL part that check low voltage limit, high voltage limit and the "ideal" ratio. This constraint is a check done before any computation. This check could be transferred in the Java part.
1) Do we need to keep this constraint.
2) Do we need to fix this constraint? 
- MIN_GENERATION: ...  
- Clarification of PQ vs PV buses. The status voltageRegulationOn is not used by the optimizer part. But we give to the simualtor a list of generators with constant targetQ.  
- Clarify management of generator with P = 0.
- Log management.  
- AMPL Outputs written in JSON.
- Transfer some of the blocks in Java (in particular Connex Component calculation and DCOPF).
- Hexagonal reactive power bounds for generators.

# Java 
- Are we resilient to a lack of high and low voltage limit on a voltage level? No, to be fixed in Java code.
- Connectivity computation could be transferred in Java.
- Maximum slack reactive total amount by bus of '500MVar' should be configurable.
- Add unit test with a voltage level with a missing high or low voltage limit.
- Correct the per unitage of lines connecting two different nominal voltages in AMPL export.
- Generator with P = 0:
- Reporter
- List of generators with constant targetQ and targetV.
- Idea: AMPL starter.  

````
# Units up and generating:
# Warning: units with Ptarget=0 are considered as out of order
````

# Exploratory

- Addition of discrete control for shunts/transformers in ACOPF. Same for line opening.
- Optimization of ACOPF via a workflow splitted into several optimizations.
- Improve handling of HVDC lines converter stations in OpenReac optimization: consider issue [#97](https://github.com/powsybl/powsybl-optimizer/issues/97) (closed for now as there were no feedbacks from users at the moment)
- Move DCOPF in AMPL to DC initialization in Java: consider [PR #79](https://github.com/powsybl/powsybl-optimizer/pull/79). The PR is closed for now since there is no plan to work on it in the near future. At the moment (July 2026), we make stability for users our first choice.