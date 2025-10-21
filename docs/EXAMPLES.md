# Tachograph Reader Examples

## Overview

This document provides comprehensive examples demonstrating how to use the Tachograph Reader library for various scenarios.

## Table of Contents

- [Basic Examples](#basic-examples)
- [Advanced Processing](#advanced-processing)
- [Data Extraction](#data-extraction)
- [Error Handling](#error-handling)
- [Integration Examples](#integration-examples)
- [Performance Optimization](#performance-optimization)

## Basic Examples

### Example 1: Simple Driver Card Processing

```csharp
using System;
using System.IO;
using System.Xml;
using DataFileReader;

class Program
{
    static void Main()
    {
        try
        {
            // Create driver card processor
            DataFile driverReader = DriverCardDataFile.Create();
            
            // Configure XML output settings
            var settings = new XmlWriterSettings
            {
                Indent = true,
                IndentChars = "  ",
                NewLineChars = "\n"
            };
            
            // Process driver card file
            using (var xmlWriter = XmlWriter.Create("driver_output.xml", settings))
            {
                driverReader.Process("driver_card.ddd", xmlWriter);
            }
            
            Console.WriteLine("Driver card processed successfully!");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
}
```

### Example 2: Simple Vehicle Unit Processing

```csharp
using System;
using System.IO;
using System.Xml;
using DataFileReader;

class VehicleProcessor
{
    public static void ProcessVehicleFile(string inputFile, string outputFile)
    {
        // Create vehicle unit processor
        DataFile vehicleReader = VehicleUnitDataFile.Create();
        
        // Enable info-level logging
        vehicleReader.LogLevel = LogLevel.INFO;
        
        using (var xmlWriter = XmlWriter.Create(outputFile, new XmlWriterSettings { Indent = true }))
        {
            vehicleReader.Process(inputFile, xmlWriter);
        }
        
        Console.WriteLine($"Vehicle file processed: {inputFile} -> {outputFile}");
    }
}
```

## Advanced Processing

### Example 3: Processing with Signature Validation

```csharp
using System;
using System.IO;
using System.Xml;
using DataFileReader;

class SecureProcessor
{
    public static void ProcessWithValidation(string filePath, bool isDriverCard)
    {
        // Enable signature validation
        Validator.ValidateSignatures = true;
        
        try
        {
            DataFile processor = isDriverCard 
                ? DriverCardDataFile.Create() 
                : VehicleUnitDataFile.Create();
            
            processor.LogLevel = LogLevel.DEBUG;
            
            using (var xmlWriter = XmlWriter.Create("validated_output.xml", 
                new XmlWriterSettings { Indent = true }))
            {
                processor.Process(filePath, xmlWriter);
            }
            
            Console.WriteLine("File processed and all signatures validated successfully!");
        }
        catch (InvalidSignatureException ex)
        {
            Console.WriteLine($"Signature validation failed: {ex.Message}");
            throw;
        }
        catch (ExpiredCertificateException ex)
        {
            Console.WriteLine($"Certificate has expired: {ex.Message}");
            throw;
        }
        finally
        {
            // Reset validation state for next file
            Validator.ValidateSignatures = false;
        }
    }
}
```

### Example 4: Batch Processing Multiple Files

```csharp
using System;
using System.IO;
using System.Linq;
using System.Xml;
using DataFileReader;

class BatchProcessor
{
    public static void ProcessDirectory(string directoryPath)
    {
        var driverFiles = Directory.GetFiles(directoryPath, "*driver*.ddd");
        var vehicleFiles = Directory.GetFiles(directoryPath, "*vehicle*.ddd");
        
        Console.WriteLine($"Found {driverFiles.Length} driver files and {vehicleFiles.Length} vehicle files");
        
        // Process driver files
        foreach (var file in driverFiles)
        {
            ProcessSingleFile(file, () => DriverCardDataFile.Create(), "driver");
        }
        
        // Process vehicle files
        foreach (var file in vehicleFiles)
        {
            ProcessSingleFile(file, () => VehicleUnitDataFile.Create(), "vehicle");
        }
    }
    
    private static void ProcessSingleFile(string inputFile, Func<DataFile> factory, string type)
    {
        try
        {
            var processor = factory();
            processor.LogLevel = LogLevel.WARN; // Only show warnings and errors
            
            string outputFile = Path.ChangeExtension(inputFile, $".{type}.xml");
            
            using (var xmlWriter = XmlWriter.Create(outputFile, new XmlWriterSettings { Indent = true }))
            {
                processor.Process(inputFile, xmlWriter);
            }
            
            Console.WriteLine($"✓ Processed: {Path.GetFileName(inputFile)}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"✗ Failed: {Path.GetFileName(inputFile)} - {ex.Message}");
        }
    }
}
```

## Data Extraction

### Example 5: Extracting Driver Information

```csharp
using System;
using System.Linq;
using DataFileReader;

class DriverInfoExtractor
{
    public class DriverInfo
    {
        public string Name { get; set; }
        public DateTime? BirthDate { get; set; }
        public string CardNumber { get; set; }
        public DateTime? CardExpiryDate { get; set; }
    }
    
    public static DriverInfo ExtractDriverInfo(string driverCardFile)
    {
        DataFile processor = DriverCardDataFile.Create();
        processor.Process(driverCardFile);
        
        var driverInfo = new DriverInfo();
        
        // Find driver identification region
        var driverIdRegion = processor.ProcessedRegions
            .FirstOrDefault(r => r.Name == "DriverCardHolderIdentification");
        
        if (driverIdRegion is ContainerRegion container)
        {
            // Extract driver name
            if (container.ProcessedRegions.TryGetValue("HolderName", out var nameRegion))
            {
                driverInfo.Name = nameRegion.ToString();
            }
            
            // Extract birth date
            if (container.ProcessedRegions.TryGetValue("DateOfBirth", out var birthRegion))
            {
                if (birthRegion is DatefRegion dateRegion)
                {
                    // Parse birth date (implementation depends on DatefRegion structure)
                    driverInfo.BirthDate = ParseDatefRegion(dateRegion);
                }
            }
        }
        
        // Find card identification
        var cardIdRegion = processor.ProcessedRegions
            .FirstOrDefault(r => r.Name == "DriverCardApplicationIdentification");
        
        if (cardIdRegion is ElementaryFileRegion elementaryFile)
        {
            // Extract card-specific information
            // Implementation depends on the specific structure
        }
        
        return driverInfo;
    }
    
    private static DateTime? ParseDatefRegion(DatefRegion dateRegion)
    {
        // Implementation depends on the specific format of DatefRegion
        // This is a placeholder
        return null;
    }
}
```

### Example 6: Extracting Vehicle Activity Data

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using DataFileReader;

class VehicleActivityExtractor
{
    public class VehicleInfo
    {
        public string VIN { get; set; }
        public string RegistrationNumber { get; set; }
        public DateTime? LastDownload { get; set; }
        public List<ActivityPeriod> Activities { get; set; } = new List<ActivityPeriod>();
    }
    
    public class ActivityPeriod
    {
        public DateTime StartTime { get; set; }
        public DateTime EndTime { get; set; }
        public string ActivityType { get; set; }
        public string DriverCard { get; set; }
    }
    
    public static VehicleInfo ExtractVehicleInfo(string vehicleFile)
    {
        DataFile processor = VehicleUnitDataFile.Create();
        processor.Process(vehicleFile);
        
        var vehicleInfo = new VehicleInfo();
        
        // Find transfer data overview
        var overview = processor.ProcessedRegions
            .OfType<IdentifiedObjectRegion>()
            .FirstOrDefault(r => r.Name == "TransferDataOverview");
        
        if (overview != null)
        {
            // Extract VIN
            if (overview.ProcessedRegions.TryGetValue("VehicleIdentificationNumber", out var vinRegion))
            {
                vehicleInfo.VIN = vinRegion.ToString();
            }
            
            // Extract registration info
            if (overview.ProcessedRegions.TryGetValue("VehicleRegistrationIdentification", out var regRegion))
            {
                if (regRegion is ContainerRegion regContainer)
                {
                    if (regContainer.ProcessedRegions.TryGetValue("VehicleRegistrationNumber", out var regNumRegion))
                    {
                        vehicleInfo.RegistrationNumber = regNumRegion.ToString();
                    }
                }
            }
            
            // Extract download information
            if (overview.ProcessedRegions.TryGetValue("VuDownloadActivityData", out var downloadRegion))
            {
                if (downloadRegion is ContainerRegion downloadContainer)
                {
                    if (downloadContainer.ProcessedRegions.TryGetValue("DownloadingTime", out var timeRegion))
                    {
                        if (timeRegion is TimeRealRegion timeReal)
                        {
                            vehicleInfo.LastDownload = timeReal.ToDateTime();
                        }
                    }
                }
            }
        }
        
        // Extract activity data
        var activityRegions = processor.ProcessedRegions
            .Where(r => r.Name.Contains("Activity"))
            .ToList();
        
        foreach (var activityRegion in activityRegions)
        {
            // Process activity data (implementation depends on specific structure)
            var activities = ExtractActivitiesFromRegion(activityRegion);
            vehicleInfo.Activities.AddRange(activities);
        }
        
        return vehicleInfo;
    }
    
    private static List<ActivityPeriod> ExtractActivitiesFromRegion(Region activityRegion)
    {
        // Implementation depends on the specific structure of activity regions
        return new List<ActivityPeriod>();
    }
}
```

## Error Handling

### Example 7: Comprehensive Error Handling

```csharp
using System;
using System.IO;
using System.Xml;
using DataFileReader;

class RobustProcessor
{
    public enum ProcessingResult
    {
        Success,
        FileNotFound,
        InvalidFormat,
        SignatureError,
        CertificateExpired,
        UnknownError
    }
    
    public class ProcessingReport
    {
        public ProcessingResult Result { get; set; }
        public string Message { get; set; }
        public Exception Exception { get; set; }
        public string OutputFile { get; set; }
    }
    
    public static ProcessingReport ProcessFileRobustly(string inputFile, bool validateSignatures = false)
    {
        var report = new ProcessingReport();
        
        try
        {
            // Validate input file exists
            if (!File.Exists(inputFile))
            {
                report.Result = ProcessingResult.FileNotFound;
                report.Message = $"Input file not found: {inputFile}";
                return report;
            }
            
            // Determine file type based on name or content
            bool isDriverCard = DetermineFileType(inputFile);
            
            // Configure processor
            DataFile processor = isDriverCard 
                ? DriverCardDataFile.Create() 
                : VehicleUnitDataFile.Create();
            
            processor.LogLevel = LogLevel.WARN;
            
            if (validateSignatures)
            {
                Validator.ValidateSignatures = true;
            }
            
            // Enable strict processing for better error detection
            DataFile.StrictProcessing = true;
            
            // Generate output filename
            string outputFile = Path.ChangeExtension(inputFile, ".xml");
            report.OutputFile = outputFile;
            
            // Process file
            using (var xmlWriter = XmlWriter.Create(outputFile, new XmlWriterSettings 
            { 
                Indent = true,
                CheckCharacters = false // Allow invalid XML characters
            }))
            {
                processor.Process(inputFile, xmlWriter);
            }
            
            report.Result = ProcessingResult.Success;
            report.Message = "File processed successfully";
            
        }
        catch (FileNotFoundException ex)
        {
            report.Result = ProcessingResult.FileNotFound;
            report.Message = $"File not found: {ex.Message}";
            report.Exception = ex;
        }
        catch (InvalidSignatureException ex)
        {
            report.Result = ProcessingResult.SignatureError;
            report.Message = $"Signature validation failed: {ex.Message}";
            report.Exception = ex;
        }
        catch (ExpiredCertificateException ex)
        {
            report.Result = ProcessingResult.CertificateExpired;
            report.Message = $"Certificate expired: {ex.Message}";
            report.Exception = ex;
        }
        catch (InvalidOperationException ex) when (ex.Message.Contains("magic") || ex.Message.Contains("format"))
        {
            report.Result = ProcessingResult.InvalidFormat;
            report.Message = $"Invalid file format: {ex.Message}";
            report.Exception = ex;
        }
        catch (Exception ex)
        {
            report.Result = ProcessingResult.UnknownError;
            report.Message = $"Unexpected error: {ex.Message}";
            report.Exception = ex;
        }
        finally
        {
            // Reset global state
            Validator.ValidateSignatures = false;
            DataFile.StrictProcessing = false;
        }
        
        return report;
    }
    
    private static bool DetermineFileType(string filename)
    {
        // Simple heuristic - could be improved with file content analysis
        string name = Path.GetFileName(filename).ToLowerInvariant();
        return name.Contains("driver") || name.Contains("card");
    }
}
```

## Integration Examples

### Example 8: ASP.NET Core Web API

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using System;
using System.IO;
using System.Threading.Tasks;
using System.Xml;
using DataFileReader;

[ApiController]
[Route("api/[controller]")]
public class TachographController : ControllerBase
{
    [HttpPost("upload")]
    public async Task<IActionResult> UploadTachographFile(
        IFormFile file, 
        [FromQuery] bool validateSignatures = false,
        [FromQuery] string fileType = "auto")
    {
        if (file == null || file.Length == 0)
        {
            return BadRequest(new { error = "No file provided" });
        }
        
        if (file.Length > 10 * 1024 * 1024) // 10MB limit
        {
            return BadRequest(new { error = "File too large" });
        }
        
        try
        {
            // Determine processor type
            DataFile processor;
            if (fileType.ToLower() == "driver")
            {
                processor = DriverCardDataFile.Create();
            }
            else if (fileType.ToLower() == "vehicle")
            {
                processor = VehicleUnitDataFile.Create();
            }
            else
            {
                // Auto-detect based on filename
                bool isDriverCard = file.FileName.ToLowerInvariant().Contains("driver");
                processor = isDriverCard 
                    ? DriverCardDataFile.Create() 
                    : VehicleUnitDataFile.Create();
            }
            
            // Configure validation
            if (validateSignatures)
            {
                Validator.ValidateSignatures = true;
            }
            
            // Process file
            using (var inputStream = file.OpenReadStream())
            using (var outputStream = new MemoryStream())
            using (var xmlWriter = XmlWriter.Create(outputStream, new XmlWriterSettings 
            { 
                Indent = true,
                OmitXmlDeclaration = false,
                Encoding = System.Text.Encoding.UTF8
            }))
            {
                processor.Process(inputStream, xmlWriter);
                xmlWriter.Flush();
                
                var xmlContent = outputStream.ToArray();
                
                return File(xmlContent, "application/xml", 
                    Path.ChangeExtension(file.FileName, ".xml"));
            }
        }
        catch (InvalidSignatureException ex)
        {
            return BadRequest(new { error = "Signature validation failed", details = ex.Message });
        }
        catch (ExpiredCertificateException ex)
        {
            return BadRequest(new { error = "Certificate expired", details = ex.Message });
        }
        catch (Exception ex)
        {
            return StatusCode(500, new { error = "Processing failed", details = ex.Message });
        }
        finally
        {
            Validator.ValidateSignatures = false;
        }
    }
    
    [HttpPost("analyze")]
    public async Task<IActionResult> AnalyzeTachographFile(IFormFile file)
    {
        if (file == null || file.Length == 0)
        {
            return BadRequest(new { error = "No file provided" });
        }
        
        try
        {
            bool isDriverCard = file.FileName.ToLowerInvariant().Contains("driver");
            DataFile processor = isDriverCard 
                ? DriverCardDataFile.Create() 
                : VehicleUnitDataFile.Create();
            
            using (var stream = file.OpenReadStream())
            {
                processor.Process(stream);
            }
            
            var analysis = new
            {
                fileType = isDriverCard ? "Driver Card" : "Vehicle Unit",
                regionsFound = processor.ProcessedRegions.Count,
                regions = processor.ProcessedRegions.Select(r => new
                {
                    name = r.Name,
                    type = r.GetType().Name
                }).ToArray()
            };
            
            return Ok(analysis);
        }
        catch (Exception ex)
        {
            return StatusCode(500, new { error = "Analysis failed", details = ex.Message });
        }
    }
}
```

### Example 9: Windows Service for File Monitoring

```csharp
using System;
using System.IO;
using System.ServiceProcess;
using System.Threading.Tasks;
using DataFileReader;

public class TachographProcessingService : ServiceBase
{
    private FileSystemWatcher _watcher;
    private readonly string _watchDirectory;
    private readonly string _outputDirectory;
    
    public TachographProcessingService()
    {
        ServiceName = "TachographProcessor";
        _watchDirectory = @"C:\TachographData\Input";
        _outputDirectory = @"C:\TachographData\Output";
    }
    
    protected override void OnStart(string[] args)
    {
        // Ensure directories exist
        Directory.CreateDirectory(_watchDirectory);
        Directory.CreateDirectory(_outputDirectory);
        
        // Setup file watcher
        _watcher = new FileSystemWatcher(_watchDirectory, "*.ddd")
        {
            NotifyFilter = NotifyFilters.CreationTime | NotifyFilters.Size,
            EnableRaisingEvents = true
        };
        
        _watcher.Created += OnFileCreated;
        _watcher.Changed += OnFileChanged;
        
        EventLog.WriteEntry("TachographProcessor", "Service started successfully");
    }
    
    protected override void OnStop()
    {
        _watcher?.Dispose();
        EventLog.WriteEntry("TachographProcessor", "Service stopped");
    }
    
    private async void OnFileCreated(object sender, FileSystemEventArgs e)
    {
        await ProcessFileAsync(e.FullPath);
    }
    
    private async void OnFileChanged(object sender, FileSystemEventArgs e)
    {
        // Wait a bit to ensure file is fully written
        await Task.Delay(1000);
        await ProcessFileAsync(e.FullPath);
    }
    
    private async Task ProcessFileAsync(string filePath)
    {
        try
        {
            // Wait for file to be available
            await WaitForFileAvailable(filePath);
            
            // Determine file type
            bool isDriverCard = Path.GetFileName(filePath).ToLowerInvariant().Contains("driver");
            
            DataFile processor = isDriverCard 
                ? DriverCardDataFile.Create() 
                : VehicleUnitDataFile.Create();
            
            processor.LogLevel = LogLevel.ERROR; // Only log errors in service
            
            // Generate output path
            string outputFile = Path.Combine(_outputDirectory, 
                Path.ChangeExtension(Path.GetFileName(filePath), ".xml"));
            
            // Process file
            using (var xmlWriter = XmlWriter.Create(outputFile, new XmlWriterSettings { Indent = true }))
            {
                processor.Process(filePath, xmlWriter);
            }
            
            EventLog.WriteEntry("TachographProcessor", 
                $"Successfully processed: {Path.GetFileName(filePath)}");
            
            // Optionally move processed file to archive
            string archivePath = Path.Combine(_outputDirectory, "Archive", Path.GetFileName(filePath));
            Directory.CreateDirectory(Path.GetDirectoryName(archivePath));
            File.Move(filePath, archivePath);
        }
        catch (Exception ex)
        {
            EventLog.WriteEntry("TachographProcessor", 
                $"Error processing {Path.GetFileName(filePath)}: {ex.Message}", 
                EventLogEntryType.Error);
        }
    }
    
    private async Task WaitForFileAvailable(string filePath, int maxWaitSeconds = 30)
    {
        var timeout = DateTime.Now.AddSeconds(maxWaitSeconds);
        
        while (DateTime.Now < timeout)
        {
            try
            {
                using (var stream = File.Open(filePath, FileMode.Open, FileAccess.Read, FileShare.None))
                {
                    return; // File is available
                }
            }
            catch (IOException)
            {
                await Task.Delay(500);
            }
        }
        
        throw new TimeoutException($"File {filePath} was not available within {maxWaitSeconds} seconds");
    }
}
```

## Performance Optimization

### Example 10: High-Performance Batch Processing

```csharp
using System;
using System.Collections.Concurrent;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using System.Xml;
using DataFileReader;

class HighPerformanceProcessor
{
    private readonly int _maxConcurrency;
    private readonly SemaphoreSlim _semaphore;
    
    public HighPerformanceProcessor(int maxConcurrency = Environment.ProcessorCount)
    {
        _maxConcurrency = maxConcurrency;
        _semaphore = new SemaphoreSlim(maxConcurrency);
    }
    
    public async Task<ProcessingStatistics> ProcessDirectoryAsync(string inputDirectory, string outputDirectory)
    {
        var stats = new ProcessingStatistics();
        var files = Directory.GetFiles(inputDirectory, "*.ddd");
        
        Console.WriteLine($"Processing {files.Length} files with {_maxConcurrency} concurrent workers...");
        
        var tasks = files.Select(file => ProcessFileWithSemaphoreAsync(file, outputDirectory, stats));
        await Task.WhenAll(tasks);
        
        return stats;
    }
    
    private async Task ProcessFileWithSemaphoreAsync(string inputFile, string outputDirectory, ProcessingStatistics stats)
    {
        await _semaphore.WaitAsync();
        
        try
        {
            await Task.Run(() => ProcessSingleFileOptimized(inputFile, outputDirectory, stats));
        }
        finally
        {
            _semaphore.Release();
        }
    }
    
    private void ProcessSingleFileOptimized(string inputFile, string outputDirectory, ProcessingStatistics stats)
    {
        var stopwatch = System.Diagnostics.Stopwatch.StartNew();
        
        try
        {
            // Determine file type
            bool isDriverCard = Path.GetFileName(inputFile).ToLowerInvariant().Contains("driver");
            
            // Create processor (these are lightweight)
            DataFile processor = isDriverCard 
                ? DriverCardDataFile.Create() 
                : VehicleUnitDataFile.Create();
            
            // Minimize logging for performance
            processor.LogLevel = LogLevel.ERROR;
            
            // Use memory-mapped files for large files
            var fileInfo = new FileInfo(inputFile);
            if (fileInfo.Length > 50 * 1024 * 1024) // 50MB
            {
                ProcessLargeFileOptimized(processor, inputFile, outputDirectory);
            }
            else
            {
                ProcessNormalFile(processor, inputFile, outputDirectory);
            }
            
            stopwatch.Stop();
            
            lock (stats)
            {
                stats.FilesProcessed++;
                stats.TotalProcessingTime += stopwatch.Elapsed;
                stats.TotalBytesProcessed += fileInfo.Length;
            }
            
            Console.WriteLine($"✓ {Path.GetFileName(inputFile)} ({fileInfo.Length:N0} bytes) in {stopwatch.ElapsedMilliseconds}ms");
        }
        catch (Exception ex)
        {
            lock (stats)
            {
                stats.FilesWithErrors++;
                stats.Errors.Add($"{Path.GetFileName(inputFile)}: {ex.Message}");
            }
            
            Console.WriteLine($"✗ {Path.GetFileName(inputFile)}: {ex.Message}");
        }
    }
    
    private void ProcessLargeFileOptimized(DataFile processor, string inputFile, string outputDirectory)
    {
        string outputFile = Path.Combine(outputDirectory, 
            Path.ChangeExtension(Path.GetFileName(inputFile), ".xml"));
        
        // Use buffered streams for large files
        using (var fileStream = new FileStream(inputFile, FileMode.Open, FileAccess.Read, 
            FileShare.Read, bufferSize: 1024 * 1024)) // 1MB buffer
        using (var outputStream = new FileStream(outputFile, FileMode.Create, FileAccess.Write,
            FileShare.None, bufferSize: 1024 * 1024))
        using (var xmlWriter = XmlWriter.Create(outputStream, new XmlWriterSettings 
        { 
            Indent = false, // Disable indentation for performance
            CheckCharacters = false
        }))
        {
            processor.Process(fileStream, xmlWriter);
        }
    }
    
    private void ProcessNormalFile(DataFile processor, string inputFile, string outputDirectory)
    {
        string outputFile = Path.Combine(outputDirectory, 
            Path.ChangeExtension(Path.GetFileName(inputFile), ".xml"));
        
        using (var xmlWriter = XmlWriter.Create(outputFile, new XmlWriterSettings 
        { 
            Indent = true,
            CheckCharacters = false
        }))
        {
            processor.Process(inputFile, xmlWriter);
        }
    }
    
    public class ProcessingStatistics
    {
        public int FilesProcessed { get; set; }
        public int FilesWithErrors { get; set; }
        public TimeSpan TotalProcessingTime { get; set; }
        public long TotalBytesProcessed { get; set; }
        public ConcurrentBag<string> Errors { get; set; } = new ConcurrentBag<string>();
        
        public double AverageProcessingTimeMs => 
            FilesProcessed > 0 ? TotalProcessingTime.TotalMilliseconds / FilesProcessed : 0;
        
        public double ThroughputMBps => 
            TotalProcessingTime.TotalSeconds > 0 ? (TotalBytesProcessed / 1024.0 / 1024.0) / TotalProcessingTime.TotalSeconds : 0;
    }
}

// Usage example
class Program
{
    static async Task Main(string[] args)
    {
        var processor = new HighPerformanceProcessor(maxConcurrency: 4);
        
        var stats = await processor.ProcessDirectoryAsync(
            @"C:\TachographData\Input", 
            @"C:\TachographData\Output");
        
        Console.WriteLine($"\nProcessing Complete:");
        Console.WriteLine($"Files processed: {stats.FilesProcessed}");
        Console.WriteLine($"Files with errors: {stats.FilesWithErrors}");
        Console.WriteLine($"Total time: {stats.TotalProcessingTime.TotalSeconds:F2}s");
        Console.WriteLine($"Average time per file: {stats.AverageProcessingTimeMs:F2}ms");
        Console.WriteLine($"Throughput: {stats.ThroughputMBps:F2} MB/s");
        
        if (stats.Errors.Any())
        {
            Console.WriteLine("\nErrors:");
            foreach (var error in stats.Errors)
            {
                Console.WriteLine($"  {error}");
            }
        }
    }
}
```

These examples demonstrate the flexibility and power of the Tachograph Reader library across various use cases, from simple file processing to high-performance batch operations and web service integration.