# Design: `atom_bond_set` — materialize a selection as an `OEAtomBondSet`

**Date:** 2026-06-11
**Status:** Approved

## Problem

OESelect can evaluate a selection to atoms (via the `OESelect` predicate,
`select`, `count`) and to residues (via the `selector_set` family), but it has
no way to return an OpenEye `OEAtomBondSet`. Users want the full set of selected
atoms plus every bond whose *both* endpoints are selected, computed in O(N).

There is currently no `OEAtomBondSet`-producing API anywhere in `src/`,
`include/`, `swig/`, `python/`, or the README.

## Semantics

- Include every atom matched by the selection.
- Include a bond **iff both** its begin atom and end atom are selected.
- Do **not** include dangling/boundary bonds (a bond with exactly one selected
  endpoint is excluded).

## Algorithm (O(N), N = atoms + bonds)

Two-pass sweep over a molecule-bound `OESelect`:

1. **Selected-atom mask.** Evaluate the predicate over every atom once,
   recording membership in a `std::vector<bool>` indexed by `atom->GetIdx()`.
   Atom indices in an `OEMolBase` are contiguous `[0, NumAtoms)`, giving O(1)
   lookup. Add each selected atom to the `OEAtomBondSet` via `AddAtom`. — O(A)
2. **Internal bonds.** Iterate `mol.GetBonds()` once; for each bond, look up
   `GetBgn()->GetIdx()` and `GetEnd()->GetIdx()` in the mask. If both are
   selected, `AddBond`. — O(B)

Total O(A + B) = O(N). The mask keeps the bond pass O(1) per bond rather than
re-evaluating the predicate, and mirrors how `Context` already caches distance
results as `std::vector<bool>`. OpenEye's built-in
`OEAtomBondSet::Add(mol, atompred, bondpred)` cannot express the "both
endpoints" rule (no built-in bond predicate for it), so the explicit sweep is
required.

## C++ API surface

New focused unit: `include/oeselect/AtomBondSet.h` + `src/AtomBondSet.cpp`,
included from the umbrella `oeselect.h`. A separate file is chosen over
appending to `ResidueSelector.h` because that header is residue-specific and an
atom+bond set is a distinct concept.

```cpp
namespace OESel {

/// Selected atoms plus every bond whose both endpoints are selected.
OEChem::OEAtomBondSet atom_bond_set(OEChem::OEMolBase& mol, const OESelection& selection);
OEChem::OEAtomBondSet atom_bond_set(OEChem::OEMolBase& mol, const std::string& selection_str);
OEChem::OEAtomBondSet atom_bond_set(const OESelect& selector);

}  // namespace OESel
```

- `mol` is a non-const reference (like `selector_set`) because
  `OEAtomBondSet::AddAtom/AddBond` require mutable `OEAtomBase*`/`OEBondBase*`.
- `OEAtomBondSet` is copyable, so returning by value is clean.
- The first two overloads delegate to the `OESelect`-bound third, matching the
  delegation chain in `ResidueSelector.cpp`.
- New CMake source entry: `src/AtomBondSet.cpp`.

**Lifetime contract** (documented; same as native OE and `OESelect`): the
returned set holds atom/bond pointers into `mol`, so `mol` must outlive the set.

## Python / SWIG bindings

Return a **native `openeye.oechem.OEAtomBondSet`** (not a C++ proxy) using the
zero-copy pointer-swap technique the grid return already uses:

- `_oeselect_wrap_as_oe_atombondset(OEChem::OEAtomBondSet*)` modeled on
  `_oeselect_wrap_as_oe_grid` — imports `openeye.oechem`, constructs an
  `OEAtomBondSet`, swaps its `this->ptr`, deletes the placeholder.
- `%typemap(out) OEChem::OEAtomBondSet*` applying that wrapper.
- Three SWIG-only inline helpers (in the `%{ %}` block, like
  `EvaluateSelection`/`CountSelection`) each returning
  `new OEChem::OEAtomBondSet(OESel::atom_bond_set(...))`, one per overload.
- Python `atom_bond_set(*args)` wrapper mirroring `selector_set(*args)`:
  dispatches on `OESelect` (unwrapping `._cpp_select`), `(mol, selection)`, or
  `(mol, str)`. Exported from `__init__.py`.

## Version bump

Minor bump 1.3.8 → 1.4.0 (new public API), applied consistently to:

- `include/oeselect/oeselect.h` (`OESELECT_VERSION_MINOR`/`PATCH`)
- `CMakeLists.txt` (`project(... VERSION ...)`)
- `pyproject.toml`
- `python/oeselect/__init__.py` (`__version__`, `__version_info__`)
- `swig/oeselect.i` (version macros)

## Tests & docs

- **C++** (`tests/cpp/test_selection.cpp`): aspirin-based cases —
  - `all` yields `NumBonds == mol.NumBonds()` and `NumAtoms == mol.NumAtoms()`;
  - a single-atom selection yields 0 bonds;
  - a two-bonded-atom selection yields exactly the connecting bond;
  - `none` yields an empty set;
  - a boundary case confirming a bond with one endpoint outside the selection
    is excluded.
- **Python** (`tests/python/test_oeselect.py`): parallel cases asserting the
  result is a native `oechem.OEAtomBondSet` with expected
  `NumAtoms()`/`NumBonds()`, plus all three call forms.
- **README**: add an "Atom/Bond Sets" subsection with C++ and Python examples,
  alongside the residue-selector section.

## Out of scope

- No boundary/dangling-bond option.
- No new bond predicate language.
