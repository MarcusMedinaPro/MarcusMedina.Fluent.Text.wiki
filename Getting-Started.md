# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Fluent.Text
```

Requires .NET 10+

## Philosophy — selective imports

Each feature lives in its own sub-namespace. Import only what you need:

```csharp
using MarcusMedina.Fluent.Text.Casing;     // case conversion
using MarcusMedina.Fluent.Text.Pattern;    // IsLike, In, Between
using MarcusMedina.Fluent.Text.Extraction; // ExtractEmails, Left, Right
```

## First example

```csharp
using MarcusMedina.Fluent.Text.Casing;
using MarcusMedina.Fluent.Text.Validation;
using MarcusMedina.Fluent.Text.Extraction;

string name = "marcus medina";

if (!name.IsNullOrWhiteSpace())
{
    Console.WriteLine(name.ToPascalCase());    // "Marcus Medina"
    Console.WriteLine(name.Left(6));           // "marcus"
    Console.WriteLine(name.CountWords());      // 2
}
```
