A simulation module is everything required for one particular simulation.  Modules can inherit from a previous module and can utilise different simulation procedures.  For example, a structure is placed under mechanical loading and then the natural frequencies of the system are extracted.

Modules must contain information about how to run the simulation:
* Mesh (geometrical discretisation)
* Linear solver options
* Non-linear solver options (when applicable)
* Visualisation of approximate solutions
* Solution strategy (transient or time invariant)
* Time information

