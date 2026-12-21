# Changelog

All notable changes to this repository are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The public interface
versioned here is the documentation set: a newly published document is a minor release, a
correction is a patch, and removing or restructuring published material is a major release.

## [Unreleased]

### Added

- docs/quarkylab-spring-2027-readiness/readiness-findings-and-plan-2026-12-18.md: QuarkyLab readiness findings 5, 6 and 7 and the first plan (draft r1, nothing run).
- docs/quarkylab-spring-2027-readiness/pre-g4-evidence-and-gate-split-2026-12-20.md: read-only and offline evidence, and the split of G4 into two approval gates.
- docs/quarkylab-spring-2027-readiness/g4a-data-mount-fix-2026-12-21.md: Gate G4-A, the fix for the failed /data mount.
- docs/quarkylab-spring-2027-readiness/post-apply-gpu-and-slurm-validation-2026-12-21.md: post-apply GPU, CUDA and Slurm validation (Slurm leg unsealed).
- docs/quarkylab-spring-2027-readiness/aar-spring-2027-readiness-2026-12-21.md: after-action report with verified timeline, lessons and open items.
- docs/quarkylab-spring-2027-readiness/README.md: index of the five readiness documents.

## [1.0.0] - 2026-08-04

Platform baseline.

### Added
- Infrastructure reference (`docs/infrastructure.md`) covering nodes, network, storage,
  services and power.
- Delivery record (`docs/roadmap.md`).

### Changed
- README restructured to lead with engineering rather than hardware inventory: value
  proposition, capability table, reader-directed navigation, and four named engineering
  decisions. Inventory relocated to `docs/` unchanged.

### Removed
- `index.html`, which duplicated the personal site and contributed a misleading language
  classification to the repository.
