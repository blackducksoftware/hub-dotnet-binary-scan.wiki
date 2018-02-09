The Hub .Net Binary Scanner allows you to scan .Net executables and libraries in their production environments for known vulnerabilities. It does not require access to source code, project files, or other metadata. A full installation of [Black Duck Hub](https://www.blackducksoftware.com/products/hub) is required to obtain the vulnerability report.

**Note:** This scanner examines .NET assembly references only. It does not examine package manifests or source code. For best visibility into your open-source risks, use [hub-detect](https://github.com/blackducksoftware/hub-detect) as part of your continuous integration/delivery process. **Whenever source code is avaialable, use [Hub-Detect](https://github.com/blackducksoftware/hub-detect) to scan it.**

For more implementation details, see ["How it works"](How-it-works).

Automated builds are [available on AppVeyor](https://ci.appveyor.com/project/yevster/hub-dotnet-binary-scan). For information on how to build the scanner on your own machine, see ["Building"](https://github.com/blackducksoftware/hub-dotnet-binary-scan/wiki/Building) 

## Supported Platforms
We have tested the scanner on Windows on .Net 4.5.2 and on Mono version 4.8 on OSX.

## Running

### Help/Usage
Run `scanner.exe` without any arguments to see the help/usage information.

### Scan to Hub
To scan directly to a hub instance, you'll need to create a file named scanner.ini in the same directory as scanner.exe with the following content:
```
url=https://myhubserver
username=myusername
password=mypassword
```

Then, just run 
```
scanner.exe "C:\Program Files\MyApp\App.exe"
```

The use of a configuration file allows for easy deployment of the scanner to various machines where .Net applications may be running without having to configure the hub location on each one.

The username and password lines may, for security reasons, be omitted. If any of these values is missing, the scanner will prompt for them when run.  


### Scan to File
If the machine containing the application to be scanned cannot reach the hub due to network configuration or other issues, the scanner can produce a standard scanner JSON file that can be uploaded to the Hub via the UI. To produce a scanner file, run
```
scanner.exe "C:\Program Files\MyApp\App.exe" -o scanResult.json
```

## Troubleshooting
If SSL connectivity errors arise due to self-signed certificates on your Hub instance, you can use the `--ignoreSslErrors=true` argument to bypass certificate validation.