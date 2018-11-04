The rules file can be placed anywhere and called anyhow. The only requirements for the file are:

1. The path to the rule file must be passed to NScan.
1. The file must be written according to syntax specified below.

# Rules file syntax:

Each rule is described by a line using the following format:

```
<<project assembly name glob>> independentOf <<dependency type>>:<<dependency name glob>>
```

* The glob matching is case-sensitive.
* Splitting a single rule into several lines is not supported.

## Example for project dependencies:

```
*Domain* independentOf project:*Persistence*
```

It is important to note that the dependency pattern describes project's assembly name, not project name.


## Example for package dependencies:

```
*Domain* independentOf package:*xunit*
```

## Example for assembly dependencies:

```
*Domain* independentOf assembly:*ThirdPartyAssembly*
```
