Welcome to the **CoherentSolutions.Extensions.Configuration.AnyWhere** project Wiki!

Here you can find technical information, tutorials and sample applications.

## About

**CoherentSolutions.Extensions.Configuration.AnyWhere** is the extension to `Microsoft.Extensions.Configuration` that allows application to setup it's configuration sources using environment variables.

## Getting Started

The best place to get started is [README.md](https://github.com/coherentsolutionsinc/anywhere-configuration/blob/master/README.md).

For more details consider visiting:

* [Passing arguments to configuration adapter](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/Passing-Arguments-to-Configuration-Source) - this document describes how you can pass and consume arguments required by `IConfigurationSource` to _configuration adapter_.

## Adapters

The following pages contains information (purpose, integration and configuration) about each of the builtin _configuration adapters_:

* [Json](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/Json-Adapter)
* [EnvironmentVariables](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/EnvironmentVariables-Adapter)
* [KeyPerFile](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/KeyPerFile-Adapter)
* [AzureKeyVault](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/AzureKeyVault-Adapter)

## Samples

* [Defining Configuration Sources](https://github.com/coherentsolutionsinc/anywhere-configuration/tree/master/samples/different-config-sources) - This sample demonstrates a minimal console application that consumes configuration from .json configuration file, from directory using key-per-file approach or from environment variables.