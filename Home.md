# MarcusMedina.Fluent.Text

Fluent extension methods for string manipulation in .NET. Import only the namespaces you need — no LINQ-style pollution.

```bash
dotnet add package MarcusMedina.Fluent.Text
```

## Why this exists

> This one is built entirely out of watching my students struggle. I paid attention to whatever confused them most about working with strings — case conversion, whitespace, line endings, the usual traps — and once a course wrapped up, turned those pain points into a library to smooth the path for the next cohort. So it's genuinely inspired by students' sweat and tears with code. It's also become one of my own everyday tools — I reach for it constantly when generating documents and need to format a pile of markdown at once.
>
> In this case, I wanted every method to solve one specific confusion I'd actually watched a student hit, not a hypothetical one.

## Who this is for

- **New to C#?** Every method here maps to a real confusion students actually hit — casing, whitespace, line endings — so it doubles as a tour of common string-handling traps.
- **Professional?** Semantic namespaces mean you import only what you need (`Casing`, `Extraction`, ...) instead of polluting IntelliSense with 200+ LINQ-style methods — a clean, focused string toolkit for document generation, data cleanup, and text processing.

## Pages

- [Getting Started](Getting-Started) — install and a first example
- [API Overview](API-Overview) — the full extension method surface
- [Advanced Usage](Advanced-Usage) — CSV/JSON round-tripping, word-set comparison, the builder
- [Namespaces](Namespaces) — what lives in each sub-namespace

## Quick Example

```csharp
using MarcusMedina.Fluent.Text.Core.Extensions.Casing;
using MarcusMedina.Fluent.Text.Core.Extensions.Extraction;

"hello world".ToPascalCase();           // "HelloWorld"
"Contact: user@example.com".ExtractEmails(); // ["user@example.com"]
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Fluent.Text/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Fluent.Text)
