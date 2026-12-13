FICTIONAL SAMPLE: all IDs, dates, descriptions and amounts are synthetic; this is not client work.
Inputs: two Excel or CSV transaction files, with an exact Order ID and amount column in each.
Matching: records are paired by exact Order ID; no fuzzy matching is used.
Matches: IDs present in both files whose USD amounts agree within $0.01.
Unmatched: IDs that appear in only one of the two files.
Amount Differences: IDs present in both files with different amounts; delta is Source B minus Source A.
Output: one XLSX workbook containing the Matches, Unmatched and Amount Differences sheets.
Delivery: within 1 business day after both files, the match key and currency are confirmed.
Scope: no account login, system changes or live customer data; remove sensitive data before sharing.
