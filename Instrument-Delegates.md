# Instrument Delegates

*This page is a work in progress. A summary is provided below*

Using instrument controllers is a great way to separate logic for various instruments. However, you will often find that by using multiple controllers, you will often be "reaching into" other controllers. For example:

```swift
class VoltmeterController {
    var instrument: Instrument

    var voltage: Double

    var viewController: ViewController
    var waveformGeneratorController: WaveformGeneratorController

    init(identifier: String) { /* ... */ }

    func readVoltage() {
        let newVoltage = // Get the voltage
        voltage = newVoltage
        viewController.voltageLabel.doubleValue = voltage
        if voltage > 10 {
            waveformGeneratorController.setVoltage(10)
        }
    }
}
```

This is generally bad practice. Your controller should not be calling methods or accessing properties on other controllers. Instead, its job should only to be to control the given instrument. This can be solved by using the delegate pattern. Create delegates for your controllers that allow for certain functionality to be *delegated* to another controller:

```swift
protocol VoltmeterDelegate: class {
    func voltageDidChange(voltage: Double)
}

class VoltmeterController {
    var instrument: Instrument

    var voltage: Double

    // Make sure to make your delegate weak
    weak var delegate: VoltmeterDelegate?

    init(identifier: String) { /* ... */ }

    func readVoltage() {
        let newVoltage = // Get the voltage
        voltage = newVoltage
        // Let the delegate handle the logic for when the voltage changed
        delegate?.voltageDidChange(voltage: newVoltage)
    }
}
```

Read more about the delegate pattern [here](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/Delegation.html).