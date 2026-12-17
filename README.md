IEP_MOP

This code accompanies the paper "Krylov and core transformation algorithms for an inverse eigenvalue problem to compute recurrences of multiple orthogonal polynomials" by
Amin Faghih, Michele Rinelli, Marc Van Barel, Raf Vandebril and Robbe Vermeiren
This research code mainly consists of three algorithms to solve the inverse eigenvalue problem (IEP):

two based on Krylov subspace methods

IEP_KRYL
IEP_KRYLREORTH


one based on core factorizations/eliminators

IEP_CORE



Experiments

The experiments discussed in section 6 of the paper can be found in:

Experiment_Hahn_Kravchuk.m: Comparison of accuracy and biorthogonalization loss for the multiple Hahn or Kravchuk polynomials

The following examples require the multiprecision toolbox Advanpix

backward_error.m: Comparison of backward error on the nodes and weights of the discrete inner products.
forward_error.m: Computation of conditioning error and forward error.
experiment_MP.m: Comparison of accuracy and biorthogonalization loss for better conditioned IEPs. These include (See nodes_weights_MP.m):

Equidistant nodes in [-1,1] and uniform random weights
Chebychev nodes in [-1,1] and uniform random weights



License
This repository is licensed under the MIT License. Please check the LICENSE file.
