# Difference between FESTIM 1.4 and 2.0 versions

***

**_TODO_**: We should have a base class describing a model composition, and several implementations of those:
* _Model_legacy_: a model using FESTIM `1.4` API
* _Model_: a model using relevant (_13/08/2025_) FESTIM `2.0` API [(src)](https://github.com/festim-dev/FESTIM/tree/2b5567f84ef8d4f5413c38b70325b2158e4083e4/src/festim)

***

Here is the list of things that have to be specified for any model:
* geometry
* materials
* boundary conditions
* _initial conditions (optional: zero Ic by default)_
* source terms
* _heat model (optional)_
* simulation settings: transient/steady, duration
* numerical settings: timestepping, etc.
* _derived quantities (optional)_
* outputs

***

A list of things that could go wrong:

* silent parsing errors: wrong names / dict structure / data types / pathes
* things initialised to zero versions
* things are initialised but not set up in the model
* wrong/incompatible paramters' values
* old function signatures used