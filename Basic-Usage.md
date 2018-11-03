# NScan Cake Addin

## How to get it?

in your cake build script, use the following preprocessor directive:

```csharp
#addin nuget:?package=Cake.NScan&loaddependencies=true
```

or, if you prefer a specific version:

```csharp
#addin nuget:?package=Cake.NScan&version=2.0.4&loaddependencies=true
```

## API

In your cake script, use the `NScanAnalyze()` method:

```csharp
NScanAnalyze(<<path to solution>>, <<path to config file>>);
```

e.g.

```csharp
NScanAnalyze(@"C:\Users\myUser\Documents\GitHub\nscan\src\NScan.sln", @"C:\Users\myUser\Documents\GitHub\nscan\nscan.config");
```

The method will log on console window and throw an exception when a check fails.

# NScan Console Runner

## How to get it?

A nuget package is available at https://www.nuget.org/packages/NScan.Console/

## How to run it?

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

# NScan Library

## How to get it?

## Entry point

