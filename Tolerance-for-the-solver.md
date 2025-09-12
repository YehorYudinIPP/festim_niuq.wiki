# Solver parameters

In FESTIM 2.0, for every problem you solve (gas transport, heat transport), you should specify a tolerance for the solver, which includes:

* `absolute tolerance`
* `relative tolerance`

**NB**: the coupling problem [CoupledTransientHeatTransferHydrogenTransport](https://github.com/festim-dev/FESTIM/blob/2b5567f84ef8d4f5413c38b70325b2158e4083e4/src/festim/coupled_heat_hydrogen_problem.py#L13), as of 22/08/2025, does not use tolerance parameters! However, they still need to be specified...

These parameters are then passed to the problem's `.solver`, which is a [dolfinx.nls.petsc.NewtonSolver](https://github.com/festim-dev/FESTIM/blob/2b5567f84ef8d4f5413c38b70325b2158e4083e4/src/festim/coupled_heat_hydrogen_problem.py#L13)

### PETSC SNES Newton's Solver 

The solver solves the nonlinear system of equations $F(x) = 0$   _(1)_ that describes the problem with Newton's method (with a line search):

$$x_{k+1} = x_{k} - J(x_{k})^{-1} F(x_{k})$$   _(2)_

by solving the linear system for the Jacobian $J(x_{k}) \Delta x_{k} = -F(x_{k})$   _(3)_ using PETSC [SNES](https://petsc.org/release/manual/snes/):

$$J(x_{k}) \Delta x_{k} = - F (x_{k})$$   _(4)_

$$x_{k+1} = x_{k} + \Delta x_{k}$$   _(5)_

The convergence criterion for the _(1)_ is then decided for the modified problem $f(\lambda) = F(x-\lambda y) \cdot y/\Vert y\Vert$    _(6)_ where $y$ is a search direction vector and $\lambda$ is next step size:

* absolute tolerance $a_{tol}$ : $f(\lambda_{i}) < a_{tol}$
* relative tolerance $r_{tol}$: $f(\lambda_{i}) < r_{tol} \cdot f(\lambda_{0})$
 
# Heuristics:

Here are some possible "rules of thumb" to set up values for the choice of absolute and relative tolerance values.

* The absolute tolerance can be chosen with respect to what absolute error in the field $x$ for which we solve the problem _(1)_ we can tolerate. For that, one should know the order of magnitude of the quantities in the final solution, which could be judged upon using initial and boundary conditions, but is not necessary according to them.

* The relative tolerance can be chosen in terms of error as a fraction of the initial value $x_{0}$ of the problem _(1)_. This can be done without knowledge of the magnitude of the resolved field. However, both tolerances have to be specified for PETSC solver.


## Cases

Here is a list of solver tolerance setting cases based on practice

1. Tritium transport with volumetric source: solver converged for an absolute tolerance of ~9 orders lower than the magnitude of concentrations 
