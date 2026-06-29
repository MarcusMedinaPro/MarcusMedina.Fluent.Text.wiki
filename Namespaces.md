# Namespaces

Each feature has its own namespace. Add only what you use.

| Namespace | What's inside |
|-----------|--------------|
| `MarcusMedina.Fluent.Text.Validation` | IsEmpty, IsNullOrEmpty, IsWhiteSpace |
| `MarcusMedina.Fluent.Text.Casing` | ToPascalCase, ToCamelCase, ToKebabCase, ToSnakeCase, ToTitleCase |
| `MarcusMedina.Fluent.Text.LineEndings` | ToUnixLineEndings, ToWindowsLineEndings, NormalizeLineEndings |
| `MarcusMedina.Fluent.Text.Pattern` | IsLike, ContainsText, In, Between |
| `MarcusMedina.Fluent.Text.Extraction` | Left, Right, Mid, ExtractEmails, ExtractUrls, ExtractHashtags |
| `MarcusMedina.Fluent.Text.Counting` | CountWords, CountSentences, CountLines, CountOccurrences |
| `MarcusMedina.Fluent.Text.Manipulation` | Reverse, Truncate, Mask, Repeat, WrapTextAt |

## Why separate namespaces?

LINQ puts all extension methods in one namespace (`System.Linq`), which means importing it adds hundreds of methods to every `IEnumerable<T>`. If you only need `ToPascalCase()`, you shouldn't get all of Extraction too.

```csharp
// Only import what you need
using MarcusMedina.Fluent.Text.Casing;
using MarcusMedina.Fluent.Text.Pattern;
```
