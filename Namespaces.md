# Namespaces

Each feature has its own namespace. Add only what you use.

| Namespace | What's inside |
|-----------|--------------|
| `MarcusMedina.Fluent.Text.Core.Extensions.Validation` | IsEmpty, IsNullOrEmpty, IsWhiteSpace |
| `MarcusMedina.Fluent.Text.Core.Extensions.Casing` | ToPascalCase, ToCamelCase, ToKebabCase, ToSnakeCase, ToTitleCase, ToScreamingSnakeCase, ToLeetSpeak, ToRandomCase, ToAlternatingCase (+ Invariant variants) |
| `MarcusMedina.Fluent.Text.Core.Extensions.LineEndings` | ToUnixLineEndings, ToWindowsLineEndings, ToMacLineEndings, NormalizeLineEndings |
| `MarcusMedina.Fluent.Text.Core.Extensions.Pattern` | IsLike, ContainsText, In, Between |
| `MarcusMedina.Fluent.Text.Core.Extensions.Extraction` | Left, Right, Mid, ExtractEmails, ExtractUrls, ExtractHashtags, ExtractAllWords, ExtractAllSentences |
| `MarcusMedina.Fluent.Text.Core.Extensions.Counting` | CountWords, CountSentences, CountLines, CountOccurrences, CountLetters, CountConsonants, CountVowels |
| `MarcusMedina.Fluent.Text.Core.Extensions.Manipulation` | Reverse, Truncate, Mask, Repeat, WrapTextAt, Shuffle, InsertAt |
| `MarcusMedina.Fluent.Text.Core.Extensions.DataFormat` | ToCsv/FromCsv, ToJsonString/FromJsonString, ToXmlContent/FromXmlContent, ToBase64/FromBase64, ToHex/FromHex, ToUrlEncoded, ToHtmlEncoded |
| `MarcusMedina.Fluent.Text.Core.Extensions.WordSet` | JaccardSimilarity, MostFrequentFirst, FrequencyScores, PresentInAll, UniqueTo |
| `MarcusMedina.Fluent.Text.Core.Builders` | `FluentTextBuilder` — fluent builder entry point (`.From(...).Build()`) |

## Why separate namespaces?

LINQ puts all extension methods in one namespace (`System.Linq`), which means importing it adds hundreds of methods to every `IEnumerable<T>`. If you only need `ToPascalCase()`, you shouldn't get all of Extraction too.

```csharp
// Only import what you need
using MarcusMedina.Fluent.Text.Core.Extensions.Casing;
using MarcusMedina.Fluent.Text.Core.Extensions.Pattern;
```
