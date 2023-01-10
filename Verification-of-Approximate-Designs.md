Here you will find an introduction to verification of approximate hardware designs.

## Overview
Approximate hardware designs trade off computational errors for savings in power, area, or latency. They are useful in applications that produce acceptable outputs despite tolerating constrained numerical inexactness, machine learning being the textbook example. Yet, different applications have different degrees of tolerance that the underlying hardware, naturally, cannot exceed. ChiselVerify provides a simple tool for performing verification of such designs by abstracting away sampling and error metric computations behind a simple API.

## Error Metrics
We provide a selection of popular error metrics (highlighted in table 1 [here](https://dl.acm.org/doi/10.1145/3572772)) that we categorize with two pairs of traits such that similar metrics have a common set of methods. Per default, all metrics take `BigInt` inputs and return `Double` outputs. If the existing metrics suffice for your needs, you do not need to know the details of these internals. For ease of use in declaring constraints, all metrics have a `maxVal: Option[Double]` field that, if non-`None`, can be used for verification.

The included metrics are all implemented as `case classes` with corresponding companion `case object`s that provide useful `apply` methods that you can use to instantiate new metrics or simply compute their value on data outside a test. For example:
```scala
ED()       // ED(None)
ED(2)      // ED(Some(2.0))
ED(12, 13) // 1.0
```

Should you want to extend the library with a new metric, you should be aware of what to extend and include. We distinguish metrics by the type of result they return, described by the `MetricResult` trait and its children traits:
- `Absolute` metrics (e.g., error distance `ED`) return non-normalized results
- `Relative` metrics (e.g., relative error distance `RED`), contrarily, return normalized or otherwise relative results

Next, we distinguish by the style of input they take, described by the `Metric` trait's children classes:
- `Instantaneous` metrics (e.g., error distance `ED`) take a single pair of samples (i.e., approximate and exact values). They must define at least
  * ``
- `HistoryBased` metrics (e.g., mean error distance `MED`) take two sequences of samples or a sequence of pairs of samples

Inheriting classes must extend either `Instantaneous` or `HistoryBased` and mixin either `Absolute` or `Relative`. Continuing our error distance example, the metric's header is the following:
```scala
case class ED(maxVal: Option[Double] = None) extends Instantaneous(maxVal) with Absolute
```

## Port Watchers (Trackers and Constraints)
Port watchers manage sampling of a single port of the approximate DUT and computing related error metrics. They are distinguished by how their reference is implemented:
- `Plain` watchers take only one port of the approximate DUT as arguments and must be supplied with an expected value when sampled with `sample(expected: BigInt): Unit`
- `Port` watchers take two ports as arguments - one from the approximate DUT and one from an exact reference DUT - but can be sampled without supplying an expected value when sampled with `sample(): Unit`

`Plain` watchers are meant to be used with software-based golden models, while `Port` watchers necessitate the definition of a combined DUT that integrates both the approximate design and its exact counterpart as ChiselTest can verify only one design at a time.

Both types are available in two implementations: `Tracker`s and `Constraint`s. `Constraint`s extend upon the tracking functionality of `Tracker`s by also supporting verifying that their contained error metrics are satisfied.

None of these details are presented to the user, but rather made available through the `track` and `constrain` objects whose `apply` methods facilitate creation of `Tracker`s and `Constraint`s. For example, assuming you have declared a _combined DUT_ with approximate and exact outputs suffixed by `_a` and `_e`, respectively, you will create a tracker with an error distance metric as follows:
```scala
track(dut.io.out_a, dut.io.out_e, ED(3)) // PortTracker(dut.io.out_a, dut.io.out_e, ED(Some(3)))
```

Beware that trackers ignore error metrics' maximum values. Assuming instead you have a _standalone DUT_ with a software-based golden model, and should you wish to constrain the approximate output rather than track it, you will do as follows:
```scala
constrain(dut.io.out_a, ED(3)) // PlainConstraint(dut.io.out_a, ED(Some(3)))
```

## Error Reporter
At the heart of the library you'll find the `ErrorReporter` that is responsible for managing your watchers. It has a very simple interface with three methods:
- `report(): String` that returns a report in string form summarizing the findings of the included watchers
- `sample(): Unit` that you call manually to sample all watchers
- `verify(): Boolean` that checks whether all contained constraints are satisfied, per default returning `true` in case no constraints are passed

Note that `Tracker`s return different reports than `Constraint`s. Both, however, distinguish between `Instantaneous` and `HistoryBased` metrics. This means:
- `Tracker` reports include
  * mean and maximum of `Instantaneous` metrics, or
  * the value of `HistoryBased` metrics
- `Constraint` reports include whether the constraint is satisfied
  * or the first violating value of `Instantaneous` metrics, or
  * or the violating value of `HistoryBased` metrics

## Example
To use our library, you simple instantiate an `ErrorReporter` object in your test and provide it with any number of port `Tracker`s or `Constraint`s using the provided `track` and `constrain` objects. As an example, let's verify a lower-part OR adder (LOA) that approximates the traditional carry-ripple adder by substituting some of its least significant full adders by simple OR gates, avoiding costly carry propagation. We first define this adder as follows:
```scala
class LOA(width: Int, approxWidth: Int) extends Module {
  val io   = IO(new Bundle {
    val a    = Input(UInt(width.W))
    val b    = Input(UInt(width.W))
    val cin  = Input(Bool())
    val s    = Output(UInt(width.W))
    val cout = Output(Bool())
  })
  val ors  = Wire(UInt(approxWidth.W))
  val sum  = Wire(UInt((width-approxWidth+1).W))
  ors     := io.a(approxWidth-1, 0) | io.b(approxWidth-1, 0)
  sum     := io.a(width-1, approxWidth) +& io.b(width-1, approxWidth)
  io.s    := sum(width-approxWidth-1, 0) ## ors
  io.cout := sum(width-approxWidth)
}
```