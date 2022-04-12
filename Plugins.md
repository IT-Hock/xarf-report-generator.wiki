# General Information about plugins

# IReportCollector

The `IReportCollector` interface provides a single function `public IEnumerable<Report> GatherReports()` which should return all reports gathered by the plugin.

# IReportProcessor

The `IReportProcessor` interface provides a single function `public bool ProcessReport(Report report)` to process a single report.