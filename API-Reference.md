# API Reference

All methods are extension methods on `string` (or `IEnumerable<string>` for the WordSet group).

## Validation — `MarcusMedina.Fluent.Text.Core.Extensions.Validation`

| Method | Returns | Description |
|--------|---------|-------------|
| `IsEmpty()` | `bool` | True if `string.Empty` |
| `IsNullOrEmpty()` | `bool` | True if null or empty |
| `IsNullOrWhiteSpace()` | `bool` | True if null, empty or whitespace |
| `IsWhiteSpace()` | `bool` | True if only whitespace |

## Casing — `MarcusMedina.Fluent.Text.Core.Extensions.Casing`

| Method | Example |
|--------|---------|
| `ToPascalCase()` | `"hello world"` → `"HelloWorld"` |
| `ToCamelCase()` | `"hello world"` → `"helloWorld"` |
| `ToKebabCase()` | `"Hello World"` → `"hello-world"` |
| `ToSnakeCase()` | `"Hello World"` → `"hello_world"` |
| `ToScreamingSnakeCase()` | `"Hello World"` → `"HELLO_WORLD"` |
| `ToTitleCase()` | `"hello world"` → `"Hello World"` |
| `ToSentenceCase()` | `"hello WORLD"` → `"Hello world"` |
| `ToNameCase()` | `"marcus medina"` → `"Marcus Medina"` |
| `ToLowerCase()` | Lowercases the string (culture-aware) |
| `ToUpperCase()` | Uppercases the string (culture-aware) |
| `ToProperCase()` | Alias for `ToTitleCase()` |
| `ToAlternatingCase(startWithUpper)` | `"hello"` → `"HeLlO"` |
| `ToRandomCase()` | Randomly upper/lowercases each letter |
| `ToLeetSpeak()` | `"leet"` → `"1337"`-style substitution |

Each of the above (except `ToLeetSpeak`) also has an `...Invariant()` overload (e.g. `ToLowerCaseInvariant()`, `ToTitleCaseInvariant()`) that uses culture-invariant rules instead of the current culture.

## Pattern — `MarcusMedina.Fluent.Text.Core.Extensions.Pattern`

| Method | Description |
|--------|-------------|
| `IsLike(pattern)` | SQL LIKE matching (`%`, `_`) |
| `ContainsText(text)` | Case-insensitive contains |
| `StartsWithText(text)` | Case-insensitive starts with |
| `EndsWithText(text)` | Case-insensitive ends with |
| `In(values)` | True if string is in the list |
| `Between(a, b)` | True if alphabetically between a and b |

## Extraction — `MarcusMedina.Fluent.Text.Core.Extensions.Extraction`

| Method | Description |
|--------|-------------|
| `Left(n)` | First n characters |
| `Right(n)` | Last n characters |
| `Mid(start, length)` | Substring |
| `ExtractEmails()` | All email addresses |
| `ExtractUrls()` | All URLs |
| `ExtractPhoneNumbers()` | All phone numbers |
| `ExtractDates()` | All date strings |
| `ExtractNumbers()` | All numeric substrings |
| `ExtractHashtags()` | All `#hashtags` |
| `ExtractMentions()` | All `@mentions` |
| `ExtractBetween(start, end, includeMarkers)` | Text between two delimiters |
| `ExtractAllWords()` | All words in the string |
| `ExtractAllSentences()` | All sentences in the string |
| `ExtractWordsContaining(substring, caseSensitive)` | Words containing a substring |
| `ExtractWordsStartingWith(prefix, caseSensitive)` | Words starting with a prefix |
| `ExtractWordsEndingWith(suffix, caseSensitive)` | Words ending with a suffix |
| `ExtractWordsOfLength(length)` | Words of an exact length |

## Counting — `MarcusMedina.Fluent.Text.Core.Extensions.Counting`

| Method | Description |
|--------|-------------|
| `CountWords()` | Word count |
| `CountSentences()` | Sentence count |
| `CountLines()` | Line count |
| `CountOccurrences(s)` | Occurrences of a substring or char |
| `CountVowels(caseSensitive)` | Vowel count |
| `CountConsonants(caseSensitive)` | Consonant count |
| `CountDigits()` | Digit count |
| `CountLetters()` | Letter count |
| `CountLowercase()` | Lowercase letter count |
| `CountUppercase()` | Uppercase letter count |

