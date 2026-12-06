# Aging and Functional Specialization

Repository accompanying the manuscript:

**Complementary features of brain-wide activity and large-scale network connectivity reveal distinct aspects of age-related loss of functional specialization**

## Overview

This repository provides canonical task-evoked activity and functional connectivity reference patterns derived from the Human Connectome Project–Aging (HCP-A), along with scripts to facilitate the reproduction and application of two complementary measures of brain functional specialization:

- **Activation selectivity:** The difference in the magnitude of task-evoked activity between canonical and noncanonical brain locations.
- **Connection similarity:** The similarity between an individual's task-state functional connectivity pattern and the canonical task-state functional connectivity pattern.

## Tasks

- GoNoGo
- FaceName
- VisMotor

## Repository Organization

### Activation_Selectivity

- `FullGroup/`: 535 participant full-group canonical activation masks for each task.
- `Scripts/`: Scripts for generating full-group and leave-one-out reference masks and quantifying activation selectivity.

### Connection_Similarity

- `FullGroup/`: 535 participant full-group canonical functional connectivity reference patterns for each task.
- `Scripts/`: Scripts for generating full-group and leave-one-out reference patterns and quantifying connection similarity.

## Reference Patterns and Reproducibility

Full-group reference patterns are provided to facilitate the application of these measures to independent datasets.

Participant-specific leave-one-out reference patterns are not distributed in this repository. Instead, scripts are provided to reproduce these reference patterns using the appropriate HCP-A data and preprocessing procedures.

## Data/Resource Availability

Repository under development.

## Citation

Manuscript in preparation.
