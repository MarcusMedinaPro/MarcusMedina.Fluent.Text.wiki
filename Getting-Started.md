# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Fluent.Text
```

Requires .NET 10+

## Philosophy — selective imports

Each feature lives in its own sub-namespace. Import only what you need:

```csharp
using MarcusMedina.Fluent.Text.Core.Extensions.Casing;     // case conversion
using MarcusMedina.Fluent.Text.Core.Extensions.Pattern;    // IsLike, In, Between
using MarcusMedina.Fluent.Text.Core.Extensions.Extraction; // ExtractEmails, Left, Right
```

## First example

```csharp
using MarcusMedina.Fluent.Text.Core.Extensions.Casing;
using MarcusMedina.Fluent.Text.Core.Extensions.Validation;
using MarcusMedina.Fluent.Text.Core.Extensions.Extraction;

string name = "marcus medina";

if (!name.IsNullOrWhiteSpace())
{
    Console.WriteLine(name.ToPascalCase());    // "Marcus Medina"
    Console.WriteLine(name.Left(6));           // "marcus"
    Console.WriteLine(name.CountWords());      // 2
}
```
