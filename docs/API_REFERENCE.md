# Tachograph Reader API Reference

## Overview

The Tachograph Reader is a C# library for reading and processing digital tachograph data files from both driver cards and vehicle units. This library implements the European tachograph data format specification (EEC 3821/85) and provides tools for parsing, validating, and converting tachograph data to XML format.

## Table of Contents

- [Core Classes](#core-classes)
- [Data File Classes](#data-file-classes)
- [Region Classes](#region-classes)
- [Validation and Security](#validation-and-security)
- [Utilities](#utilities)
- [Exceptions](#exceptions)
- [Configuration](#configuration)

## Core Classes

### DataFile

The core class that can read a configuration describing the tachograph data structure and process binary data files.

**Namespace:** `DataFileReader`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `StrictProcessing` | `bool` (static) | Enables strict processing mode for validation |
| `ProcessedRegions` | `List<Region>` | List of processed regions from the data file |
| `LogLevel` | `LogLevel` | Current logging level for debug output |

#### Methods

##### `Create(string configFile)`
Creates a DataFile instance from an XML configuration file.

**Parameters:**
- `configFile` (string): Path to the XML configuration file

**Returns:** `DataFile` - New instance ready for processing

**Example:**
```csharp
DataFile dataFile = DataFile.Create("path/to/config.xml");
```

##### `Process(string dataFile, XmlWriter writer)`
Processes a binary tachograph file and outputs XML.

**Parameters:**
- `dataFile` (string): Path to the binary tachograph file
- `writer` (XmlWriter): XML writer for output

**Example:**
```csharp
using (var writer = XmlWriter.Create("output.xml"))
{
    dataFile.Process("tachograph.ddd", writer);
}
```

##### `Process(Stream stream)`
Processes a binary tachograph data stream.

**Parameters:**
- `stream` (Stream): Stream containing tachograph data

**Example:**
```csharp
using (var fileStream = File.OpenRead("tachograph.ddd"))
{
    dataFile.Process(fileStream);
}
```

##### `Process(Stream stream, XmlWriter writer)`
Processes a binary tachograph data stream and outputs XML.

**Parameters:**
- `stream` (Stream): Stream containing tachograph data
- `writer` (XmlWriter): XML writer for output

## Data File Classes

### DriverCardDataFile

Specialized DataFile for processing driver card data files.

**Namespace:** `DataFileReader`

#### Methods

##### `Create()`
Creates a DriverCardDataFile instance with embedded driver card configuration.

**Returns:** `DataFile` - New instance configured for driver card data

**Example:**
```csharp
DataFile driverCardReader = DriverCardDataFile.Create();
driverCardReader.Process("driver_card.ddd", xmlWriter);
```

### VehicleUnitDataFile

Specialized DataFile for processing vehicle unit data files.

**Namespace:** `DataFileReader`

#### Methods

##### `Create()`
Creates a VehicleUnitDataFile instance with embedded vehicle unit configuration.

**Returns:** `DataFile` - New instance configured for vehicle unit data

**Example:**
```csharp
DataFile vehicleReader = VehicleUnitDataFile.Create();
vehicleReader.Process("vehicle_unit.ddd", xmlWriter);
```

## Region Classes

### Region (Abstract Base Class)

Abstract base class for all data regions in tachograph files.

**Namespace:** `DataFileReader`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Name` | `string` | Name of the region (becomes XML element name) |
| `GlobalValue` | `bool` | Whether this region's value should be stored globally |
| `LogLevel` | `LogLevel` | Logging level for this region |

#### Methods

##### `Copy()`
Creates a deep copy of the region.

**Returns:** `Region` - Copied region instance

##### `Process(CustomBinaryReader reader)`
Processes the region from binary data.

**Parameters:**
- `reader` (CustomBinaryReader): Binary reader positioned at region start

##### `ToXML(XmlWriter writer)`
Outputs the region as XML.

**Parameters:**
- `writer` (XmlWriter): XML writer for output

### IdentifiedObjectRegion

Region identified by a magic number/identifier.

**Namespace:** `DataFileReader`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Identifier` | `string` | Magic number identifier for the region |

#### Methods

##### `Matches(string identifier)`
Checks if the region matches a given identifier.

**Parameters:**
- `identifier` (string): Identifier to match against

**Returns:** `bool` - True if matches

### ContainerRegion

Generic class for regions that contain other regions.

**Namespace:** `DataFileReader`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `ProcessedRegions` | `Dictionary<string, Region>` | Dictionary of processed child regions by name |
| `Regions` | `ArrayList` | List of child region definitions |

### ElementaryFileRegion

Represents an elementary file in the tachograph data structure.

**Namespace:** `DataFileReader`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Unsigned` | `bool` | Whether this file is unsigned (no signature validation) |
| `signature` | `byte[]` | Digital signature bytes (if present) |

#### Methods

##### `IsSignature(CustomBinaryReader reader)`
Checks if the current position contains a signature.

**Parameters:**
- `reader` (CustomBinaryReader): Binary reader to check

**Returns:** `bool` - True if signature is present

## Validation and Security

### Validator

Handles digital signature validation for tachograph data.

**Namespace:** `DataFileReader`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `ValidateSignatures` | `bool` (static) | Enables/disables signature validation |

#### Methods

##### `SetCACertificate(Region certificateRegion)`
Sets the Certificate Authority certificate for validation.

**Parameters:**
- `certificateRegion` (Region): Region containing CA certificate data

##### `SetCertificate(Region certificateRegion)`
Sets the device certificate for validation.

**Parameters:**
- `certificateRegion` (Region): Region containing device certificate data

##### `Reset()`
Resets the validator state.

##### `CheckIfValidated(DateTimeOffset? newestDateTime)`
Checks if all signatures have been validated.

**Parameters:**
- `newestDateTime` (DateTimeOffset?): Newest timestamp for certificate validity check

### RSAPublicKey

Represents an RSA public key for signature verification.

**Namespace:** `DataFileReader.Validator`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Modulus` | `BigInteger` | RSA modulus |
| `Exponent` | `BigInteger` | RSA exponent |

#### Methods

##### `Decrypt(BigInteger data)`
Decrypts/verifies data using the public key.

**Parameters:**
- `data` (BigInteger): Encrypted data to decrypt

**Returns:** `byte[]` - Decrypted data

### CertificationAuthorityReference

Structure representing a certification authority reference.

**Namespace:** `DataFileReader.Validator`

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `nation` | `byte` | Nation code |
| `nationCode` | `string` | Nation code string |
| `serialNumber` | `byte` | Certificate serial number |
| `additionalInfo` | `ushort` | Additional information |
| `caIdentifier` | `byte` | CA identifier |

## Utilities

### CustomBinaryReader

Extended BinaryReader with tachograph-specific reading methods.

**Namespace:** `DataFileReader`

#### Methods

##### `ReadSInt32()`
Reads a 32-bit signed integer in little-endian format.

**Returns:** `uint` - Read value

##### `ReadSInt24()`
Reads a 24-bit signed integer in little-endian format.

**Returns:** `uint` - Read value

##### `ReadSInt16()`
Reads a 16-bit signed integer in little-endian format.

**Returns:** `uint` - Read value

##### `ReadString(int length)`
Reads a string of specified length using ASCII encoding.

**Parameters:**
- `length` (int): Number of bytes to read

**Returns:** `string` - Read string

##### `ReadString(int length, Encoding encoding)`
Reads a string of specified length using specified encoding.

**Parameters:**
- `length` (int): Number of bytes to read
- `encoding` (Encoding): Text encoding to use

**Returns:** `string` - Read string

##### `ReadTimeReal()`
Reads a timestamp as seconds since January 1, 1970.

**Returns:** `DateTime` - Parsed date and time

##### `ReadBCDString(int lengthInBytes)`
Reads a Binary Coded Decimal (BCD) string.

**Parameters:**
- `lengthInBytes` (int): Number of bytes to read (max 4)

**Returns:** `uint` - Parsed BCD value

## Exceptions

### ReaderException

Base exception class for tachograph reader errors.

**Namespace:** `DataFileReader`

#### Constructors

- `ReaderException()`
- `ReaderException(string message)`
- `ReaderException(string message, Exception inner)`

### InvalidSignatureException

Exception thrown when signature validation fails.

**Namespace:** `DataFileReader`

#### Constructors

- `InvalidSignatureException(string message)`

### ExpiredCertificateException

Exception thrown when a certificate has expired.

**Namespace:** `DataFileReader`

#### Constructors

- `ExpiredCertificateException(string message)`

## Configuration

The library uses XML configuration files to define the structure of tachograph data:

- **DriverCardData.config**: Defines the structure for driver card data files
- **VehicleUnitData.config**: Defines the structure for vehicle unit data files

These configurations are embedded as resources in the library and automatically loaded by the respective data file classes.

## Logging

The library includes a simple logging system with the following levels:

```csharp
public enum LogLevel
{
    NONE = 0,
    DEBUG = 1,
    INFO = 2,
    WARN = 3,
    ERROR = 4
}
```

Set the `LogLevel` property on any `Region` or `DataFile` to control logging output.