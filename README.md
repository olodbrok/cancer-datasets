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

### OncoParser benchmark

The published benchmark covers 11 synthetic mCODE bundles and 16 synthetic
clinical notes. It comes from OncoParser's curated `benchmark/` and includes
both source evidence and the patient journeys derived from it.

| Directory | Contents |
| --- | --- |
| [`benchmark/extract/`](benchmark/extract/) | Reviewed source evidence in `*.evidence.json` using `onco-source-evidence/1`. |
| [`benchmark/journey/`](benchmark/journey/) | Episodes, linked treatment history, and clinical assessments in `*.out.json` using `oncojourney/2`. |

Each directory includes `minimal/*.min.txt` for tab-separated review and
`flat/*.flat.txt` for concept comparison. mCODE exports use the `mcode_`
prefix. Text exports use `test_XX`. Evidence files link to the corresponding
input using a repository-relative path. The mCODE bundles and text files match
the reviewed inputs byte for byte.

The benchmark was seeded from OncoParser commit
`944f1a60170567693386444671a0dce3feac88b4`. The catalog hash is
`44754304d54eb453f56faeb997d2a45b67d12367d6b1c52c681accf447c35f9c`.
The original extracts replayed with OncoJourney 3.1.0 at commit
`99d277d9a3eec4d72933e607cfc4a48b976e66f1`, oncotx 3.1.0, and the matching
`tx_support/tx_metadata.json`. Replay runs locally without a model call.
The saved journeys preserve the benchmark for comparison. Replaying with the
current builder can change dates or evidence links while retaining the same
set of final concepts.

The December 11 benchmark refresh adds the historical initial diagnosis events
for `test_03`, `test_04`, and `test_05`. The breast diagnosis in `test_05` is dated
2023. The other dates are unknown. This copy also includes the December 10
OncoParser benchmark additions for qualitative low hemoglobin in the journeys.

The December 13 publication adds five synthetic notes, `test_12` through
`test_16`, and their reviewed extraction and journey benchmarks from
[OncoParser v3.4.0](https://github.com/olodbrok/oncoparser/tree/v3.4.0/benchmark).
Their saved catalog hash identifies the catalog used. The existing benchmarks
for the first 11 notes and the mCODE cohort retain their original provenance.

```bash
oncojourney build benchmark/extract/test_01.evidence.json \
  --catalog /path/to/oncoparser/tx_support/tx_metadata.json \
  --output /tmp/test_01.out.json
```

The publication copy preserves clinical assertions, proposals, source
references, and curation metadata. It omits extraction diagnostics and
inventories of unmatched source concepts. See [NOTICE](NOTICE) for upstream
terminology terms. The [3.0.0 snapshot](https://github.com/olodbrok/cancer-datasets/tree/c8df00ce6e58c5b8e012f5715e289fa34c712a53/output/extract)
is available in Git history.

### Latest OncoParser run

[`output/extract/`](output/extract/) and [`output/journey/`](output/journey/)
contain the December 11, 2026 run for the original 22 synthetic cases, with flat and
minimal exports for both stages. Use the curated files under `benchmark/` as
the comparison reference. This publication retains the run settings and LLM
usage and uses repository-relative paths to the source files.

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
