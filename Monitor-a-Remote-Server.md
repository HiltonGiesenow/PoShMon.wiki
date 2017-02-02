Building on the example in the [Getting Started](https://github.com/HiltonGiesenow/PoShMon/wiki/Getting-Started-With-PoShMon) guide, you might be starting with a simple one-line PoShMon command like the following:

**`PS> Invoke-OSMonitoring -PoShMonConfiguration (New-PoShMonConfiguration { OperatingSystem -CPULoadThresholdPercent 5 }) -Verbose`**

However, at this point it is monitoring the local machine, whereas you may instead want to remotely monitor a set of servers for basic operating system-level metrics, such as disk space, cpu usage, etc. To add this, we need to provide some additional configuration to PoShMon so that it knows what to do. Before we do that, let's change how the code currently looks so that we can more easily read and change the configuration settings.

First, let's split out the creating of the Configuration object, as follows:

```
$poShMonConfiguration = New-PoShMonConfiguration { OperatingSystem -CPULoadThresholdPercent 5 }
Invoke-OSMonitoring -PoShMonConfiguration $poShMonConfiguration -Verbose
```

Now the script looks a little cleaner, but we can also split out the New-PoShMonConfiguration command on to multiple lines, because it will likely grow as we add settings. Let's do the following:

```
$poShMonConfiguration = New-PoShMonConfiguration {
            OperatingSystem -CPULoadThresholdPercent 5
        }
Invoke-OSMonitoring -PoShMonConfiguration $poShMonConfiguration -Verbose
```

This looks a bit neater, but let's change the settings to something more realistic. We'll take out the CPU threshold setting, and add in a list of the Event Log levels to scan for as well as a Windows Service we'd like to make sure is in a Running state on the servers.

```
$poShMonConfiguration = New-PoShMonConfiguration {
            OperatingSystem -EventLogCodes 'Error','Warning' -WindowsServices 'BITS'
        }
Invoke-OSMonitoring -PoShMonConfiguration $poShMonConfiguration -Verbose
```

We're now ready to add the next setting, which is the set of servers we want to monitor. This requires us to add the "General" configuration element, as follows:

```
$poShMonConfiguration = New-PoShMonConfiguration {
            General -MinutesToScanHistory 30 -ServerNames 'Server1','Server2'
            OperatingSystem -EventLogCodes 'Error','Warning' -WindowsServices 'BITS'
        }
Invoke-OSMonitoring -PoShMonConfiguration $poShMonConfiguration -Verbose
```

To make the example a little more complete, I've also told PoShMon how far back in time to go when analysing things like the Event Log history or any similar history logs (such as the Timer Job and User Profile Sync histories for SharePoint monitoring)