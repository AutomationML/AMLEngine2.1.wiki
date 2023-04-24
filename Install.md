# Installation

The AMLEngine2.1 can be installed as a [NUGET package](https://www.nuget.org/packages/Aml.Engine/) using the NUGET package manager in VS code or Visual Studio.

	Install-Package Aml.Engine -Version 3.1.3

These platforms are currently supported:

- .NET Framework 4.8
- .NETStandard2.1
- .NET 6.0
- .NET 7.0

The package contains the **Aml.Engine.dll**. The Aml.Engine.dll provides the CAEX Class model. For the usage of services, an additional [NUGET package](https://www.nuget.org/packages/Aml.Engine.Services/) is provided. This package contains the **Aml.Engine.Services.dll** which provides some extended services for advanced AutomationML model processing tasks. 