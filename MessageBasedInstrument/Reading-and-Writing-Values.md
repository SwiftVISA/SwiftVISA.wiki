# Reading and Writing Values
Instruments that communicate using the `MessageBasedInstrument` protocol can communicate via ASCII messages.

## Querying a Value
For most cases, the standard `query()` will be what you want.

```swift
let voltage = try? multimeterInstrument?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self)
```

This is equivalent to doing a `write()` followed by a `read()`.
```swift
try? multimeterInstrument?.write("MEASURE:SCALAR:VOLTAGE:DC?")
let voltage = try? multimeterInstrument?.read(as: Double.self)
```

If you want a delay between the two commands, specify that with `readDelay`.

```swift
let voltage = try? multimeterInstrument?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self, readDelay: 0.5)
```

## Querying Multiple Values
If you want, say, 30 data points, there's a function for that.

```swift
let voltages = try? multimeterInstrument?.query("MEASURE:VOLTAGE:DC?", as: Double.self, numberOfReads: 30)
```

By default, a write/read pair will be sent a _maximum_ of every 500 ms. This, however, can be specified (say, every 50 ms instead) with `timeBetweenReads`.

```swift
let voltages = try? multimeterInstrument?.query("MEASURE:VOLTAGE:DC?", as: Double.self, numberOfReads: 30, timeBetweenReads: 0.05)
```

As one would expect, you can still use the `readDelay` parameter when querying multiple times.

```swift
let voltages = try? multimeterInstrument?.query("MEASURE:VOLTAGE:DC?", as: Double.self, numberOfReads: 30, timeBetweenReads: 0.05, readDelay: 0.001)
```

If `readDelay` is larger than `timeBetweenReads`, you will end up with a lot of `nil`s in the returned array. This is because if the query takes longer to execute than `timeBetweenReads`, then the _next_ query is skipped. This is because `timeBetweenReads` is really the _maximum_ time that a query can take to execute.

## Advanced Usage
If for some reason, the default `read()` doesn't work, then you can use `read_raw()` instead; which does nothing to the response except convert the buffer to a string (termination characters are _not_ stripped.)

```swift

```
