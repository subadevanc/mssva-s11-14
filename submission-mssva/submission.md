## MSSVA Software Security Investigation — dataproc-agent

Role: Security Researcher  
Lab: Software Security Lab (HPRCSE)

This submission documents a design-aware security investigation of the
`dataproc-agent` system. The work focuses on understanding internal assumptions,
adding instrumentation for visibility, and identifying security-relevant
failures without exploitation or remediation.

Exactly five required flags are reported, supported by static analysis,
dynamic analysis, instrumentation, and fuzzing observations.
