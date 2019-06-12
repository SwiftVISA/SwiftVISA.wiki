# Decoding
Message based instruments communicate by sending ASCII strings back and forth. Often however, when reading from an instrument, it is more useful to work with the data as a different type. For example, querying the message `MEASURE:SCALAR:VOLTAGE:DC?` will result in the instrument returning a number, which is easier to work with if it is of type `Double` than of type `String`. In SwiftVISA, you specify which type of value you would like returned when reading or querying a message based instrument. To query the message above and receive the value back as a `Double`, you would run the following:
```swift
try instrument.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self)
```
To simply read the next value as a `Double`, you would run the following:
```swift
try instrument.read(as: Double.self)
```
If the message received from the instrument could not be decoded, the function throws a `VISAError.couldNotDecode` error.

## Built-in decoders
SwiftVISA includes support for the decoding of the following types:
### String
SwiftVISA returns the ASCII message unaltered that it received from the instrument.
### Int
SwiftVISA tries to convert the message it received into an integer. If it receives a decimal value with a non-negative fractional component, it will only return the integer portion of the value.
### Double
SwiftVISA tries to convert the message it received into a floating-point number. SwiftVISA also correctly identifies when it has been sent ±∞ and NaN, as per the SCPI syntax guidelines.
### Bool
SwiftVISA tries to convert the message it received into a boolean value.
### Data
SwiftVISA converts the message it received into raw data using the ASCII encoding.
### Optional
SwiftVISA supports returning an optional of any of the above types (`String?`, `Int?`, `Double?`, `Bool?`). For all types besides `String?`, if an empty string is returned from the message, the decoder will return `nil`, and will otherwise decode the type normally. For `String?` there is differentiation between an empty string and `nil`, so the empty string is returned. 

## Custom decoders
It may sometimes be useful to change the behavior of the decoder. For this, SwiftVISA provides support for writing your own custom decoders. To write a custom decoder, simply declare conformance to `VISADecoder` for your custom type and add a `decode(_:) throws -> T` function, where `T` is the type that the decoder decodes to.

An example for needing custom decoding behavior was if you wanted to have `Double` values returned that were clamped to a given range. This can be achieved with the following code:

```swift
struct ClampedDecoder: VISADecoder {
    var range = 0.0...10.0
    func decode(_ string: String) throws -> Double {
        guard let doubleValue = Double(string) else { throw VISAError.couldNotDecode }
        if doubleValue > range.upperBound {
            return range.upperBound
        }
        if doubleValue < range.lowerBound {
            return range.lowerBound
        }
        return doubleValue
    }
}
```

To use your custom decoder, add the optional `decoder` parameter to the needed read/query operations and provide your decoder:
```swift
let clampedDecoder = ClampedDecoder(range: -2.5...2.5)
try instrument.read(as: Double.self, decoder: clampedDecoder)
try instrument.query("MEASURE:SCALAR:VOLTAGE:DC?", as: Double.self, decoder: clampedDecoder)
```
### Custom decoding types
In some situations, it may be useful to convert the message you receive back from an instrument into some other type. For this, SwiftVISA supports custom decodable types. To add decoding support for a type, simply add conformance to the `VISADecodable` protocol, and implement the `static var defaultVISADecoder` property.

An example where this may be useful is if you were working with an instrument that returned a two dimensional point, and would like to have the value be decoded as a `CGPoint`. This can be done with the following extension:
```swift
extension CGPoint: VISADecodable {
    public static var defaultVISADecoder = DefaultVISACGPointDecoder()
}

public struct DefaultVISACGPointDecoder: VISADecoder {
    public func decode(_ string: String) throws -> CGPoint {
        // remove whitespace
        let strippedString = string.filter { !$0.isWhitespace }
        // seperate the string into components separated by commas
        let components = string.components(separatedBy: ",")
        // there should be exactly two components
        guard components.count == 2 else { throw VISAError.couldNotDecode }
        // try to convert the componenets into Double values
        let doubleComponents = try components.map { string -> Double in
            guard let doubleValue = Double(string) else { throw VISAError.couldNotDecode }
            return doubleValue
        }
        // return the point
        return CGPoint(x: doubleComponents[0], y: doubleComponents[1])
    }
}
```