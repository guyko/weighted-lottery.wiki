Welcome to the [weighted-lottery](https://github.com/guyko/weighted-lottery) wiki!

Weighted lotteries are used when we need to randomly select k of n items with given probabilities.
* The sample size k is typically much smaller than n
* The sample can ask for unique items, or allow repetitions

This project offers several weighted lottery implementations written in _Kotlin_ or _Java_

# Usage

_IntLottery_ represents the facade for obtaining the next item

```Kotlin
interface IntLottery {
    fun draw(): Int
    fun empty(): Boolean
    fun remaining(): Int
}
```

All implementations of _IntLottery_ expect to get a _DoubleArray_ of probabilities, where an index in the array will be returned with each call to _draw_ according to its given probability

```Kotlin
val weights = doubleArrayOf(0.15, 0.0, 0.2, 0.0, 0.65)
val lottery : IntLottery = ...  // some implementation, initialized with the weights
(0 until k).forEach {
  val index = lottery.draw()
  // do something
}
```

## Allow repetitions

With _SimpleWeightedLottery_, one can draw as many times as needed - with the complexity of _log(N)_

```Kotlin
val weights = doubleArrayOf(0.15, 0.0, 0.2, 0.0, 0.65)
val lottery = SimpleWeightedLottery(weights)
val k = ... // no limitation on the value of k
(0 until k).forEach {
  val index = lottery.draw()
  // do something
}
```

## No repetitions

_SimpleWeightedLotteryNoRepetitions_ wraps a _SimpleWeightedLottery_ and tries to minimize number of re-_draws_ by keeping track of the chance to hit the same element twice. In case a threshold is crossed - the internal _SimpleWeightedLottery_ is re-allocated

```Kotlin
val weights = doubleArrayOf(0.15, 0.0, 0.2, 0.0, 0.65)
val lottery = SimpleWeightedLotteryNoRepetitions(weights = weights, hitRatioThreshold = 0.7)
val k = ... // k < weights.size
(0 until k).forEach {
  val index = lottery.draw()
  // do something
}

```

# Benchmark

All implementations are benchmarked using [jmh](http://tutorials.jenkov.com/java-performance/jmh.html), with gc profiler enabled, where each method checks a single implementation - with either random distribution of probabilities, or power distribution _(0.5, 0.25, 0.125, .....)_


* [WeightedLotteryWithRepetitionsBenchmark](https://github.com/guyko/weighted-lottery/blob/master/WeightedLottery/src/test/java/com/wl/benchmark/WeightedLotteryWithRepetitionsBenchmark.java) - test different implementations of weighted lottery allowing repetitions
* [WeightedLotteryNoRepetitionsBenchmark](https://github.com/guyko/weighted-lottery/blob/master/WeightedLottery/src/test/java/com/wl/benchmark/WeightedLotteryNoRepetitionsBenchmark.java) - test different implementations of weighted lottery without repetitions


The results of the latest benchmark can be found [here](https://jmh.morethan.io/?source=https://raw.githubusercontent.com/guyko/weighted-lottery/master/jmh-result.json)

# How to contribute ?

New implementations are welcome. we prefer you to use _Kotlin_, but _Java_ is also possible

Your pull request must contain:
* Short description of your logic
* Implement _IntLottery_ in _src/main/java/com/wl_
* Implement either _WeightedLotteryNoRepetitionsTestBase_ or _WeightedLotteryWithRepetitionsTestBase_ in _src/test/java/com/wl_
* Add a benchmark method with your new implementation to _WeightedLotteryNoRepetitionsBenchmark_ or to _WeightedLotteryWithRepetitionsBenchmark_ in _src/test/java/com/wl/benchmark_

 
