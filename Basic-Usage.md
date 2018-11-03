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

## commandline arguments



## Return value

### Example

# NScan Library

## How to get it?

## Entry point

