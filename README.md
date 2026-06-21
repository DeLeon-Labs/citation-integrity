# Citation Integrity

Citation Integrity is a planned DeLeon Labs plugin for showing whether claims and
references remain traceable, supported, and accurately represented.

## Status

Foundation. The product charter is defined; implementation has not started.

## Product boundary

Citation Integrity owns citation parsing, claim-to-source inspection, integrity
findings, uncertainty reporting, and re-verification. It does not choose the
user's argument, discover sources for general inspiration, or rewrite notes.

## Ecosystem relationship

Citation Integrity consumes claims, citations, and source references from a
bounded context package and returns evidence-linked findings. The canonical
charter and shared contracts live in the [DeLeon Labs Manual](https://github.com/DeLeon-Labs/lab-manual).

## Next milestone

Prototype one claim-and-source inspection flow that distinguishes verified,
unsupported, stale, and unresolvable evidence.
