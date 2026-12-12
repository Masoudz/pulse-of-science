# The Pulse of Science

Two interactive pages and an open dataset about one idea: science moves in a pulse of convergence and divergence.

- **Convergence**: two or more fields meet and a new field is born.
- **Divergence**: that new field branches out and feeds later ones.
- **The pulse**: these two movements repeating, each time on a wider circle, because every birth adds one more field that can meet the others.

The map follows 45 of those births from 1820 to 2026, starting from nine old disciplines.

**Live site:** https://masoudz.github.io/pulse-of-science/

| Page | What it is |
| --- | --- |
| [`ride/`](ride/) | A cinematic ride through a horn of flowing light, with sound generated from the map and a looping background track. At the end you can make the next meeting yourself. |
| [`map/`](map/) | A calm, readable 3D map with a timeline, filters, the lineage of each field, an essay on the idea, and sources. |
| [`data/`](data/) | The dataset on its own: fields and links as CSV and JSON, in English and Persian, with a data dictionary. |
| [`index.html`](index.html) | A small landing page that links to all of these. |

Both pages are bilingual (English and Persian) and each one is a single self-contained HTML file: three.js, fonts, data and audio are embedded, so they also work offline.

## Publish with GitHub Pages

1. Put the contents of this folder at the root of a repository.
2. In the repository, open Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. After a minute the site is live at `https://<user>.github.io/<repository>/`.

The empty `.nojekyll` file tells GitHub Pages to serve the files as they are.

## What this is, and what it is not

- It is a selection, not a census. The 45 fields were chosen because they were born from meetings, so the map overstates how often fields begin that way.
- Birth years are symbolic: a naming, a founding paper, a first department or a first journal.
- The parent links are editorial choices, not measurements.
- Twelve dates were checked against sources, which are listed on the map page. The rest come from general reference and are marked as such there.
- In the ride, the colours and the notes are an interpretation, not data.

## Use the data

If you only want the data, take it from [`data/`](data/): `fields.csv`, `links.csv` and `pulse-of-science.json`. The map page also has download buttons that work offline. Please read the notes in [`data/README.md`](data/README.md) first: the data is an editorial selection and cannot be used to estimate how common convergence is.

## License

Free to use with attribution.

- **Code** (the HTML, CSS and JavaScript of the pages): [MIT License](LICENSE).
- **Data, text and visual design**: [Creative Commons Attribution 4.0 International](LICENSE-CC-BY-4.0.txt). Please credit "Masoud Zamani, The Pulse of Science" and link to this repository. GitHub's "Cite this repository" button gives a ready citation.
- **Background music in the ride** is not covered by these licenses. It was generated with ElevenLabs Music and stays subject to ElevenLabs' terms.
- **Third-party components** (three.js and the typefaces) keep their own licenses, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Credits

- Idea and direction: Masoud Zamani, [t.me/MasoudSharings](https://t.me/MasoudSharings)
- Design and code developed with Claude (Anthropic)
- 3D rendering: three.js
- Typefaces: Inter, Fraunces, Vazirmatn
- Background music in the ride: generated with ElevenLabs Music. The bells and the heartbeat are synthesised live in the browser.

## فارسی

دو صفحه‌ی تعاملی و یک دادگان آزاد درباره‌ی یک ایده: علم با تپشی از همگرایی و واگرایی پیش می‌رود.

- **همگرایی:** دو یا چند رشته به هم می‌رسند و رشته‌ای تازه زاده می‌شود.
- **واگرایی:** همان رشته‌ی تازه شاخه می‌دهد و در تولد رشته‌های بعدی سهم پیدا می‌کند.
- **تپش:** تکرار همین دو حرکت، هر بار روی دایره‌ای بزرگ‌تر.

پوشه‌ی `ride` نسخه‌ی سفر با نور و صداست، پوشه‌ی `map` نسخه‌ی آرام با خط زمان، فیلترها و منابع، و پوشه‌ی `data` خودِ دادگان به شکل CSV و JSON. استفاده با ذکر منبع آزاد است: کد با مجوز MIT و دادگان، متن و طراحی با مجوز CC BY 4.0. موسیقی نسخه‌ی سفر مشمول این مجوزها نیست.
