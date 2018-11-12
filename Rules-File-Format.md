The rules file can be placed anywhere and called anyhow. The only requirements for the file are:

1. The path to the rule file must be passed to NScan.
1. The file must be written according to syntax specified below.

# Rules file syntax:

Each rule is described by a line using the following format:

```
<<project assembly name glob>> independentOf <<dependency type>>:<<dependency name glob>>
```

where:

* `<<project assembly name glob>>` is a depending project assembly name pattern in glob format
* `<<dependency type>>` is either "project", "assembly" or "package"
* `<<dependency name glob>>` is a dependency name pattern in glob format

Two things worth remembering:

* The glob matching is case-sensitive.
* Splitting a single rule definition into several lines is not supported, so you can't write something like:

  ```
  *Domain* 
  independentOf 
  project:*Persistence*
  ```

## Example for project dependencies:

"Every project with the word *Domain* in its assembly name must not depend on any project with the word *Persistence* in its assembly name":

```
*Domain* independentOf project:*Persistence*
```

It is important to note that the dependency pattern describes project's assembly name, not project name.


## Example for package dependencies:

"Every project with the word *Domain* in its assembly name must not depend on any package with the word *xunit* in its package name":


```
*Domain* independentOf package:*xunit*
```

## Example for assembly dependencies:

"Every project with the word *Domain* in its assembly name must not depend on any assembly with the phrase *ThirdPartyAssembly* in its name":

```
*Domain* independentOf assembly:*ThirdPartyAssembly*
```

# Specifying exclusions

NScan syntax also supports pattern exclusions in addition to the `<<project assembly name glob>>`. 
The syntax is:

```
<<project assembly name glob>> except <<excluded assembly name glob>> independentOf <<dependency type>>:<<dependency name glob>>
```

The exclusion syntax allows saying things like: "I want all except test projects independent of composition root project". In NScan syntax, this can be written as:

```
* except *Tests* independentOf *CompositionRoot*
```
