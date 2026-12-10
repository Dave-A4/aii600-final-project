# Data

The notebook reads `data/toyotacorolla_clean.csv`. That file is not committed. The listings were supplied as a local workbook, and the project proposal treats them as not licensed for republication. There is no public download URL and no `data` release.

Build the CSV from the local workbook `toyotacorolla_data.xlsx`, sheet `data`. The copy used here had two cleaning steps that the model does not use: whitespace stripped from `Model`, and one `cc` value of 16000 set to 1600. `Price`, `Age_08_04`, `KM`, `HP`, and `Weight` are unchanged from that workbook.

```bash
python -c "import pandas as pd; pd.read_excel(r'PATH/toyotacorolla_data.xlsx', sheet_name='data').to_csv('data/toyotacorolla_clean.csv', index=False)"
```

SHA-256 of `data/toyotacorolla_clean.csv`:

```text
554640d4f87bdd607e482dfc5fa4e1657810f740afb764830f2b16fdd4f7029f
```

The notebook checks this hash before fitting and stops if it does not match.

Each row is one used Toyota Corolla advertised in the Netherlands. There are 1,000 rows. Age is in months as of August 2004. The cars were built from 1999 through 2004. `Price` is the advertised price in euros, not a transaction price and not a trade-in bid.
