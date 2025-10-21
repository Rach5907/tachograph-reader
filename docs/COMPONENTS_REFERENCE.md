# Tachograph Reader Components Reference

## Overview

This document provides detailed information about all the components (region classes) used in the Tachograph Reader library. These components represent different data structures found in tachograph files.

## Table of Contents

- [Core Region Types](#core-region-types)
- [Data Type Regions](#data-type-regions)
- [String Regions](#string-regions)
- [Time and Date Regions](#time-and-date-regions)
- [Specialized Regions](#specialized-regions)
- [Collection and Container Regions](#collection-and-container-regions)

## Core Region Types

### Region (Abstract Base)

The abstract base class for all data regions in tachograph files.

**Properties:**
- `Name` (string): XML element name for the region
- `GlobalValue` (bool): Whether to store value in global scope
- `LogLevel` (LogLevel): Logging level for this region

**Key Methods:**
- `Process(CustomBinaryReader reader)`: Processes binary data
- `ToXML(XmlWriter writer)`: Outputs region as XML
- `Copy()`: Creates a deep copy of the region

### ContainerRegion

A region that contains other regions as children.

**Properties:**
- `ProcessedRegions` (Dictionary<string, Region>): Child regions by name
- `Regions` (ArrayList): Region definitions from configuration

**Usage:**
Used as a wrapper for complex data structures that contain multiple sub-elements.

**Example:**
```xml
<Object Name="VehicleRegistrationIdentification">
    <UInt8 Name="VehicleRegistrationNation"/>
    <InternationalString Name="VehicleRegistrationNumber" Length="13"/>
</Object>
```

### IdentifiedObjectRegion

A container region identified by a magic number.

**Properties:**
- `Identifier` (string): Magic number identifier (e.g., "0x7601")

**Methods:**
- `Matches(string identifier)`: Checks if region matches identifier

**Usage:**
Used for top-level data structures that have unique identifiers in the tachograph file format.

### ElementaryFileRegion

Represents an elementary file in the tachograph data structure.

**Properties:**
- `Unsigned` (bool): Whether file requires signature validation
- `signature` (byte[]): Digital signature data

**Methods:**
- `IsSignature(CustomBinaryReader reader)`: Checks if current position contains signature

**Usage:**
Used for file-level data structures that may have associated digital signatures.

## Data Type Regions

### UInt8Region

Represents an 8-bit unsigned integer.

**Properties:**
- `Length` (int): Number of bytes to read (typically 1)

**Methods:**
- `ToByte()`: Returns value as byte
- `ToUInt()`: Returns value as uint

**Usage:**
```xml
<UInt8 Name="ClockStop" Length="1"/>
```

### UInt16Region

Represents a 16-bit unsigned integer.

**Properties:**
- `Length` (int): Number of bytes to read (typically 2)

**Methods:**
- `ToUInt()`: Returns value as uint

**Usage:**
```xml
<UInt16 Name="IcIdentifier" Length="2"/>
```

### UInt24Region

Represents a 24-bit unsigned integer.

**Methods:**
- `ToUInt()`: Returns value as uint

**Usage:**
Used for specialized 24-bit values in tachograph data.

### HexValueRegion

Represents binary data as hexadecimal values.

**Properties:**
- `Length` (int): Number of bytes to read

**Methods:**
- `ToBytes()`: Returns raw byte array
- `ToString()`: Returns hex string representation

**Usage:**
```xml
<HexValue Name="IcSerialNumber" Length="4"/>
<HexValue Name="Signature" Length="128"/>
```

### BCDStringRegion

Represents Binary Coded Decimal (BCD) encoded data.

**Properties:**
- `Size` (int): Number of bytes containing BCD data

**Usage:**
```xml
<BCDString Name="ModuleEmbedder" Size="2"/>
```

### FlagRegion

Represents boolean flag values.

**Usage:**
Used for single-bit or boolean values in the data structure.

## String Regions

### SimpleStringRegion

Represents ASCII-encoded string data.

**Properties:**
- `Length` (int): Fixed length of string in bytes

**Usage:**
```xml
<SimpleString Name="CardApprovalNumber" Length="8"/>
<SimpleString Name="NationCode" Length="3"/>
```

### CodePageStringRegion

Represents internationalized string data with code page encoding.

**Properties:**
- `Length` (int): Maximum length of string

**Usage:**
```xml
<InternationalString Name="VehicleRegistrationNumber" Length="13"/>
```

### NameRegion

Specialized region for name data structures.

**Usage:**
Used for complex name structures that may include multiple components.

## Time and Date Regions

### TimeRealRegion

Represents timestamp data as seconds since January 1, 1970.

**Methods:**
- `ToDateTime()`: Returns DateTime object

**Usage:**
```xml
<TimeReal Name="CurrentDateTime"/>
<TimeReal Name="MinDownloadableTime"/>
```

### DatefRegion

Represents date information in a specific format.

**Usage:**
Used for date-only values (without time component).

## Specialized Regions

### CountryRegion

Represents country codes with lookup functionality.

**Methods:**
- `GetId()`: Returns country ID byte
- `ToString()`: Returns country name

**Usage:**
```xml
<Country Name="Nation"/>
```

**Supported Countries:**
The region includes a lookup table for European countries as defined in the tachograph specification.

### CardNumberRegion

Represents tachograph card number data.

**Usage:**
Used for card identification numbers in various contexts.

### FullCardNumberRegion

Extended card number with additional information.

**Usage:**
```xml
<FullCardNumber Name="FullCardNumber"/>
```

### ExtendedSerialNumberRegion

Represents extended serial number information.

**Usage:**
```xml
<ExtendedSerialNumber Name="CardExtendedSerialNumber"/>
```

### SignatureRegion

Handles digital signature data and validation.

**Properties:**
- `signedDataOffsetBegin` (static long): Start of signed data
- `signedDataOffsetEnd` (static long): End of signed data
- `newestDateTime` (static DateTimeOffset?): Newest timestamp for validation

**Methods:**
- `Reset()`: Resets signature tracking
- `GetSignedDataLength()`: Returns length of signed data

**Usage:**
```xml
<Signature Name="DataSignature"/>
```

## Collection and Container Regions

### CollectionRegion

Represents repeating data structures.

**Usage:**
Used for arrays or collections of similar data structures.

**Example:**
```xml
<Collection Name="VuCompanyLocksData">
    <Object Name="VuCompanyLocksRecord">
        <TimeReal Name="LockInTime"/>
        <TimeReal Name="LockOutTime"/>
        <Name Name="CompanyName"/>
    </Object>
</Collection>
```

### RepeatingRegion

Handles repeated occurrences of a data structure.

**Usage:**
Similar to CollectionRegion but with different processing semantics.

### CyclicalActivityRegion

Specialized region for cyclical activity data.

**Usage:**
Used for driver activity data that may wrap around in circular buffers.

### DriverCardDailyActivityRegion

Specialized region for daily activity records from driver cards.

**Usage:**
Processes complex daily activity data including driving periods, work periods, and rest periods.

### ActivityChangeRegion

Represents activity change events.

**Usage:**
Used for tracking when driver activities change (driving, working, available, rest).

### PaddingRegion

Represents padding bytes in the data structure.

**Usage:**
Used to skip over unused or padding bytes in the binary format.

## Region Configuration

Regions are configured through XML files that define the data structure:

### Driver Card Configuration Elements

Common elements in `DriverCardData.config`:

```xml
<ElementaryFile Name="CardIccIdentification" Identifier="0x0002" Unsigned="true">
    <UInt8 Name="ClockStop" Length="1"/>
    <ExtendedSerialNumber Name="CardExtendedSerialNumber"/>
    <SimpleString Name="CardApprovalNumber" Length="8"/>
</ElementaryFile>
```

### Vehicle Unit Configuration Elements

Common elements in `VehicleUnitData.config`:

```xml
<IdentifiedObject Name="TransferDataOverview" Identifier="0x7601">
    <SimpleString Name="VehicleIdentificationNumber" Length="17"/>
    <TimeReal Name="CurrentDateTime"/>
    <Object Name="VuDownloadablePeriod">
        <TimeReal Name="MinDownloadableTime"/>
        <TimeReal Name="MaxDownloadableTime"/>
    </Object>
</IdentifiedObject>
```

## Custom Region Development

To create custom regions, inherit from the appropriate base class:

```csharp
public class CustomRegion : Region
{
    protected override void ProcessInternal(CustomBinaryReader reader)
    {
        // Custom processing logic
    }

    protected override void InternalToXML(XmlWriter writer)
    {
        // Custom XML output logic
    }
}
```

## Region Attributes

Regions support various XML attributes for configuration:

- `Name`: Element name in XML output
- `Length`: Fixed byte length for data types
- `Size`: Size parameter for BCD and other specialized types
- `Identifier`: Magic number for identified objects
- `Unsigned`: Skip signature validation for elementary files
- `GlobalValue`: Store value in global scope for reference

## Error Handling in Regions

Regions may throw various exceptions during processing:

- `InvalidOperationException`: Data format errors
- `InvalidSignatureException`: Signature validation failures
- `ReaderException`: General processing errors

Always handle these exceptions appropriately in your application code.