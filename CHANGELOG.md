# Changelog

All notable changes to the pipeline-recalibrate-BAM pipeline.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update release action to use GitHub App

## [3.1.1] - 2026-12-04

### Changed

- Trigger Nextflow configuration tests with `pull_request` instead of `pull_request_target`

## [3.1.0] - 2026-11-20

### Changed

- Disable `ociAutoPull` when library or cache dir is given

## [3.0.1] - 2026-11-09

### Fixed

- Sanitize sample IDs consistently in contamination QC so samples whose IDs change when sanitized (e.g. `WGS_IL_T_1`) are no longer dropped from `run_CalculateContamination_GATK` ([#27](https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/issues/27))
- Sanitize sample IDs when selecting interval BAMs for deletion so `remove_interval_BAMs` still matches samples after the contamination QC change

## [3.0.0] - 2026-10-30

### Changed

- Update to support Nextflow v25.10.5

## [2.6.0] - 2026-10-14

### Added

- Add support for `BWA-MEM3` aligner source.

## [2.5.2] - 2026-10-09

### Changed

- Update config submodule to fix task property access

## [2.5.1] - 2026-10-06

### Changed

- Update module submodule with CRAM validation handling

## [2.5.0] - 2026-08-28

### Changed

- Tar process logs on success

## [2.4.0] - 2026-08-21

### Changed

- Update GATK to `v4.7.0.0`

## [2.3.0] - 2026-07-20

### Added

- Add support for `minibwa` aligner source

## [2.2.0] - 2026-07-08

### Added

- Add Singularity containerization profile

## [2.1.0] - 2026-05-29

### Removed

- Usage of `addParams`

### Fixed

- Proper following of `save_intermediate_files` param with QC process

## [2.0.0] - 2026-04-23

### Added

- Options for selecting combination of BQSR and IndelRealignment
- Resource allocations for validation process
- `GatherBamFiles` for merging chromosome-parallelized BAMs
- Add containerization profiles

### Changed

- Update to branch of `pipeline-Nextflow-config`
- Replace node-specific configs with computed `resources.json` file
- Use `resource_handler.handle_resources()`
- Output per-sample BAMs from IndelRealignment using `--nWayOut`
- Run `ApplyBQSR` per-sample and per-interval rather than just per-interval
- Parallelize `BaseRecalibrator` to run per-sample and per-interval
- Parallelize `PileupSummaries`
- Use `TheBoutrosLab` submodules
- Update GATK to `v4.6.2.0`
- Update Picard to `v3.4.0`
- Update SAMtools to `v1.23`

## [1.0.2] - 2024-10-08

### Added

- Add release management workflows from `tool-create-release`

### Changed

- Use `run_validate_PipeVal_with_metadata` to gate on validation
- Move index/dictionary file discovery to configuration stage
- Include all parameters from `default.config` in the README

## [1.0.1] - 2024-05-29

### Changed

- Update Nextflow configuration test workflows
- Use `methods.setup_process_afterscript()` for process logs

### Fixed

- Resolve interval path for original given intervals to ensure the index file for intervals is found when present

## [1.0.0] - 2024-03-13

### Added

- Sort BAMs before merging for consistent order of output BAM @PG header lines
- Add NFTest case
- Add new flow diagram to README
- Add additional details to Pipeline Steps section of README
- Option to provide base recalibration tables for any subset of samples to skip `BaseRecalibrator`
- Output pipeline parameters to log directory using `store_object_as_json`
- Add Action to deploy documentation to GitHub Pages
- Add Nextflow configuration test action and two regression tests
- Add requirements to README

### Changed

- Use modularized `set_env` function
- Use modularized `check_limits` function

## [1.0.0-rc.4] - 2023-09-29

### Fixed

- Resource updater to allow update for all processes
- Channel handling to save contamintion estimate files

## [1.0.0-rc.3] - 2023-08-09

### Added

- Customization options for which input BAMs to delete with metapipeline

## [1.0.0-rc.2] - 2023-08-02

### Added

- Custom resource allocation updates through configuration parameters

## [1.0.0-rc.1] - 2023-07-27

### Added

- Basic configuration setup
- Input YAML templates and handling
- Per-patient input YAML handling
- Interval splitting process, either per-chromosome by default or scattered
- Indel Realignment workflow
- BQSR workflow
- Merging workflow
- Contamination and depth of coverage processes
- Input deletion
- Intermediate file deletion
- Schema validation
- Documentation

[1.0.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v1.0.0-rc.4...v1.0.0
[1.0.0-rc.1]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/releases/tag/v1.0.0-rc.1
[1.0.0-rc.2]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v1.0.0-rc.1...v1.0.0-rc.2
[1.0.0-rc.3]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v1.0.0-rc.2...v1.0.0-rc.3
[1.0.0-rc.4]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v1.0.0-rc.3...v1.0.0-rc.4
[1.0.1]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v1.0.0...v1.0.1
[1.0.2]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v1.0.1...v1.0.2
[2.0.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v1.0.2...v2.0.0
[2.1.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.0.0...v2.1.0
[2.2.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.1.0...v2.2.0
[2.3.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.2.0...v2.3.0
[2.4.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.3.0...v2.4.0
[2.5.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.4.0...v2.5.0
[2.5.1]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.5.0...v2.5.1
[2.5.2]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.5.1...v2.5.2
[2.6.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.5.2...v2.6.0
[3.0.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v2.6.0...v3.0.0
[3.0.1]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v3.0.0...v3.0.1
[3.1.0]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v3.0.1...v3.1.0
[3.1.1]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v3.1.0...v3.1.1
[unreleased]: https://github.com/TheBoutrosLab/pipeline-recalibrate-BAM/compare/v3.1.1...HEAD
