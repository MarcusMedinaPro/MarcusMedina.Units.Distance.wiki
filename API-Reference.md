# API Reference

Every unit below exposes two extension methods: a **creation** method on `int`/`double` (e.g. `Kilometers()`) and a **conversion** method on `Distance` (e.g. `ToKilometers()`). `Distance` always stores its value internally in metres, so any unit — from Ångström to gigaparsec — can be freely mixed with any other.

## `Distance` struct

`MarcusMedina.Units.Distance.Distance` — `readonly struct`, base unit **metres** (`Meters` property). Implements `IComparable<Distance>`, `IEquatable<Distance>`, and operators `+`, `-`, `*` (by `double`), `/` (by `double` or by another `Distance`), plus `==`, `!=`, `<`, `>`, `<=`, `>=`.

## `MarcusMedina.Units.Distance.Metric`

SI-standard units, metres as base.

| Unit | Create | Convert |
|---|---|---|
| Nanometre | `Nanometers()` | `ToNanometers()` |
| Micrometre | `Micrometers()` | `ToMicrometers()` |
| Millimetre | `Millimeters()` | `ToMillimeters()` |
| Centimetre | `Centimeters()` | `ToCentimeters()` |
| Decimetre | `Decimeters()` | `ToDecimeters()` |
| Metre | `Meters()` | `ToMeters()` |
| Decametre | `Decameters()` | `ToDecameters()` |
| Hectometre | `Hectometers()` | `ToHectometers()` |
| Kilometre | `Kilometers()` | `ToKilometers()` |
| Myriametre (10,000 m) | `Myriameters()` | `ToMyriameters()` |

## `MarcusMedina.Units.Distance.US`

US customary survey units. The US survey foot (1200/3937 m) differs very slightly from the international foot used in `British`.

| Unit | Create | Convert |
|---|---|---|
| US survey foot (≈0.3048006 m) | `SurveyFeet()` | `ToSurveyFeet()` |
| US survey mile (5280 survey feet) | `SurveyMiles()` | `ToSurveyMiles()` |
| US rod (16.5 survey feet) | `UsRods()` | `ToUsRods()` |
| US chain (66 survey feet) | `UsChains()` | `ToUsChains()` |

## `MarcusMedina.Units.Distance.British`

Modern British imperial units.

| Unit | Create | Convert |
|---|---|---|
| Inch (0.0254 m) | `Inches()` | `ToInches()` |
| Foot (0.3048 m) | `Feet()` | `ToFeet()` |
| Yard (0.9144 m) | `Yards()` | `ToYards()` |
| Mile (1609.344 m) | `Miles()` | `ToMiles()` |
| Nautical mile (1852 m) | `NauticalMiles()` | `ToNauticalMiles()` |

## `MarcusMedina.Units.Distance.BritishOld`

Historical English/British land-measurement units.

| Unit | Create | Convert |
|---|---|---|
| Link (0.201168 m) | `Links()` | `ToLinks()` |
| Rod (25 links) | `Rods()` | `ToRods()` |
| Chain (4 rods / 100 links) | `Chains()` | `ToChains()` |
| Furlong (10 chains) | `Furlongs()` | `ToFurlongs()` |
| League (3 miles) | `Leagues()` | `ToLeagues()` |
| Fathom (6 feet) | `Fathoms()` | `ToFathoms()` |
| Cable (1/10 nautical mile) | `Cables()` | `ToCables()` |

## `MarcusMedina.Units.Distance.Swedish`

Modern Swedish unit. Sweden has used SI (metres) since 1889, but "mil" is still common in everyday speech.

| Unit | Create | Convert |
|---|---|---|
| Mil (10,000 m, modern definition) | `Mil()` | `ToMil()` |

## `MarcusMedina.Units.Distance.SwedishOld`

Historical Swedish units, pre-1889, based on the Rhineland foot.

| Unit | Create | Convert |
|---|---|---|
| Tum (1/12 fot, ≈0.02615 m) | `Tum()` | `ToTum()` |
| Fot (Rhineland foot, ≈0.31385 m) | `Fot()` | `ToFot()` |
| Kvart (1/2 fot) | `Kvart()` | `ToKvart()` |
| Aln (2 fot) | `Alnar()` | `ToAlnar()` |
| Famn (3 alnar) | `Famnar()` | `ToFamnar()` |
| Ref (1/4 old mil, 2672 m) | `Ref()` | `ToRef()` |
| Old Swedish mil (10,688 m, pre-1889) | `SwedishMiles()` | `ToSwedishMiles()` |

## `MarcusMedina.Units.Distance.Astronomical`

Astronomical distance units.

| Unit | Create | Convert |
|---|---|---|
| Light-second | `LightSeconds()` | `ToLightSeconds()` |
| Light-minute | `LightMinutes()` | `ToLightMinutes()` |
| Light-hour | `LightHours()` | `ToLightHours()` |
| Light-day | `LightDays()` | `ToLightDays()` |
| Light-year | `LightYears()` | `ToLightYears()` |
| Astronomical unit (AU) | `AstronomicalUnits()` | `ToAstronomicalUnits()` |
| Parsec | `Parsecs()` | `ToParsecs()` |
| Kiloparsec | `Kiloparsecs()` | `ToKiloparsecs()` |
| Megaparsec | `Megaparsecs()` | `ToMegaparsecs()` |
| Gigaparsec | `Gigaparsecs()` | `ToGigaparsecs()` |

There is also `ToKesselRun()` — a `Distance` extension that always throws `InvalidOperationException`, with a message explaining that a parsec is a unit of distance, not time. A small in-joke, not a real conversion.

## `MarcusMedina.Units.Distance.Microscopic`

Microscopic and subatomic distance units.

| Unit | Create | Convert |
|---|---|---|
| Ångström | `Angstroms()` | `ToAngstroms()` |
| Picometre | `Picometers()` | `ToPicometers()` |
| Femtometre | `Femtometers()` | `ToFemtometers()` |
| Attometre | `Attometers()` | `ToAttometers()` |
| Bohr radius (a₀) | `BohrRadii()` | `ToBohrRadii()` |
| Planck length | `PlanckLengths()` | `ToPlanckLengths()` |
