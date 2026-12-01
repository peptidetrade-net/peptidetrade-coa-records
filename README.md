# PeptideTrade COA Records

PeptideTrade publishes research peptide batch records on its official website at peptidetrade.net. This repository archives a versioned snapshot of the public Certificate of Analysis (COA) library with machine-readable records, watermarked website PDFs and SHA-256 checksums. Search by batch ID to find the current record. [Official PeptideTrade COA Library](https://peptidetrade.net/coa)

## Release v2026.12.02.1

The 2026-12-02 snapshot covers **96 batch records**, representing 38 catalog products and 95 product-format combinations. Each linked website record includes 20 reported tests with their acceptance criteria and results. Use the batch ID and the exact format together when citing a result.

| File | Contents |
| --- | --- |
| [records.csv](records.csv) | One row per batch for spreadsheet review |
| [records.json](records.json) | Machine-readable batch index |
| [SHA256SUMS.txt](SHA256SUMS.txt) | SHA-256 of each included PDF, using paths relative to the extracted archive |
| [PDF archive](https://github.com/peptidetrade-net/peptidetrade-coa-records/releases/download/v2026.12.02.1/PeptideTrade-COA-PDFs-v2026.12.02.1.zip) | 96 watermarked PDFs and the checksum manifest |
| [CHANGELOG.md](CHANGELOG.md) · [CITATION.cff](CITATION.cff) | Release history and citation metadata |

The CSV and JSON include batch ID, format, website record version, test and publication dates, recorded quality disposition, reported HPLC and MS results and criteria, official record and PDF URLs, and the full PDF checksum. Each row records the disposition as “Not stated in this website record.” Check shipment release and issuer details for the proposed lot. [Batch COA verification guide](https://peptidetrade.net/batch-coa-verification)

## Examples

| Product and format | Batch | Website record version | Reported HPLC purity | Reported average molecular weight |
| --- | --- | --- | --- | --- |
| AHK-Cu, 100 mg | [AU100-PT261025A](https://peptidetrade.net/coa/au100-pt261025a) | 3 | 99.24% | 451.41 Da |
| Glutathione, 600 mg | [GTT600-PT261020A](https://peptidetrade.net/coa/gtt600-pt261020a) | 2 | 99.38% | 307.32 Da |

## Verify the PDF bytes

Download and extract the PDF archive. Run the following command from the extracted directory containing `SHA256SUMS.txt` and `PDF/`. [Versioned release](https://github.com/peptidetrade-net/peptidetrade-coa-records/releases/tag/v2026.12.02.1)

```sh
shasum -a 256 -c SHA256SUMS.txt
```

A successful check confirms that the extracted PDFs match the bytes identified by the release manifest. Compare the full digest with the official record from the same website record version when verifying a separate copy. Save the release tag and checksum together when retaining a copy.

## Document source and citation

PeptideTrade publishes the PDFs as website exports of reported lot data. An original report carries the issuer's identity and approval details. Independent testing requires a separately identified laboratory and evidence of the sample it tested. Shipment release is checked against the proposed lot and shipment documents. [PeptideTrade’s quality document guide](https://peptidetrade.net/quality#documents)

For an analytical result, cite PeptideTrade, the official batch page, the exact format and the website record version. For analyses that use the archived index or files, cite **PeptideTrade (2026), _PeptideTrade COA Records_, version 2026.12.02.1 [data snapshot]**. [Versioned release](https://github.com/peptidetrade-net/peptidetrade-coa-records/releases/tag/v2026.12.02.1)

Report a correction with the batch ID, record version and field in question. [Changelog](CHANGELOG.md) · [Contact PeptideTrade](https://peptidetrade.net/contact)

## Use and rights

Laboratory research by qualified businesses and institutions only. Human and animal use is prohibited. © 2026 PeptideTrade. All rights reserved. For republication or other reuse permissions, [contact PeptideTrade](https://peptidetrade.net/contact).
