### AddClass(string value)

Adds a CSS Class to the builder with space separator.

```csharp
public CssBuilder AddClass(string value)
```

#### Example

```csharp
var ClassToRender = new CssBuilder("item-one")
                            .AddClass("item-two")
                            .Build();

// ClassToRender: "item-one item-two"
```

### AddClass(string value, bool when = true)

Adds a conditional CSS Class to the builder with space separator.

```csharp
public CssBuilder AddClass(string value, bool when = true)
```

#### Example

```csharp
var ClassToRender = CssBuilder.Default("item-one")
                            .AddClass("item-two", when: true)
                            .AddClass("item-three", when: false)
                            .AddClass("item-four")
                            .Build();

// ClassToRender: "item-one item-two item-four"
```

### AddClass(string value, Func&lt;bool&gt; when = null)

```csharp
public CssBuilder AddClass(string value, Func<bool> when = null)
```

#### Example

```csharp
Func<bool> isRendered = () => false;
var ClassToRender = CssBuilder.Default("item-one")
                            .AddClass("item-two", when: true)
                            .AddClass("item-three", when: isRendered)
                            .AddClass("item-four")
                            .Build();

// ClassToRender: "item-one item-two item-four"
```

### AddClass(Func&lt;string&gt; value, bool when = true)

Adds a conditional CSS Class to the builder with space separator.

```csharp
public CssBuilder AddClass(Func<string> value, bool when = true)
```

#### Example

Using a `Func<string>` as a parameter ensures that the method is called only when a condition is met. This allows CssBuilder to easily chain something as complex as a dictionary lookup and ToString method call without throwing a key not found exception.

```csharp
IReadOnlyDictionary<string, object> attributes = new Dictionary<string, object> { { "class", "my-custom-class-1" } };
var ClassToRender = CssBuilder.Default("item-one")
                .AddClass(()=> attributes["class"].ToString(), when: attributes.ContainsKey("class"))
                .Build();

// ClassToRender: "item-one my-custom-class-1"
```

### AddClass(Func&lt;string&gt; value, Func&lt;bool&gt; when = null)

Adds a conditional CSS Class to the builder with space separator.

```csharp
public CssBuilder AddClass(Func<string> value, Func<bool> when = null)
```

#### Example

```csharp
// contribute?
```

### AddClass(CssBuilder builder, bool when = true)

Adds a conditional nested CssBuilder to the builder with space separator.

```csharp
public CssBuilder AddClass(CssBuilder builder, bool when = true)
```
#### Example

The CssBuilder can also accept other CssBuilder structs as parameters. This is helpful for scenarios where an entire tree of values needs to be conditional.

```csharp
var ClassToRender = new CssBuilder("item-one")
                .AddClass("item-two", when: false)
                .AddClass(new CssBuilder("b-item-one")
                                .AddClass("b-item-two", false)
                                .AddClass("b-item-three"),
                                when: true)
                .AddClass("item-four")
                .AddClass("item-five", when: false)
                .Build();

//ClassToRender: "item-one b-item-one b-item-three item-four"
```

### AddClass(CssBuilder builder, Func&lt;bool&gt; when = null)

Adds a conditional nested CssBuilder to the builder with space separator.

```csharp
public CssBuilder AddClass(CssBuilder builder, Func<bool> when = null)
```

#### Example
```csharp
// contribute?
```