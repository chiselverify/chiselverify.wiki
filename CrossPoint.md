There is a subcategory of `Cover` constructs which use special bins that can contain _cross ranges_, meaning the range defined by the [Cartesian product](https://en.wikipedia.org/wiki/Cartesian_product) of multiple ranges. These special constructs are called `Cross` constructs.    
```scala
abstract class Cross(name: String, ports: Seq[Data])(val bins: List[CrossBin]) extends Cover(name, ports)
```

There are two types of `Cross` constructs:  
- `CrossPoint`: Defines a cover relation between two ports within the same cycle.  
- `TimedCross`: Defines a cover relation between two ports within a given delay.  
  
## CrossPoint  
A `CrossPoint` defines a cover relation betweusing a set of ranges, each associated with a given port.  
```scala
case class CrossPoint(n: String, p: Data*)(b: CrossBin*)
```