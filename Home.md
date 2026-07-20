# MarcusMedina.Units.Distance

Fluent distance unit conversion for .NET 10+ — metric, US customary, British imperial (current and historical), historical Swedish, astronomical, and microscopic units, all through one strongly-typed `Distance` struct.

```bash
dotnet add package MarcusMedina.Units.Distance
```

## Why this exists

> This one wasn't born from teaching — it fascinated me on its own. It started with something mundane: working out how far you'd driven, and realising the answer depends on which country you're reporting to, since not everyone agrees on units or rounding. That's what got the whole thing started. From there it grew into astronomical and microscopic units too — parsecs and Bohr radii have nothing to do with a commute, but once I was building unit families properly I couldn't stop at just the practical ones. I wanted every conversion broken into the same small, explicit steps, whether you're measuring a construction site or the distance to a star.

## Who this is for

- **New to C#?** A concrete, readable example of extension methods and a value-type struct doing real work — `4.24.LightYears().ToParsecs()` reads like plain English.
- **Professional?** Zero dependencies, strongly-typed, fully tested across metric, imperial, astronomical, and microscopic scales. Skip hand-rolling the conversion factors.

## Pages
- [[Getting Started]]
- [[API Reference]]

## Quick Example

```csharp
using MarcusMedina.Units.Distance.Metric;
using MarcusMedina.Units.Distance.Astronomical;
using MarcusMedina.Units.Distance.SwedishOld;

// Create a Distance from any supported unit
Distance trip = 42.Kilometers();
Distance star = 4.24.LightYears();

// Convert to whatever unit you need
double miles   = trip.ToMiles();     // ≈ 26.1
double parsecs = star.ToParsecs();   // ≈ 1.3

// Historical Swedish units work the same way
Distance oldMap = 10.Alnar();

// Arithmetic works directly on Distance values
Distance total = trip + 1.SwedishMiles();

// Comparisons
bool farther = star > trip;
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Units.Distance/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Units.Distance)
