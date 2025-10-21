# Tachograph Reader Usage Guide

## Getting Started

The Tachograph Reader library provides a simple API for processing digital tachograph data files. This guide covers common usage patterns and examples.

## Basic Usage

### Processing Driver Card Data

```csharp
using System.IO;
using System.Xml;
using DataFileReader;

// Create a driver card data file processor
DataFile driverCardReader = DriverCardDataFile.Create();

// Process a driver card file and output to XML
using (var xmlWriter = XmlWriter.Create("driver_output.xml", new XmlWriterSettings { Indent = true }))
{
    driverCardReader.Process("driver_card.ddd", xmlWriter);
}
```

### Processing Vehicle Unit Data

```csharp
using System.IO;
using System.Xml;
using DataFileReader;

// Create a vehicle unit data file processor
DataFile vehicleReader = VehicleUnitDataFile.Create();

// Process a vehicle unit file and output to XML
using (var xmlWriter = XmlWriter.Create("vehicle_output.xml", new XmlWriterSettings { Indent = true }))
{
    vehicleReader.Process("vehicle_unit.ddd", xmlWriter);
}
```

## Advanced Usage

### Working with Processed Regions

After processing a file, you can access the parsed data directly:

```csharp
// Process the file without XML output
DataFile vudf = VehicleUnitDataFile.Create();
using (var stream = File.OpenRead("vehicle_unit.ddd"))
{
    vudf.Process(stream);
}

// Access specific regions
var transferDataOverview = vudf.ProcessedRegions
    .OfType<IdentifiedObjectRegion>()
    .FirstOrDefault(r => r.Name == "TransferDataOverview");

if (transferDataOverview != null)
{
    var vehicleId = transferDataOverview.ProcessedRegions["VehicleIdentificationNumber"];
    Console.WriteLine($"Vehicle ID: {vehicleId}");
}
```

### Enabling Signature Validation

```csharp
// Enable signature validation before processing
Validator.ValidateSignatures = true;

try
{
    DataFile driverCardReader = DriverCardDataFile.Create();
    driverCardReader.Process("driver_card.ddd", xmlWriter);
    Console.WriteLine("All signatures validated successfully");
}
catch (InvalidSignatureException ex)
{
    Console.WriteLine($"Signature validation failed: {ex.Message}");
}
catch (ExpiredCertificateException ex)
{
    Console.WriteLine($"Certificate expired: {ex.Message}");
}
```

### Enabling Debug Logging

```csharp
DataFile dataFile = DriverCardDataFile.Create();
dataFile.LogLevel = LogLevel.DEBUG;

// This will output detailed processing information to console
dataFile.Process("driver_card.ddd", xmlWriter);
```

### Strict Processing Mode

Enable strict processing to catch data format violations:

```csharp
// Enable strict processing
DataFile.StrictProcessing = true;

try
{
    DataFile dataFile = DriverCardDataFile.Create();
    dataFile.Process("driver_card.ddd", xmlWriter);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Data format error: {ex.Message}");
}
```

## Working with Streams

### Processing from Memory

```csharp
byte[] tachographData = LoadDataFromSomewhere();

using (var memoryStream = new MemoryStream(tachographData))
using (var xmlWriter = XmlWriter.Create("output.xml"))
{
    DataFile dataFile = DriverCardDataFile.Create();
    dataFile.Process(memoryStream, xmlWriter);
}
```

### Processing Multiple Files

```csharp
string[] driverFiles = Directory.GetFiles("driver_data", "*.ddd");

foreach (string file in driverFiles)
{
    try
    {
        DataFile reader = DriverCardDataFile.Create();
        string outputFile = Path.ChangeExtension(file, ".xml");
        
        using (var xmlWriter = XmlWriter.Create(outputFile, new XmlWriterSettings { Indent = true }))
        {
            reader.Process(file, xmlWriter);
        }
        
        Console.WriteLine($"Processed: {file} -> {outputFile}");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error processing {file}: {ex.Message}");
    }
}
```

## Error Handling

### Common Exception Types

```csharp
try
{
    DataFile dataFile = DriverCardDataFile.Create();
    dataFile.Process("driver_card.ddd", xmlWriter);
}
catch (InvalidSignatureException ex)
{
    // Handle signature validation errors
    Console.WriteLine($"Signature error: {ex.Message}");
}
catch (ExpiredCertificateException ex)
{
    // Handle expired certificate errors
    Console.WriteLine($"Certificate expired: {ex.Message}");
}
catch (ReaderException ex)
{
    // Handle general reader errors
    Console.WriteLine($"Reader error: {ex.Message}");
}
catch (FileNotFoundException ex)
{
    // Handle missing files
    Console.WriteLine($"File not found: {ex.Message}");
}
catch (IOException ex)
{
    // Handle I/O errors
    Console.WriteLine($"I/O error: {ex.Message}");
}
```

## Data Extraction Examples

### Extracting Driver Information

```csharp
DataFile dcdf = DriverCardDataFile.Create();
dcdf.Process("driver_card.ddd");

// Find driver identification
var driverIdRegion = dcdf.ProcessedRegions
    .FirstOrDefault(r => r.Name == "DriverCardHolderIdentification");

if (driverIdRegion is ContainerRegion container)
{
    var driverName = container.ProcessedRegions["HolderName"];
    var birthDate = container.ProcessedRegions["DateOfBirth"];
    
    Console.WriteLine($"Driver: {driverName}");
    Console.WriteLine($"Birth Date: {birthDate}");
}
```

