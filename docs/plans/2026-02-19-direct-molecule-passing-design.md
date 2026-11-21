# Design: Direct Molecule Passing and API Parity

## Problem

The current SWIG bindings serialize OpenEye molecules to SMILES strings in Python, pass the string to C++, and reconstruct a new molecule. This destroys 3D coordinates, residue information, chain IDs, atom names, and secondary structure assignments -- breaking most selection keywords beyond `elem` and `index`.

The OpenEye convention (and the oemmpa project) passes `OEMolBase` objects directly between Python and C++ using a cross-module SWIG typemap. The original Python oeselect package has a richer API that the C++ bindings should match.

## Goals

1. Replace SMILES-based molecule passing with direct `OEMolBase` passing (oemmpa pattern)
2. Achieve full API parity with the original Python oeselect package (excluding Schrodinger-specific features and box/xbox predicates)
3. Implement new features (Selector, OEResidueSelector, custom predicates, utility functions) in C++ with SWIG exposure

## Non-Goals

- Schrodinger ASL conversion (`selectors_to_asl`)
- `box`/`xbox` predicates (users can use `around`/`xaround`)
- Context manager for `select()` (no resource management benefit)

---

## Architecture

### Layer 1: SWIG Typemaps

Adopt the oemmpa cross-module SWIG type bridging pattern. OpenEye's Python bindings register molecules as `OEGraphMolWrapper *` in a separate SWIG runtime type table. Our module registers `OEChem::OEMolBase *`. SWIG's automatic cross-module linking doesn't resolve these different names.

The typemap bridges this by:
1. First trying SWIG's normal `SWIG_ConvertPtr`
2. Falling back to Python `isinstance(obj, oechem.OEMolBase)` check
3. Extracting the C++ pointer from the SWIG object's `.this` attribute

Three typemaps are needed:
- `OEChem::OEMolBase&` (non-const, for `OESelect` constructor -- needs mutable access for caching)
- `const OEChem::OEMolBase&` (const, for utility functions)
- `const OEChem::OEAtomBase&` (for `OESelect::operator()` to receive atoms from Python)

Each has a matching `typecheck` for SWIG overload resolution.

### Layer 2: New C++ Components

All new features are implemented in C++ for performance and consistency:

#### `ResidueSelector.h` / `ResidueSelector.cpp`

**`Selector` struct** -- Identifies a unique residue position:
```cpp
struct Selector {
    std::string name;           // Residue name (e.g., "ALA")
    int residue_number;         // Sequence number
    std::string chain;          // Chain ID
    std::string insert_code;    // PDB insert code (default " ")

    // Construction
    static Selector FromAtom(const OEChem::OEAtomBase& atom);
    static Selector FromResidue(const OEChem::OEResidue& res);
    static Selector FromString(const std::string& selector_str);
    std::string ToString() const;  // "ALA:123: :A" format

    // Comparison (chain, residue_number, insert_code)
    bool operator<(const Selector& other) const;
    bool operator==(const Selector& other) const;
    // ... other comparison operators
};
```

**`OEResidueSelector` class** -- Predicate matching atoms by residue selector:
```cpp
class OEResidueSelector : public OESystem::OEUnaryPredicate<OEChem::OEAtomBase> {
public:
    explicit OEResidueSelector(const std::string& selector_str);
    explicit OEResidueSelector(const std::set<Selector>& selectors);

    bool operator()(const OEChem::OEAtomBase& atom) const override;
    OESystem::OEUnaryFunction<OEChem::OEAtomBase, bool>* CreateCopy() const override;

private:
    std::set<Selector> selectors_;
};
```

**Utility functions:**
```cpp
// Parse selector string ("ALA:123: :A,GLY:124: :A") into set
std::set<Selector> ParseSelectorSet(const std::string& selector_str);

// Extract unique selectors from molecule (optionally filtered)
std::set<Selector> MolToSelectorSet(const OEChem::OEMolBase& mol);

// Extract unique selector strings from molecule with a selection applied
std::set<std::string> StrSelectorSet(OEChem::OEMolBase& mol, const std::string& selection_str);

// Extract selector string from an atom
std::string GetSelectorString(const OEChem::OEAtomBase& atom);
```

#### `CustomPredicates.h` / `CustomPredicates.cpp`

**`OEHasResidueName`** -- Case/whitespace-insensitive residue name matching:
```cpp
class OEHasResidueName : public OESystem::OEUnaryPredicate<OEChem::OEAtomBase> {
public:
    explicit OEHasResidueName(const std::string& residue_name,
                              bool case_sensitive = false,
                              bool whitespace = false);
    bool operator()(const OEChem::OEAtomBase& atom) const override;
    OESystem::OEUnaryFunction<OEChem::OEAtomBase, bool>* CreateCopy() const override;
};
```

