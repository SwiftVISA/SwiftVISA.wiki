# Introduction
MessageBasedInstrument is the only part of SwiftVISA that is fully completed. This is because the original authors only had access to MessageBasedInstruments, and therefore could not test the rest of the code.

You should cast the instrument to `MessageBasedInstrument` if your device works by sending SCPI commands. Below is a brief example

```swift
import SwiftVISA

let im = InstrumentManager.default
let multimeter = try? InstrumentManager.makeInstrument("USB0::0x0957::0x1A07::MY53205040::0::INSTR") as? MessageBasedInstrument
print(try? multimeter?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self))
```

- An instrument is created and then casted to `MessageBasedInstrument`. The casting is required to get proper functionality (more reading)
- The instrument queries a DC voltage value, which is casted to `Double` before it is returned. This is done through the SwiftVISA Decoder logic.

Alternatively, you can wrap the instrument creation in a guard to remove `?` from needing to be added on every use.

```swift
let im = InstrumentManager.default
guard let multimeter = try? InstrumentManager.makeInstrument("USB0::0x0957::0x1A07::MY53205040::0::INSTR") as? MessageBasedInstrument else {
    return
}

print(try? multimeter.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self))
```
