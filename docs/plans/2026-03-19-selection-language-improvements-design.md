# Selection Language Improvements Design

**Date:** 2026-03-19
**Status:** Draft
**Source:** Ported from 3dmol-js-gui selection language enhancements

## Summary

Three targeted improvements to the oeselect selection language, informed by
comparing with the 3dmol-js-gui implementation:

1. New `capping`/`caps` keyword for terminal capping groups
2. Expanded protein residue recognition (10 additional variants)
3. Bug fix: incorrect solvent residue code (`MET` -> `MOH`)

## 1. `capping` / `caps` Keyword

### Motivation

Terminal capping groups (ACE, NME) are commonly used in MD simulations and
need to be selected or excluded independently. Currently the only way to
select them is `resn ACE+NME`.

### Behavior

- `capping` or `caps` selects all atoms in residues named ACE or NME.
- ACE/NME remain classified as PROTEIN in the Tagger. The `protein` keyword
  continues to include capping residues.
- `protein and not capping` excludes caps from a protein selection.
- Canonical form: `"capping"`.

### Implementation

**Approach:** Simple residue-name predicate (no Tagger or ComponentFlag changes).

| File | Change |
|------|--------|
| `include/oeselect/Predicate.h` | Add `CAPPING` to `PredicateType` enum |
| `include/oeselect/predicates/ComponentPredicates.h` | Add `CappingPredicate` class declaration |
| `src/Predicate.cpp` | Add `CappingPredicate::Evaluate()` checking residue name against `{"ACE", "NME"}` |
| `src/Parser.cpp` | Add PEGTL grammar rules for `capping`/`caps` in `specifier` rule alongside other component keywords; action creates `CappingPredicate` |
| `swig/oeselect.i` | Add `CAPPING` to the duplicated `PredicateType` enum so Python bindings stay in sync |
| Tests | Parser tests, evaluation tests, `ContainsPredicate(CAPPING)` introspection test |

### CappingPredicate class

```cpp
class CappingPredicate : public Predicate {
public:
    bool Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const override;
    [[nodiscard]] std::string ToCanonical() const override { return "capping"; }
    [[nodiscard]] PredicateType Type() const override { return PredicateType::CAPPING; }
};
```

`Evaluate()` gets the residue name via `OEAtomGetResidue().GetName()` and
compares directly against `"ACE"` and `"NME"` — consistent with how
`ResnPredicate` works (no whitespace trimming, matching raw residue names).

## 2. Expanded Protein Residue List

### Motivation

The 3dmol-js-gui recognizes 10 additional amino acid variants that oeselect
currently misses. These are commonly encountered in PDB structures and MD
force fields.

### Residues to add to `AMINO_ACIDS` in `Tagger.cpp`

| Code | Description |
|------|-------------|
| MSE | Selenomethionine (common in X-ray crystallography) |
| SEC | Selenocysteine (21st amino acid) |
| PYL | Pyrrolysine (22nd amino acid) |
| ASX | Ambiguous ASP/ASN |
| GLX | Ambiguous GLU/GLN |
| HSD | Histidine delta-protonated (CHARMM naming, equivalent to HID) |
| HSE | Histidine epsilon-protonated (CHARMM naming, equivalent to HIE) |
| HSP | Histidine doubly-protonated (CHARMM naming, equivalent to HIP) |
| CYM | Deprotonated cysteine |
| LYN | Neutral (deprotonated) lysine |

### Implementation

Single change to `src/Tagger.cpp`: add these 10 codes to the `AMINO_ACIDS`
set alongside the existing protonation state entries.

## 3. Bug Fix: `MET` in Solvents

### Problem

`MET` appears in the `SOLVENTS` set (`Tagger.cpp:73`), but `MET`
(methionine) is also in `AMINO_ACIDS`. Since `AMINO_ACIDS` is checked first
in `classify_residue()`, the solvent entry is dead code.

### Fix

Replace `MET` with `MOH` (the correct PDB 3-letter code for methanol) in the
`SOLVENTS` set.

## Documentation Updates

- `README.md`: Add `capping`/`caps` to the keyword reference table.

## Testing

### Capping keyword
- Parser tests: `capping` and `caps` parse correctly, combine with logical
  operators (e.g., `protein and not capping`).
- Evaluation tests: `capping` matches atoms in ACE/NME residues, does not
  match standard amino acids (ALA, GLY, etc.).
- `ContainsPredicate(PredicateType::CAPPING)` introspection test.
- Compound test: `protein and not capping` selects standard residues but
  excludes ACE/NME.

### Expanded protein residues
- Existing `protein` tests continue to pass (ACE/NME still classified as
  PROTEIN).
- Verify new amino acid codes (MSE, SEC, PYL, ASX, GLX, HSD, HSE, HSP,
  CYM, LYN) are recognized by the `protein` keyword.

### Solvent bug fix
- Verify `MOH` is classified as SOLVENT.
- Verify `MET` continues to be classified as PROTEIN.
