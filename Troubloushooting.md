# Troubleshooting

## Wrong/Missing global.json

If Visual Studio cannot load the project, this is probably because it is missing a `global.json` variable or that the version that is set in it is the wrong one.

To fix, open a command prompt window and `cd` to the location of the basilisk project. Then run the following command:

`dotnet new globaljson`

