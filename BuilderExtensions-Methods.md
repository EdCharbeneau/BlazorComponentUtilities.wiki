```csharp
public static class BuilderExtensions
```
Used to convert a CssBuilder into a null when it is empty.
Usage: class=null causes the attribute to be excluded when rendered.

```csharp
public static string NullIfEmpty(this CssBuilder builder)
```

Used to convert a StyleBuilder into a null when it is empty.
Usage: style=null causes the attribute to be excluded when rendered.

```csharp
public static string NullIfEmpty(this StyleBuilder builder)
```

Used to convert a string.IsNullOrEmpty into a null when it is empty.
Usage: attribute=null causes the attribute to be excluded when rendered.

```csharp
public static string NullIfEmpty(this string s)
```

#### Examples

See the following pages for examples with:

* [CssBuilder.AddClassFromAttributes-Method][cssbuilder-addattributes]
* [StyleBuilder.AddStyleFromAttributes-Method][stylebuilder-addattributes]

[cssbuilder-addattributes]: https://github.com/EdCharbeneau/CssBuilder/wiki/CssBuilder.AddClassFromAttributes-Method#example-removing-unused-attributes
[stylebuilder-addattributes]: https://github.com/EdCharbeneau/CssBuilder/wiki/StyleBuilder.AddStyleFromAttributes-Method#example-removing-unused-attributes