# Hosken slide filenames

Every slide gets one filename, built from the numbers and letters printed in Franziska Porges Hosken's lists:

```text
LIST_STATE_CITY_EDIFICE_VIEW.tif
```

For example, `1_4_1_1_a.tif` is List 1, state 4 (California), city 1 (Los Angeles), edifice 1 (Baldwin Hills), view a (community center).

Rules 1–10 cover all ten scanned lists: Lists 1 to 9 and the List 8 supplement. A few printed pages are missing from the scans; see [Missing pages](#missing-pages).

## Quick reference

| Situation | Rule | Example |
| --- | --- | --- |
| US state | Printed state number | `1_4_1_1_a.tif` |
| Country with a printed code | The printed code, as is | `2_AU_1_1_a.tif` |
| Country with no printed code | ISO three-letter code | `8_MEX_1_1_a.tif` |
| Region between country and city | Region and city numbers, joined by a hyphen | `8_MEX_8-1_2_a.tif` |
| Buildings grouped under one entry | Group and building numbers, joined by a hyphen | `8_VEN_1_1-1_a.tif` |
| More than 26 views | `aa`, `bb`, `cc` after `z` | `8_30_2_5_vv.tif` |
| A number isn't printed | `0` in its place | `8_GR_16_0_a.tif` |
| No lettered views | `0` as the view | `2_SW_4_3_0.tif` |
| A slide inserted after `i`, printed `ii` | `ii` | `7_11_1_40_ii.tif` |

## Rules

### 1. Five parts, always in the same order

- There are always exactly five parts, separated by underscores, then `.tif`.
- A hyphen only ever appears inside the city or edifice part (rules [5](#5-city) and [6](#6-edifice)).
- There are no spaces. Country codes are capitals; view letters are lowercase.
- Numbers have no leading zeros: `1`, not `01`.

### 2. Use what is printed

Copy the printed numbers and letters, even where the list skips some. Never renumber to close a gap. For example, Holyoke Center in List 8 has no view x, so it goes from `8_19_2_21_w.tif` to `8_19_2_21_y.tif`.

Correct a number or letter only when the scan was misread, after checking the page image.

### 3. List

The number of the printed list, 1 to 9.

The List 8 supplement (Montreal and Expo 67) has no number of its own, so it uses `8`. Its Montreal entries start at 6, and List 8 stops at 5, so the two never share a filename: `8_CA_2_6-1_a.tif`.

### 4. State or country

**US states** use the number printed beside the state, such as `4` for California or `30` for New York.

**Countries** use the code printed beside the name, such as `AU` for Austria.

**Countries with no printed code** use the ISO 3166-1 three-letter code: `MEX`, `VEN`, `TTO`, `GRD` and `VIR` in List 8, and `BEL` for Belgium in List 6.

**One exception:** List 9 prints `FI` for both Finland and Fiji. Finland keeps `FI`, and Fiji uses its ISO code, `FJI`.

The printed codes are Hosken's own, not a standard, and some mean a different country elsewhere. `AU` is Austria here, but Australia in ISO. `DE` is Denmark, not Germany (`GE`). The Netherlands is `HO` (Holland) in List 4 and `NE` in List 9, and Belgium is `BE` in Lists 4 and 9 but has no code in List 6. For the standard code, use the `COUNTRY_CODE` column in the CSV, which always holds the ISO three-letter code (`USA` for US states).

| In the filename | Country | COUNTRY_CODE | Lists |
| --- | --- | --- | --- |
| `AU` | Austria | `AUT` | 2, 4, 8, 9 |
| `AUS` | Australia | `AUS` | 9 |
| `BE` | Belgium | `BEL` | 4, 9 |
| `BEL` | Belgium | `BEL` | 6 |
| `BER` | Bermuda | `BMU` | 9 |
| `CA` | Canada | `CAN` | 8, 8 supplement |
| `CZ` | Czechoslovakia | `CSK` | 2, 9 |
| `DE` | Denmark | `DNK` | 4, 6, 9 |
| `EN` | England | `GBR` | 2, 4, 5, 6, 7, 9 |
| `FI` | Finland | `FIN` | 8, 9 |
| `FJI` (printed `FI`) | Fiji | `FJI` | 9 |
| `FR` | France | `FRA` | 2, 4, 7, 8 |
| `GE` | Germany | `DEU` | 4, 5, 6, 8, 9 |
| `GR` | Greece | `GRC` | 6, 8, 9 |
| `GRD` | Grenada | `GRD` | 8 |
| `HO` | Holland | `NLD` | 4 |
| `IT` | Italy | `ITA` | 5, 6, 7, 8, 9 |
| `JU` | Jugoslavia | `YUG` | 8 |
| `MEX` | Mexico | `MEX` | 8 |
| `MO` | Morocco | `MAR` | 8 |
| `NE` | Netherlands | `NLD` | 9 |
| `NO` | Norway | `NOR` | 4, 8, 9 |
| `NZ` | New Zealand | `NZL` | 9 |
| `PR` | Puerto Rico | `PRI` | 7 |
| `SC` | Scotland | `GBR` | 5, 9 |
| `SP` | Spain | `ESP` | 7 |
| `SW` | Switzerland | `CHE` | 2, 4, 5, 7, 8 |
| `SWE` | Sweden | `SWE` | 4, 9 |
| `TTO` | Trinidad | `TTO` | 8 |
| `TU` | Turkey | `TUR` | 8 |
| `VEN` | Venezuela | `VEN` | 8 |
| `VIR` | St. Thomas, Virgin Islands | `VIR` | 8 |

`CSK` and `YUG` are retired ISO codes, kept because those countries no longer exist.

`TAC` (The Architects Collaborative) isn't a country. List 8 prints it as its own heading for a model of the University of Baghdad, so it takes the state position, with no `COUNTRY_CODE`: `8_TAC_0_0_a.tif`.

`EX` in List 7 is likewise not a country but an exhibit, "Formgivers at Midcentury", at the Boston Museum of Fine Arts. It is handled the same way: city `0`, then the printed model numbers, with no `COUNTRY_CODE`: `7_EX_0_1_a.tif`.

### 5. City

The number printed beside the city. It doesn't have to be a real city: "Shasta Dam" and "St. Moritz Area" count.

When a region sits between the country and the city, join the two numbers with a hyphen, region first. In the CSV, `CITY` shows both names.

| Printed | CITY | City part | Example |
| --- | --- | --- | --- |
| Mexico > 8. Yucatan > 1. Uxmal | Yucatan: Uxmal | `8-1` | `8_MEX_8-1_2_a.tif` |
| Germany > 1. Bavaria > 6. Munich | Bavaria: Munich | `1-6` | `8_GE_1-6_1_a.tif` |

Without the region number, Uxmal and Mexico City would both be city 1 of Mexico.

### 6. Edifice

The number printed beside the building or subject.

When buildings are numbered inside a numbered group, join the two numbers with a hyphen, group first. In the CSV, `EDIFICE` shows both names.

| Printed | Edifice part | Example |
| --- | --- | --- |
| 1. University of Venezuela > 1. Baseball and Tennis Stadiums | `1-1` | `8_VEN_1_1-1_a.tif` |
| 36. University of Southern California > 1. Olin Hall of Engineering | `36-1` | `8_4_1_36-1_a.tif` |
| 1. Town of Rhodes > 1. Harbor | `1-1` | `8_GR_15_1-1_a.tif` |
| 8. Brussels World Fair > 1. U.S. Pavilion | `8-1` | `6_BEL_1_8-1_a.tif` |
| 3. New Housing Projects of Berlin > 1. Gropiusstadt | `3-1` | `9_GE_4_3-1_a.tif` |
| 54. Lincoln Center > 1. Opera | `54-1` | `9_30_1_54-1_a.tif` |
| 6. Expo 67 > 1. Habitat | `6-1` | `8_CA_2_6-1_a.tif` |

Category codes such as (H), (S), (O), (C) and TVA never go in the filename. They are in the `category` column.

### 7. View

The printed letter, in lowercase. After `z`, the lists double the letters: `aa`, `bb`, `cc`. The longest run ends at `vv`: `8_30_2_5_vv.tif`.

One slide is printed `ii`, squeezed in between `i` and `j` of the Barrington summerhouse in List 7. It keeps `ii`, and `j` onwards keep their printed letters: `7_11_1_40_i.tif`, `7_11_1_40_ii.tif`, `7_11_1_40_j.tif`. Under the `aa`, `bb` scheme `ii` would mean the 35th view, but this building has only 17, so it can't clash.

### 8. Use 0 where nothing is printed

| What's missing | Example | Subject |
| --- | --- | --- |
| Edifice: views are listed straight under the city | `8_GR_16_0_a.tif` | Patmos |
| Edifice: the building has no number | `1_40_5_0_a.tif` | Pickwick dam |
| City and edifice | `8_TAC_0_0_a.tif` | University of Baghdad model |
| View: the entry has no lettered views | `2_SW_4_3_0.tif` | Reformation Monument, Geneva |

Eight slides have `0` as the view: `2_SW_4_3_0.tif`, `4_SW_11_1_0.tif`, `4_SW_11_2_0.tif`, `4_SW_11_3_0.tif`, `6_IT_7_1_0.tif`, `7_IT_11_1_0.tif`, `8_AU_4_11_0.tif` and `8_AU_7_2_0.tif`. `8_AU_7_2_0.tif` is provisional, because the page that may list its views is hidden in the scan.

When two unnumbered buildings would both get `0` in the same city, number them instead, to keep filenames unique. List 6 prints two Waltham buildings with no number, straight after building 7, so they are `8` (Brandeis Music Center, `6_19_11_8_a.tif`) and `9` (Northeast Elementary School, `6_19_11_9_a.tif`). List 7 carries Waltham on at 10, so these numbers don't clash.

### 9. Entries that point to another list

A note such as "For a–f, see List #1" gets no filename here, because those slides belong to the other list. The remaining views keep their printed letters, so a building can start at `g`.

### 10. Mistakes in the original

- **A slide typed twice,** word for word, gets one filename. East Kilbride in List 9 prints view g twice, so it has one `9_SC_3_1_g.tif`.
- **Letters that skip** are kept as printed ([rule 2](#2-use-what-is-printed)). For example, Carbrain Village in List 9 goes from `h` to `k`.
- **Letters printed out of order** are kept. Hradcin Palace in List 9 prints `k` before `j`, and both keep their letters.

## Missing pages

These printed pages are missing from the scans, or hidden under another sheet. Their slides have no filename yet, and need a rescan:

| List | Printed pages | What's missing |
| --- | --- | --- |
| 4 | 7 | Oslo City Hall from view j, to Oslo 7 |
| 7 | 14 and 15 | Rome 32 from view g, Florence, Pisa and the start of Venice (only Venice 2, views f–j, shows) |
| 8 | 16, 17, 48 and 49 | Mostly covered by other sheets in the scan |

## Checking a filename

Every filename is in the `identifier` column of its list's CSV, and each one is unique. This pattern matches all of them:

```text
^\d+_(\d+|[A-Z]{2,3})_\d+(-\d+)?_\d+(-\d+)?_([a-z]{1,2}|0)\.tif$
```

| List | CSV | Slides |
| --- | --- | ---: |
| 1 | Hosken List 01.csv | 520 |
| 2 | Hosken List 02.csv | 728 |
| 3 | Hosken List 03.csv | 925 |
| 4 | Hosken List 04.csv | 346 |
| 5 | Hosken List 05.csv | 367 |
| 6 | Hosken List 06.csv | 533 |
| 7 | Hosken List 07.csv | 1,216 |
| 8 | Hosken List 08.csv | 3,510 |
| 8 supplement | Hosken List 08 Supplement 01.csv | 198 |
| 9 | Hosken List 09.csv | 1,392 |
| **Total** | | **9,735** |

The CSVs are made by `hosken_list_to_csv.py`. Corrections to misread text go in that list's `fixes_listNN.csv`, not in the CSV, which is overwritten on each run:

```bash
python3 hosken_list_to_csv.py "Hosken List 08.pdf" --list 8 --fixes fixes_list08.csv -o "Hosken List 08.csv"
```

The supplement uses list number 8 and its own fixes file:

```bash
python3 hosken_list_to_csv.py "Hosken List 08 Supplement 01.pdf" --list 8 --fixes fixes_list08supp01.csv -o "Hosken List 08 Supplement 01.csv"
```

Besides `find,replace[,page]` rows, a fixes file can hold:

- `@text,pdf` or `@text,tesseract,PAGE`: which OCR text to read, for the whole list or one page.
- `@noview`, put into the text by a replacement: a slide with no lettered views (view `0`).
- `@end`, put into the text by a replacement: stop reading, for example before the back cover.
- `@spread,3R 4L 5R …`: the scan is a folded booklet with two printed pages per sheet. List the sheet halves in reading order (List 6 uses this).
