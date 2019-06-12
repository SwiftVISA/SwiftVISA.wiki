# Creating Instruments
In order to run commands using SwiftVISA, you must first create an `Instrument` instance. `Instrument` instances provide methods for communicating with devices. In order to connect to an instrument, you must provide the instrument's identifier. This can be found by running the NI MAX program that is included with the NI-VISA installation, and can be found next to the label "VISA Resource Name":

