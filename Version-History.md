## Version (Upcoming)

### Includes
* CoherentSolutions.Extensions.Configuration.AnyWhere.AzureKeyVault (2.2)

### New

* Introduced support for `ClientId` + `ClientSecret` authorization flow in **AzureKeyVault** adapter.

  _Please see updated [documentation](https://github.com/coherentsolutionsinc/anywhere-configuration/wiki/AzureKeyVault-Adapter) for more details._

### Fixed

* Now all implementations of `IAnyWhereConfigurationEnvironment` return correct keys when calling `GetValues()` method.

  _Previously if environment was prefixed - then prefixed keys were returned. This isn't correct because prefixed key cannot be used to obtain value using `GetValue()` method_.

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