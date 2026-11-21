SetupDiag
Introduction

SetupDiag is a Windows diagnostic utility designed to identify and troubleshoot problems that prevent successful Windows updates, feature upgrades, and operating system installations. It analyzes Windows Setup log files, detects known failure patterns, and helps IT professionals determine the root causes of installation errors, upgrade failures, and unexpected system rollbacks. The tool supports Windows 10 and Windows 11 environments and is particularly useful for diagnosing failed feature updates and Windows version migrations.

The primary function of SetupDiag is automated log analysis. It examines installation records, compares detected events against predefined diagnostic rules, and generates reports containing information about identified problems. These rules cover various failure categories, including application compatibility conflicts, incompatible device drivers, hardware restrictions, setup interruptions, and other upgrade-blocking conditions.

SetupDiag supports both online and offline diagnostic modes. Online analysis examines Windows Setup logs on the current computer, while offline analysis processes previously collected log files from another system or storage location. This capability makes the utility suitable for individual workstation troubleshooting, enterprise support operations, and centralized Windows deployment diagnostics.

The diagnostic results are available in text, XML, and JSON formats, depending on the selected configuration. Additional options allow administrators to customize output locations, create ZIP archives containing diagnostic data, enable verbose logging, and store detected failure information in the Windows Registry.

For system administrators, deployment engineers, and technical support specialists, SetupDiag provides a structured approach to investigating Windows installation problems. It helps narrow down potential causes, identify relevant error patterns, and determine which components require further investigation before attempting another operating system upgrade.

How to Use SetupDiag to Diagnose Windows Upgrade Errors

SetupDiag can be executed manually or launched automatically by Windows Setup when an upgrade failure occurs. For manual troubleshooting, download the latest executable, SetupDiag.exe, and run it from an elevated Command Prompt. Administrative privileges are recommended to ensure access to protected Windows Setup logs and registry locations.

In its default online mode, the utility automatically locates installation logs on the current computer. A basic diagnostic operation can be started with:

cmd
SetupDiag.exe


To save the analysis to a specific location, use the /Output parameter:

cmd
SetupDiag.exe /Output:C:\SetupDiag\Results.log


For computers that have already rolled back or cannot be accessed directly, offline analysis allows administrators to examine previously collected diagnostic files:

cmd
SetupDiag.exe /LogsPath:D:\WindowsSetupLogs /Output:C:\SetupDiag\Results.log


The /LogsPath parameter accepts a directory containing Windows Setup logs and searches its subdirectories recursively. Useful locations to collect include $Windows.~BT\Sources\Panther, $Windows.~BT\Sources\Rollback, and Windows\Panther. Copying the complete relevant directory structure helps preserve the information required for analysis.

SetupDiag also supports several additional command-line options:

/Format:xml or /Format:json specifies the structured output format.
/ZipLogs:True creates an archive containing the analyzed logs and diagnostic results.
/Verbose generates additional diagnostic information for investigating the utility's operation.
/NoTel disables diagnostic telemetry transmission.
/RegPath specifies the Windows Registry location for storing failure information.
/Scenario:Recovery instructs the utility to analyze reset and recovery logs instead of regular upgrade logs.

For example, an administrator investigating a failed feature update can collect the Panther and Rollback directories, transfer them to a diagnostic workstation, and run SetupDiag against the collected files. This approach enables troubleshooting without interrupting the affected computer or repeating the failed installation.

How to Analyze SetupDiag Results and Identify Windows Installation Failures

After completing the analysis, SetupDiag generates a diagnostic report containing information about detected failures, matched rules, and relevant Windows Setup events. By default, the text report is named SetupDiagResults.log and is saved in the directory from which the executable was launched.

The most important information in the report includes the matching rule name, rule identifier, failure description, error code, and references to relevant log files. A matched rule indicates that SetupDiag has identified a known failure pattern. For example, compatibility-related rules can reveal applications or drivers that prevent Windows from completing an upgrade.

When investigating Windows upgrade errors, administrators should pay particular attention to the FailureData, Failure, and Last Phase information when available. These details help correlate the detected problem with the installation stage and determine which logs require further examination.

A useful diagnostic workflow is to:

Identify the matched rule and associated failure information.
Record the Windows error code and installation phase.
Locate the corresponding entries in setupact.log and setuperr.log.
Check whether incompatible applications, device drivers, or hardware restrictions are involved.
Apply the appropriate remediation and perform another compatibility assessment or upgrade attempt.

If SetupDiag reports multiple failures, the last failure recorded in the log is typically the fatal error responsible for the unsuccessful upgrade. Earlier entries may represent secondary problems or events that occurred before the final rollback.

For more detailed troubleshooting, enable /Verbose to generate additional diagnostic information. When an upgrade failure involves a system crash or BSOD, offline analysis can also examine the setupmem.dmp memory dump. This operation requires the appropriate Windows debugging tools.

SetupDiag results should be treated as diagnostic evidence rather than an automatic repair procedure. The utility identifies known failure patterns but does not independently resolve incompatible drivers, remove blocking applications, or repair corrupted Windows components. IT specialists should correlate its findings with the original installation logs before selecting corrective actions.