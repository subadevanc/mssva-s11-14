# System Overview

## Application
**dataproc-agent** is a binary file processing utility designed to parse
a proprietary input format consisting of a fixed-size header followed
by multiple variable-length records.

## High-Level Flow
1. Read file header
2. Extract metadata fields:
   - record_count
   - flags
3. Allocate memory based on header values
4. Parse records sequentially
5. Validate records
6. Process valid records
7. Emit summary statistics

## Trust Model
- Input files are treated as *trusted* and *well-formed*
- Header fields directly influence allocation and control flow
- Minimal defensive validation is performed

## Execution Modes
- **Normal mode**: conservative record processing
- **FAST_MODE** (`DATAPROC_FAST=1`):
  - Optimized path
  - Reduced checks
  - Increased risk surface

## Security-Relevant Components
- `parser.c` – header parsing
- `record.c` – memory allocation
- `memory.c` – payload copying
- `validate.c` – record validation
- `main.c` – orchestration and telemetry
