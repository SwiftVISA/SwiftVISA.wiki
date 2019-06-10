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

If you want a delay between the two commands, specify that.

```swift
let voltage = try? multimeterInstrument?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self, readDelay: 0.5)
```

## Querying Multiple Values
If you want, say, 30 data points, there's a function for that.

```swift
let voltages = try? multimeterInstrument?.query("MEASURE:VOLTAGE:DC?", as: Double.self, numberOfReads: 30)
```

By default, a write/read pair will be sent a _maximum_ of every 500 ms. This, however, can be specified (say, every 50 ms instead).

```swift
let voltages = try? multimeterInstrument?.query("MEASURE:VOLTAGE:DC?", as: Double.self, numberOfReads: 30, timeBetweenReads: 0.05)
```
