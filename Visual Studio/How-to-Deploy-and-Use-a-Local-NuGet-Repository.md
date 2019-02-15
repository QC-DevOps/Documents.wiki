## Subscribe to NuGet Feed
1. Navigate to Tools > Options > NuGet Package Manager > Package Sources.
1. Click the + symbol in the upper right corner to add a new feed.
1. In the Name field type "Sedona NuGet"
1. In the Source field type `\\st-dfs.sedonatek.com\Networking\NuGet`
1. Click OK.

![](https://github.com/QC-DevOps/Documents/blob/master/Wiki/Images/LocalNuget/LocalNuget-1.png)

	
## How to use the new feed
1. Navigate to the NuGet Package Manager by Tools > NuGet Package Manager > Manage NuGet Packages for Solution…
1. Click the Browse tab at the top of the Manager.
1. In the upper right corner change the Package Source to Sedona NuGet.
1. You should now see a list of all available packages with the ability to search.
1. Select the desired package.
1. Check the boxes for the projects you would like to install to.
1. Click Install.

![](https://github.com/QC-DevOps/Documents/blob/master/Wiki/Images/LocalNuget/LocalNuget-2.png)

![](https://github.com/QC-DevOps/Documents/blob/master/Wiki/Images/LocalNuget/LocalNuget-3.png)


## Download/Install NuGet.exe
1. Download NuGet from https://www.nuget.org/downloads
1. Chose the latest recommended version under the Windows x86 Commandline section.
1. Move the downloaded NuGet.exe to "C:\Program Files (x86)\Microsoft Visual Studio\"
1. Click the Start button, type "Control Panel"
1. Click System > Advanced system settings > Environment Variables
1. Double-click the Variable "Path" from the list.
1. Click New.
1. Paste in the location of the NuGet.exe, "C:\Program Files (x86)\Microsoft Visual Studio\"
1. Click OK.
1. Click OK.
1. Click OK.
1. Restart the command prompt if you have it open.
	

## Create/Publish NuGet Package Manually
1. Navigate to your library directory repo via CMD.
1. Type the following command `nuget pack TheNameOfClassLibraryProject.csproj`
1. Now publish the nuget package to the network path via the following command `nuget push TheNameOfClassLibraryProject.1.0.0.0.nupkg -source "\\st-dfs.sedonatek.com\Networking\NuGet"`
	
![](https://github.com/QC-DevOps/Documents/blob/master/Wiki/Images/LocalNuget/LocalNuget-4.png)


## Create/Publish NuGet Package Automatically
1. In your project for you Class Library, double-click Properties in the Solution Explorer.
1. Select Build Events on the left.
1. Click Edit Post-build button.
1. Type `nuget pack "$(ProjectPath)"` press return, type `nuget push TheNameOfClassLibraryProject.@(VersionNumber).nupkg -source "\\st-dfs.sedonatek.com\Networking\NuGet"`
1. Click OK.
1. Right-click the project in the solution explorer.
1. Choose Unload Project.
1. Right-click the project in the solution explorer again.
1. Choose Edit TheNameOfClassLibraryProject.csproj
1. At the top between `<PropertyGroup>` and `</PropertyGroup>` paste the following code `<GenerateDocumentationFile>true</GenerateDocumentationFile>`
1. Scroll to bottom of the config.
1. Between `<Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" />` and `<PropertyGroup>` paste the following code 
```xml
<Target Name="PostBuildMacros">
    <GetAssemblyIdentity AssemblyFiles="$(TargetPath)">
        <Output TaskParameter="Assemblies" ItemName="Targets"/>
    </GetAssemblyIdentity>
    <ItemGroup>
        <VersionNumber Include="@(Targets->'%(Version)')"/>
    </ItemGroup>
</Target>
```
13. Between `<PropertyGroup>` and `<PostBuildEvent>nuget pack "$(ProjectPath)"` paste the following code 
```xml
<PostBuildEventDependsOn>
    $(PostBuildEventDependsOn);
    PostBuildMacros;
</PostBuildEventDependsOn>
```
14. Save and reload the project.

![](https://github.com/QC-DevOps/Documents/blob/master/Wiki/Images/LocalNuget/LocalNuget-5.png)