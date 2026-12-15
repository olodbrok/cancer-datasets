# Cancer Dataset Resources

Curated links to public and semi-public datasets, registries, terminology systems, and APIs relevant to cancer research, oncology analytics, real-world data, and FHIR-based applications.

## Scope

This repository provides dataset links, access notes, and synthetic test data.
See [NOTICE](NOTICE) for Synthea/MITRE attribution and the terms for embedded
terminology.

## OncoParser Test Data

The [FHIR bundles](mcode/) come from the mCODE test dataset with ten years
of medical history. The [synthetic clinical notes](textfiles/) are plain text.
[mCODE Test Data](https://confluence.hl7.org/spaces/COD/pages/80119851/mCODE+Test+Data) ·
[Original mCODE download](https://mitre.box.com/shared/static/7k7lk7wmza4m17916xnvc2uszidyv6vm.zip)

### OncoParser benchmark and output

The benchmark and output each cover 11 synthetic mCODE bundles and 16 synthetic
clinical notes. This sync uses the December 15 OncoParser 3.4.0 companion update
at [commit `98ce300`](https://github.com/olodbrok/oncoparser/commit/98ce300),
with OncoJourney and the shared `oncotx` package at 3.4.0.

| Directory | Contents |
| --- | --- |
| [`benchmark/extract/`](benchmark/extract/) | Reviewed source evidence in `*.evidence.json` using `onco-source-evidence/1`. |
| [`benchmark/journey/`](benchmark/journey/) | Episodes, linked treatment history, and clinical assessments in `*.out.json` using `oncojourney/2`. |
| [`benchmark/sequence/`](benchmark/sequence/) | Reviewed within-note event order for the 16 text benchmarks. |
| [`output/extract/`](output/extract/) | Saved source extraction from the latest run for each case. |
| [`output/journey/`](output/journey/) | Saved journeys for the corresponding output extracts. |

Each extract and journey directory includes `minimal/*.min.txt` for tab-separated review and
`flat/*.flat.txt` for concept comparison. mCODE exports use the `mcode_`
prefix. Text exports use `test_XX`. Evidence files link to the corresponding
input using a repository-relative path. The mCODE bundles and text files match
the reviewed inputs byte for byte.

The publication retains clinical assertions, treatment proposals, chronology,
curation metadata, and available run settings and LLM usage. It omits extraction
diagnostics and unmatched source-concept inventories. Sequence reference
checksums correspond to the published extraction files. The catalog hash is
`119f053de0eca0da123735cd2c2e0b72a95cc2089ddfad1ee1b02a149a065dd9`.

Use the matching `tx_support/tx_metadata.json` from the linked OncoParser
commit to replay a benchmark locally without model calls.

```bash
oncojourney build benchmark/extract/test_01.evidence.json \
  --catalog /path/to/oncoparser/tx_support/tx_metadata.json \
  --sequence-reference benchmark/sequence/test_01.sequence.json \
  --output /tmp/test_01.out.json
```

See [NOTICE](NOTICE) for upstream data and terminology terms. Earlier
snapshots remain available in Git history.

## Dataset Catalog

| Name | Category | Description | Access | Link |
|---|---|---|---|---|
| SEER | Cancer registry | US cancer incidence, survival, and population statistics | Registration required for some data | https://seer.cancer.gov/ |
| Genomic Data Commons | Cancer genomics | NCI cancer genomics and clinical data platform | Open and controlled access | https://gdc.cancer.gov/ |
| ClinicalTrials.gov | Trials | Public registry of clinical studies | Open | https://clinicaltrials.gov/ |
| Synthea | Synthetic data | Synthetic patient records, including FHIR output | Open | https://synthea.mitre.org/ |
| HL7 FHIR | Standard | Healthcare data exchange standard | Open specification | https://hl7.org/fhir/ |
| mCODE | Oncology FHIR model | Minimal Common Oncology Data Elements | Open specification | https://mcodeinitiative.org/ |
| LOINC | Lab terminology | Laboratory and clinical observation codes | Free registration/license | https://loinc.org/ |
| RxNorm | Drug terminology | Normalized drug names and codes | Open via NLM | https://www.nlm.nih.gov/research/umls/rxnorm/ |
| ICD-10-CM | Diagnosis coding | US clinical modification of ICD-10 | Open | https://www.cms.gov/medicare/coding-billing/icd-10-codes |
| SNOMED CT | Clinical terminology | Comprehensive clinical terminology | License-dependent by country | https://www.snomed.org/ |

## Categories

- Cancer registries
- Cancer genomics
- Real-world data
- Synthetic data
- Clinical trials
- Terminologies
- FHIR and oncology standards
- Drug and treatment resources

## Notes on Use

Always check the original source license, access terms, citation requirements, and redistribution rules before using a dataset.

## Contributing

Suggestions are welcome. Please include:

- Dataset name
- Short description
- Link
- Access requirements
- License or usage restrictions
- Suggested category

## License

The repository's original material is licensed under [Apache 2.0](LICENSE).
See [NOTICE](NOTICE) for the terms on source data and terminology.

## Citations
Jason Walonoski, Mark Kramer, Joseph Nichols, Andre Quina, Chris Moesel, Dylan Hall, Carlton Duffett, Kudakwashe Dube, Thomas Gallagher, Scott McLachlan, Synthea: An approach, method, and software mechanism for generating synthetic patients and the synthetic electronic health care record, Journal of the American Medical Informatics Association, Volume 25, Issue 3, March 2018, Pages 230–238, https://doi.org/10.1093/jamia/ocx079
