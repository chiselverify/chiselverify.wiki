Here you will find tutorials that will help you use the Constrained Random Verification (CRV) tools offered in chiselverify.  
  
## Overview  
`Constrained Random Verification` is a very powerful tool that allows a verification engineer to automate the testing process by defining constraints that direct randomized inputs to a DUT, allowing one to obtain more interesting results than with purely uniform randomness. This can then be adapted in order to create a _Coverage-Based mutational workflow_, which means that coverage outputs are used in order to update constraints until a certain coverage amount is attained.  
  
### Constrained Randomness  
`CRV` needs two main elements in order to function:  
- __Constraint Satisfaction Problem (CSP) Solver__: Back-end of the CRV tool, solves an equation defined by a given set of constraints and random variables.  
- __Constraint Programming Language__: Front-end of the CRV tool, allows for the user to define constraints and random variables.  
  
