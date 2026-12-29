# Turbolift open data

Three small, open strength training datasets from the people who make [Turbolift](https://getturbolift.com/), a local-first strength training log.

| Dataset                    | Files                                           | Rows                             | License   |
| -------------------------- | ----------------------------------------------- | -------------------------------- | --------- |
| Lifter Exercise Vocabulary | `data/lifter-exercise-vocabulary-v1.{json,csv}` | 295 exercises (7 of them cardio) | CC BY 4.0 |
| Workout App Price Index    | `data/workout-app-price-index-2027.{json,csv}`  | 35 apps, US prices               | CC BY 4.0 |
| Raw Strength Standards     | `data/strength-standards.json`                  | 54 cells, squat, bench, deadlift | CC0 1.0   |

**No user data.** None of these contains, or was made from, a Turbolift user's workouts. Turbolift keeps no server copy of workout logs. Raw Strength Standards is counted from public meet results and names no lifter.

## Live versions and API

- **Workout App Price Index 2027 (web table):** https://getturbolift.com/workout-app-prices-2027
- **Strength Standards calculator:** https://getturbolift.com/strength-standards/
- **Remote MCP server (read-only, no auth):** https://getturbolift.com/mcp/ ([setup guide and tool docs](https://github.com/TommyTurboTech/turbolift-mcp))

## Lifter Exercise Vocabulary

What lifters call their exercises, matched to one canonical name each. "Incline db", "inclines" and "incline dumbbell press" are one lift. Use it to clean up a training log, match names between apps, or give a search box the words people type.

| Column              | Type    | Meaning                                                                                                                                                                                |
| ------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                | text    | Stable slug, such as `romanian-deadlift`                                                                                                                                               |
| `name`              | text    | Display name                                                                                                                                                                           |
| `aliases`           | list    | Words lifters use for it, abbreviations included                                                                                                                                       |
| `pattern`           | text    | Movement pattern: `horizontal_push`, `vertical_push`, `horizontal_pull`, `vertical_pull`, `squat`, `hinge`, `lunge`, `isolation_upper`, `isolation_lower`, `core`, `carry` or `cardio` |
| `equipment`         | text    | `barbell`, `dumbbell`, `machine`, `cable`, `bodyweight`, `kettlebell`, `band` or `other`                                                                                               |
| `timed`             | boolean | A hold, logged in seconds                                                                                                                                                              |
| `bodyweight`        | boolean | The logged weight is added to, or taken off, body weight                                                                                                                               |
| `assisted`          | boolean | The logged weight is help, so less is heavier work                                                                                                                                     |
| `per_hand`          | boolean | Lifters quote the weight of one dumbbell                                                                                                                                               |
| `primary_muscles`   | list    | Prime movers                                                                                                                                                                           |
| `secondary_muscles` | list    | Assisting muscles                                                                                                                                                                      |
| `body_part_credits` | map     | Sets to count per body part for one working set                                                                                                                                        |

`body_part_credits` is the Turbolift counting convention: 1.0 when a prime mover belongs to the body part, 0.5 when only an assisting muscle does, and nothing for cardio. It is a way to count sets. It is not a measurement of muscle activity and not a prescription. The JSON file lists which muscles make up each body part.

### Sources and what the license covers

Muscle target and synergist assignments refer to the [ExRx.net exercise directory](https://exrx.net/Lists/Directory). ExRx.net is not affiliated with this dataset and has not reviewed or endorsed it. For how a lift is performed, go to ExRx.net itself. A few assignments also follow published muscle activity studies: Schanke and colleagues (2012) and Porcari and colleagues (2018), both sponsored by the American Council on Exercise, and Contreras and colleagues (2015).

AuraLogic Inc. licenses only its own exercise alias table, schema and classification under CC BY 4.0. Nothing here licenses ExRx.net content.

## Workout App Price Index 2027

US prices, free plan limits and account rules for 35 lifting apps. Every row was read from the vendor's own site or its own App Store or Google Play listing. Apps whose prices could not be confirmed that way were left out. The [web version](https://getturbolift.com/workout-app-prices-2027) shows the same rows.

| Column             | Type   | Meaning                                                     |
| ------------------ | ------ | ----------------------------------------------------------- |
| `name`             | text   | App name                                                    |
| `platforms`        | text   | Where it runs                                               |
| `free_plan`        | text   | `free`, `trial` or `none`                                   |
| `free_limit`       | text   | What the free plan or trial includes                        |
| `monthly_usd_low`  | number | Lowest monthly price seen                                   |
| `monthly_usd_high` | number | Highest monthly price seen, the same when there is one      |
| `yearly_usd`       | number | Yearly plan                                                 |
| `lifetime_usd`     | number | One-time purchase                                           |
| `account_required` | text   | `Required`, `Not required` or `For sync`                    |
| `source_url`       | text   | The page the row was read from                              |
| `source_type`      | text   | `Vendor site`, `App Store listing` or `Google Play listing` |
| `checked_date`     | date   | The day it was read                                         |

An empty value means the source lists no such plan, or gives no figure we could confirm. A price of 0 means the app is free. Prices change, so check `source_url` before relying on one.

**Disclosure.** Turbolift is made by AuraLogic Inc., the publisher of this index. Its row shows the standard yearly rate of $49.99. A Founding rate of $34.99 a year, recurring while active, is also offered. App names and trademarks belong to their owners, who are not affiliated with this dataset.

## Raw Strength Standards

Novice, Intermediate, Advanced and Elite one-rep maxes for the squat, bench press and deadlift, by body weight range. Each level is a share of the median (`p50Kg`) lifter in that range: 0.55, 0.75, 0.95 and 1.2, rounded to 0.5 kg. Try it interactively at [getturbolift.com/strength-standards](https://getturbolift.com/strength-standards/).

| Column                                                | Type   | Meaning                                                                       |
| ----------------------------------------------------- | ------ | ----------------------------------------------------------------------------- |
| `table`                                               | text   | `men` or `women`                                                              |
| `lift`                                                | text   | `squat`, `bench` or `deadlift`                                                |
| `maxKg`                                               | number | Top of the body weight range in kg. Null is the open range above the last one |
| `n`                                                   | number | Lifters counted                                                               |
| `p50Kg`                                               | number | Their median best, in kg                                                      |
| `noviceKg`, `intermediateKg`, `advancedKg`, `eliteKg` | number | The four levels, in kg                                                        |

This dataset uses data from the [OpenPowerlifting project](https://www.openpowerlifting.org), which is public domain (CC0 1.0). You may download a copy of the data at [data.openpowerlifting.org](https://data.openpowerlifting.org). OpenPowerlifting is not affiliated with this dataset and has not reviewed or endorsed it.

It counts raw, drug-tested, full power results from lifters aged 18 to 65, and those with no age listed. Each lifter counts once per lift, at their best. People who enter meets are stronger than most people who lift, so read a level as a reference point, not as coaching advice. The snapshot date and the archive's SHA-256 are in the file.

## CSV format

UTF-8, one header row, RFC 4180 quoting, LF line endings. Lists are separated by `|`. Credits are written `chest:1|arms:0.5`. Null is an empty cell.

## License and credit

The Lifter Exercise Vocabulary and the Workout App Price Index are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). The full text is in [`LICENSE`](LICENSE) and the scope note in [`data/LICENSE-CC-BY-4.0.txt`](data/LICENSE-CC-BY-4.0.txt). The license does not cover Raw Strength Standards, which is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Suggested credit:

> AuraLogic Inc. (Turbolift). Lifter Exercise Vocabulary, version 1.0.0. CC BY 4.0. https://getturbolift.com/

> AuraLogic Inc. (Turbolift). Workout App Price Index 2027. CC BY 4.0. https://getturbolift.com/workout-app-prices-2027

## Updates

The files are generated by the Turbolift build from the same sources that power the live pages, so the same input gives the same bytes. Please do not edit the data files by hand; open an issue if you spot a wrong price or a missing alias.

Questions: hello@getturbolift.com
