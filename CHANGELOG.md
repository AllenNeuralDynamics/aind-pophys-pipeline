## [4.0.2](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/compare/v4.0.1...v4.0.2) (2026-12-15)


### Bug Fixes

* **pipeline:** default to a native v2 session and stop publishing pair files ([#78](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/78)) ([db919c4](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/commit/db919c44a8b0537631a6e91c399de353f846b7bd))



## [4.0.1](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/compare/v4.0.0...v4.0.1) (2026-11-21)


### Bug Fixes

* **pipeline:** complete SLURM and local results with relative input names ([#74](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/74)) ([48a5299](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/commit/48a52995a5a1fc53c40c0ad72bf945a8aad08c3b)), closes [#56](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/56) [#60](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/60) [#56](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/56) [#57](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/57)



# [4.0.0](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/compare/v3.0.0...v4.0.0) (2026-11-20)


* feat(pipeline)!: one main.nf for Code Ocean, SLURM and local runs (#68) ([686bd50](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/commit/686bd50162a49633ea04b3b3712132dd6e046f44)), closes [#68](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/68)


### BREAKING CHANGES

* the session is passed as --ophys_mount_url and has no default; process_versions_custom.env keys are <STEP>_LIBRARY_REPO and <STEP>_LIBRARY_COMMIT; upgrade_legacy_metadata is no longer a parameter; step capsules are no longer used.



# [3.0.0](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/compare/v2.1.0...v3.0.0) (2026-11-05)


### Features

* aind-data-schema v2 pophys pipeline ([#62](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/62)) ([5f17f0b](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/commit/5f17f0bdd52b495701adcb478bf39dc5540d261d))


### BREAKING CHANGES

* input assets must carry aind-data-schema v2 metadata, and every step writes v2 processing.json and quality_control.json; the QC aggregator step is removed.



# [2.1.0](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/compare/v2.0.0...v2.1.0) (2026-07-28)


### Features

* v1 qc patch ([#56](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/56)) ([#57](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/issues/57)) ([e735c3e](https://github.com/AllenNeuralDynamics/aind-pophys-pipeline/commit/e735c3e14e9f391d513ac0903fd8fbe7d721db2b))



