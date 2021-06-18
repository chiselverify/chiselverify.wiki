# WIP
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