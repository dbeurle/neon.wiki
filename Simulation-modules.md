A simulation module is everything required for one particular simulation.  Modules can inherit from a previous module and can utilise different simulation procedures.  For example, a structure is heated to a steady-state conditions and then a coupled thermo-mechanical simulation module is run to determine thermal stresses.

Modules must contain information about how to run the simulation:
* [Mesh](https://github.com/dbeurle/neon/wiki/Simulation-modules#mesh) (geometrical discretisation)
* Linear solver options
* [Non-linear solver options](https://github.com/dbeurle/neon/wiki/Simulation-modules#non-linear-solvers)(when applicable)
* Visualisation of approximate solutions
* Solution strategy (transient (dynamic) or steady state (static))
* Time information

## Mesh

## Linear solvers

## Non-linear solvers

The non-linear solver used in `neon` is the Newton-Raphson method, where only converged values are used in the computation of the stress results.  This is sometimes known as the _secant_ Newton-Raphson method.  Two parameters are currently required for the solver, namely
* `"ResidualTolerance"` - The 2-norm of the residual force vector
* "`DisplacementTolerance"` - The 2-norm of the incremental displacement vector
Because the 2-norm measure is used, these are unit sensitive and should be adjusted according to the problem.