The application preferences dialog can be started from the top menu bar.
# Preferences

## General

The application can automatically connect to one Synology NAS of choice.

You can pick an alternate spot to store the Storage Analyzer report repository.

You can choose how many Storage Analyzer runs you want to keep stored on your NAS.

## Charting

On this page you can change the randomly chose colors for the chart elements.

## Security

### sudo rm
On this page you can change the way the application invokes the removal of the analyzer.db file.

The default option is to remove the file(s) using 'interactive sudo rm'. This option uses the password from your host configuration to respond to the sudo password challenge interactively.
You can select 'Remove the file using sudo rm' if you configured your NAS to elevate the user automatically upon request with 'sudo rm'.

### Keyfile pass phrases

The default option is to ask the pass phrase interactively.
The pass phrase can be stored in your configuration files using DPAPI encryption.
 
## Proxy

On this page the proxy options for SSH.NET can be entered.

## Differences

On this page you can configure your external 'diff' tool.
