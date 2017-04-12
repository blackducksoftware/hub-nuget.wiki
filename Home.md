## Overview ##

This plugin provides the ability to generate a Black Duck I/O formatted file containing the dependency information gathered from the C# projects. The file is generated in either the specified folder, or defaults to the blackduck folder at the root of the solution or project. This plugin also has the ability to upload the Black Duck I/O file up to the hub to create a code location in the hub. In order to generate the file and upload the contents to the hub the buildBom.exe in the NuGet package for this integration must be executed in the directory containing the solution file. 

### Documentation

[Hub NuGet Integration v.1.0.0](https://github.com/blackducksoftware/hub-nuget/blob/master/Hub_NuGet_Plugin_v.1.0.0.pdf)