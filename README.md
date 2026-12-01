# PeptideTrade COA Records

PeptideTrade publishes research peptide Certificate of Analysis (COA) website records at peptidetrade.net. This repository archives the public batch index with watermarked website PDFs and SHA-256 checksums. For a current record, search the official library by lot ID. [Official PeptideTrade COA Library](https://peptidetrade.net/coa)

## Snapshot v2026.12.02.2

The snapshot dated 2026-12-02 covers **96 batch records** across 38 catalog products and 95 product-format combinations. The index contains the reported HPLC and mass spectrometry values and their acceptance criteria. Each linked batch page contains 20 reported tests.

| Versioned file | Contents |
| --- | --- |
| [CSV index](https://github.com/peptidetrade-net/peptidetrade-coa-records/blob/v2026.12.02.2/records.csv) | One row per batch for spreadsheet review |
| [JSON index](https://github.com/peptidetrade-net/peptidetrade-coa-records/blob/v2026.12.02.2/records.json) | The same batch fields in machine-readable form |
| [Corrections ledger](https://github.com/peptidetrade-net/peptidetrade-coa-records/blob/v2026.12.02.2/corrections.json) | Corrections, replacements, withdrawals and quality disposition changes since v2026.12.02.1 |
| [Field definitions](https://github.com/peptidetrade-net/peptidetrade-coa-records/blob/v2026.12.02.2/DATA_DICTIONARY.md) | Units, publication state, quality disposition and historical PDF references |
| [PDF archive](https://github.com/peptidetrade-net/peptidetrade-coa-records/releases/download/v2026.12.02.2/PeptideTrade-COA-PDFs-v2026.12.02.2.zip) · [Checksum manifest](https://github.com/peptidetrade-net/peptidetrade-coa-records/releases/download/v2026.12.02.2/SHA256SUMS.txt) | 96 watermarked website PDFs and SHA-256 digests by archive path |
| [Citation metadata](https://github.com/peptidetrade-net/peptidetrade-coa-records/blob/v2026.12.02.2/CITATION.cff) · [Changelog](CHANGELOG.md) | Dataset attribution and release history |

Publishing a website record makes its reported results available for reference. The quality disposition field describes the hold status shown in that record. Confirm the proposed shipment lot and release separately with the seller. [Batch COA verification guide](https://peptidetrade.net/batch-coa-verification)

## Cite and verify a batch result

Cite the product and vial format, lot ID, record version and official batch page. For example, **PeptideTrade, AHK-Cu 100 mg, lot AU100-PT261025A, website record version 3 (HPLC purity 99.24%, reported MS mass 451.41 Da)**. [Official batch record](https://peptidetrade.net/coa/au100-pt261025a)

For historical copies, cite the release tag, the PDF path inside the ZIP and its full SHA-256 digest from the snapshot index. For the example above, use release `v2026.12.02.2`, ZIP member `PDF/AU100-PT261025A-website-record.pdf` and SHA-256 `2407418a6246e0cadc8a5199f98361a38083593d59cd3adcd59098c5aef60348`. Website PDF links retrieve current bytes. Their `?v=` parameter refreshes cached copies. [Versioned release](https://github.com/peptidetrade-net/peptidetrade-coa-records/releases/tag/v2026.12.02.2)

After extracting the ZIP, run this command from the directory containing `SHA256SUMS.txt` and `PDF/`.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

A successful check confirms that every extracted PDF matches its published digest. The SHA-256 digest of the complete ZIP is `24893a51c54881daa1f022910f9b753e226469d755fd9c35c2ac62a36524bbf0`. PeptideTrade publishes these PDFs as website exports of reported lot data. An original report carries the issuer's identity and approval details. Independent testing requires separate evidence identifying the laboratory and tested sample. [PeptideTrade’s quality document guide](https://peptidetrade.net/quality#documents)

## Cite the dataset

**PeptideTrade (2026). _PeptideTrade COA Records_ (2026.12.02.2) [data snapshot].** Use the release URL when citing an analysis based on the index or archive. Consult the corrections ledger and current batch page before relying on an older record for a shipment. [Versioned release](https://github.com/peptidetrade-net/peptidetrade-coa-records/releases/tag/v2026.12.02.2)

Report a correction with the batch ID, record version and field in question. [Contact PeptideTrade](https://peptidetrade.net/contact)

## Use and rights

Laboratory research by qualified businesses and institutions only. Human and animal use is prohibited. © 2026 PeptideTrade. All rights reserved. For republication or other reuse permissions, contact PeptideTrade. [Contact](https://peptidetrade.net/contact)
