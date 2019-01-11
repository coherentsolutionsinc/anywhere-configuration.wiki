The adapter wraps the `Microsoft.Extensions.Configuration.Json` configuration source.

## Integration

The adapter can be referenced using the following values:

| ADAPTER VARIABLE | Value |
|:---|:---|
| NAME | Json |
| TYPE_NAME | CoherentSolutions.Extensions.Configuration.AnyWhere.Json.AnyWhereJsonConfigurationSourceAdapter |
| ASSEMBLY_NAME | CoherentSolutions.Extensions.Configuration.AnyWhere.Json |

## Configuration

The underlying configuration source accepts the following arguments:

| ARGUMENT | TYPE | CONSTRAINTS |
|:---|:---|:---:|
| PATH | string | - |
| OPTIONAL | bool | true, false |
| RELOAD_ON_CHANGE | bool | true, false |