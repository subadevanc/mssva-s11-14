# Telemetry Gaps Analysis

## Problem
The system logs only:
- Header metadata (`record_count`, `flags`)
- Final aggregate statistics

No telemetry is emitted for:
- Parsing failures
- Invalid record drops
- Early termination conditions
- Header/record inconsistencies

## Example

### Malformed Input
```text
[SEC]record_count:65535
[SEC]flags:0
[STATS] records_processed=0 invalid_records=0
