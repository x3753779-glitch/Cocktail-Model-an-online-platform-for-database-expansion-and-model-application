# v1.0.1 — Composition labels and sample order

## Whiskey and gin (GID10)

The author reported a transposition of the Whiskey/Gin composition labels. This release corrects the labels in the GID10 source mapping and the three partition maps. The percentages below are in Whiskey/Gin order.

| Partition | Worksheet | Source ID | Previous label | Corrected label |
| --- | --- | --- | --- | --- |
| Training (1.xlsx) | 6 | 7 | 35/65 | 15/85 |
| Validation (2.xlsx) | 6 | 7 | 35/65 | 15/85 |
| Test (3.xlsx) | 1 | 3 | 15/85 | 35/65 |

The test label now matches the reference values already in Table_cocktail_gid_summary.csv. Source IDs, partition membership, measurement files, model weights, predictions and metrics are unchanged. This metadata correction does not establish which labels were used in the original training run. The model was not retrained or re-evaluated for this release.

## Serum sample order

For the four-component serum results, display sample 1 corresponds to group 14 and display sample 2 corresponds to group 11. Group IDs are stable identifiers. The original result tables retain their group IDs and row order.
