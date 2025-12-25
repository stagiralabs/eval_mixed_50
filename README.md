# eval_mixed_50

## Overview
Mixed theorems from all sources

## What This Eval Tests
Cross-domain generalization across multiple mathematical areas

## Dataset Size
50 theorems

## Files
- `Library/` - Theorem files with `@[target]` annotations and `sorry` proofs
- `Library.lean` - Root import file
- `lakefile.lean` - Lake build configuration
- `lake-manifest.json` - Dependency manifest

## Source
Randomly sampled theorems from Mathlib, PFR, HepLean, Carleson, ConNF, PrimeNumberTheoremAnd

## Usage with Agora
```bash
lake update
lake build
```
Then point Agora to this repository URL.

## Dependencies
- Lean 4 (v4.17.0)
- Mathlib4 (v4.17.0)
- VerifiedAgora
