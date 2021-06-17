# Coverage Tutorials  
Here you will find tutorials that will help you use the Functional Coverage tools offered in chiselverify.  
  
## Overview   
Code Coverage is one of the most important tools used by verification engineers. There are two main types of coverage: 
- `Statement Coverage`: _How many lines of code have been tested?_ (__quantitative__ approach).
- `Functional Coverage`: _Which features have been tested?_ (__qualitative__ approach).  
  
### Statement Coverage
Statement Coverage is generally handled by the simulator and work has been done, in the scope of this project, in order to add statement coverage to the [Treadle](https://github.com/chipsalliance/treadle) FIRRTL execution engine. This work can be found [here](https://github.com/chipsalliance/treadle/pull/263).  
  
### Functional Coverage  
Functional Coverage works by defining a in-test version of your design's _specification_. This is representation of what you are trying to achieve is called a _[Verification Plan](http://testbench.in/TS_24_VERIFICATION_PLAN.html)_. 
  
