List of things to implement, simulate, or at least try, as of:..

**14/08/2025**

(Immediate things)

UQ

* ✓(09/10/2025) Visualisation of higher order Sobol indices, as a function of: radius 
     
     _Comment (09/10/2025) Format the labels_

Utilities

* ✓(09/10/2025) Scanning for arbitrary parameters 
   
     _Comment (09/10/2025) Mind the convergence of individual runs; visualise integreal Sobol indices or selected scalar QoIs_

* Scan of heat transport model for h_coeff

FESTIM model

* ✓(03/09/2025) Implement setup (and run) for FESTIM 2.0 version

* ✓(03/09/2025) Add more physically advanced BC, according to the current FESTIM functionality

* Simulate, scan, record, and compare/benchmark the effect of different BCs on gas transport

* Implement and record diagnostics for quantities related to tritium release: 
      concentration flux across surface, total amount of gas released, relation to inventory/retention/redeposition/trapped gas
    
Environment (03/09/2025):

* Run `FESTIM 2.0` model in a Python-`venv` environment with `EasyVVUQ` `QCG-PJ` resource pool management:
    
      Resolve `scifem` versioning issues during `pip`-installation of `FESTIM 2.0` 





