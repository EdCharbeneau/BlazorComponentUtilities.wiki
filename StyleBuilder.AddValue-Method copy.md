### AddValue(string, string)

Adds a raw string to the builder that will be concatenated with the next class or value added to the builder. This method is generally used internally by StyleBuilder to append content directly to the internal string buffer.

```csharp
public StyleBuilder AddValue(string prop, string value)
```

#### Example

```csharp
StyleToRender = new StyleBuilder("background-color", "#000000")
                    .AddValue("z-index:99999;")
                .Build();

// StyleToRender: "background-color:#000000;z-index:99999;"
```