# General Information about plugins

# IReportCollector

The `IReportCollector` interface provides a single function `public IEnumerable<Report> GatherReports()` which should return all reports gathered by the plugin.

## Example

```csharp
public class SampleCollector : IReportCollector
{
    public IEnumerable<Report> GatherReports()
    {
        return Array.Empty<Report>();
    }
}
```

# IReportProcessor

The `IReportProcessor` interface provides a single function `public bool ProcessReport(Report report)` to process a single report.

## Example

```csharp
public class SampleProcessor : IReportProcessor
{
    public bool ProcessReport(Report report)
    {
        File.WriteAllText($"report_{report.SourceIpAddress}.txt", report.ToString());
        return true;
    }
}
```
