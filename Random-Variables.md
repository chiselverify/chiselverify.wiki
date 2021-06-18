# WIP  
A random field can be added to a `RandObj` by declaring a Rand variable.
```scala
  val len: Rand = new Rand(0, 10)
```

Random-cyclic variable can be added by declaring a `Randc` field inside a `RandObj`
```scala
  val noRepeat: Randc = Randc(0, 1)
```