## Manipulation — `MarcusMedina.Fluent.Text.Core.Extensions.Manipulation`

| Method | Description |
|--------|-------------|
| `Reverse()` | Reverse characters |
| `Truncate(n, suffix)` | Shorten with a suffix (default `...`) |
| `Mask(start, length, maskChar)` | Replace a range with a mask character |
| `RemoveWhitespace()` | Remove all whitespace |
| `CollapseWhitespace()` | Multiple spaces → single space |
| `Repeat(n)` | Repeat string n times |
| `WrapTextAt(n, breakWords)` | Word-wrap at n characters |
| `InsertAt(index, text)` | Insert text at a position |
| `Shuffle()` | Randomly shuffle the characters |
| `ShuffleWords()` | Randomly shuffle the words |
| `ShuffleSentences()` | Randomly shuffle the sentences |

## Line Endings — `MarcusMedina.Fluent.Text.Core.Extensions.LineEndings`

| Method | Description |
|--------|-------------|
| `ToUnixLineEndings()` | `\r\n` → `\n` |
| `ToWindowsLineEndings()` | `\n` → `\r\n` |
| `ToMacLineEndings()` | → classic Mac `\r` |
| `NormalizeLineEndings()` | Mixed → platform default |

## Data Format — `MarcusMedina.Fluent.Text.Core.Extensions.DataFormat`

Conversion helpers for CSV, JSON, XML, Base64, URL encoding, HTML encoding and hex.

| Method | Description |
|--------|-------------|
| `ToCsvField()` / `FromCsvField()` | Escape/unescape a single CSV field |
| `SplitCsvLine(delimiter)` | Split one CSV line into fields |
| `ToCsvLine(values, delimiter)` | Join values into one CSV line |
| `ToCsv(data, delimiter)` | `string[,]`, `List<List<string>>` or `IEnumerable<IEnumerable<string>>` → CSV text |
| `FromCsvToArray()` / `FromCsvToList()` | CSV text → `string[,]` / `List<List<string>>` |
| `ToJsonString()` / `FromJsonString()` | Escape/unescape a JSON string value |
| `IsValidJson()` | True if the string parses as JSON |
| `ToJsonArray(data)` | `string[,]`, `List<List<string>>` or `IEnumerable<IEnumerable<string>>` → JSON array text |
| `FromJsonToArray()` / `FromJsonToList()` | JSON array text → `string[,]` / `List<List<string>>` |
| `ToXmlContent()` / `FromXmlContent()` | Escape/unescape XML text content |
| `ToBase64()` / `FromBase64()` | Base64 encode/decode |
| `IsValidBase64()` | True if the string is valid Base64 |
| `ToUrlEncoded()` / `FromUrlEncoded()` | URL encode/decode |
| `ToHtmlEncoded()` / `FromHtmlEncoded()` | HTML entity encode/decode |
| `ToHex(uppercase)` / `FromHex()` | Hex encode/decode |
| `IsValidHex()` | True if the string is valid hex |

## Word Set — `MarcusMedina.Fluent.Text.Core.Extensions.WordSet`

Extension methods on `IEnumerable<string>` for comparing and ranking collections of words or tags.

| Method | Description |
|--------|-------------|
| `JaccardSimilarity(other)` | Similarity score (0.0–1.0) between two word sets |
| `MostFrequentFirst()` | Distinct values, ordered most to least frequent |
| `FrequencyScores()` | Each distinct value paired with its occurrence count |
| `PresentInAll(others)` | Values present in this collection and every other collection |
| `UniqueTo(others)` | Values present only in this collection |

## Builders — `MarcusMedina.Fluent.Text.Core.Builders`

| Type | Description |
|------|-------------|
| `FluentTextBuilder.From(value)` | Creates a builder instance wrapping `value` |
| `.Build()` | Returns the processed string |

```csharp
using MarcusMedina.Fluent.Text.Core.Builders;

var result = FluentTextBuilder.From("example").Build();
```
