Welcome to the Multiscale-KMC-with-SA wiki!

![state space partitioning](http://i.imgur.com/B8DVZbc.png)

This project contains four methods for simulating a chemical reaction network. Each is either deterministic or stochastic and has either one or two time scales. The methods are summarized in the following table.

|   | Single time-scale | Two time-scale |
| --- | --- | --- |
| Deterministic | ordinary differential equation (ODE) | algebraic differential equation (ADE) |
| Stochastic | stochastic simulation algorithm (SSA) | multiscale SSA |

All models have built-in sensitivity analysis for the dependence of species populations on the rate constants. No parameter perturbations are needed. The deterministic models use a set of adjoint ODEs to compute the sensitivities. The stochastic methods use either the single-scale or multiscale likelihood ratio methods.

### References
* [A. Hashemi, M. Nunez, P. Plechac, D.G. Vlachos, “Stochastic Averaging and Sensitivity Analysis for Two Scale Reaction Networks” Journal of Chemical Physics 144, 074104 (2016)](http://arxiv.org/abs/1509.03802)  
* [M. Núñez and D.G. Vlachos, J. Chem. Phys. 142 (4), 044108 (2015)](http://scitation.aip.org/content/aip/journal/jcp/142/4/10.1063/1.4905957)

