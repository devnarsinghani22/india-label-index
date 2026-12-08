# India Label Index 2026

What 3,798 Indian food labels say about sugar and salt. By [Dev Narsinghani](https://devnarsinghani22.github.io/).

Full write-up with charts: **https://devnarsinghani22.github.io/india-label-index/**

## Findings

From 3,798 Indian packaged foods with an ingredient list (plain staples like atta, rice, dal, oil, spices, tea and coffee left out):

- **6 in 10** list an added sugar (60%).
- **4 in 10** have a sugar in the first 3 ingredients (42%).
- **2 in 10** list sugar under 2 or more names (19%). For biscuits it is **7 in 10**.
- **2 in 3** are ultra-processed (NOVA group 4, 68%).
- Instant noodles and pasta have a median of **2.5 g of salt in 100 g**, half of the 5 g a day WHO sets for adults.

### Warning labels

- **FSSAI's proposed limits** (ICMR-NIN 2024, as cited to the Supreme Court, 28 Aug 2026), 664 foods with full nutrition: **73%** would carry a warning under FSSAI's current plan (any 1 of added sugar, added fat, salt high; affidavit of 23 Sep 2026), against **42%** under the 2-or-more plan it dropped. Soft drinks: 75% are high in added sugar, but only 3% would have been warned under the dropped plan. [Page](https://devnarsinghani22.github.io/india-label-index/fssai-warning-labels/), `fssai.py`, [`out/fssai.json`](out/fssai.json). Corrected 11 November 2026: On Open Food Facts, volunteers had typed some foods' added sugar as 0 g or too low, while the pack's nutrition photo prints more. I read those photos by eye and fixed 27 values. I also dropped 1 record whose nutrition photo shows no food pack, which is why 665 foods became 664. All foods under FSSAI's current plan: 71% of 665 foods tested before, 73% of 664 foods tested now. The 2-nutrient plan FSSAI dropped: 41% before, 42% now. The values are in `photo_fixes.csv` (`python -I fssai.py --photo-fixes photo_fixes.csv`).
- **Chile's 2019 limits**, 687 foods: 69% would carry at least one warning. [Page](https://devnarsinghani22.github.io/india-label-index/warning-labels/), `warnings.py`, [`out/warnings.json`](out/warnings.json).

### Which fat is in the pack (6 Oct 2026)

- Of **2,015** Indian packaged foods whose ingredient list names a fat or oil (staples left out), **52%** name palm oil (palm oil, palm fruit oil, palmolein, palm kernel or palm fat). Instant noodles **90%** (109 lists), biscuits **82%** (354), chips **77%** (164), namkeen **66%** (99). **15%** list a hydrogenated, interesterified or shortening fat (chocolate 36%, biscuits 29%). **7%** say only "vegetable oil" and never name the plant. [Page](https://devnarsinghani22.github.io/india-label-index/palm-oil/), `fats.py`, [`out/fats.json`](out/fats.json).
- Updated 8 Oct 2026 (first published as 1,917 lists, 51%): `english_list()` replaces `str.isascii()`, so a stray accent or symbol, or a second language printed next to the English list, no longer drops a list; "palm fruit oil" counts as palm; "sunflower, safflower and/or canola oil" names all three oils; soy/soy bean/soya bean merge into soybean. Every share moved by 2 points or less. `fats.json` now carries the counts behind each share, and pages round once, from the counts.

### India vs the world (8 Oct 2026)

The same foods in Open Food Facts, India against 15 other countries (one download, 6 Oct 2026; `world.py`, [`out/world.json`](out/world.json), [`out/world_table.csv`](out/world_table.csv), which holds every number on the page with its count). [Page](https://devnarsinghani22.github.io/india-label-index/india-vs-world/).

- **Chips (crisps):** of 159 Indian chips lists in English that name a fat or oil, **78%** (124) name palm oil. UK **3.3%** (46 of 1,380), US **7.6%** (211 of 2,779), Canada 6.1% (22 of 359), Australia 6.7% (15 of 225): about **23 times** the UK rate. Open Food Facts' own palm-oil tag (any language) agrees: India 83% (113 of 136) vs 3.1% to 21% in 8 other countries. The 159 lists come from about 58 brands (77 brand tags, spellings of one name merged); the biggest is 16% of them (25 of 159), and without it the share is still 78% (104 of 134).
- **Saturated fat in chips:** median **13.8 g** per 100 g in India (58 packs) vs **2.4 g** in the UK (1,773) and 3.6 g in the US (1,023). Only 8 Indian packs that do not name palm have a value, too few to test whether the oil explains the gap.
- **Instant noodles only** (no dry pasta): palm oil tag in **95%** of Indian packs (81 of 85) vs 67% UK (137 of 203), 76% US (146 of 193), 78% France (591 of 760), 77% Germany (277 of 362).
- **5 or more additives, same food:** biscuits India **45%** (158 of 350), the most of 12 countries with enough data (UK 21% of 1,612, US 33% of 11,231); instant noodles India 82% (80 of 97), UK 47% (106 of 227), US 64% (146 of 229).
- **5 or more additives, all foods** (every pack with an ingredient list and an additive count, baby food and supplements left out): India **19%** (958 of 5,159) vs UK 13% (61,585), France 10% (363,226), Germany 8.9% (123,174), US 18% (444,380).
- Other countries are shown only with at least 100 products; India uses the Index rules (50 lists for a share, 30 values for a median).
- Corrected 8 Oct 2026, the day it went up: the all-foods additive figure first covered only analyse.py's 22 food groups (23%, 3,421 packs); the English-list, palm fruit oil and oil-run fixes above apply here too; INS numbers written "INS-330", "INS:330" or "INS.330" are now found (1,228 Indian lists, was 1,197); shares are stored with their counts so pages round once (the UK noodles figure is 67%, not 68%; Indian noodles with 5+ additives 82%, not 83%).

### The Diwali box (9 Oct 2026)

What the labels on packaged mithai and namkeen say, before Diwali (8 Nov 2026). `diwali.py`, [`out/diwali.json`](out/diwali.json), [`out/diwali_table.csv`](out/diwali_table.csv) (every number with its count). [Page](https://devnarsinghani22.github.io/india-label-index/diwali/).

- **Which products:** Open Food Facts tags only 1 Indian product as an Indian sweet, so the sets were built: [`festive_labels.csv`](festive_labels.csv) (barcode, type, the local model's answer), 40 mithai and 294 namkeen ingredient lists, every one read and sorted by hand. A local model (qwen3:14b) sorted 1,918 lists first, but a blind 50-row hand check found 39 of 50 right (78%), under the 90% bar, so its sort was not used ([`festive_model.csv`](festive_model.csv) keeps its answers and the check).
- **Mithai, sugar:** sugar, sugar syrup or jaggery is the first ingredient in **19 of 40** (48%), first or second in **34 of 40** (85%). Items are split at commas, semicolons, "&" and "and" outside brackets ("milk solids & sugar" puts sugar second). 7 of 40 name 2 or more sugars.
- **Mithai, fat:** 21 of 40 name a fat or oil. Of those, 12 of 21 name palm oil, 7 of 21 a hydrogenated, vanaspati or interesterified fat, 9 of 21 ghee, and 6 of 21 ghee with no other fat (one list writes "Sun Flower oil", counted as a plant oil in diwali.py; fats.py, which the palm study uses, reads only "sunflower").
- **Mithai, colours:** 6 of 40 add a colour, all synthetic (INS 110 in 5, INS 102 in 4, INS 122 in 1).
- **Namkeen:** palm oil is named in **172 of 283** lists that name a fat (61%); hydrogenated or vanaspati 16 of 283. The largest brand is 67 of 294 lists; without it, palm is 120 of 218 (55%). The palm oil study's namkeen row (66%, 99 lists) used Open Food Facts' category tags instead.
- **FSSAI's proposed warning** (fssai.py logic, any 1 of added sugar, added fat, salt high; supplements out): **39 of 40** namkeen packs with a full nutrition table (high fat 38, salt 34); 17 of the 40 are one brand, and the other 23 are all warned. Only 4 mithai have a full nutrition table (all 4 warned, for added sugar).
- **INS numbers:** namkeen INS 330 in 86 of 294, INS 551 in 35, INS 627 and 631 in 25 each; mithai INS 202 (potassium sorbate) in 6 of 40. A dye named in words counts as its INS number.

Per-category numbers: [`out/category_table.csv`](out/category_table.csv). Everything: [`out/results.json`](out/results.json).

### Grain words in the name vs FSSAI's warning (10 Oct 2026)
This study checks if grain words in food names (like 'whole wheat') go with fewer FSSAI proposed warning labels. It uses the script names.py and outputs to out/names.json. The study is based on 549 Indian packaged foods.

- 21 of 27 packs with grain words would carry the proposed warning (78%).
- 403 of 482 packs with no healthy-sounding word in the name would carry the proposed warning (84%).
- In bread and bakery, all 7 grain-word packs would be warned, all 7 for salt.
- In breakfast cereals, 7 of 12 grain-word packs would be warned.
- Of the 23 grain-word packs with a food category, 18 would be warned, against 19.1 expected at the rate of the plain packs in their own category. This shows grain words make no real difference.

The lists come from Open Food Facts, entered by volunteers, not a random sample. FSSAI's warning is a proposal, not yet law, and the Supreme Court has not ruled. The fat count is an upper estimate. The numbers are small, so read the shares as rough. No brands are named. See the full study: https://devnarsinghani22.github.io/india-label-index/healthy-names/

### Sugar and salt across borders (13 Oct 2026)
This study checks how often added sugar and salt appear in food labels across countries. It uses a script called `sugar_world.py` and outputs files like `out/sugar_world.json` and `out/sugar_world_table.csv`.

The lists come from Open Food Facts, entered by volunteers, not a random sample. Country figures show a gap, not its cause. No brands are named.

- Indian packs list added sugar in the first 3 ingredients 42% of the time (1,679 of 3,964).
- Indian sweetened soft drinks have 10.6 g sugar per 100 ml (34 packs).
- UK packs list added sugar in the first 3 ingredients 30% of the time (16,463 of 54,616).
- UK sweetened soft drinks have 4.6 g sugar per 100 ml (466 packs).

See the full page: https://devnarsinghani22.github.io/india-label-index/sugar-salt-world/

### The FSSAI test scoreboard (16 Oct 2026)
This study checks how many food samples failed FSSAI tests and how many convictions followed. It uses the script `enforcement.py` and outputs `out/enforcement.json` and `out/enforcement_table.csv`.

- 17.9% of samples failed in 2025-26 (40,023 of 223,808), down from 28.6% in 2018-19
- 3.3 convictions per 100 failed samples over five years
- 51.0% of India's failed samples in 2025-26 came from Uttar Pradesh
- 15 of 36 states and union territories had failed samples but no conviction in 2025-26

This study is not Open Food Facts data: every row comes from Lok Sabha answers, PIB releases and FSSAI annual reports. A high fail share can mean more bad food or more targeted sampling; a low one can mean clean food or less testing. No brands are named.

See the full page: https://devnarsinghani22.github.io/india-label-index/fssai-scoreboard/

### Sweeteners in soft drinks (18 Oct 2026)
This study checks if Indian soft drinks list non-sugar sweeteners. It uses the script sweeteners.py and outputs out/sweeteners.json and out/sweeteners_table.csv.

- 44 of 139 Indian soft drinks list a non-sugar sweetener (32%)
- 20 of those 44 also list an added sugar
- 21 of 72 packs named diet, zero or sugar free list a non-sugar sweetener

The lists come from Open Food Facts, entered by volunteers, and are not a random sample. The count is of names on the ingredient list and makes no health claim about any sweetener or food. No brands are named. Open Food Facts data is under the ODbL.

See the full page: https://devnarsinghani22.github.io/india-label-index/sweeteners/

### Millet-named foods (18 Oct 2026)
This study checks labels of foods named after millets, using the script `millet.py` which reads data from `data/off_india.csv` and `millet_labels.csv`, and writes output to `out/millet.json`.

- 30 of 49 millet-named foods list a millet as the first ingredient
- 28 of the 49 print how much millet is inside, with the middle value at 25%
- 25 of those 28 print less than half millet
- 34 of 49 name an added sugar, and 4 have sugar before the first millet

The lists come from Open Food Facts, entered by volunteers, and are not a random sample. Open Food Facts data is under the ODbL, no brands are named, and the first ingredient is the most by weight, not half or more.
See the full page: https://devnarsinghani22.github.io/india-label-index/millets/

### 'No added sugar' packs (27 Oct 2026)
This study checks whether the lists of foods that say 'no added sugar' name something that sweetens. It uses the script `nas.py`, which reads data from `data/off_india.csv` and `nas_labels.csv`, and writes output to `out/nas.json`.

- 42 of 56 Indian packaged foods whose pack says 'no added sugar' list something that sweetens the food instead
- 26 of the 56 list a non-sugar sweetener, such as maltitol or stevia
- 13 of the 56 list dates or date powder
- 14 of the 56 list none of these sweeteners

The lists come from Open Food Facts, entered by volunteers, and are not a random sample. The count is of what the lists name; it does not judge any pack against FSSAI's rule and makes no health claim. No brands are named, and Open Food Facts data is under the ODbL.
See the full page: https://devnarsinghani22.github.io/india-label-index/no-added-sugar/

### Warnings per serving (23 Oct 2026)
This study checks how many foods have warnings based on serving size, using the script `per_serving.py`. It runs the study 3 foods with the serving size typed into Open Food Facts and writes out `out/per_serving.json` and `out/per_serving_table.csv`.

- 349 foods have a usable printed serving size
- 265 of the 349 (76%) are warned under the per-100 g test
- 214 of the 349 (61%) are warned when the same limits are put on one printed serving
- 53 solid foods lose the warning under the per-serving test

This study still runs on the 1 Oct 2026 set of foods, from before the 11 Nov 2026 photo fixes, and the page carries a dated base line. FSSAI's warning is a proposal, not yet law, and the Supreme Court reserved its order on 28 Sep 2026 and has not ruled. The per-serving test is a what-if, not FSSAI's rule. The lists come from Open Food Facts, entered by volunteers, not a random sample. No brands are named, and the data is under the ODbL.
See the full page: https://devnarsinghani22.github.io/india-label-index/per-serving/

### Maltodextrin (27 Oct 2026)
This study checks how often maltodextrin appears on Indian packaged-food labels. It uses the script `maltodextrin.py` and produces the file `out/maltodextrin.json`.

- 287 of 3,919 Indian packaged-food lists name maltodextrin
- 63 of 170 chips and crisps lists name maltodextrin
- 97 of the 287 name maltodextrin only inside brackets
- 264 of the 287 also name an added sugar

The count says nothing about safety or amounts; maltodextrin is a permitted ingredient, and the Label Checker does not count it as a sugar name. The lists come from Open Food Facts, entered by volunteers, not a random sample, and no brands are named. Open Food Facts data is under the ODbL.
See the full page: https://devnarsinghani22.github.io/india-label-index/maltodextrin/

### Food Authority approvals vs finals (30 Oct 2026)
This study checks how many food standards changes approved by the Food Authority are listed as final on FSSAI's notifications list. It uses the script `food_authority.py` and outputs `out/food_authority.json`.

- 31 food standards changes were approved for final notification on 7 March 2025
- 0 of the 31 are on FSSAI's list as a final as of 29 October 2026, 601 days later
- 9 of 42 changes approved for final notification across four meetings are on FSSAI's list as finals
- 862 days since the bold per-serve label rule was approved, and no final is on FSSAI's list

This study is not Open Food Facts data: it uses FSSAI's own Food Authority minutes and notifications list. The counts are of what FSSAI's notifications list shows as of 29 October 2026.
See the full page: https://devnarsinghani22.github.io/india-label-index/food-authority/

## Data

[Open Food Facts](https://world.openfoodfacts.org/), every product tagged as sold in India (21,189 products, read 1 October 2026). 4,656 have an English ingredient list. Baby food and supplements are left out. Open Food Facts is filled in by volunteers, so this is not a random sample of every pack in India.

The raw product data is not stored here. `pull_csv.py` downloads it again from Open Food Facts.

## Method

- Sugar names are found with the rules of the [Label Checker](https://devnarsinghani22.github.io/tools/label-checker/) (`aliases.json`, `sugar.py`), based on FSSAI and WHO definitions. Fruit juice concentrate counts as a sugar, as WHO counts it. Fibres such as FOS, flavour names and "no added sugar" claim text are not counted.
- "First 3 ingredients" = the first 3 top-level items, split on commas and semicolons outside brackets. A sugar inside a bracket belongs to the item before it.
- Salt = the salt value, or sodium × 2.5. Medians per category; a category needs 50 ingredient lists (charts) or 30 values (medians) to be shown on the page.
- `audit.py` prints every matched sugar phrase with its context. Every phrase was checked by hand and the rules were fixed where they were wrong.
- Results are category-level. Nothing here rates a brand or product.

## Reproduce

```
pip install requests regex
python pull_csv.py     # streams the Open Food Facts CSV export, keeps India (about 20 minutes)
python sugar.py        # matcher self-test
python analyse.py      # writes out/results.json and out/category_table.csv
python audit.py        # every matched sugar phrase with context
python warnings.py     # Chile-rule warning labels -> out/warnings.json
python fssai.py        # FSSAI proposed limits, Phase I vs II -> out/fssai.json
python fats.py         # which fat the list names: palm, other plant oil, dairy, unnamed -> out/fats.json (self-test first)
python -I pull_multi.py   # slim multi-country extract for cross-country comparisons (data/off_multi.tsv, 20-40 min)
python world.py        # India vs the world: chips (crisps), instant noodles, additives -> out/world.json, out/world_table.csv (self-test first)
python -I diwali.py    # the Diwali box: mithai and namkeen (reads festive_labels.csv) -> out/diwali.json, out/diwali_table.csv (self-test first)
python -I names.py     # checks grain words in names vs fssai warnings, outputs out/names.json
python -I sugar_world.py    # sugar_world.py: Compares sugar and salt in food labels across countries
python -I enforcement.py    # Run enforcement.py to check FSSAI test failures and convictions
python -I sweeteners.py     # sweeteners.py: checks for non-sugar sweeteners in Indian soft drinks
python -I millet.py         # Run millet.py to check millet-named foods labels from Open Food Facts
python -I nas.py            # nas.py: checks 'no added sugar' claims in Indian packaged foods
python -I per_serving.py    # Run per_serving.py: checks warnings per serving using Open Food Facts data
python -I maltodextrin.py   # maltodextrin.py: checks maltodextrin in Indian packaged-food labels
python -I food_authority.py # food_authority.py: checks Food Authority approvals vs FSSAI finals
```

Run the two `pull_*` scripts with `python -I`: this folder has a `warnings.py`, which shadows the standard-library module that `requests` needs.

## Licence

Code: MIT. Data: derived from Open Food Facts under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/). Reuse with credit to Open Food Facts and this project.

## Cite

Narsinghani, D. (2026). India Label Index 2026: What 3,798 Indian food labels say about sugar and salt. https://devnarsinghani22.github.io/india-label-index/. Data from Open Food Facts (ODbL). https://doi.org/10.5281/zenodo.23245061

DOI: [10.5281/zenodo.24225977](https://doi.org/10.5281/zenodo.24225977) (Zenodo, release v1.4). All versions: [10.5281/zenodo.23245061](https://doi.org/10.5281/zenodo.23245061).

BibTeX:

```bibtex
@dataset{narsinghani_2026_india_label_index,
  author    = {Narsinghani, Dev},
  title     = {India Label Index 2026: What 3,798 Indian food labels say about sugar and salt},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.23245061},
  url       = {https://doi.org/10.5281/zenodo.23245061}
}
```

Author ORCID: [0009-0001-7941-6724](https://orcid.org/0009-0001-7941-6724)
