# Advanced Usage

## Round-tripping tabular data through CSV and JSON

`DataFormat` isn't just single-field escaping — `ToCsv`/`FromCsvToArray` and `ToJsonArray`/`FromJsonToArray` convert a whole 2D table, with three overloads each (`string[,]`, `List<List<string>>`, `IEnumerable<IEnumerable<string>>`):

```csharp
using MarcusMedina.Fluent.Text.Core.Extensions.DataFormat;

string[,] table = { { "Name", "Age" }, { "Alice", "30" } };
string csv = table.ToCsv();                 // "Name,Age\r\nAlice,30"
string[,] roundTrip = csv.FromCsvToArray();

string json = table.ToJsonArray();          // [["Name","Age"],["Alice","30"]]
List<List<string>> asJson = json.FromJsonToList();
```

## Extracting delimited text

`ExtractBetween(start, end, includeMarkers)` in `Extraction` pulls every occurrence between a pair of markers, not just the first:

```csharp
using MarcusMedina.Fluent.Text.Core.Extensions.Extraction;

"Hello [world] and [universe]!".ExtractBetween("[", "]");
// ["world", "universe"]
"Hello [world] and [universe]!".ExtractBetween("[", "]", includeMarkers: true);
// ["[world]", "[universe]"]
```

## Comparing more than two word sets

`WordSet` extensions work on `IEnumerable<string>` — useful for tag lists or keyword sets. `PresentInAll` and `UniqueTo` both accept a variable number of comparison sets via `params`:

```csharp
using MarcusMedina.Fluent.Text.Core.Extensions.WordSet;

var postA = new[] { "csharp", "dotnet", "fluent" };
var postB = new[] { "csharp", "linq" };
var postC = new[] { "csharp", "dotnet" };

postA.PresentInAll(postB, postC);   // ["csharp"] — in postA and every other set
postA.UniqueTo(postB, postC);       // ["fluent"] — only in postA
postA.JaccardSimilarity(postB);     // set-overlap score, 0.0–1.0
```

`MostFrequentFirst()` and `FrequencyScores()` are single-collection helpers — they rank a word list (e.g. extracted hashtags) by how often each distinct value repeats, no comparison set needed.

## Word-boundary extraction and filtering

Beyond `ExtractAllWords()`, `Extraction` has filtered variants for scanning text without writing your own LINQ query: `ExtractWordsContaining`, `ExtractWordsStartingWith`, `ExtractWordsEndingWith`, and `ExtractWordsOfLength` — each takes `caseSensitive` where relevant.

## Word-wrapping and masking

`Manipulation.WrapTextAt(maxLength, breakWords = true)` wraps text at a column width; set `breakWords: false` to only break on existing word boundaries instead of mid-word. `Mask(start, length, maskChar = '*')` replaces a specific character range — handy for redacting part of a string (e.g. showing only the last 4 digits of a value) without hand-rolling substring math:

```csharp
"4111111111111111".Mask(0, 12);   // "************1111"
```

## The builder is intentionally minimal — for now

`FluentTextBuilder.From(value).Build()` currently just wraps a string and returns it unchanged — there are no chained transformation methods on it yet. If you're looking for chainable string operations today, call the extension methods directly on the string (`value.ToPascalCase().Truncate(20)`); the builder is a placeholder entry point rather than a working pipeline as of this writing.
