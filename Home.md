# Welcome to the RemitaIntegrate.NET wiki!

This aims to provide basic documentation on the various applications of RemitaIntegrate.NET. 

## Samples and Examples.
We have included a sample ASP.NET MVC 5 project that uses RemitaIntegrate.NET as the library to talk to Remita.
The project is based on .NetFramework 4.7.1. RemitaIntegrate itself is a netstandard 2.0 based library. The choice
of making the sample project a project that is based on the .netframework was to prove that you can use the project
anywhere you choose.
### Caveat
I discovered a bug when trying to get the sample project to work with RemitaIntegrate.NET was that found on the [dotnet issue 504](https://github.com/dotnet/standard/issues/504). The work around is to add the following to your web.config or similar.

`<system.web> <compilation debug="true" targetFramework="4.7.1" > <assemblies> <add assembly="netstandard, Version=2.0.0.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51"/> </assemblies> </compilation> <httpRuntime targetFramework="4.7.1" />`



