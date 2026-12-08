# Data card: Singapore sentencing data

This card describes release `datasets-v1-2026-12-07`.

## Source

Published criminal judgments of the Singapore courts, read from two places:

- the Singapore Courts' eLitigation site (www.elitigation.sg), wherever it holds the judgment;
- CommonLII (www.commonlii.org), for judgments the court's site does not hold, mostly of the District Courts and Magistrates' Courts.

Each row names its source. It links to the judgment on the court's site wherever the court's site holds it, and to CommonLII only where it does not. We do not republish judgments; a row quotes only the passages its values rest on.

## Coverage

| | Count |
|---|---|
| Judgments published | 217 |
| Rows published (one per accused) | 229 |
| Decision dates | 10 October 2025 to 28 October 2026 |

By court:

| Court | Judgments | Rows |
|---|---|---|
| Court of Appeal | 12 | 14 |
| High Court | 32 | 33 |
| District Courts | 131 | 139 |
| Magistrates' Courts | 41 | 42 |
| Youth Courts | 1 | 1 |

The rows cover charges and their outcomes, not only sentences: an accused acquitted of every charge, or whose charges were all withdrawn, has a row with no sentence. Names appear as the court published them; where a judgment redacts a name, the row does too.

Read the court table before drawing conclusions: a figure taken across all rows mixes courts with very different sentencing powers.

## Method

1. Each judgment is read by an AI model. For each value it records the passage it was read from, word for word, and the position of that passage in our copy of the judgment's text.
2. Each value is then checked against its quote. A value the judgment's words do not back is not published. A factor that cannot be backed is left out of its list; any other value that cannot be backed holds the whole judgment back. Held judgments follow in a later release, once every value in them is backed.
3. Fixed checks run on every row. For example, the overall term of imprisonment must match the terms for each charge (the sum of the consecutive terms, or the longest concurrent one, within a month).
4. On an appeal, the "final" sentence is the position after the appeal; the sentence below is kept beside it, and the row carries the citation of the decision below where the judgment states it.
5. Every row in this release passed two full checks across all 2,569 scored legal-weight values (completed 3 December 2026, 0 unresolved values) and three consecutive daily random samples of 30 values each on 4, 5 and 6 December 2026: 90 randomly sampled values read against the judgment text, with 0 errors found (0.0% observed sample error rate; 95% one-sided confidence upper bound 3.3%, two-sided 95% exact Clopper-Pearson interval 0.0% to 4.0%). Zero errors in a 90-value sample does not mean zero errors in the dataset; read the quoted passage and the judgment before relying on any value.

   We check by sampling. Each day a random batch of values is read against the judgments, so no part of the data is favoured and the checks accumulate.

Some values carry no quote. The citation, court, decision date and link describe the judgment itself. A default, such as a plea marked unstated, records that the judgment gave nothing more. Computed values, such as the total months of imprisonment, show the quoted passage they were computed from.

## Known limits and failure modes

These are from our own testing before release. We list them so you can allow for them.

- **Missed values are the main error.** In our test runs, most corrections made in review were to add something the model had left out, not to fix something it got wrong. Treat an empty field as "not found", not as "not in the judgment".
- **Results vary from one run to the next.** Reading the same judgments twice gave noticeably different results in our tests. A value may change between releases even where the judgment has not.
- **Charges dropped.** Earlier versions sometimes produced a row with no charges and no sentence for an accused who was convicted. Rows like that are held back in this release.
- **Held-back judgments.** A judgment whose values could not all be quoted is missing from this release until a later run succeeds. Hard judgments are more likely to be held back, so they are under-represented.
- **Long judgments.** For long judgments the model reads the opening, the end and the passages around the sentence, not every page. A factor discussed only in the middle of a long judgment may be missed.
- **Positions in the text.** The position given with each quote is in our copy of the judgment's text. It may not match the court's page character for character. Search for the quoted words instead.
- **Overall sentence covers all charges.** For an accused with several charges, the overall sentence is the total for all of them. Compare like with like by filtering on the charges.
- **Same case, two rows.** A case decided at first instance and on appeal has two rows, one per published judgment. The appeal row carries the citation of the decision below where the judgment states it; where it does not, the two rows are not linked. Count cases, not rows, when you need one per case.
- **Court levels.** A few older courts (for example the Privy Council and the Federal Court of the 1960s) do not map neatly onto today's court levels.
- **Free text.** The offence description, factors and summary are short paraphrases or extracts; the quote is the authority, not the paraphrase.

## Updates

We do not commit to a release schedule. What changed in each release is in `CHANGELOG.md`.

## Fields

The full field list, with types and descriptions, is in `schema.json`.

## Contact

Found an error? Open an issue with the release, the row and what the judgment says. If a court withdraws or anonymises a judgment, its rows follow in the next release.
