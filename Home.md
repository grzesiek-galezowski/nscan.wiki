NScan checks for dependency constraints specified in a [rules file](https://github.com/grzesiek-galezowski/nscan/wiki/Rules-File-Format)

* [Rules file syntax](https://github.com/grzesiek-galezowski/nscan/wiki/Rules-File-Format)

NScan comes in three forms:

* [NScan .NET Standard 2.0 Library](https://github.com/grzesiek-galezowski/nscan/wiki/.NET-Standard-Library)
* [Cake build system addin](https://github.com/grzesiek-galezowski/nscan/wiki/Cake-Addin)
* [Console runner](https://github.com/grzesiek-galezowski/nscan/wiki/Console-Runner)

It may be that NScan does not meet your needs. In such case, take a look at the following alternatives:

* [Convention Tests](https://github.com/TestStack/TestStack.ConventionTests) - contrary to NScan, it typically works on assemblies (as a part of test suite) and requires loading them into the code.
* [NSDepCop](https://marketplace.visualstudio.com/items?itemName=FerencVizkeleti.NsDepCopVS2017-CodedependencycheckerforC) - a plugin for Visual Studio that allows per-project configuration and works on namespaces. Also allows integration with MSBuild
* [ndepend](https://www.ndepend.com/) - a commercial workhorse for dependency and technical debt management. Includes a console version to run on a build server.