To get started with PoShMon, you first need to install the actual PowerShell module and then you need to run the specific monitoring command based on what you're trying to monitor. This page will show more about how to do both.

## Installation Instructions
PoShMon can be run from a server or even directly from your workstation, but you first need to make sure that the PowerShell module is installed on the machine in question. PoShMon is available on the [PowerShell Gallery](https://www.powershellgallery.com/packages/PoShMon) so you can install it directly from the gallery onto your local workstation or server using

`PS> Install-Module -Name PoShMon`

After that, you might need to import the module into your running PowerShell session to use it immediately (you'll probably only need to do this one) by running

`PS> Import-Module -Name PoShMon`

Alternatively, you can Clone or download this GitHub repo to get the latest copy, but you'll need to run the `Import-Module` command after that, pointing to the downloaded PoShMon.psd1 file.

## Running a Monitoring Task
Once you've installed the module, you can immediately run a monitoring task with just one command:

`PS> Invoke-OSMonitoring -PoShMonConfiguration New-PoShMonConfiguration {} `

This will run a 