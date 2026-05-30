# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

## [Unreleased]

---

## [0.1.1] - 2026-04-27

### Added

Regime verification integration via `se-regimes` dependency

- `verify-regimes` CLI command
- `src/se_mapping_education_math_g8/verify_regimes.py`
- `cases/education/math/g8/` case suite (39 cases, 39 passing)
- `reports/stress_report.md` generated artifact

Mapping-grounded stress-test suite:

- 39 cases
- 39 passing
- Real source artifacts referenced in the report `source` column
- Six framework families represented: NAEP, CCSS, Finland, Norway, PISA, Singapore

CTX decomposition cases across multiple framework structures:

- NAEP: ENR, CTX, NOR, OBL, OCC, REC baseline Grade 8 coverage
- CCSS: CTX decomposition
  (Grade 8 domain decomposition into EE and SP subcontexts)
- Finland: CTX decomposition
  (lower-secondary grade-band decomposition, grades 7-9 -> per grade)
- Norway: CTX decomposition
  (lower-secondary grade-band decomposition, grades 8-10 -> per-grade, sharper structural break)
- PISA: CTX decomposition
- (age-15, age-band, first non-grade-banded context)
- Singapore: CTX decomposition + high-confidence equivalence NOR cases
  (Secondary 2 topic decomposition)

Cross-jurisdiction ENR cases:

- Singapore and Norway mapped to the same NOR locus, `nor.math.g8.solve_linear_eq_one_var`
- Finland and Singapore mapped to the same NOR locus
- Confirms ENR-L preserves shared locus identity across frameworks
- Confirms ENR-I breaks at the curriculum artifact boundary

Expanded NOR cases for new statistics targets:

- `nor.math.g8.describe_variability`
- `nor.math.g8.compute_simple_probability`
- `nor.math.g8.compare_distributions`
- `nor.math.g8.compute_mean`
- `nor.math.g8.compute_median`
- (Singapore equivalence)

- PISA one-to-many alignment cases:
  - `PISA.Math.UncertaintyAndData` evaluated against multiple NOR targets independently
  - Confirms NOR-C evaluation is independent of alignment cardinality

- CI workflow: `.github/workflows/verify-regimes.yml`
  - Runs on push, pull request, and `workflow_dispatch`
  - Supports `workflow_call` with `cases_path` and `report_path` inputs for admin aggregation
  - Uploads `stress_report.md` as a build artifact

---

## [0.1.0] - 2026-04-26

### Added

- Initial repository scaffold with `src/`, `data/`, and `docs/` structure
- Context declarations for NAEP, CCSS, Finland, Norway, PISA, and Singapore
- NOR definitions for Grade 8 mathematics (linear equations, statistics, probability)
- Mapping files for NAEP Grade 8 mathematics:
  - linear equations
  - statistics and probability
- Validation module for mapping files (`validate`)
- Coverage matrix generation (`matrix`)
- CLI entry points (`python -m se_mapping_education_math_g8 validate|matrix|sort`)
- Validation, matrix, and sort via `se-mapping-education` shared library
- Initial multi-system coverage matrix (NAEP, CCSS, PISA, Singapore, Finland, Norway)

---

## Notes on versioning and releases

- We use **SemVer**:
  - **MAJOR** – breaking changes to artifact structure or validation semantics
  - **MINOR** – backward-compatible additions to schema or validation rules
  - **PATCH** – fixes, documentation, tooling
- Versions are driven by git tags. Tag `vX.Y.Z` to release.
- Docs are deployed per version tag and aliased to **latest**.
- Sample commands:

```shell
# as needed
git tag -d v0.1.1
git push origin :refs/tags/v0.1.1

# new tag / release
git tag v0.1.1 -m "0.1.1"
git push origin v0.1.1
```

[Unreleased]: https://github.com/structural-explainability/se-mapping-education-math-g8/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/structural-explainability/se-mapping-education-math-g8/releases/tag/v0.1.1
[0.1.0]: https://github.com/structural-explainability/se-mapping-education-math-g8/releases/tag/v0.1.0
