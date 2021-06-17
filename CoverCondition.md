`CoverConition` is a `Cover` construct that is entirely based on `Condition`s.  
```scala
case class CoverCondition(pointName: String, ports: Data*)(conditions: Condition*)
```  
> The `Condtion` construct allows one to attach a readable name to a function that takes a set of DUT port values and returns a `Boolean`.  
> ```scala
> case class Condition(name: String, cond: Seq[BigInt] => Boolean)
> ```  
The `CoverCondition` construct can work on a arbitrary number of ports and can thus be used in two ways: with a single port or with multiple ports.  

### Single Port
This is the same thing as a `CoverPoint` using a purely conditional `Bin`.  
```scala
CoverCondition("condA", dut.io.outA)(Condition("onlyEven", {case Seq(x) => x % 2 == 0}))

//Is the same as
CoverPoint("condA", dut.io.outA)(Bins("binOnlyEven", Condition("onlyEven", {case Seq(x) => x % 2 == 0})))
```  
The only difference between the two is that the `CoverCondition` syntax is a bit lighter and should thus be preferred to trying to use a purely conditional `CoverPoint`. `CoverPoint`s should thus be preferred when wanting to apply a condition over a specific range of values.  
  
### Multiple Ports  
In this case, a `CoverCondition` is a relation between multiple ports, defined by a set of `Conditions`.