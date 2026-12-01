# PeptideTrade COA Records field definitions

The UTF-8 CSV and JSON publish the same values. Each row identifies one website record by `lot_id`, `vial_format` and `website_record_version`. Read the result, criterion, units and exact product format together. Dates use `YYYY-MM-DD` and publication dates follow the Asia/Shanghai calendar. [Official COA Library](https://peptidetrade.net/coa)

| Field | Meaning |
| --- | --- |
| `product_name` | Product name shown by PeptideTrade |
| `vial_format` | Labeled vial strength or exact format, with units |
| `lot_id` | Public batch identifier printed in the website record |
| `tested_on` | Reported test date |
| `published_on` | Date this version of the individual website record was published |
| `website_record_version` | Version of the individual website record. Store as a string. |
| `quality_disposition` | Display text from the website record describing its disposition |
| `hplc_result` | Reported high-performance liquid chromatography (HPLC) area purity, with its reported percent notation |
| `hplc_criterion` | Reported HPLC acceptance criterion. `NLT` means “not less than.” |
| `ms_result` | Reported mass spectrometry (MS) result, with values and units kept as reported in the website record. Blend records may label multiple components in one field. |
| `ms_criterion` | Reported MS acceptance criterion. In blend records, match the component label before comparing criterion and result. |
| `official_batch_url` | Canonical website URL for the lot. This leads to the current record or the status shown for that lot. |
| `official_pdf_url` | Website link captured at publication that downloads the current PDF. The `?v=` suffix refreshes caches. |
| `pdf_sha256` | Full lowercase SHA-256 digest of the archived PDF, as recorded in `SHA256SUMS.txt` |
| `record_status` | Website publication state when the snapshot was created |
| `quality_disposition_code` | Machine-readable code corresponding to `quality_disposition` |
| `pdf_evidence_type` | `website_record` identifies an official PeptideTrade website export of reported lot data |
| `snapshot_version` | GitHub release tag for the complete index and archive |
| `snapshot_date` | Publication date of this snapshot |
| `archive_release_url` | Release page for retrieving and citing this historical snapshot |
| `archive_pdf_path` | Relative path of the batch PDF inside the snapshot ZIP |

HPLC purity is a peak-area measurement. Assay, net peptide content and vial content are separate measurements. The official batch page preserves the full test table. Refer to that page for the sample form and any reported MS ion assignment. [How to read a peptide COA](https://peptidetrade.net/resources/how-to-read-a-peptide-coa)

The index lists records with `record_status=published` at release time. The website can later mark a record `superseded` when a later version takes its place or `withdrawn` if the record should no longer be relied on. A `quality_disposition_code` of `hold` marks a documented quality hold at the time of publication. `not_stated` means the website record carries no stated quality disposition. Confirm shipment release separately for the exact lot proposed. [Batch COA verification guide](https://peptidetrade.net/batch-coa-verification)

## Corrections ledger

`corrections.json` records verified public events since its `since_release` baseline up to `through_release`. It states its `schema_version` and `snapshot_date` at the top level. An empty `events` array means the interval contains no batch record changes.

| Event field | Meaning |
| --- | --- |
| `event_type` | `correction`, `supersession`, `withdrawal` or `disposition_change` |
| `lot_id`, `vial_format` | Exact affected record identity |
| `effective_on` | Public effective date of the event |
| `record_version`, `record_status`, `quality_disposition_code` | Version of the affected record and its states after the event |
| `replacement_version`, `replacement_batch_url` | Verified replacement version and canonical website URL when available. Use null for both where no replacement exists. |
| `official_batch_url` | Official batch or public status page documenting the event |
| `summary` | Brief public explanation of the affected fields or status |

Compare the latest available ledger with the official website record before reusing an older result. [Release history](https://github.com/peptidetrade-net/peptidetrade-coa-records/releases)
