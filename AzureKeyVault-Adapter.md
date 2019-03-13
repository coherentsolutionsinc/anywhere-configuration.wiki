**(Upcoming release)**

The adapter introduces support for accessing Azure Key Vault secrets (_keys and certificates aren't supported currently_) using [Managed Identity](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview).

## Integration

The adapter can be referenced using the following values:

| NAME| VALUE |
|:---|:---|
| NAME | AzureKeyVault |
| TYPE_NAME | CoherentSolutions.Extensions.Configuration.AnyWhere.AzureKeyVault.AnyWhereAzureKeyVaultConfigurationSourceAdapter |
| ASSEMBLY_NAME | CoherentSolutions.Extensions.Configuration.AnyWhere.AzureKeyVault |

## Configuration

The adapter accepts the following arguments:

| NAME| TYPE | CONSTRAINTS | OPTIONAL |
|:---|:---|:---:|:---:|
| VAULT | string | - | false |
| SECRETS | string | - | false |

### VAULT

The **VAULT** argument is expected to be set to Azure Key Vault DNS name. However adapter treats **VAULT** value as opaque string and passes it directly to Azure Key Vault communication API (i.e. [KeyValueClient](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.keyvault.keyvaultclient?view=azure-dotnet)).

### SECRETS

The **SECRETS** argument is represented in form of "secrets string". "Secrets string" has the following format:

```
<secret-name>:<?secret-version>
```

where `<secret-name>` - is the name of secret to read;
      `<secret-version>` - is an **optional** version of secret to read;

```
// Example (read 'version-one' of 'secret-one')
SECRETS=secret-one:version-one

// Example (read latest version of 'secret-one')
SECRETS=secret-one
```

"Secrets string" can include multiple "secrets" separated from each other by semicolon character (`;`)

```
SECRETS=secret-one;secret-two;secret-three
```