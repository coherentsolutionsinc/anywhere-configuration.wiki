## Version 1.0.3 (Upcoming)

### Announcement

* The repository and all NuGet packages are switched from MS-PL license to MIT license.

  _Please see [LICENSE.md](https://github.com/coherentsolutionsinc/anywhere-configuration/blob/master/LICENSE.md) for more details._

* All NuGet packages are updated with new icon!

### New

* New **AzureKeyVault** adapter. It introduces support for accessing Azure Key Vault secrets using Managed Identity.
  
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