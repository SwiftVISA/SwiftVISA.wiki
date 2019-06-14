# Instrument Types

`Instrument` is the base protocol that all instruments inherit from. This deals with session information and getting/setting attributes. From here, the intrument hierarchy breaks down into `MessageBasedInstrument`, `RegisterBasedInstrument`, and "Other". 99% of the time, you likely want to cast to either `MessageBasedInstrument` or `RegisterBasedInstrument`, as those parent protocols provide the majority of the functionality.

This hierarchy follows PyVISAs class hierarchy. 

<p align="center">
   <img src="https://raw.githubusercontent.com/SwiftVISA/SwiftVISA/master/Wiki%20Resources/instrumentHierarchy%20(1).png" alt="InstrumentHierarchy" width="600" height="500">
</p>

## Message Based Instruments
This protocol is meant for all instruments that communicate using SCPI strings. This is mostly implemented.

## Register Based Instruments
This protocol is meant for all instruments that communicate using memory. This is not implemented.

## Miscellaneous Instruments
???. Not implemented.