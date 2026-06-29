# MarcusMedina.Fluent.Text

Fluent extension methods for string manipulation in .NET. Import only the namespaces you need — no LINQ-style pollution.

```bash
dotnet add package MarcusMedina.Fluent.Text
```

## Pages
- [[Getting Started]]
- [[API Reference]]
- [[Namespaces]]

## Quick Example

```csharp
using MarcusMedina.Fluent.Text.Casing;
using MarcusMedina.Fluent.Text.Extraction;

"hello world".ToPascalCase();           // "HelloWorld"
"Contact: user@example.com".ExtractEmails(); // ["user@example.com"]
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Fluent.Text/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Fluent.Text)
