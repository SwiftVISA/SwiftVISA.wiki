# Creating Instruments
In order to run commands using SwiftVISA, you must first create an `Instrument` instance. `Instrument` instances provide methods for communicating with devices. In order to connect to an instrument, you must provide the instrument's identifier. This can be found by running the NI MAX program that is included with the NI-VISA installation, and can be found next to the label "VISA Resource Name":

<p align="center">
  <img src="https://github.com/SwiftVISA/SwiftVISA/blob/master/Wiki%20Resources/NI%20MAX%20Screenshot.png" alt="Screenshot" width="812"/>
</p>

Instruments are created though the `InstrumentManager` (it is not possible to initialize instruments directly). The default `InstrumentManager` is available by calling `InstrumentManager.default`. **Note:** this property is `nil` if the instrument manager could not be initialized properly.

To create an instrument though the instrument manager with the identifier from above, call the following code:

```swift
let instrument = try? InstrumentManager.default.makeInstrument(identifier: "USB0::0x0957::0x1A07::MY53205040::INSTR")
```

Note: this method throws if the instrument could not be created properly. If you are receiving the error `VISAError.resourceNotFound`, check that you have copied the identifier string properly, and have the instrument plugged in.

## Instrument Casting
VISA supports a variety of instrument types that have [differing capabilities](https://github.com/SwiftVISA/SwiftVISA/wiki/Instrument-Types). Most instruments fall under one of two categories: message based instruments, and register based instruments. When creating an instrument, a generic `Instrument` is returned, which only supports functionality that is supported by *all* VISA compatible instruments. In order to use specific capabilities, you must cast the provided instrument into some other more specific type. Usually, the instrument can simply be cast to either `MessageBasedInstrument` or `RegisterBasedInstrument`, however, sometimes device specific behavior is needed, and the instrument may be cast to its specific instrument type such as `USBInstrument`. To cast the instrument to, for example, a `MessageBasedInstrument` simply call the following code:
```swift
let instrument = try? InstrumentManager.default.makeInstrument(identifier: "...") as? MessageBasedInstrument
```
Here `MessageBasedInstrument` can be substituted out for any other instrument type that you may need.