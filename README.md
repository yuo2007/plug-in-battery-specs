# Plug-in battery specs (Germany and the Netherlands)

Technical data of 29 plug-in batteries for balcony solar kits and wall sockets that are, or until recently were, sold in
Germany and/or the Netherlands. One row per model, with sources, dates and known conflicts.

**File:** [`data/plug-in-battery-specs.csv`](data/plug-in-battery-specs.csv) (UTF-8, comma-separated, header row)
**Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
**Version:** 2026-12-25.2 (see [Changes](#changes))

The table is maintained by the editors of [balkonspeicher-rechner.de](https://balkonspeicher-rechner.de/) (German) and
[thuisbatterij-rekenen.nl](https://thuisbatterij-rekenen.nl/) (Dutch), two free calculators that estimate whether such a
battery pays off. The sites are, or are planned to be, financed by affiliate links, which are marked as advertising there.
No link in this dataset is an affiliate link, but some of the pages in `page_nl` contain one.

## Columns

| Column | Meaning |
|---|---|
| `slug` | stable identifier |
| `brand`, `model` | maker and model name |
| `coupling` | `ac`: charges from the house circuit, no solar input; `dc`: sits between solar modules and an external micro-inverter; `hybrid`: own inverter and solar inputs |
| `markets` | `de`, `nl`: country tables the model is listed in, space-separated |
| `capacity_kwh` | listed capacity of the base unit or of the set named in `remarks` |
| `capacity_basis` | what the listed figure is. `nominal`: a source calls it nominal or rated, or it equals the rated voltage times the ampere-hours in the manual; `as_listed`: the maker or listing only calls it capacity. Where `usable_kwh` is filled, use that figure for the usable part |
| `usable_kwh` | usable capacity, only where a source states it, or calculated from `capacity_kwh` and the depth of discharge or usable share that a source states |
| `expandable_to_kwh` | maximum with expansion modules or further units, as listed; usually a nominal figure |
| `default_grid_out_w`, `max_grid_out_w` | AC output into the house circuit: as delivered, and the maximum. Built-in or off-grid sockets can deliver more |
| `max_pv_in_w`, `mppt` | solar input power and number of trackers |
| `chemistry`, `cycles`, `warranty_years` | as stated by the maker or in a listing; cycle counts use different end-of-life limits |
| `status` | `current`, or `superseded`: our assessment that a newer model of the line exists, not always a maker statement |
| `specs_source`, `specs_as_of` | main source of the row, and the date of that source or of our check |
| `other_sources` | one or two further sources, space-separated, for values that the main source does not give, or gives differently |
| `remarks` | known conflicts and limits of the row |
| `page_de`, `page_nl` | page about the model on the two sites; some models share one page |

An empty cell means that the value does not apply (for example solar input of an `ac` battery) or that we have no
reliable value. It does not mean zero.

## How the data was collected

About a third of the rows rest mainly on maker datasheets and product pages. The others rest on a price comparison site
(heise Preisvergleich, 7 rows), retailer pages, trade press and consumer organisations. We did not test any device. Where
we found that sources disagree, `remarks` says so. Prices are left out on purpose, because they change within days.

## Limits

- Not a complete market overview, and not a ranking.
- `capacity_kwh` is not directly comparable between rows. `as_listed` rows without a `usable_kwh` value can be nominal
  or usable, so a difference of about 10% may not be real.
- `usable_kwh` is empty for most rows, because we found no maker page or listing that states a usable capacity or a depth
  of discharge for them. Values measured in independent tests are not entered in this column; `remarks` mentions some of
  them. Do not read `capacity_kwh` as usable there.
- A higher `max_grid_out_w` does not mean that you may use it on a wall socket. National rules apply.

## Changes

**2026-12-25.2**
- EcoFlow STREAM Pro: added `max_pv_in_w` (1500) and `warranty_years` (10). EcoFlow STREAM Ultra X: added
  `expandable_to_kwh` (23, six complete units).
- Anker Solarbank Max AC and Zendure SolarFlow 800 Plus: `remarks` now give the usable energy that an independent test
  measured. Anker Solarbank 2 E1600 Pro: added a source for the nominal capacity.
- README: clearer definitions of `capacity_basis`, `usable_kwh` and `other_sources`, and a corrected note on affiliate links.

**2026-12-25**
- New column `usable_kwh`. `capacity_kwh` now always holds the listed figure, and `capacity_basis` no longer has the value
  `usable`.
- `capacity_kwh` moved from the usable to the listed figure: AEG SolarCube Pro 6 (5.4 to 6), HomeWizard Plug-In Battery
  (2.47 to 2.688), Marstek Venus C (2.3 to 2.56). The old figures are now in `usable_kwh`.
- Jackery HomePower 2000 Ultra: `max_pv_in_w` corrected from 2800 to 2000.
- Added: warranty and cycles for EcoFlow STREAM Ultra X and Zendure SolarFlow Hyper 2000, `mppt` for STREAM Ultra X.
- More rows are labelled `nominal` instead of `as_listed`, and sources and remarks were extended.

**2026-12-23**: first version.

## Licence

CC BY 4.0 covers our compilation: the selection, the labels and the remarks. It does not cover the linked source
documents or the brand names, which belong to their owners.

## Corrections

Please open an issue with the model, the value and a link to the source.

## Citation

> Redaktion Balkonspeicher-Rechner / Redactie Thuisbatterij-Rekenen: Plug-in battery specs (Germany and the Netherlands), version 2026-12-25.2. CC BY 4.0.
