Although SwiftVISA already has a great deal of functionality, there is still a lot of room for expansion.

## Register Based Instruments

Currently SwiftVISA only works with message based instruments. Many instruments are register based instruments rather than message based instruments. These should be incorporated into the framework. As of now, the framework has skeleton classes for these instruments, but their initializers produce fatal errors. Further, the protocol RegisterBasedInstrument is defined, but does not have any of the needed requirements. The first SwiftVISA team was unable to implement these instruments because they did not have access to any register based instruments. A future team should implement these instruments if they have access to them.

## SwiftVISA Backend

Currently SwiftVISA uses the NI-VISA C binary-compiled framework. This comes with several draw backs.
1. Because the NI-VISA C binary framework was compiled for Intel processors, it is not possible to run the framework on iOS and iPadOS because they use ARM processors.
2. The library is unable to use the Swift Package Manager (SPM), because SPM does not support the use of binary compiled frameworks. Instead we are forced to create a Cocoa Framework. In order to be able to use SPM, we would need the source code of NI-VISA which costs ≈$500, and is ≈$150 per distribution (which would be impossible to track due to our project being open source).
3. In order to work with events in NI-VISA, you must make use of callbacks. Callbacks are imported into Swift as `@convention(c)` closures, which do not support capturing values, making them a pain to use because you cannot access `self`. By writing the backend in Swift, we would not have to worry about making closures be `@convention(c)`.

A future team should write an open-source replacement for the NI-VISA C framework in Swift. Doing so would allow the the whole project to use SPM and be fully platform-independent. This would mean that SwiftVISA could run on any system that supports Swift such as Linux. It would even allow for SwiftVISA to run on devices that NI-VISA does not support such as iOS. 

## Full NI-VISA Implementation

Currently, SwiftVisa does not support the full range of features that NI-VISA's C framework supports. A future team should finish implementing all of the functionality. Notably:
- Events are not implemented.
- Non message based instruments (including instruments that are not register based either) are not implemented.
- Many memory-based operations are not implemented.
- Only PyVISA instrument types are added, not the full range of NI-VISA supported instruments.
- Not all attributes are implemented.

## Documentation
- Make a script that compiles the Jazzy docs and uploads them to the GitHub Pages repository
- Move the docs away from the GitHub wiki (which is incredibly rudimentary) onto the Github pages (would require some web design.)