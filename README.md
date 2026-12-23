# Plug-in battery specs (Germany and the Netherlands)

Technical data of 29 plug-in batteries for balcony solar kits and wall sockets that are, or until recently were, sold in
Germany and/or the Netherlands. One row per model, with sources, dates and known conflicts.

**File:** [`data/plug-in-battery-specs.csv`](data/plug-in-battery-specs.csv) (UTF-8, comma-separated, header row)
**Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
**Version:** 2026-12-23

The table is maintained by the editors of [balkonspeicher-rechner.de](https://balkonspeicher-rechner.de/) (German) and
[thuisbatterij-rekenen.nl](https://thuisbatterij-rekenen.nl/) (Dutch), two free calculators that estimate whether such a
battery pays off. Those sites earn money with some affiliate links; the links in this dataset are not affiliate links.

## Columns

| Column | Meaning |
|---|---|
| `slug` | stable identifier |
| `brand`, `model` | maker and model name |
| `coupling` | `ac`: charges from the house circuit, no solar input; `dc`: sits between solar modules and an external micro-inverter; `hybrid`: own inverter and solar inputs |
| `markets` | `de`, `nl`: country tables the model is listed in, space-separated |
| `capacity_kwh` | capacity of the base unit or of the set named in `remarks` |
| `capacity_basis` | `usable`: a usable figure is stated, or nominal × stated depth of discharge; `nominal`: stated as nominal, or no usable figure published; `as_listed`: we did not establish which of the two it is |
| `expandable_to_kwh` | maximum with expansion modules or further units, as listed; usually a nominal figure, also where `capacity_kwh` is usable |
| `default_grid_out_w`, `max_grid_out_w` | AC output into the house circuit: as delivered, and the maximum. Built-in or off-grid sockets can deliver more |
| `max_pv_in_w`, `mppt` | solar input power and number of trackers |
| `chemistry`, `cycles`, `warranty_years` | as stated by the maker or in a listing; cycle counts use different end-of-life limits |
| `status` | `current`, or `superseded`: our assessment that a newer model of the line exists, not always a maker statement |
| `specs_source`, `specs_as_of` | main source of the row, and the date of that source or of our check |
| `other_sources` | second source for values that the main source does not give, or gives differently |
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
- `capacity_kwh` is not directly comparable between rows. `as_listed` rows can be nominal or usable, so a difference of
  about 10% may not be real. The two sites currently show the same figures as usable capacity; this table is stricter.
- A higher `max_grid_out_w` does not mean that you may use it on a wall socket. National rules apply.

## Licence

CC BY 4.0 covers our compilation: the selection, the labels and the remarks. It does not cover the linked source
documents or the brand names, which belong to their owners.

## Corrections

Please open an issue with the model, the value and a link to the source.

## Citation

> Redaktion Balkonspeicher-Rechner / Redactie Thuisbatterij-Rekenen: Plug-in battery specs (Germany and the Netherlands), version 2026-12-23. CC BY 4.0.
