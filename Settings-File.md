Set the connection to generator service and the commands the generator service has to execute.

[See generator configuration for details and all possible commands](https://github.com/KY-Programming/generator/wiki/Configuration)

## .json
```
{
    "Generator": {
        "Connection": "http://localhost:51914/Generator"
    },
    ... generator commands here
}
```

## .config or .xml
```
<?xml version="1.0" encoding="utf-8" ?>
<Configuration>
  <Generator>
    <Connection>http://localhost:51914/Generator</Connection>
  </Generator>
  <!-- generator commands here -->
</Configuration>
```
