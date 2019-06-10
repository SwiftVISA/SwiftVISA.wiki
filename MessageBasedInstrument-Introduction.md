# Introduction
MessageBasedInstrument is the only part of SwiftVISA that is fully completed. This is because the original authors only had access to MessageBasedInstruments, and therefore could not test the rest of the code.

You should cast the instrument to `MessageBasedInstrument` if your device works by sending SCPI commands. Below is a brief example

```swift
import SwiftVISA

let im = InstrumentManager.default
let multimeter = try? InstrumentManager.makeInstrument("USB0::0x0957::0x1A07::MY53205040::0::INSTR") as? MessageBasedInstrument
print(try? multimeter?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self))
```

There's a lot going on with this example:
- An instrument is created and then casted to `MessageBasedInstrument`
- The instrument queries a DC voltage value, which is casted to `Double` before it is returned.
