# Redakas.Enumerations

Smart enums ([Ardalis.SmartEnum](https://github.com/ardalis/SmartEnum)) for money and
measurements: enumerations with data and behavior, which a plain `enum` can't carry.

## `Currency`

| Member | |
|---|---|
| `BRL`, `USD`, `EUR` | the supported currencies |
| `Code` | the ISO 4217 code (`BRL`), the same as `Name` |
| `MinorUnits` | how many decimals an amount has: 2 for cents |
| `Symbol` | `R$`, `$`, `€` |
| `Round(amount)` | to the minor unit, halves away from zero, as receipts do |
| `Fits(amount)` | whether the amount has no more decimals than the currency allows |

Store a currency by its code (`Name`), never by `Value`, which only orders the list. Adding a
currency is a minor version.

## `MeasurementUnit`

`Piece`, `Pack`, `Kilogram`, `Gram`, `Liter`, `Milliliter`.

| Member | |
|---|---|
| `AllowsFraction` | `false` for units counted whole (pieces, packs) |
| `BaseUnit`, `ToBaseFactor` | grams for kilograms (1000), milliliters for liters; a base unit is its own |
| `IsConvertibleTo(other)` | whether both share a base unit; pieces and packs convert to nothing else |

Why a smart enum and not a plain `enum`: `Quantity` (Redakas.ValueObjects) needs each unit's
fraction rule and conversion factor, which a plain enum would scatter across `switch`es.

Copied from Cartly at `24db868` (`Core/Enumerations`). Cartly's application enumerations
(permissions, roles, list roles) stay there.
