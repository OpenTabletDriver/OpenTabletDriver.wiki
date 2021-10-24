**This is out of date, and will be removed as of the v0.6.0 release. The updated wiki can be found [here](https://opentabletdriver.net/Wiki).**

- [Device information](#device-information)
  - [Identifiers Overview](#identifiers-overview)
- [Conversion Formulas](#conversion-formulas)
- [Shortlist](#shortlist)

# Device information

- Name
  - Manufacturer name and the product name.
  - It is preferred to find a name that is specific to the tablet, instead of something like "Wacom Intuos Small".
- Digitizer Identifiers
  - Digitizer specific identifiers for the USB HID endpoint for digitizer functions 
  - Pen position, pressure, tilt, etc
- Auxiliary Identifiers
  - Generic device identifiers for the USB HID endpoint for the auxiliary functions
  - Express keys, wheels, sliders, etc
  - Some devices don't use a separate endpoint for these functions, and instead rely on the same endpoint as the digitizer.
- Attributes
  - Attributes for external libraries and programs to use.
  - Typically can be left empty with no consequences.

## Identifiers Overview

**These properties apply to all tablet digitizer identifiers.**
> Extends on the generic device identifier

- Width
  - The width of the digitizer in millimeters
  - LPI conversion formula can be used to determine this.
- Height
  - The height of the digitizer in millimeters
  - LPI conversion formula can be used to determine this.
- Max X
  - The maximum horizontal value in device units, or device pixels
  - The tablet debugger can be used determine this.
- Max Y
  - The maximum vertical value in device units, or device pixels
  - The tablet debugger can be used determine this.
- Max Pressure
  - The maximum pressure value for the pen
  - Typically whats on the product page - 1
- Active Report ID
  - Usually unneeded, but allows you to restrict to specific report types by their ID in a certain range.
  - Syntax is based on interval notation, but separated by `..`
    - Example: `[0..16)`
      - All values greater than or equal to 0, less than 16.
    - Example: `(null..null)`
      - All values.

**These properties apply to all device identifiers including tablet digitizer identifiers.**

- Vendor ID
  - The device's defined vendor ID. This is set by the USB-IF. 
- Product ID
  - The device's defined product ID. This is set by the product manufacturer, and not necessarily different between different products.
- Input Report Length
  - The length of the reports sent by the digitizer device endpoint.
  - This is typically required when there is more than one endpoint available.
- Output Report Length
  - The length of the reports sent to the digitizer device endpoint.
  - This is rarely required, but it can be used to further specify an endpoint.
- Report Parser
  - The HID report parser to be used. Most generic HID tablets will function with the default report parser.
  - These are defined in the source code or externally in a plugin.
- Feature Initialization Report
  - A byte array sent to the device to initialize certain features on the device.
- Output Initialization Report
  - A byte array sent to the device to control certain properties on the device.
- Device Strings
  - A dictionary of values to match devices against. It is especially useful to differentiate between different devices with the same Vendor ID and Product ID.
  - This is checked against the USB device itself, and not any specific endpoint.
- Initialization String Indexes
  - List of indexes to call the `GET_STRING_DESCRIPTOR` USB request to.
  - Used to unlock certain features on tablets that are locked down by their manufacturer.

# Conversion Formulas

- Inches to millimeters
  - <img src="https://render.githubusercontent.com/render/math?math=mm=inches\cdot 25.4"/>
- Millimeters & LPI to device units
  - <img src="https://render.githubusercontent.com/render/math?math=px=\frac{mm}{25.4}\cdot LPI"/>
- LPI & device units to millimeters
  - <img src="https://render.githubusercontent.com/render/math?math=mm=\frac{25.4}{LPI}\cdot px"/>

# Shortlist

| Property             | Value Type  | Unit / Valid Value | Optional |
| -------------------- | ----------- | ------------------ | -------- |
| Name                 | string      | n/a                | No       |
| Width                | double      | mm                 | No       |
| Height               | double      | mm                 | No       |
| Max X                | uint        | device px          | No       |
| Max Y                | uint        | device px          | No       |
| Max Pressure         | uint        | pressure unit      | No       |
| Active Report ID     | range       | interval notation  | Yes      |
| Vendor ID            | ushort      | integer            | No       |
| Product ID           | ushort      | integer            | No       |
| Input Report Length  | uint        | optional integer   | Yes      |
| Output Report Length | uint        | optional integer   | Yes      |
| Report Parser        | string      | type path          | Yes      |
| Feature Init Report  | byte[]      | spaced hex values  | Yes      |
| Output Init Report   | byte[]      | spaced hex values  | Yes      |
| Device Strings       | byte:string | integer:string     | Yes      |
| Init Strings         | byte[]      | spaced integers    | Yes      |