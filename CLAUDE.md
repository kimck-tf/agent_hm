# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository implements an end-to-end automation system for CAE (Computer-Aided Engineering) workflows:

**Pipeline: CATIA → HyperMesh → Abaqus**

The system automates:
1. Importing 3D CATIA geometry with metadata preservation
2. Intelligent mesh generation using HyperMesh BatchMesher
3. Shape optimization via HyperMorph morphing
4. Abaqus solver execution with error handling and self-healing
5. Automated result extraction from ODB files

## Architecture

### Scripting Languages
- **Tcl/Tk**: HyperMesh automation (import, meshing, morphing, export)
- **Python**: Abaqus control (job submission, monitoring, post-processing via ODB API)

### Key Modules (expected structure)
```
Scripts/
  hm_import.tcl    # Geometry import and metadata handling
  hm_mesh.tcl      # BatchMesher configuration and mesh generation
  hm_bc.tcl        # Boundary conditions and load set creation
  hm_morph.tcl     # HyperMorph shape optimization
  abq_run.py       # Abaqus job execution and error handling
  abq_post.py      # ODB result extraction
```

### Directory Structure for Optimization Runs
```
Optimization_Loop_vXX/
  Run_XXXX/
    input.catpart
    mesh.hm
    analysis.inp
    analysis.odb
    result_summary.json
```

## Key Technical Concepts

### CATIA Import
- Use `ct_reader.ini` with `@AttributesAsMetadata="on"` to preserve material and thickness data
- Publication names from CATIA become identifiers for boundary condition automation
- Component naming conventions (e.g., `_SOL_` for solid, `_SHL_` for shell) drive mesh parameter selection

### HyperMesh Commands
- `*feinputwithdata2` - CAD import with options
- `*feinputpreserveincludefiles` - Preserve assembly hierarchy
- `*createmark`, `hm_getmark`, `hm_getentityvalue` - Entity queries
- `*morphvolumeenclose`, `*morphvolumesplit`, `*morphvolumeregister` - Morph volume creation
- `*morphhandlepertxyz`, `*save_shape` - Shape definition for optimization
- `*feoutputwithdata` - Export to Abaqus .inp

### Abaqus Control
- Use `waitForCompletion()` with timeout handling, or monitor `.lck`/`.sta` files
- Parse `.msg` files for error keywords:
  - `"TIME INCREMENT REQUIRED IS LESS THAN MINIMUM"` → convergence failure
  - `"EXCESSIVE DISTORTION"` → mesh quality issue (triggers remeshing feedback)
- Extract results via `odbAccess` module targeting predefined node/element sets

## Execution Modes

Run all processes in headless/batch mode:
- HyperMesh: `hmbatch -tcl main_process.tcl`
- Abaqus: `abaqus job=job_name interactive` or `abaqus python run_driver.py`

## Design Principles

- **Semantic continuity**: Use named entities (not IDs) for robust design change handling
- **Self-healing loops**: Automatically adjust mesh or solver parameters on failure
- **Metadata-driven**: Material properties and thicknesses flow from CAD attributes
- **Modular scripts**: Each processing stage is independently executable and testable
