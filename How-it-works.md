![Black Duck Logo](https://cloud.githubusercontent.com/assets/7320197/24118398/06a04b52-0d84-11e7-81ce-9e79adb2532f.png)
# Hub Binary Scanner for .Net

## How it works
Unlike binary files on many platforms, .NET assemblies (.exe and .dll) files can be examined to determine what other assemblies they reference. Those in turn can be examined to see what assemblies they reference, all the way down to the class libraries of .Net itself. Which is important, because the .Net runtime itself could be open-source, and it will be even more important in the future, as Microsoft and the .Net foundation work to create a single, standardized, open-source library across all the runtimes. Thus, every .Net application will have open-source dependencies that can have vulnerabilities, and those dependencies will not be in the metadata scanned by the current Nuget/msbuild integration.
 
Additionally, when .Net code invokes native libraries, these libraries can be installed into a shared location on the target system without appearing in source code metadata. This scanner finds calls to such native libraries (known as "platform invocations" or "P-Invokes") and includes those libraries into its scan result.

![DotNetReferenceTreeDiagram](https://cloud.githubusercontent.com/assets/7320197/24118422/19b15d3a-0d84-11e7-8722-763218959b64.jpg)
