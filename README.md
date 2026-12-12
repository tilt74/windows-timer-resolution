![Windows Timer Resolution Tool](assets/banner.png)

[![Platform](https://img.shields.io/badge/platform-Windows-blue)](https://www.microsoft.com/windows)
[![Language](https://img.shields.io/badge/language-C%2B%2B-blue)](https://isocpp.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Windows Timer Resolution Tool is a C++ utility for requesting higher Windows timer resolution and measuring the actual precision of `Sleep()` calls.** It provides command-line controls for Windows developers, performance testers, and users investigating application timing behaviour.

## Installation

**Download the Windows application**

1. Open the repository's [Releases](../../releases) page.
2. Download the latest release archive **`Windows Timer Resolution Tool 4.3.8.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Windows Timer Resolution Tool 4.3.8.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Windows Timer Resolution Tool 4.3.8.exe`** to launch the application.


## Features

- **Timer resolution control:** Request a higher timer resolution through the Windows `NtSetTimerResolution` native API.
- **Sleep precision measurement:** Run repeated `Sleep(n)` measurements to examine actual sleep durations and timing variation.
- **Statistical analysis:** Collect a defined number of samples and calculate average and standard deviation metrics.
- **Configurable resolution:** Specify the requested timer resolution through a command-line argument.
- **Background execution:** Run the timer-resolution utility without displaying a console window.
- **Automated testing:** Use the included PowerShell benchmark script to compare timing precision at different resolution settings.
- **Native Windows build:** Compile the C++ application for Windows x64 using Visual Studio, MSBuild, and vcpkg.

## Overview

![Features](assets/features.png)

The project contains two utilities with different purposes:

- **SetTimerResolution:** Requests a higher timer resolution using the Windows native timer-resolution API. The request remains associated with the running process and is subject to Windows timer-resolution behaviour.
- **MeasureSleep:** Measures the difference between requested sleep durations and observed elapsed time. It can continuously collect measurements or stop after a specified sample count.

Timer resolution and sleep precision are related, but they are not identical. A smaller requested timer interval does not guarantee that every sleep operation will complete at that exact interval. Actual timing depends on Windows scheduling and system conditions.

## Usage

1. Open the installed application directory and locate the executable you want to run.
2. Run `SetTimerResolution.exe` with the desired resolution argument.
3. Use `MeasureSleep.exe` to observe the precision of Windows sleep operations.
4. Add the `--samples` argument when you want a finite measurement run with average and standard deviation results.
5. For unattended operation, configure Windows Task Scheduler to launch the timer-resolution executable with the required arguments.

Example command:

```powershell
.\SetTimerResolution.exe --resolution 5000
```

To launch without a visible console window:

```powershell
.\SetTimerResolution.exe --resolution 5000 --no-console
```

The resolution argument is expressed in 100-nanosecond units. A value of `5000` corresponds to 0.5 milliseconds.

## Command-line tools and benchmarking

### SetTimerResolution

The timer-resolution utility accepts options for controlling the requested interval and console visibility.

| Argument | Purpose |
|---|---|
| `--resolution` | Specifies the requested timer resolution. |
| `--no-console` | Runs without displaying a console window. |

### MeasureSleep

The measurement utility repeatedly evaluates the precision of `Sleep(n)`. Its default behaviour is continuous measurement. Use `--samples` to request a finite collection of samples and obtain summary statistics.

### Precision benchmarks

The included `micro-adjust-benchmark.ps1` PowerShell script automates comparisons between timer-resolution settings and measured timing precision.

Benchmark results can be exported and visualized using Plotly Chart Studio. This is useful when investigating the relationship between requested timer intervals and observed sleep accuracy.

## Windows timer resolution notes

Windows timer-resolution requests do not necessarily have identical effects across Windows versions and processes.

The application uses `NtSetTimerResolution` to make its request. The effective behaviour depends on the operating system and its timer-management policies. In particular, newer Windows releases can apply different rules to process-specific and system-wide timer-resolution requests.

A registry setting sometimes discussed for Windows 11 and Windows Server 2022 or newer is:

```reg
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\kernel]
"GlobalTimerResolutionRequests"=dword:00000001
```

This changes system behaviour and should be treated as a debugging configuration, not a routine requirement. Changing system-wide timer behaviour can affect power consumption and other applications. Understand the implications before modifying system registry settings.

## Security

The utilities interact with Windows timing APIs and measure local sleep behaviour. They do not require a remote service to perform their core timing operations. Keep the executable in a trusted directory and review command-line arguments before configuring automatic execution through Task Scheduler. Report security issues or unexpected behaviour through the repository's issue tracker.

## License

MIT License.