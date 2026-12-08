# Singapore sentencing data

Structured data read from published Singapore criminal judgments: for each accused in each judgment, the charges and provisions, the outcome of each charge (acquittals included), the sentence passed, the factors the court weighed and, on appeal, what the appeal court did. Every value read from a judgment comes with the passage it was read from, so you can check it in seconds and cite the judgment, not us.

Release: `datasets-v1-2026-12-07` · Rows: 229 from 217 judgments · Licence: ODbL 1.0

## What is in a row

One row is one accused in one judgment. A judgment with three accused gives three rows, sharing the same case details. An accused acquitted of every charge has a row too, with the outcome of each charge and no sentence: acquittals are data as much as sentences. A case decided at first instance and on appeal has two rows, linked: the appeal row carries the citation of the decision below where the judgment states it.

| Group | What it holds |
|---|---|
| The case | Neutral citation, case title, court and its level, whether it is an appeal, date of decision, catchwords, a link to the judgment on the court's site (on CommonLII where the court's site does not hold it) and, for an appeal, the citation of the decision below where the judgment states it |
| The accused | Name as the court published it (a name the judgment redacts stays redacted), age, plea (guilty, claimed trial, mixed), whether there were previous convictions |
| Each charge | The provision charged (as written, with the Act and section), any punishing or "read with" provision, a short description of the offence, a broad offence family, the outcome (convicted on plea or after trial, acquitted, taken into consideration, withdrawn, discharge not amounting to an acquittal), dates of the offence, as precise as the judgment gives them (a year, a month or a day), amount involved, any enhancement (mandatory minimum, repeat offender and the like), and the sentence for that charge |
| The overall sentence | Total imprisonment (also as a single number of months, for sorting), life imprisonment, death, strokes of the cane, fine, other orders (such as disqualification, compensation, reformative training), and the date the sentence was backdated to |
| On appeal | The sentence below, the sentence after the appeal, and the outcome (dismissed, allowed and varied, set aside, remitted). For a first-instance judgment, "appeal pending" where the judgment records that an appeal has been filed. |
| Sentencing factors | Aggravating and mitigating factors as the court stated them, and the sentencing frameworks the court applied |
| Summary | The prosecution's position on sentence, and a one-sentence summary of the outcome |
| Evidence | For every value read from a judgment: the words it was read from, and where they appear in our copy of the judgment's text |

The full field list, with types and descriptions, is in `schema.json`.

## How it is made

We read each judgment with an AI model and record each value together with the passage it was read from, quoted word for word. Each value is then checked against its quote. A value the judgment's words do not back is not published. A factor that cannot be backed is left out of its list; any other value that cannot be backed holds the whole judgment back. Held judgments follow in a later release, once every value in them is backed.

Some values carry no quote. The citation, court, decision date and link describe the judgment itself. A default, such as a plea marked unstated, records that the judgment gave nothing more. Computed values, such as the total months of imprisonment, show the quoted passage they were computed from.

We do not republish judgments. The quotes are the short passages each value rests on; the link takes you to the full judgment.

## How it is checked

Every row in this release passed two full checks across all 2,569 scored legal-weight values (completed 3 December 2026, 0 unresolved values) and three consecutive daily random samples of 30 values each on 4, 5 and 6 December 2026: 90 randomly sampled values read against the judgment text, with 0 errors found (0.0% observed sample error rate; 95% one-sided confidence upper bound 3.3%, two-sided 95% exact Clopper-Pearson interval 0.0% to 4.0%). Zero errors in a 90-value sample does not mean zero errors in the dataset; read the quoted passage and the judgment before relying on any value.

We check by sampling. Each day a random batch of values is read against the judgments, so no part of the data is favoured and the checks accumulate.

## What it is not

- Not legal advice, and not a substitute for reading the judgment. Check the quote and the judgment before you rely on a value.
- Not complete. This first release holds 217 criminal judgments of the Court of Appeal, the High Court, the District Courts, the Magistrates' Courts and the Youth Courts, decided 10 October 2025 to 28 October 2026: a first set of recent judgments, not every judgment the courts publish. Judgments held back because a value could not be backed by the judgment's words are left out, and follow in a later release. It holds published judgments only, so it is not a picture of all sentencing in Singapore; see `datasets/sg-sentencing/DATACARD.md` for how the courts are represented.
- Not one row per offence. The overall sentence covers every charge against that accused. To compare like with like, filter on the charges, not the overall sentence alone.
- Not frozen. A later release may correct a value. Cite the release you used.

## How to cite

> Attribution: Elefant | https://elefant.legal/
>
> Elefant | https://elefant.legal/, *Singapore sentencing data*, release `datasets-v1-2026-12-07`, https://github.com/elegantelefant/open-datasets (ODbL 1.0).

When you rely on a value, cite the judgment itself; the row gives its citation.

## Licence

The database is made available under the Open Database License (ODbL) 1.0; the full text is in `LICENSE`. In the licence's own summary, you may copy, use and adapt it as long as you attribute it, share any adapted version you publish under the same licence, and keep it open (https://opendatacommons.org/licenses/odbl/summary/; the summary is not the licence). The judgments, and the passages quoted from them in each row, are the courts' words, not ours. We do not republish judgments; each row links to the judgment. Our licence covers our database only. See `ATTRIBUTION.md`.

## Report an error

Found an error? Open an issue with the release, the row and what the judgment says. If a court withdraws or anonymises a judgment, its rows follow in the next release.

## Releases

Each release is a dated tag (`datasets-v1-YYYY-MM-DD`) with the data attached as `sg-sentencing.jsonl.gz` and `sg-sentencing.csv`, each accused's values and their quotes as `sg-sentencing-evidence.csv`, the field list as `schema.json`, and a `manifest.json` of file sizes, the row count and SHA-256 checksums. A published release is never edited. Corrections appear in the next release. We do not commit to a release schedule. We aim to keep the data as current and as accurate as possible, and we review error reports as soon as is practicable. What changed in each release is in `CHANGELOG.md`.
