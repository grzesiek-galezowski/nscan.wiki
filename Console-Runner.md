# How to get it?

A nuget package is available at https://www.nuget.org/packages/NScan.Console/

# How to run it?

You can run the console runner using the syntax:

```
dotnet NScan.Console.dll -p <<solution path>> -r <<config file path>> 
```

For example:

```
dotnet NScan.Console.dll -p C:\Users\myUser\Documents\GitHub\nscan\src\NScan.sln -r nscan.config
```

## Return value

The console runner returns `-1` when it fails and `0` on success.
