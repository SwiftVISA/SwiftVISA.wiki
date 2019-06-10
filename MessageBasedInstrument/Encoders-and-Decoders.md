# Encoders and Decoders
One of the main benefits of SwiftVISA (over say, PyVISA) is that SwiftVISA supports encoding and decoding data automatically, without having to deal with casts yourself.

This can be seen in the basic MessageBasedInstrument example:
```swift
try? multimeter?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self)
```

The decoder is the `as: Double.self`. This tells the `query()` function to cast the result as a Double using the default decoder (more on that later.)
