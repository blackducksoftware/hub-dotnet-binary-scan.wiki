## Visual Studio
The executables can be built by opening `Scanner.sln` in Visual Studio 2017 on Windows and Mac, or with msbuild as described below:

## Without Visual Studio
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

The `Scanner/bin/Release` directory now contains everything needed to run the Hub .Net Binary Scanner.