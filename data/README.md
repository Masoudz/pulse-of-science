# The data

Three files with the same content in two shapes. They are free to use with attribution under CC BY 4.0. Please credit: **Masoud Zamani, The Pulse of Science** and link to this repository.

| File | Content |
| --- | --- |
| `fields.csv` | 54 rows: the 9 old disciplines (roots) and the 45 fields born from meetings |
| `links.csv` | 114 rows: one row for each parent that fed a new field |
| `pulse-of-science.json` | Everything in one file: `meta`, `families`, `fields`, `links` |

The CSV files are UTF-8 with a byte order mark, so the Persian names open correctly in Excel.

## Read this before you use it

- This is a selection, not a census. The 45 fields were chosen because they were born from meetings between older fields, so the data overstates how often fields begin that way. It cannot be used to estimate how common convergence is.
- Birth years are symbolic: a naming, a founding paper, a first department or a first journal. Most could be argued a decade either way.
- Parent links are editorial choices, not measurements.
- Only 12 of the 45 birth years were checked against a source (`date_checked = yes`). The rest come from general reference.
- The six families are a reading aid, not a classification.

## Two terms

- **Convergence**: two or more fields meet and a new field is born. In the data, a field's convergence is its list of `parents`.
- **Divergence**: that new field branches out and feeds later ones. In the data, a field's divergence is every row of `links.csv` where it is the `parent_id`.

## fields.csv

| Column | Meaning |
| --- | --- |
| `id` | Short stable identifier, used in `parents` and in `links.csv` |
| `name_en`, `name_fa` | Field name in English and Persian |
| `kind` | `root` for the nine old disciplines, `field` for the 45 born from meetings |
| `birth_year` | Symbolic birth year. Empty for roots |
| `family_id`, `family_en`, `family_fa` | One of six broad families |
| `parents` | Ids of the fields that met, separated by `;`. Empty for roots |
| `parent_count` | Number of parents |
| `generation` | 0 for roots. Otherwise 1 plus the highest generation among the parents |
| `moment_en`, `moment_fa` | The event the birth year stands for |
| `date_checked` | `yes` if the year was checked against the source in the next two columns, otherwise `no` |
| `source_title`, `source_url` | The source used for the check |

## links.csv

| Column | Meaning |
| --- | --- |
| `parent_id`, `parent_en` | The older field |
| `child_id`, `child_en` | The new field it fed |
| `child_year` | Symbolic birth year of the new field |
| `parent_family`, `child_family` | Family ids of the two fields |
| `cross_family` | `yes` if the two fields belong to different families |
