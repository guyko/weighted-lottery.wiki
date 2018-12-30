Welcome to the [weighted-lottery](https://github.com/guyko/weighted-lottery) wiki!

Weighted lotteries are used when we need to randomly select k of n items with given probabilities.
* The sample size k is typically much smaller than n
* The sample can ask for unique items, or allow repetitions

This project offers several weighted lottery implementations written in kotlin or java

# Usage

## Allow repetitions

With _SimpleWeightedLottery_, one can draw as many times as needed - with the complexity of _log(N)_

```Kotlin
val weights = doubleArrayOf(0.15, 0.0, 0.2, 0.0, 0.65)
val lottery = SimpleWeightedLottery(weights)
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
(0 until k).forEach {
  val index = lottery.draw()
  // do something
}

```

# Benchmark

All implementations are benchmarked using [jmh](http://tutorials.jenkov.com/java-performance/jmh.html), with gc profiler enabled.

* [WeightedLotteryWithRepetitionsBenchmark](https://github.com/guyko/weighted-lottery/blob/master/WeightedLottery/src/test/java/com/wl/benchmark/WeightedLotteryWithRepetitionsBenchmark.java) - test different implementations of weighted lottery allowing repetitions, with both random and power distributions
* [WeightedLotteryNoRepetitionsBenchmark](https://github.com/guyko/weighted-lottery/blob/master/WeightedLottery/src/test/java/com/wl/benchmark/WeightedLotteryNoRepetitionsBenchmark.java) - test different implementations of weighted lottery without repetitions, with both random and power distributions


The results of the latest benchmark can be found [here](https://jmh.morethan.io/?source=https://raw.githubusercontent.com/guyko/weighted-lottery/master/jmh-result.json)

To execute the benchmark yourself - you just need to execute [this](https://github.com/guyko/weighted-lottery/blob/master/WeightedLottery/src/test/java/com/wl/benchmark/WeightedLotteryNoRepetitionsBenchmark.java) main function
