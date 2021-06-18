Here you will find tutorials that will help you use the Constrained Random Verification (CRV) tools offered in chiselverify.  
  
## Overview  
`Constrained Random Verification` is a very powerful tool that allows a verification engineer to automate the testing process by defining constraints that direct randomized inputs to a DUT, allowing one to obtain more interesting results than with purely uniform randomness. This can then be adapted in order to create a _Coverage-Based mutational workflow_, which means that coverage outputs are used in order to update constraints until a certain coverage amount is attained.  
  
### Constrained Randomness  
`CRV` needs two main elements in order to function:  
- __Constraint Satisfaction Problem (CSP) Solver__: Back-end of the CRV tool, solves an equation defined by a given set of constraints and random variables.  
- __Constraint Programming Language__: Front-end of the CRV tool, allows for the user to define constraints and random variables.  
  
### CSP Solver  
ChiselVerify's `CRV` uses the [JaCoP](https://github.com/radsz/jacop) CSP Solver as a back-end.  
  
### Constraint Programming Language  
Our `CRV` library offers a specialized constraint definition language as a front-end. Constraints are defined as a type of `RandObj`. Each `RandObj` represents a Constraint Satisfaction Problem and needs to be solvable in order to generate random outputs.  

There are 3 main elements in the Constraint Programming Language:  
- [Random Objects]()
- [Random Variables]()  
- [Constraints]()  

## Example  
Here is an example of how to use to `CRV` tools to define constraints:  
```scala
class Packet extends RandObj(new Model(3)) {
    val idx = new Randc("idx", 0, 10)
    val size = new Rand("size", 1, 100)
    val len = new Rand("len", 1, 100)
    val payload: Array[Rand] = Array.tabulate(11)(
        new Rand(s"byte[$_]", 1, 100)
    )

    //Example Constraint with operations
    val single = payload(0) #= (len #- size)
	
    //Example conditional constraint
    val conditional = IfCon(len #= 1) {
        payload.size #= 3
    } ElseC {
        payload.size #= 10
    }
    val idxConst = idx #< payload.size
}
//Instantiate RandObj
val pckt = new Packet

//Check that the constraints were solvable
assert(pckt.randomize)

// [...] ChiselTest boilerplate [...]

//Example use of random variables in a DUT
while(pckt.randomize && /*Coverage isn't 80%*/) {
    dut.portA.poke(
        pckt.payload(pckt.idx.value()).value()
    )

    // [...] Sample the coverage and update constraints
}
```  
The Coverage and ChiselTest code was left out, since it is out of the scope of this tutorial.  
  
>Next topic: [Random Objects]() or [return home](https://github.com/chiselverify/chiselverify/wiki)


========Copy-paste of the README========


### Random Fields
A random field can be added to a `RandObj` by declaring a Rand variable.
```scala
  val len: Rand = new Rand(0, 10)
```

Random-cyclic variable can be added by declaring a `Randc` field inside a `RandObj`
```scala
  val noRepeat: Randc = Randc(0, 1)
```

### Constraints
Each variable can have one or multiple constraint. Constraint relations are usually preceded by the `#` symbol.
```scala
len #>= 2
```
In the previous block of code we are specifying that the variable `len` can only take values that are grater then 2. 
Each constraint can be assigned to a variable and  enabled or disabled at any time during the test
```scala
val lenConstraint = len #> 2
[....]
lenConstraint.disable()
[....]
lenConstraint.enable()
```

Constraint can also be grouped together in a `ConstraintGroup` and the group itself can be enabled or disabled.

```scala
val legal: ConstraintGroup = new ConstraintGroup {
  len #>= 2
  len #<= 5
  payload.size #= len
}
[...]
legal.disable()
[...]
legal.enable()
```

By default, constraints and constraints groups are enabled when they are declared. 


The list of operator used to construct constraint is the following:
`#<`, `#<=`, `#>`, `#>=`,`#=`, `div`, `#*`, `mod`, `#+`, `-`, `#\=`, `#^`, `in`, `inside`

It is also possible to declare conditional constraints with constructors like `IfCon` and `IfElseCon`.
```scala
val constraint1: crv.Constraint = IfCon(len #= 1) {
        payload.size #= 3
    } ElseC {
        payload.size #= 10
    }
```

### Usage
As in SystemVerilog, each random class exposes a method called `randomize()` this method automatically solves the
constraint specified in the class and assign to each random filed a random value. The method returns `true`  only if the
CSP found a set of values that satisfy the current constraints.
```scala
val myPacket = new Frame(new Model)
assert(myPacket.randomize)
```

Other usage examples can be found in `src/test/scala/backends/jacopsrc/test/scala/verifyTests/crv/backends/jacop/`