**`OEHasAtomNameAdvanced`** -- Case/whitespace-insensitive atom name matching:
```cpp
class OEHasAtomNameAdvanced : public OESystem::OEUnaryPredicate<OEChem::OEAtomBase> {
    // Same interface as OEHasResidueName but operates on atom names
};
```

### Layer 3: Updated SWIG Interface

**Remove:** SMILES-based `EvaluateSelection` and `CountSelection` C++ helpers.

**Expose directly:**
- `OESelect` class (constructor takes `OEMolBase&`, has `__call__`, `__iter__`, `GetSelection()`)
- `Selector` struct (with all factory methods and `ToString()`)
- `OEResidueSelector` class
- `OEHasResidueName` and `OEHasAtomNameAdvanced` classes
- All utility functions: `ParseSelectorSet`, `MolToSelectorSet`, `StrSelectorSet`, `GetSelectorString`

**New bulk helpers** (replace SMILES-based ones):
```cpp
std::vector<unsigned int> EvaluateSelection(OEChem::OEMolBase& mol, const std::string& selection_str);
unsigned int CountSelection(OEChem::OEMolBase& mol, const std::string& selection_str);
```

These create a temporary `OESelect`, iterate atoms in C++, and return results in a single roundtrip.

### Layer 4: Python API

The Python layer provides thin wrappers for ergonomic usage:

**`OESelect` wrapper** -- inherits `oechem.OEUnaryAtomPred` for OpenEye compatibility:
```python
class OESelect(oechem.OEUnaryAtomPred):
    def __init__(self, mol, sele=None):
        super().__init__()
        self._mol = mol
        self._cpp_select = _oeselect.OESelect(mol, sele if isinstance(sele, str) else sele)

    def __call__(self, atom):
        return self._cpp_select(atom)

    def __iter__(self):
        return self._mol.GetAtoms(self)

    def CreateCopy(self):
        return OESelect(self._mol, self._cpp_select.GetSelection()).__disown__()
```

This is needed because `mol.GetAtoms(pred)` requires an `oechem.OEUnaryAtomPred`, and our SWIG-wrapped C++ `OESelect` is a different SWIG type. The Python wrapper bridges this.

**Convenience functions:**
```python
def select(mol, selection_str):
    """Return list of matching atom indices (bulk, fast)."""
    return list(EvaluateSelection(mol, selection_str))

def count(mol, selection_str):
    """Return count of matching atoms (bulk, fast)."""
    return CountSelection(mol, selection_str)

def parse(selection_str):
    """Parse and return OESelection object."""
    return OESelection.Parse(selection_str)

def str_selector_set(mol, selection_str):
    """Return set of selector strings for matching atoms."""
    return StrSelectorSet(mol, selection_str)
```

---

## Files Modified

| File | Changes |
|------|---------|
| `swig/oeselect.i` | Add typemaps, expose OESelect/Selector/predicates, remove SMILES helpers |
| `swig/CMakeLists.txt` | Add new source files to build |
| `CMakeLists.txt` | Add new source files |
| `python/oeselect/oeselect.py` | Auto-regenerated by SWIG |
| `python/oeselect/__init__.py` | Update exports, add Python OESelect wrapper |
| `tests/python/test_oeselect.py` | Rewrite for direct molecule passing, add new feature tests |
| `README.md` | Update examples |
| `docs/getting-started/quickstart.rst` | Update examples |
| `docs/python-lib/index.rst` | Update API reference |

## New Files

| File | Purpose |
|------|---------|
| `include/oeselect/ResidueSelector.h` | `Selector` struct, `OEResidueSelector` class, utility function declarations |
| `src/ResidueSelector.cpp` | Implementation |
| `include/oeselect/CustomPredicates.h` | `OEHasResidueName`, `OEHasAtomNameAdvanced` declarations |
| `src/CustomPredicates.cpp` | Implementation |

## Verification

1. Build C++ and run existing tests (should still pass -- no C++ API changes to existing code)
2. Build SWIG bindings and run Python tests with direct molecule passing
3. Verify distance-based selections work (they require 3D coordinates)
4. Verify residue/chain info selections work (they require OEResidue data)
5. Verify `OESelect` works with `mol.GetAtoms(pred)` and `oechem.OECount(mol, pred)`
6. Grep for stale SMILES-based patterns
