**Configuration Adapter** is a "bridge" between _configuration engine_ and _configuration source_. This bridge is represented by class implementing `IAnyWhereConfigurationAdapter` interface:

``` csharp
public interface IAnyWhereConfigurationAdapter
{
  void ConfigureAppConfiguration(
    IConfigurationBuilder configurationBuilder,
    IAnyWhereConfigurationEnvironmentReader environmentReader);
}
```

_Configuration Adapter_ doesn't produce any application configuration. Instead of this it adds additional configuration sources into application configuration:

``` csharp
public class SomeConfigurationSource : IConfigurationSource
{
  // ... implementation
}

// ... code
configurationBuilder.Add(new SomeConfigurationSource());
```

In cases when implementation of `IConfigurationSource` requires input arguments we need to pass these arguments to _configuration adapter_. 

This can be done by specifying **LOCAL** variables or by using in **Configuration File**.

To better understand how this works consider the following example where `MySource` configuration source requires a string argument to be passed in:

``` csharp
public class MySourceAdapter : IAnyWhereConfigurationAdapter
{
  public class MySource : IConfigurationSource
  {
    public MySource(string argument)
    {
      // ...
    }
  }
}
// ...
configurationBuilder.Add(new MySource(/* ??? */));
```

## Passing arguments using LOCAL variables

**LOCAL** variables are consumed by both _configuration engine_ and _configuration adapters_.  They are specified using special environment variables of the following format: **ANYWHERE_ADAPTER\_\{INDEX\}\_\{VARIABLE_NAME\}**:

* **ANYWHERE_ADAPTER** - is a predefined prefix.
* **\{INDEX\}** - is a zero based index of the adapter being configured.
* **\{VARIABLE_NAME\}** - is a name of the variable.

In the example above the `argument` can be passed using `ANYWHERE_ADAPTER_0_ARGUMENT=<argument value>` environment variable. 

Then variable value is consumed inside `MySourceAdapter` by using provided instance of `IAnyWhereConfigurationEnvironmentReader`:

``` csharp
var argument = environmentReader.GetValue("ARGUMENT", optional: false);
// ...
configurationBuilder.Add(new MySource(argument));
```

> **NOTE**
>
> When **LOCAL** variables are consumed inside _configuration adapter_ the **ANYWHERE_ADAPTER** prefix and **INDEX** aren't specified.

## Passing arguments using configuration file

*Configuration File* is represented by a physical file with the same name as _configuration adapter_ assembly but with **.anywhere** extension. The file and assembly should be collocated.

Content of _configuration file_ is a `Environment.NewLine` separated list `Key=Value` pairs where each pair represents a variable with it's value.

In the example above `MySourceAdapterAssembly.anywhere` would have the following content: 

```
ARGUMENT=<argument value>
```

> **NOTE**
>
> Variables specified in _configuration file_ doesn't have **ANYWHERE_ADAPTER** prefix and **INDEX**.

Then variable value is consumed inside `MySourceAdapter` by using provided instance of `IAnyWhereConfigurationEnvironmentReader`:

``` csharp
var argument = environmentReader.GetValue("ARGUMENT", optional: false);
// ...
configurationBuilder.Add(new MySource(argument));
```