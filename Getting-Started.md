# Installation
SwiftVISA is a front-end for the VISA library (think of it as a Swift analog to PyVisa.) It runs on Swift 5.

Install by downloading the framework from the [Github releases](https://github.com/SwiftVISA/SwiftVISA/releases) page.

Note, based upon the location of your VISA.framework, you might need to compile the SwiftVISA framework yourself.  

App Sandbox must be turned off to use SwiftVISA.  We haven't yet figured out what settings need to be changed in order for SwiftVISA to be compliant with App Sandbox.

# Backend
The SwiftVISA Framework currently ships with the compiled NI-VISA backend. There is currently no alternative (see [future work](https://github.com/SwiftVISA/SwiftVISA/wiki/Next-Steps)).

If you are compiling SwiftVISA yourself, you will need to use at least version 18.0 of the VISA.framework (download: http://www.ni.com/en-us/support/downloads/drivers/download.ni-visa.html#305862).

# HelloVISA
To make your first SwiftVISA app, create a `HelloVISA.swift` file, with this:
```swift
import SwiftVISA

let im = InstrumentManager.default
print(im.resources)
```

...and that's it! If you have any resources connected, they will be displayed.