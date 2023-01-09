Here you will find an introduction to verification of approximate hardware designs.

## Overview
Approximate hardware designs trade off computational errors for savings in power, area, or latency. They are useful in applications that produce acceptable outputs despite tolerating constrained numerical inexactness, machine learning being the textbook example. Yet, different applications have different degrees of tolerance that the underlying hardware, naturally, cannot exceed.

Our library provides a simple tool for performing verification of such designs by abstracting away sampling and error metric computations behind a simple API.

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
- `Instantaneous` metrics (e.g., error distance `ED`) take a single pair of samples (i.e., approximate and exact values)
- `HistoryBased` metrics (e.g., mean error distance `MED`) take two sequences of samples or a sequence of pairs of samples

Inheriting classes must extend either `Instantaneous` or `HistoryBased` and mixin either `Absolute` or `Relative`. Continuing our error distance example, the metric's header is the following:
```scala
case class ED(maxVal: Option[Double] = None) extends Instantaneous(maxVal) with Absolute
```

## Trackers and Constraints


## Example
To use our library, you simple instantiate an `ErrorReporter` object in your test and provide it with any number of port `Tracker`s or `Constraint`s using the provided `track` and `constrain` objects:
```scala
val er = new ErrorReporter(
  track(...),
  constrain(...),
  ...
)
```