### Extracting Vehicle Information

```csharp
DataFile vudf = VehicleUnitDataFile.Create();
vudf.Process("vehicle_unit.ddd");

// Find transfer data overview
var overview = vudf.ProcessedRegions
    .OfType<IdentifiedObjectRegion>()
    .FirstOrDefault(r => r.Name == "TransferDataOverview");

if (overview != null)
{
    var vin = overview.ProcessedRegions["VehicleIdentificationNumber"];
    var regInfo = overview.ProcessedRegions["VehicleRegistrationIdentification"];
    
    Console.WriteLine($"VIN: {vin}");
    Console.WriteLine($"Registration: {regInfo}");
}
```

## Performance Considerations

### Large File Processing

For large files, consider processing in chunks or using streaming:

```csharp
// For very large files, you might want to process without storing all regions
DataFile.StrictProcessing = false; // Allow some flexibility

DataFile dataFile = VehicleUnitDataFile.Create();
dataFile.LogLevel = LogLevel.WARN; // Reduce logging overhead

using (var fileStream = new FileStream("large_file.ddd", FileMode.Open, FileAccess.Read, FileShare.Read, bufferSize: 64 * 1024))
{
    dataFile.Process(fileStream, xmlWriter);
}
```

### Memory Management

```csharp
// Explicitly dispose of resources when processing many files
for (int i = 0; i < files.Length; i++)
{
    using (var dataFile = DriverCardDataFile.Create())
    using (var xmlWriter = XmlWriter.Create($"output_{i}.xml"))
    {
        dataFile.Process(files[i], xmlWriter);
    }
    
    // Force garbage collection periodically for large batches
    if (i % 100 == 0)
    {
        GC.Collect();
        GC.WaitForPendingFinalizers();
    }
}
```

## Integration Examples

### ASP.NET Core Web API

```csharp
[ApiController]
[Route("api/[controller]")]
public class TachographController : ControllerBase
{
    [HttpPost("process")]
    public async Task<IActionResult> ProcessTachographFile(IFormFile file)
    {
        if (file == null || file.Length == 0)
            return BadRequest("No file provided");

        try
        {
            using (var stream = file.OpenReadStream())
            using (var outputStream = new MemoryStream())
            using (var xmlWriter = XmlWriter.Create(outputStream, new XmlWriterSettings { Indent = true }))
            {
                DataFile dataFile = file.FileName.EndsWith("driver", StringComparison.OrdinalIgnoreCase)
                    ? DriverCardDataFile.Create()
                    : VehicleUnitDataFile.Create();

                dataFile.Process(stream, xmlWriter);
                xmlWriter.Flush();

                return File(outputStream.ToArray(), "application/xml", "tachograph_data.xml");
            }
        }
        catch (Exception ex)
        {
            return StatusCode(500, $"Error processing file: {ex.Message}");
        }
    }
}
```

### Console Application

```csharp
class Program
{
    static void Main(string[] args)
    {
        if (args.Length == 0)
        {
            ProcessDataDirectories();
            return;
        }

        if (args.Length < 2)
        {
            Console.WriteLine("Usage: tachograph-reader --driver <file> [output] or --vehicle <file> [output]");
            return;
        }

        DataFile processor = null;
        if (args[0] == "--driver")
            processor = DriverCardDataFile.Create();
        else if (args[0] == "--vehicle")
            processor = VehicleUnitDataFile.Create();
        else
        {
            Console.WriteLine("First argument must be --driver or --vehicle");
            return;
        }

        processor.LogLevel = LogLevel.DEBUG;
        
        string outputFile = args.Length > 2 ? args[2] : "output.xml";
        
        try
        {
            using (var xmlWriter = XmlWriter.Create(outputFile, new XmlWriterSettings { Indent = true }))
            {
                processor.Process(args[1], xmlWriter);
            }
            
            Console.WriteLine($"Successfully processed {args[1]} -> {outputFile}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
            Environment.Exit(1);
        }
    }

    static void ProcessDataDirectories()
    {
        ProcessDirectory("data/driver", () => DriverCardDataFile.Create());
        ProcessDirectory("data/vehicle", () => VehicleUnitDataFile.Create());
    }

    static void ProcessDirectory(string directory, Func<DataFile> factory)
    {
        if (!Directory.Exists(directory))
            return;

        var files = Directory.GetFiles(directory, "*.ddd");
        foreach (var file in files)
        {
            try
            {
                var processor = factory();
                processor.LogLevel = LogLevel.INFO;
                
                string outputFile = Path.ChangeExtension(file, ".xml");
                using (var xmlWriter = XmlWriter.Create(outputFile))
                {
                    processor.Process(file, xmlWriter);
                }
                
                Console.WriteLine($"Processed: {Path.GetFileName(file)}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error processing {Path.GetFileName(file)}: {ex.Message}");
            }
        }
    }
}
```

## Best Practices

1. **Always use `using` statements** for proper resource disposal
2. **Enable signature validation** in production environments
3. **Handle exceptions appropriately** for your use case
4. **Use appropriate log levels** to control output verbosity
5. **Consider memory usage** when processing large numbers of files
6. **Validate input files** before processing
7. **Use streaming** for large files to minimize memory usage