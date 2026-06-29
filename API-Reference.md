# API Reference

All methods are extension methods on `string`.

## Validation — `MarcusMedina.Fluent.Text.Validation`

| Method | Returns | Description |
|--------|---------|-------------|
| `IsEmpty()` | `bool` | True if `string.Empty` |
| `IsNullOrEmpty()` | `bool` | True if null or empty |
| `IsNullOrWhiteSpace()` | `bool` | True if null, empty or whitespace |
| `IsWhiteSpace()` | `bool` | True if only whitespace |

## Casing — `MarcusMedina.Fluent.Text.Casing`

| Method | Example |
|--------|---------|
| `ToPascalCase()` | `"hello world"` → `"HelloWorld"` |
| `ToCamelCase()` | `"hello world"` → `"helloWorld"` |
| `ToKebabCase()` | `"Hello World"` → `"hello-world"` |
| `ToSnakeCase()` | `"Hello World"` → `"hello_world"` |
| `ToTitleCase()` | `"hello world"` → `"Hello World"` |
| `ToSentenceCase()` | `"hello WORLD"` → `"Hello world"` |
| `ToNameCase()` | `"marcus medina"` → `"Marcus Medina"` |

## Pattern — `MarcusMedina.Fluent.Text.Pattern`

| Method | Description |
|--------|-------------|
| `IsLike(pattern)` | SQL LIKE matching (`%`, `_`) |
| `ContainsText(text)` | Case-insensitive contains |
| `StartsWithText(text)` | Case-insensitive starts with |
| `EndsWithText(text)` | Case-insensitive ends with |
| `In(values)` | True if string is in the list |
| `Between(a, b)` | True if alphabetically between a and b |

## Extraction — `MarcusMedina.Fluent.Text.Extraction`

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
| `ExtractBetween(a, b)` | Text between two delimiters |

## Counting — `MarcusMedina.Fluent.Text.Counting`

| Method | Description |
|--------|-------------|
| `CountWords()` | Word count |
| `CountSentences()` | Sentence count |
| `CountLines()` | Line count |
| `CountOccurrences(s)` | Occurrences of substring |
| `CountVowels()` | Vowel count |
| `CountDigits()` | Digit count |

## Manipulation — `MarcusMedina.Fluent.Text.Manipulation`

| Method | Description |
|--------|-------------|
| `Reverse()` | Reverse characters |
| `Truncate(n)` | Shorten with `…` |
| `Mask(char)` | Replace with mask character |
| `RemoveWhitespace()` | Remove all whitespace |
| `CollapseWhitespace()` | Multiple spaces → single space |
| `Repeat(n)` | Repeat string n times |
| `WrapTextAt(n)` | Word-wrap at n characters |

## Line Endings — `MarcusMedina.Fluent.Text.LineEndings`

| Method | Description |
|--------|-------------|
| `ToUnixLineEndings()` | `\r\n` → `\n` |
| `ToWindowsLineEndings()` | `\n` → `\r\n` |
| `NormalizeLineEndings()` | Mixed → platform default |
