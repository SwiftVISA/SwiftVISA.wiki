# Instrument Controllers

*This tutorial assumes that you have a working knowledge of SwiftVISA and macOS development*

When starting on a small project, it is often easiest to write your program in the following format:
```swift
class ViewController: NSViewController {
    var instrument: MessageBasedInstrument?
    
    override func viewDidLoad() {
        
        // Make instrument
        
        guard let instrument = try? InstrumentManager.default?.makeInstrument(identifier: "USB0::0x0957::0x1A07::MY53205040::INSTR") as? MessageBasedInstrument else { return }
        self.instrument = instrument
        
        // Do something with instrument
        
        // Do something else
        
        instrument.dispatchQueue.async {
            // Do something on another thread
        }
    }
}
```
However, if you are working on a larger or more complex project, this can quickly get out of hand. In this tutorial, we will walk you though refactoring the code of a more complex project that is written in the format above to make it easier to work with. The project we will be working with an application that allows the user to set the voltage on a waveform generator. The application also graphs the voltage over time by sampling data from a multimeter using the [Charts](https://github.com/danielgindi/Charts) framework. Currently, the project has all of its code in "ViewController.swift":
```swift
import Cocoa
import SwiftVISA
import Charts

class ViewController: NSViewController {
    @IBOutlet weak var setVoltageTextField: NSTextField!
    @IBOutlet weak var chartView: LineChartView!
    
    var waveformGenerator: MessageBasedInstrument?
    var multimeter: MessageBasedInstrument?
    
    // Chart properties
    
    var startTime: Date!
    var lastVoltage = 0.0
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // Create instruments
        
        guard let waveformGenerator = try? InstrumentManager.default?.makeInstrument(identifier: "USB0::0x0957::0x2607::MY52200879::INSTR") as? MessageBasedInstrument else {
            return
        }
        
        guard let multimeter = try? InstrumentManager.default?.makeInstrument(identifier: "USB0::0x0957::0x1A07::MY53205040::INSTR") as? MessageBasedInstrument else {
            return
        }
        
        self.waveformGenerator = waveformGenerator
        self.multimeter = multimeter
        
        // Turn on waveform generator
        
        do {
            try waveformGenerator.write("OUTPUT1 ON")
            try waveformGenerator.write("SOURCE1:WAVEFORM DC")
        } catch {
            print(error)
        }
        
        // Set impedence of waveform generator
        
        do {
            try waveformGenerator.write("OUTPUT1:LOAD INF")
        } catch {
            print(error)
        }
        
        // Start loop on another thread to read the voltage and update the chart
        
        multimeter.dispatchQueue.async {
            while true {
                do {
                    
                    // Read the voltage
                    
                    guard let voltage = try self.multimeter?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self) else { return }
                    
                    // Set the value of last voltage on the main thread
                    
                    DispatchQueue.main.async {
                        self.lastVoltage = voltage
                    }
                } catch {
                    print(error)
                }
                usleep(10_000)
            }
        }
        
        // Create the chart
        
        let dataset = LineChartDataSet(entries: [], label: "Voltage")
        dataset.colors = [.red]
        dataset.drawCirclesEnabled = false
        dataset.drawValuesEnabled = false
        
        chartView.data = LineChartData(dataSet: dataset)
        chartView.backgroundColor = .white
        
        startTime = Date()
        
        // Start a loop to update the chart
        
        Timer.scheduledTimer(withTimeInterval: 0.01, repeats: true) { [weak self] _ in
            guard let self = self else { return }
            
            let currentTime = Date()
            let dt = currentTime.timeIntervalSince(self.startTime)
            let entry = ChartDataEntry(x: dt, y: self.lastVoltage)
            self.chartView.data?.addEntry(entry, dataSetIndex: 0)
            self.chartView.xAxis.axisMinimum = dt - 10
            self.chartView.xAxis.axisMaximum = dt + 10
            self.chartView.notifyDataSetChanged()
            self.chartView.moveViewToX(dt)
        }
    }
    
    @IBAction func setVoltagePressed(_ sender: NSButton) {
        
        // Called when the user presses the set voltage button
        
        let voltage = setVoltageTextField.doubleValue
        
        // Set the voltage
        
        waveformGenerator?.dispatchQueue.async {
            do {
                try self.waveformGenerator?.write("SOURCE1:VOLTAGE:OFFSET \(voltage)")
            } catch {
                print(error)
            }
        }
    }
}
```
As you can see, this project is fairly complex, and the decision to put all of the code in `viewDidLoad()` has made it somewhat difficult to read. If it were not for the comments, it would be very challenging to understand what was going on. Let's fix that. First, to make our code more readable, lets refactor our code into different functions:
```swift
class ViewController: NSViewController {
    @IBOutlet weak var setVoltageTextField: NSTextField!
    @IBOutlet weak var chartView: LineChartView!
    
    var waveformGenerator: MessageBasedInstrument?
    var multimeter: MessageBasedInstrument?
    
    // Chart properties
    
    var startTime: Date!
    var lastVoltage = 0.0
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // Create instruments
        
        guard let waveformGenerator = try? InstrumentManager.default?.makeInstrument(identifier: "USB0::0x0957::0x2607::MY52200879::INSTR") as? MessageBasedInstrument else {
            return
        }
        
        guard let multimeter = try? InstrumentManager.default?.makeInstrument(identifier: "USB0::0x0957::0x1A07::MY53205040::INSTR") as? MessageBasedInstrument else {
            return
        }
        
        self.waveformGenerator = waveformGenerator
        self.multimeter = multimeter
        
        turnOnWaveformGenerator()
        setImpedence()
        startVoltageUpdateLoop()
        
        initializeChart()
        startChartUpdateLoop()
    }
    
    @IBAction func setVoltagePressed(_ sender: NSButton) {
        
        // Called when the user presses the set voltage button
        
        let voltage = setVoltageTextField.doubleValue
        
        // Set the voltage
        
        setVoltage(voltage)
    }
    
    func turnOnWaveformGenerator() {
        guard let waveformGenerator = waveformGenerator else { return }
        
        do {
            try waveformGenerator.write("OUTPUT1 ON")
            try waveformGenerator.write("SOURCE1:WAVEFORM DC")
        } catch {
            print(error)
        }
    }
    
    func setImpedence() {
        guard let waveformGenerator = waveformGenerator else { return }
        
        do {
            try waveformGenerator.write("OUTPUT1:LOAD INF")
        } catch {
            print(error)
        }
    }
    
    func updateVoltage() {
        do {
            
            // Read the voltage
            
            guard let voltage = try self.multimeter?.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self) else { return }
            
            // Set the value of last voltage on the main thread
            
            DispatchQueue.main.async {
                self.lastVoltage = voltage
            }
        } catch {
            print(error)
        }
    }
    
    func startVoltageUpdateLoop() {
        guard let multimeter = multimeter else { return }
        
        multimeter.dispatchQueue.async {
            while true {
                self.updateVoltage()
                usleep(10_000)
            }
        }
    }
    
    func initializeChart() {
        // Create the chart
        
        let dataset = LineChartDataSet(entries: [], label: "Voltage")
        dataset.colors = [.red]
        dataset.drawCirclesEnabled = false
        dataset.drawValuesEnabled = false
        
        chartView.data = LineChartData(dataSet: dataset)
        chartView.backgroundColor = .white
        
        startTime = Date()
    }
    
    func startChartUpdateLoop() {
        Timer.scheduledTimer(withTimeInterval: 0.01, repeats: true) { [weak self] _ in
            guard let self = self else { return }
            
            let currentTime = Date()
            let dt = currentTime.timeIntervalSince(self.startTime)
            let entry = ChartDataEntry(x: dt, y: self.lastVoltage)
            self.chartView.data?.addEntry(entry, dataSetIndex: 0)
            self.chartView.xAxis.axisMinimum = dt - 10
            self.chartView.xAxis.axisMaximum = dt + 10
            self.chartView.notifyDataSetChanged()
            self.chartView.moveViewToX(dt)
        }
    }
    
    func setVoltage(_ voltage: Double) {
        guard let waveformGenerator = waveformGenerator else { return }
        
        waveformGenerator.dispatchQueue.async {
            guard let waveformGenerator = self.waveformGenerator else { return }
            do {
                try waveformGenerator.write("SOURCE1:VOLTAGE:OFFSET \(voltage)")
            } catch {
                print(error)
            }
        }
    }
}
```
Our code is not much easier to read. Using this code it will be easier to make changes to our program and to add functionality in the future. However, a hint that we may still may be doing something wrong is that we are handling a lot of logic not related to views in our view controller. To make our program more organized we should refactor our instrument logic into another class. We can do this by making *instrument controllers*. Like view controllers, instrument controllers encapsulate logic related to your instrument. Let's start by creating two new classes: `WaveformGeneratorController` and `MultimeterController`:
```swift
class MultimeterController {
    let instrument: MessageBasedInstrument
    
    init?(identifier: String) {
        guard let instrument = try? InstrumentManager.default?.makeInstrument(identifier: identifier) as? MessageBasedInstrument else {
            return nil
        }
        self.instrument = instrument
        
        instrument.dispatchQueue.async {
            while true {
                self.updateVoltage()
                usleep(10_000)
            }
        }
    }
    
    var lastVoltage: Double = 0.0
    
    // MARK: Functions
    
    func updateVoltage() {
        do {
            let voltage = try instrument.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self)
            DispatchQueue.main.async {
                self.lastVoltage = voltage
            }
        } catch {
            print(error)
        }
    }
}

class WaveformGeneratorController {
    let instrument: MessageBasedInstrument
    
    init?(identifier: String) {
        guard let instrument = try? InstrumentManager.default?.makeInstrument(identifier: identifier) as? MessageBasedInstrument else {
            return nil
        }
        self.instrument = instrument
        turnOn()
        setImpedence()
    }
    
    // MARK: Functions
    
    func setImpedence() {
        do {
            try instrument.write("OUTPUT1:LOAD INF")
        } catch {
            print(error)
        }
    }
    
    func turnOn() {
        do {
            try instrument.write("OUTPUT1 ON")
            try instrument.write("SOURCE1:WAVEFORM DC")
        } catch {
            print(error)
        }
    }
    
    func setVoltage(_ voltage: Double) {
        do {
            try instrument.write("SOURCE1:VOLTAGE:OFFSET \(voltage)")
        } catch {
            print(error)
        }
    }
}
```
**Note:** it is recommended that you put each class into its own file.

These two classes are now able to handle all of the logic related to our instruments. Controllers are not limited to instruments only. You can use controllers to separate any kind of logic in your application. While we're at it, let's add a chart controller:
```swift
class ChartController {
    let chartView: LineChartView
    let startTime: Date
    let multimeterController: MultimeterController
    
    init(chartView: LineChartView, multimeterController: MultimeterController) {
        self.chartView = chartView
        self.multimeterController = multimeterController
        
        let dataset = LineChartDataSet(entries: [], label: "Voltage")
        dataset.colors = [.red]
        dataset.drawCirclesEnabled = false
        dataset.drawValuesEnabled = false
        
        chartView.data = LineChartData(dataSet: dataset)
        chartView.backgroundColor = .white
        
        startTime = Date()
        
        Timer.scheduledTimer(withTimeInterval: 0.01, repeats: true) { [weak self] _ in
            self?.update()
        }
    }
    
    func update() {
        let lastVoltage = self.multimeterController.lastVoltage
        
        let currentTime = Date()
        let dt = currentTime.timeIntervalSince(self.startTime)
        let entry = ChartDataEntry(x: dt, y: lastVoltage)
        self.chartView.data?.addEntry(entry, dataSetIndex: 0)
        self.chartView.xAxis.axisMinimum = dt - 10
        self.chartView.xAxis.axisMaximum = dt + 10
        self.chartView.notifyDataSetChanged()
        self.chartView.moveViewToX(dt)
    }
}
```
With these three new controllers, we can remove a lot from our view controller:
```swift
class ViewController: NSViewController {
    @IBOutlet weak var setVoltageTextField: NSTextField!
    @IBOutlet weak var chartView: LineChartView!
    
    var waveformGeneratorController: WaveformGeneratorController?
    var multimeterController: MultimeterController?
    var chartController: ChartController?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // Create instruments
        
        waveformGeneratorController = WaveformGeneratorController(identifier: "USB0::0x0957::0x2607::MY52200879::INSTR")
        multimeterController = MultimeterController(identifier: "USB0::0x0957::0x1A07::MY53205040::INSTR")
        
        guard let mc = multimeterController else { return }
        
        chartController = ChartController(chartView: chartView, multimeterController: mc)
    }
    
    @IBAction func setVoltagePressed(_ sender: NSButton) {
        
        // Called when the user presses the set voltage button
        
        let voltage = setVoltageTextField.doubleValue
        
        // Set the voltage
        
        waveformGeneratorController?.instrument.dispatchQueue.async {
            self.waveformGeneratorController?.setVoltage(voltage)
        }
    }
}
```
Now, our view controller is only responsible for dealing with user interaction and simply initializing the other controllers. In the future, if we need to add more functionality to our application, it would be easy to add a method on one of our instrument controllers. Further, it would be simple to even add an entirely new instrument controller if we needed to work with an additional instrument.