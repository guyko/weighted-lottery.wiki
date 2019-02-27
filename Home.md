Welcome to the [weighted-lottery](https://github.com/guyko/weighted-lottery) wiki!

Weighted lotteries are used when we need to randomly select k of n items with given probabilities.
* The sample size k is typically much smaller than n
* The sample can ask for unique items, or allow repetitions

This project offers several weighted lottery implementations written in _Kotlin_ or _Java_

# Usage

### Maven
```xml
<dependency>
  <groupId>io.github.guyko</groupId>
  <artifactId>WeightedLottery</artifactId>
  <version>1.0</version>
</dependency>
```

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

With _SimpleWeightedLottery_, one can draw as many times as needed - with the complexity of _log(n)_

```Kotlin
val weights = doubleArrayOf(0.15, 0.0, 0.2, 0.0, 0.65)
val lottery = SimpleWeightedLottery(weights)
val k = ... // no limitation on the value of k
(0 until k).forEach {
  val index = lottery.draw()
  // do something
}
```
_AliasLottery_ is based on [alias method sampling algorithm](https://en.wikipedia.org/wiki/Alias_method), with preprocessing complexity of _O(n)_, and draw complexity of _O(1)_ (cost of 2 random calls)

_TwistedAliasLottery_ delegates draw calls to the _SimpleWeightedLottery_ while building an _AliasLottery_ in the background using a different thread. When init is done - it switches the delegated implementation

## No repetitions

_SimpleWeightedLotteryNoRepetitions_ wraps a _SimpleWeightedLottery_ and tries to minimize number of re-_draws_ by keeping track of the chance to hit the same element twice. In case a threshold is crossed - the internal _SimpleWeightedLottery_ is re-allocated. Complexity is hard to analyze as it depends on the type of distribution

```Kotlin
val weights = doubleArrayOf(0.15, 0.0, 0.2, 0.0, 0.65)
val lottery = SimpleWeightedLotteryNoRepetitions(weights)
val k = ... // k < weights.size
(0 until k).forEach {
  val index = lottery.draw()
  // do something
}
```
_SumTreeLottery_ holds a sum tree data structure, with _O(n)_ complexity for preprocessing and _log(n)_ for draw (in oppose to the 'Simple' implementation - no need for any reallocation/preprocessing) 

_ReservoirLottery_ is based on A-Chao's weighted version of [reservoir sampling algorithm](https://en.wikipedia.org/wiki/Reservoir_sampling), with preprocessing complexity of _O(n+klogk)_, draw complexity of _O(1)_. However, it depends on prior knowledge of _k_ 

```Kotlin
val weights = doubleArrayOf(0.15, 0.0, 0.2, 0.0, 0.65)
val lottery = ReservoirLottery(weights, k = 2)
val first = lottery.draw()
val second = lottery.draw()
lottery.draw() // NoSuchElementException
```

# Benchmark

All implementations are benchmarked using [jmh](http://tutorials.jenkov.com/java-performance/jmh.html), with gc profiler enabled
### Use cases
* _'with repetitions'_ vs _'without repetitions'_
* When measuring, we may care about _preprocessing_ phase, _draw_ phase in other cases and sometimes both together
* one sample of k items vs many samples of k items (some implementations may be better when reusing the same weights)
* uniform vs exponential distribution _(0.9^1, 0.9^2, 0.9^3, .....)_ of probabilities

Follow [benchmark wiki page](https://github.com/guyko/weighted-lottery/tree/master/WeightedLottery-benchmark/src/test/java/com/wl/benchmark) to further deep dive

The results of the latest benchmark can be found [here](https://jmh.morethan.io/?source=https://raw.githubusercontent.com/guyko/weighted-lottery/master/jmh-result.json)

# How to contribute ?

New implementations are welcome. we prefer you to use _Kotlin_, but _Java_ is also possible

Your pull request must contain:
* Short description of your logic 
* Implement _IntLottery_ in _WeightedLottery/src/main/java/com/wl_
* Implement either _WeightedLotteryNoRepetitionsTestBase_ or _WeightedLotteryWithRepetitionsTestBase_ in _src/test/java/com/wl_
* Add benchmark methods as described [here](https://github.com/guyko/weighted-lottery/tree/master/WeightedLottery-benchmark/src/test/java/com/wl/benchmark)

 
