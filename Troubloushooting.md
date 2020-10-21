## (Unloaded) Wrong/Missing global.json

*error  : The project file cannot be opened by the project system, because it is missing some critical imports or the referenced SDK cannot be found.*

Detailed Information:
Unable to locate the .NET Core SDK. Check that it is installed and that the version specified in global.json (if any) matches the installed version.


If Visual Studio cannot load the project, this is probably because it is missing a `global.json` variable or that the version that is set in it is the wrong one.

To fix, open a command prompt window and `cd` to the location of the basilisk project. If the `global.json` file exists already, delete it. If not, run the following command:

```
dotnet new globaljson
```

