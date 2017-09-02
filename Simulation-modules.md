A simulation module is everything required for one particular simulation.  Modules can inherit from a previous module and can utilise different simulation procedures.  For example, a structure is heated to a steady-state conditions and then a coupled thermo-mechanical simulation module is run to determine thermal stresses.

Modules must contain information about how to run the simulation:
* [Mesh](https://github.com/dbeurle/neon/wiki/Simulation-modules#mesh) (geometrical discretisation)
* [Linear solver](https://github.com/dbeurle/neon/wiki/Simulation-modules#linear-solvers) options
* [Non-linear solver options](https://github.com/dbeurle/neon/wiki/Simulation-modules#non-linear-solvers)(when applicable)
* Visualisation of approximate solutions
* Solution strategy (transient (dynamic) or steady state (static))
* Time information

## Mesh

The mesh section is the work-horse of the finite element method.  All the element matrices are computed on the local level and assembled into a system of linear equations.  Each mesh can contain
* Multiple boundary conditions
* A constitutive model
* [A material](https://github.com/dbeurle/neon/wiki/Materials)


## Linear solvers

## Non-linear solvers

The non-linear solver used in `neon` is the Newton-Raphson method, where only converged values are used in the computation of the stress results.  This is sometimes known as the _secant_ Newton-Raphson method.  Two parameters are currently required for the solver, namely
* `"ResidualTolerance"` - The 2-norm of the residual force vector
* "`DisplacementTolerance"` - The 2-norm of the incremental displacement vector

Since the 2-norm measure is used, these are tolerances are unit sensitive and should be adjusted according to the problem and the solver tolerances required.  If these are set too tight, additional linear solves are performed, and if too loose inaccurate results are likely to occur.