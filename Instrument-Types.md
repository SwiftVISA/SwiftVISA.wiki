# Instrument Types

`Instrument` is the base protocol that all instruments inherit from. This deals with session information and getting/setting attributes. From here, the intrument hierarchy breaks down into `MessageBasedInstrument`, `RegisterBasedInstrument`, and "Other". 99% of the time, you likely want to cast to either MessageBasedInstrument or RegisterBasedInstrument, as those parent protocols provide the majority of the functionality.

<p align="center">
   <img src="https://raw.githubusercontent.com/SwiftVISA/SwiftVISA/master/Wiki%20Resources/instrumentHierarchy%20(1).png" alt="InstrumentHierarchy" width="600" height="500">
</p>

## Message Based Instruments

## Register Based Instruments

## Miscellaneous Instruments