The Hub .Net Binary Scanner allows you to scan .Net executables and libraries in their production environments for known vulnerabilities. It does not require access to source code, project files, or other metadata. A full installation of [Black Duck Hub](https://www.blackducksoftware.com/products/hub) is required to obtain the vulnerability report.

For more implementation details, see ["How it works"](How-it-works).

## Supported Platforms
We have tested the scanner on Windows on .Net 4.5.2 and on Mono version 4.8 on OSX.

## Building
The executables can be built by opening `Scanner.sln` in Visual Studio 2017 on Windows and Mac, or with msbuild as described below:

### Requirements for building without Visual Studio
There are a couple of downloads required to build without Visual Studio:
1. Download the [Visual Studio 2017 Build Tools](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15).
2. Run the Visual Studio 2017 Build Tools installer. Click on the "Individual Components" tab, and choose the following components:

   * .NET Framework 4.6.1 SDK
   * .NET Framework 4.6.1 Targeting Pack
   * C# and Visual Basic Roslyn compilers

![Component Selection Screenshot](https://s10.postimg.org/8k58v1wy1/VSBTInstall.jpg)
3. [Download Nuget 4 or later](https://dist.nuget.org/index.html).

### Building with msbuild
If you don't have Visual Studio 2017 installed, follow the steps in the previous section to obtain the required tools.

1. Run the "Developer Command Prompt for VS2017" and navigate to the source directory.
2. Run `nuget.exe restore Scanner.sln`
3. Run `msbuild Scanner.sln /p:configuration=Release`
The release directory now contains everything needed to run the Hub .Net Binary Scanner.

## Running
### Scan to Hub
To scan directly to a hub instance, you'll need to create a file named scanner.ini in the same directory as scanner.exe with the following content:
```
url=http://myhubserver
username=myusername
password=mypassword
```

Then, just run 
```
scanner.exe "C:\Program Files\MyApp\App.exe"
```

The use of a configuration file allows for easy deploymen of the scanner to various machines where .Net applications may be running without having to configure the hub location on each one.

__Caution:__ Storing the password in cleartext, as above, is an obvious security risk, and something [we plan to remedy](https://github.com/blackducksoftware/hub-dotnet-binary-scan/issues/2). Until then, use a sufficiently low-priveleged Hub acount for this feature or follow the "Scan to File" instructions below to use the scanner without storing a Hub password. 

### Scan to File
If the machine containing the application to be scanned cannot reach the hub due to network configuration or other issues, the scanner can produce a standard scanner JSON file that can be uploaded to the Hub via the UI. To produce a scanner file, run
```
scanner.exe "C:\Program Files\MyApp\App.exe" scanResult.json
```
