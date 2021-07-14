Here you will find tutorials that will help you use the Functional Coverage tools offered in chiselverify.  
  
## Overview   
Code Coverage is one of the most important tools used by verification engineers. There are two main types of coverage: 
- `Statement Coverage`: _How many lines of code have been tested?_ (__quantitative__ approach).
- `Functional Coverage`: _Which features have been tested?_ (__qualitative__ approach).  
  
### Statement Coverage
Statement Coverage is generally handled by the simulator and work has been done, in the scope of this project, in order to add statement coverage to the [Treadle](https://github.com/chipsalliance/treadle) FIRRTL execution engine. This work can be found [here](https://github.com/chipsalliance/treadle/pull/263).  
  
### Functional Coverage  
Functional Coverage works by defining a in-test version of your design's _specification_. This representation of what you are trying to achieve is called a [Verification Plan](http://testbench.in/TS_24_VERIFICATION_PLAN.html). A Verification Plan is defined using a `CoverageReporter` that is linked to the Device Under Test (DUT).
```scala
val cr = new CoverageReporter(dut)
```   
The `CoverageReporter` can then be used to register a set of `Cover` constructs, which are grouped together in `CoverGroups`. This is done using the `CoverageReporter`'s `register` method. Each call to said method generates a new `CoverGroup`.  
```scala
def register(points: Cover*): CoverGroup
```  
Once the different `CoverGroups` have been registered, they must be sampled throughout the test suite by calling the `sample()` method a the right time. This should be done whenever a set of input `poke`s should cause covered output ports to change values.   
  
Once the test suite is done and that we are ready to see our coverage report, we can generate it using the `report` method. This will return a `CoverageReport` which contains a set of `binHits`. These define how many times each bin in has been hit. 
```scala
def binNHits(groupId: BigInt, pointName: String, binName: String): BigInt
```
These results can then be used to update constraints used in Constrained Random Verification. If you simply wish to see a readable coverage report all you need to do is call the `printReport()` method.  

#### Cover Constructs  
There are multiple ways to define a cover construct. All of these share a similar API and inherit from the `Cover` abstract class.  
```scala
abstract class CoverConst(val pointName: String, val ports: Seq[Data])
```  
Here is a list of the different `Cover` constructs that we offer. The different pages can be explored if the reader wants to know more about the different internal representations used for the cover points: 
- [`CoverPoint`](https://github.com/chiselverify/chiselverify/wiki/CoverPoint)
- [`CoverCondition`](https://github.com/chiselverify/chiselverify/wiki/CoverCondition)  
- [`CrossPoint`](https://github.com/chiselverify/chiselverify/wiki/CrossPoint)
- [`TimedCross`](https://github.com/chiselverify/chiselverify/wiki/TimedCross)
    
## Declaring a Verification Plan  
A Verification Plan is declared by creating `Cover` constructs and registering them in the `CoverageReporter`. Creating a `Cover` construct can be done using the following function:  
```scala
cover(name: String, ports: Data*)(bins: Bin*)
```
This will generate a `CoverPoint` or a `CrossPoint`, depending on the number of ports that are used. This is the simplest form of a `Cover` construct.    
```scala
cover(name: String, ports: Data*)(delay: DelayType)(bins: Bin*)
```
Adding a [delay](https://github.com/chiselverify/chiselverify/wiki/TimedCross) will generate a `TimedCross`, which can be used to compare two different ports sampled at different cycles.    
```scala
cover(name: String, ports: Data*)(conditions: Condition*)
```
Using a `Condition` instead of a `Bin` will generate a `CoverCondition`, which can be used to compare multiples ports using a user defined predicate.
  
On top of this, the `bin` and `cross` functions can be used to generate `Bin`, `Condition` and `CrossBin`.  
```scala
//Generates a Bin or a Condition depending on if a Range is used
bin(name: String, range: Range, condition: Seq[BigInt] => Boolean, expectedHits: BigInt) 

//Generates a CrossBin
cross(name: String, ranges: Seq[Range], expectedHits: BigInt = 0)
```  

## Example 
Let's show a simple example showing how to write a verification plan using our functional coverage tool.  
Given the following DUT:  
```scala
class TimedToyDUT(size: Int) extends Module {
    val io = IO(new Bundle {
        val a = Input(UInt(size.W))
        val b = Input(UInt(size.W))
        val c = Input(UInt(size.W))
        val outA = Output(UInt(size.W))
        val count = Output(UInt(size.W))
        val outB = Output(UInt(size.W))
        val outC = Output(UInt(size.W))
    })
    val regA = Counter(5)

    regA.inc()

    io.outA := io.a
    io.count := regA.value
    io.outB := io.b
    io.outC := io.c
}
```
We can test it with:
```scala
val cr = new CoverageReporter(dut)
cr.register(
    //Declare CoverPoints with conditional bins
    cover("accu", dut.io.outA)(
        bin("lo10even", 0 until 10, (x: Seq[BigInt]) => x.head % 2 == 0),
        bin("First100odd", 0 until 100, (x: Seq[BigInt]) => x.head % 2 != 0)),
    //Declare CoverPoints without conditional bins
    cover("test", dut.io.outB)(
        bin("testLo10", 0 until 10)),
    //Declare CoverConditions
    cover("aAndB",dut.io.outA, dut.io.outB)(
        bin("aeqb", condition = (x: Seq[BigInt]) => x.head == x(1)),
        bin("asuptobAtLeast100", condition = (x: Seq[BigInt]) => x.head > x(1), expectedHits = 100)),
    //Declare cross points
    cover("accuAndTest", dut.io.outA, dut.io.outB)(
        cross("both1", Seq(1 to 9 by 2, 1 to 1))),
    //Declare timed cross points
    cover("timedAB", dut.io.outA, dut.io.count)(Exactly(3))(
        cross("ExactlyBoth3", Seq(3 to 3, 3 to 3))),
    cover("EventuallyTimedAB", dut.io.outB, dut.io.count)(Eventually(3))(
        cross("EventuallyBoth1", Seq(1 to 1, 1 to 1))),
    cover("AlwaysTimedAB", dut.io.outC, dut.io.outA)(Always(3))(
        cross("AlwaysBoth3", Seq(3 to 3, 3 to 3)))
)

//Dummy test just to get a report
def test(): Unit = {
    dut.io.a.poke(3.U)
    dut.io.b.poke(1.U)
    dut.io.c.poke(3.U)
    cr.step(3)
    dut.io.c.poke(0.U)
    cr.sample()
    cr.step()
    dut.io.c.expect(0.U)
}

test()

//Generate report in a usable form
val report = cr.report

//Simply print out the report
cr.printReport()

```
The coverage report we obtain is:  
```
============ COVERAGE REPORT ============
============== GROUP ID: 1 ==============
COVER_POINT PORT NAME: accu
BIN lo10even COVERING Range 0 until 10 WITH CONDITION onlyEven HAS 0 HIT(S) = 0,00%
BIN First100odd COVERING Range 0 until 100 WITH CONDITION onlyOdd HAS 1 HIT(S) = 1,00%
=========================================
COVER_POINT PORT NAME: test
BIN testLo10 COVERING Range 0 until 10 HAS 1 HIT(S) = 10,00%
=========================================
COVER_CONDITION NAME: aAndB
CONDITION aeqb HAS 0 HITS
CONDITION asuptobAtLeast100 HAS 5 HITS EXPECTED 100 = 5.0%
=========================================
CROSS_POINT accuAndTest
BIN both1 COVERING: CROSS(Range 1 to 1, Range 1 to 1) HAS 0 HIT(S) = 0,00%
=========================================
CROSS_POINT timedAB WITH AN EXACT DELAY OF 3 CYCLES
BIN ExactlyBoth3 COVERING: CROSS(Range 3 to 3, Range 3 to 3) HAS 1 HIT(S) = 100,00%
=========================================
CROSS_POINT EventuallyTimedAB WITH AN EVENTUAL DELAY OF 3 CYCLES
BIN EventuallyBoth1 COVERING: CROSS(Range 1 to 1, Range 1 to 1) HAS 1 HIT(S) = 100,00%
=========================================
CROSS_POINT AlwaysTimedAB WITH AN ALWAYS DELAY OF 3 CYCLES
BIN AlwaysBoth3 COVERING: CROSS(Range 3 to 3, Range 3 to 3) HAS 1 HIT(S) = 100,00%
=========================================
=========================================
```  
  
> Next topic: [CoverPoint](https://github.com/chiselverify/chiselverify/wiki/CoverPoint) or [return home](https://github.com/chiselverify/chiselverify/wiki).