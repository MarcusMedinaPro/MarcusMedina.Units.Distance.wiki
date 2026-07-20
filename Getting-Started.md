# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Units.Distance
```

**Requirements:** .NET 10.0+, C# 14.0+

## Philosophy

`Distance` is a `readonly struct` that always stores its value internally as metres. Each unit family lives in its own namespace and adds two kinds of extension methods:

- A **creation** extension on `int`/`double`, e.g. `42.Kilometers()` or `4.24.LightYears()`, which produces a `Distance`.
- A **conversion** extension on `Distance`, e.g. `distance.ToMiles()` or `distance.ToParsecs()`, which returns a plain `double`.

Because the underlying storage is always metres, distances created from completely different scales — a construction measurement in feet, a road trip in kilometres, a star's distance in light-years — can be freely combined in the same expression without manual conversion. You only need to `using` the namespace(s) for the units you actually want, covering: `Metric`, `US`, `British`, `BritishOld`, `Swedish`, `SwedishOld`, `Astronomical`, and `Microscopic`.

Arithmetic (`+`, `-`, `*`, `/`) and full comparison operators (`<`, `>`, `==`, etc.) are supported directly on `Distance` values.

## First example

```csharp
using MarcusMedina.Units.Distance.Metric;
using MarcusMedina.Units.Distance.British;
using MarcusMedina.Units.Distance.Astronomical;

// Create distances from wildly different scales
Distance commute = 12.5.Kilometers();
Distance shelf    = 6.Feet();
Distance star     = 4.24.LightYears();

// Convert to whichever unit you need to display
double commuteInMiles = commute.ToMiles();  // ≈ 7.77
double shelfInMeters  = shelf.ToMeters();   // ≈ 1.83
double starInParsecs  = star.ToParsecs();   // ≈ 1.3

// Mixing units in arithmetic is always safe —
// Distance is stored internally in meters regardless of the unit used to create it
Distance total = commute + 500.Meters();

// Comparisons work directly on Distance values
bool starIsFarther = star > commute;
```

Next: see the [[API Reference]] for the full list of supported units across all eight unit families — including astronomical and microscopic scales.
