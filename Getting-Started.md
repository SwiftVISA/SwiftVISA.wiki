# Installation
SwiftVISA is a front-end for the VISA library (think of it as a Swift analog to PyVisa.) It runs on Swift 5.

Install by downloading the framework from the [Github releases](https://github.com/SwiftVISA/SwiftVISA/releases) page.

Note, based upon the location of your VISA.framework, you might need to compile the SwiftVISA framework yourself.  

App Sandbox must be turned off to use SwiftVISA.  We haven't yet figured out what settings need to be changed in order for SwiftVISA to be compliant with App Sandbox.

Disable Library Validation must be turned on to use the VISA library.  This setting can be found in XCode v.11.3 under Signing & Capabilities → Hardened Runtime → Runtime Exceptions.  This "Allows an application to load plug-ins or frameworks signed by other developers."

# Backend
The SwiftVISA Framework currently ships with the compiled NI-VISA backend. There is currently no alternative (see [future work](https://github.com/SwiftVISA/SwiftVISA/wiki/Next-Steps)).

If you are compiling SwiftVISA yourself, you will need to use at least version 18.0 of the VISA.framework (download: http://www.ni.com/en-us/support/downloads/drivers/download.ni-visa.html#305862).

# HelloVISA
To make your first SwiftVISA app, create a `HelloVISA.swift` file, with this:
```swift
import SwiftVISA

let visaAddress = "USB0::0x0957::0x1A07::MY53205040::0::INSTR"
let instrumentManager = InstrumentManager.default
let multimeter = try? instrumentManager.makeInstrument(visaAddress) as? MessageBasedInstrument
print(try? multimeter?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self))
```

...and that's it! You have created an instance of the default Instrument Manager.  Used that manager to create a new instance of a Message Based Instrument (a multimeter in this case) and then sent a query to the instrument to read the multimeter's current voltage.  **NOTE**: for your own device, you would need to replace the `visaAddress` we used in this example with your equipment's actual VISA address.

# Example Application
Go to the Hildreth Group's [Resistivity Utility](https://github.com/seeaya/Resistivity-Utility) written by [Connor](https://github.com/orgs/SwiftVISA/people/seeaya) to look at a full-feature application made using SwiftVISA.  This application uses SwiftVISA to communicate to a Keysight 34420A Nano-volt/Micro-Ohm meter connected to 4 point-probe station so that we can automate 4-point resistance measurements and resistivity calculations. 