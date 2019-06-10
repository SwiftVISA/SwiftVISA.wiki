# Installation
SwiftVISA is a front-end for the VISA library (think of it as a Swift analog to PyVisa.) It runs on Swift 5.

Install with:
```

```

# Backend
In order to work, SwiftVISA needs a VISA backend. Currently, there is only the NI-VISA backend, which can be downloaded from [NI's website](https://www.ni.com/en-us/support/downloads/drivers/download.ni-visa.html#305862). Follow the installation instructions from NI.

# HelloVISA
To make your first SwiftVISA app, create a `HelloVISA.swift` file, with this:
```swift
import SwiftVISA

let im = InstrumentManager.default
print(im.resources)
```

...and that's it! If you have any resources connected, they will be displayed.