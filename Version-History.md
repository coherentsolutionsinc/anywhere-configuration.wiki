## Version 1.1.0

### Includes
* CoherentSolutions.Extensions.Configuration.AnyWhere (1.1)
* CoherentSolutions.Extensions.Configuration.AnyWhere.AzureKeyVault (2.2)

### Configuration Engine

#### New

* When loading _configuration adapters_, _configuration engine_ checks for existence of **\<assembly\>.anywhere** configuration file. If exists then variables from this _configuration file_ are loaded as part of _configuration adapter_ environment (passed to adapter in form of `IAnyWhereConfigurationEnvironmentReader`).

  _Please see more [documentation](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/Passing-Arguments-to-Configuration-Source) and [sample](https://github.com/coherentsolutionsinc/anywhere-configuration/tree/master/samples/external-configuration) for more details_.

#### Enhancements

* _Configuration Engine_ throws an exception when _configuration adapter_ files are found in multiple directories specified in `PROBING_PATH`.

  _Example:_
  ```
  /bin
    - assembly.dll
  /bin2
    - assembly.dll
  ```
 
  _Previously configuration engine was loading first matching assembly without visiting other directories._

* _Configuration Adapter_ assembly and its dependencies are now loaded from the same directory.

  _Previously configuration adapter dependencies could be loaded from any directory specified in `PROBING_PATH`_

* All implementations of `IAnyWhereConfigurationEnvironment` now return correct keys when calling `GetValues()` method.

  _Previously if environment had prefix or postfix all return keys were with prefix / postfix. This lead to an issue when returned key was used in `GetValue` method which expects a key without prefix / postfix_.

### AzureKeyVault Adapter

#### Announcement

* Removed dependency on [Polly](https://github.com/App-vNext/Polly).

#### New

* Support for `ClientId` + `ClientSecret` authorization flow.

  _Please see updated [documentation](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/AzureKeyVault-Adapter) for more details._

#### Enhancements

* All requested secrets are now loaded from Azure Key Vault in `IConfigurationProvider.Load` method.

  _Previously all requested secrets were loaded during configuration adapter initialization on application startup._

#### Fixed

* Secrets string with ending semicolons are parsed incorrectly.

  _Previously secrets string 'value;' was parsed into two element sequence: [0] value and [1] value. Now this secrets string is correctly parsed into single element sequence: [0] value._


## Version 1.0.3

### Includes
* CoherentSolutions.Extensions.Configuration.AnyWhere (1.0.3)
* CoherentSolutions.Extensions.Configuration.AnyWhere.Abstractions (1.0.2)
* CoherentSolutions.Extensions.Configuration.AnyWhere.AdapterList (1.1.1)
* CoherentSolutions.Extensions.Configuration.AnyWhere.AzureKeyVault (2.1.1)
* CoherentSolutions.Extensions.Configuration.AnyWhere.EnvironmentVariables (2.1.1)
* CoherentSolutions.Extensions.Configuration.AnyWhere.Json (2.1.1)
* CoherentSolutions.Extensions.Configuration.AnyWhere.KeyPerFile (2.1.1)

### Announcement

* All NuGet packages have new icon!
* The repository and all NuGet packages are switched from MS-PL license to MIT license.

  _Please see [LICENSE.md](https://github.com/coherentsolutionsinc/anywhere-configuration/blob/master/LICENSE.md) for more details._

### New

* **AzureKeyVault** adapter. It introduces support for accessing Azure Key Vault secrets using Managed Identity.
  
  _Please see the [documentation](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/AzureKeyVault-Adapter) for more details._

### Enhancements

* Slightly improved performance of `IAnyWhereConfigurationEnvironment` and `IAnyWhereConfigurationEnvironmentReader` operations.

### Fixed

* Error message of `FileNotFoundException` thrown when adapter assembly cannot be found or loaded.

  _Was_
  ```
  The assembly: '<assembly>' isn't found in any of probing paths:

  -
  <probing path>- 
  <probing path>-
  ```
  _Now_
  ```
  The assembly: '<assembly>' isn't found in any of probing paths:
  - <probing path>
  - <probing path>
  ```

## Version 1.0.2

This is the initial release. 

Please see [README.md](https://github.com/coherentsolutionsinc/anywhere-configuration/blob/master/README.md) for details.