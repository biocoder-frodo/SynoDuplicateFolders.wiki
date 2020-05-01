The application preferences dialog can be started from the top menu bar.
# Preferences

## General
![](https://github.com/biocoder-frodo/SynoDuplicateFolders/raw/master/wiki-images/synoreport-client-preferences-general.png)

The application can automatically connect to one Synology NAS of choice.

You can pick an alternate spot to store the Storage Analyzer report repository.

You can choose how many Storage Analyzer runs you want to keep stored on your NAS.

## Charting
![](https://github.com/biocoder-frodo/SynoDuplicateFolders/raw/master/wiki-images/synoreport-client-preferences-charting.png)

On this page you can change the randomly chose colors for the chart elements.

## Security
### Analyzer.db remove method
![](https://github.com/biocoder-frodo/SynoDuplicateFolders/raw/master/wiki-images/synoreport-client-preferences-security.png)

The way the application invokes the removal of the analyzer.db file is configurable.

The default option is to remove the file(s) using 'interactive sudo rm'. This option uses the password from your host configuration to respond to the sudo password challenge interactively.
You can select 'Remove the file using sudo rm' if you configured your NAS to elevate the user automatically upon request with 'sudo rm'.

### Keyfile pass phrases

The default option is to ask the pass phrase interactively.
The pass phrase can be stored in your configuration files using DPAPI encryption.

### DPAPI Entropy

The DPAPI encryption can be initialized with text or a file reference. All the passwords are unrecoverable if you lose or change the DPAPI initialization vector.

## Proxy
![](https://github.com/biocoder-frodo/SynoDuplicateFolders/raw/master/wiki-images/synoreport-client-preferences-proxy.png)

On this page the proxy options for SSH.NET can be entered.

## Differences
![](https://github.com/biocoder-frodo/SynoDuplicateFolders/raw/master/wiki-images/synoreport-client-preferences-differences.png)

On this page you can configure your external 'diff' tool.
