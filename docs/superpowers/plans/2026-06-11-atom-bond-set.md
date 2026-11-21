# atom_bond_set Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add an `atom_bond_set` API (C++ and Python) that materializes a selection into an OpenEye `OEAtomBondSet` containing the selected atoms plus every bond whose both endpoints are selected, in O(N).

**Architecture:** A new focused C++ unit (`AtomBondSet.h`/`.cpp`) provides three `lower_snake_case` free-function overloads mirroring the existing `selector_set` family. The implementation does a two-pass O(atoms+bonds) sweep using a `std::vector<bool>` selection mask. SWIG bindings return a *native* `openeye.oechem.OEAtomBondSet` via the same zero-copy pointer-swap helper already used for `OEScalarGrid`. The Python public wrapper mirrors `selector_set(*args)`.

**Tech Stack:** C++17, OpenEye OEChem Toolkit, CMake, GoogleTest, SWIG 4, pytest.

---

## Background / Key Facts (read before starting)

- **No existing API** returns an `OEAtomBondSet`. The closest patterns are the `selector_set` free-function family (`src/ResidueSelector.cpp`) and the SWIG inline helpers `EvaluateSelection`/`CountSelection` (`swig/oeselect.i`).
- **`OEAtomBondSet` API** (from `oechem/api/oechem/subset.h`): default-constructible, copyable; `bool AddAtom(OEAtomBase*)`, `bool AddBond(OEBondBase*)`, `unsigned int NumAtoms() const`, `unsigned int NumBonds() const`, `bool IsEmpty() const`. Holds raw pointers into the parent molecule.
- **Atom/bond indexing**: `OEAtomBase::GetIdx()` returns a contiguous-ish index in `[0, OEMolBase::GetMaxAtomIdx())`. Use `GetMaxAtomIdx()` (not `NumAtoms()`) to size the mask so deleted-atom gaps don't cause out-of-range writes. Bonds expose `GetBgn()` / `GetEnd()` returning `OEAtomBase*`.
- **Cross-runtime return**: returning a C++-built OpenEye object to Python as a *native* object requires the pointer-swap helper pattern (`_oeselect_wrap_as_oe_grid` at `swig/oeselect.i:173`, applied via a `%typemap(out)` at ~line 387). We replicate this for `OEAtomBondSet`.
- **Public Python `OESelect`** (in `python/oeselect/__init__.py`) wraps the C++ object as `self._cpp_select`. The public `selector_set(*args)` unwraps that before delegating to the SWIG layer; `atom_bond_set` must do the same.
- **Version bump**: 1.3.8 → 1.4.0. `vrzn.toml` enumerates every location (see Task 4).
- **Preserve unrelated change**: `CMakeLists.txt` has an uncommitted edit (cmake-openeye `GIT_TAG v1.2.0` → `v1.2.1`). Do **not** revert or commit it as part of this work; only add the new source file line.
- **Test molecule** for deterministic bond counts: propane `CCC` → 3 atoms (idx 0,1,2), 2 bonds (0–1, 1–2). Selection results:
  - `all` → 3 atoms, 2 bonds
  - `none` → 0 atoms, 0 bonds (empty)
  - `index 0` → 1 atom, 0 bonds (bond 0–1 is dangling, excluded)
  - `index 1` → 1 atom, 0 bonds (both bonds have an unselected endpoint)
  - `index 0-1` → 2 atoms, 1 bond (0–1)
  - `index 0-2` → 3 atoms, 2 bonds (same as `all`)

### Build & test commands

C++-only loop (does not need Python; avoids the stale `Python3_EXECUTABLE` path in the preset):

```bash
cmake --preset default -DOESELECT_BUILD_PYTHON=OFF
cmake --build build --target oeselect_tests -j
ctest --test-dir build --output-on-failure -R AtomBondSet
```

> If `cmake --preset default` fails on the `Python3_EXECUTABLE` cache path (the preset references a legacy miniforge path that may no longer exist), it is irrelevant with `-DOESELECT_BUILD_PYTHON=OFF` because `find_package(Python3)` is then skipped. If configure still complains, pass `-DPython3_EXECUTABLE=$(which python3)`.

Python loop (Task 3) requires SWIG and a working OpenEye-enabled Python environment with the extension rebuilt. The exact rebuild/install command depends on the executor's environment; the C++ tests are the primary automated gate. Run the Python tests with:

```bash
pytest tests/python/test_oeselect.py -k AtomBondSet -v
```

If OpenEye is not importable in the active interpreter, the Python test module self-skips (it already guards with `pytest.skip` on `ImportError`); record that the Python tests were skipped rather than inventing results.

---

## Task 1: C++ core — `atom_bond_set` header, source, build wiring, and tests

**Files:**
- Create: `include/oeselect/AtomBondSet.h`
- Create: `src/AtomBondSet.cpp`
- Modify: `CMakeLists.txt` (add `src/AtomBondSet.cpp` to `OESELECT_SOURCES`)
- Modify: `include/oeselect/oeselect.h` (add umbrella include)
- Test: `tests/cpp/test_selection.cpp` (append a new `AtomBondSetTest` fixture + cases)

- [ ] **Step 1: Write the failing tests**

Append to the end of `tests/cpp/test_selection.cpp` (the file already does `using namespace OESel;` and includes `<oeselect/oeselect.h>` and `<oechem.h>`):

```cpp
// ============================================================================
// atom_bond_set tests
// ============================================================================
class AtomBondSetTest : public ::testing::Test {
protected:
    void SetUp() override {
        // Propane: atoms idx 0,1,2; bonds 0-1 and 1-2.
        OEChem::OESmilesToMol(mol_, "CCC");
    }

    OEChem::OEGraphMol mol_;
};

TEST_F(AtomBondSetTest, AllIncludesEveryAtomAndBond) {
    const OEChem::OEAtomBondSet abset = atom_bond_set(mol_, "all");
    EXPECT_EQ(abset.NumAtoms(), mol_.NumAtoms());
    EXPECT_EQ(abset.NumBonds(), mol_.NumBonds());
    EXPECT_EQ(abset.NumAtoms(), 3u);
    EXPECT_EQ(abset.NumBonds(), 2u);
}

TEST_F(AtomBondSetTest, NoneIsEmpty) {
    const OEChem::OEAtomBondSet abset = atom_bond_set(mol_, "none");
    EXPECT_TRUE(abset.IsEmpty());
    EXPECT_EQ(abset.NumAtoms(), 0u);
    EXPECT_EQ(abset.NumBonds(), 0u);
}

TEST_F(AtomBondSetTest, BothEndpointsSelectedYieldsBond) {
    const OEChem::OEAtomBondSet abset = atom_bond_set(mol_, "index 0-1");
    EXPECT_EQ(abset.NumAtoms(), 2u);
    EXPECT_EQ(abset.NumBonds(), 1u);
}

TEST_F(AtomBondSetTest, DanglingBondIsExcluded) {
    // Only atom 0 selected: bond 0-1 has one unselected endpoint, so excluded.
    const OEChem::OEAtomBondSet abset = atom_bond_set(mol_, "index 0");
    EXPECT_EQ(abset.NumAtoms(), 1u);
    EXPECT_EQ(abset.NumBonds(), 0u);
}

TEST_F(AtomBondSetTest, MiddleAtomAloneHasNoBonds) {
    // Atom 1 selected alone: both of its bonds have an unselected endpoint.
    const OEChem::OEAtomBondSet abset = atom_bond_set(mol_, "index 1");
    EXPECT_EQ(abset.NumAtoms(), 1u);
    EXPECT_EQ(abset.NumBonds(), 0u);
}

TEST_F(AtomBondSetTest, AcceptsParsedSelection) {
    const OESelection sele = OESelection::Parse("index 0-1");
    const OEChem::OEAtomBondSet abset = atom_bond_set(mol_, sele);
    EXPECT_EQ(abset.NumAtoms(), 2u);
    EXPECT_EQ(abset.NumBonds(), 1u);
}

TEST_F(AtomBondSetTest, AcceptsBoundSelector) {
    const OESelect selector(mol_, "index 0-2");
    const OEChem::OEAtomBondSet abset = atom_bond_set(selector);
    EXPECT_EQ(abset.NumAtoms(), 3u);
    EXPECT_EQ(abset.NumBonds(), 2u);
}
```

- [ ] **Step 2: Build to verify the tests fail**

Run:
```bash
cmake --preset default -DOESELECT_BUILD_PYTHON=OFF
cmake --build build --target oeselect_tests -j
```
Expected: **compile error** — `error: use of undeclared identifier 'atom_bond_set'` (the function does not exist yet).

- [ ] **Step 3: Create the header `include/oeselect/AtomBondSet.h`**

```cpp
/**
 * @file AtomBondSet.h
 * @brief Materialize a selection into an OpenEye OEAtomBondSet.
 *
 * Provides free functions that evaluate a selection against a molecule and
 * return an OEAtomBondSet containing every selected atom plus every bond whose
 * begin and end atoms are both selected.
 */

#ifndef OESELECT_ATOMBONDSET_H
#define OESELECT_ATOMBONDSET_H

#include <string>

#include <oechem.h>

namespace OESel {

class OESelection;
class OESelect;

/**
 * @brief Build an OEAtomBondSet from a parsed selection.
 *
 * The result contains every atom matched by @p selection and every bond whose
 * begin and end atoms are both matched. Bonds with only one selected endpoint
 * are excluded. Runs in O(atoms + bonds).
 *
 * @param mol The molecule to evaluate (must outlive the returned set, which
 *            holds atom and bond pointers into it).
 * @param selection Parsed PyMOL-style selection.
 * @return OEAtomBondSet of selected atoms and fully-internal bonds.
 */
OEChem::OEAtomBondSet atom_bond_set(
    OEChem::OEMolBase& mol, const OESelection& selection);

/**
 * @brief Build an OEAtomBondSet from a selection string.
 *
 * @param mol The molecule to evaluate (must outlive the returned set).
 * @param selection_str PyMOL-style selection string.
 * @return OEAtomBondSet of selected atoms and fully-internal bonds.
 * @throws SelectionError if the selection string cannot be parsed.
 */
OEChem::OEAtomBondSet atom_bond_set(
    OEChem::OEMolBase& mol, const std::string& selection_str);

/**
 * @brief Build an OEAtomBondSet from a molecule-bound selector.
 *
 * Uses the molecule and parsed selection already bound to @p selector.
 *
 * @param selector Molecule-bound selector to evaluate.
 * @return OEAtomBondSet of selected atoms and fully-internal bonds.
 */
OEChem::OEAtomBondSet atom_bond_set(const OESelect& selector);

}  // namespace OESel

#endif  // OESELECT_ATOMBONDSET_H
```

- [ ] **Step 4: Create the source `src/AtomBondSet.cpp`**

```cpp
/**
 * @file AtomBondSet.cpp
 * @brief atom_bond_set implementation.
 */

#include "oeselect/AtomBondSet.h"

#include <vector>

#include "oeselect/Selection.h"
#include "oeselect/Selector.h"

#include <oechem.h>

namespace OESel {

OEChem::OEAtomBondSet atom_bond_set(const OESelect& selector) {
    // OEAtomBondSet stores mutable pointers, so iterate the molecule mutably.
    OEChem::OEMolBase& mol = const_cast<OEChem::OEMolBase&>(selector.GetMol());

    OEChem::OEAtomBondSet result;

    // Pass 1: record selected atoms in an index-keyed mask and add them.
    // GetMaxAtomIdx() bounds GetIdx() and tolerates gaps from deleted atoms.
    std::vector<bool> selected(mol.GetMaxAtomIdx(), false);
    for (OESystem::OEIter<OEChem::OEAtomBase> atom = mol.GetAtoms(); atom; ++atom) {
        if (selector(*atom)) {
            selected[atom->GetIdx()] = true;
            result.AddAtom(&*atom);
        }
    }

    // Pass 2: add bonds whose begin and end atoms are both selected.
    for (OESystem::OEIter<OEChem::OEBondBase> bond = mol.GetBonds(); bond; ++bond) {
        const unsigned int bgn = bond->GetBgn()->GetIdx();
        const unsigned int end = bond->GetEnd()->GetIdx();
        if (bgn < selected.size() && end < selected.size() &&
            selected[bgn] && selected[end]) {
            result.AddBond(&*bond);
        }
    }

    return result;
}

OEChem::OEAtomBondSet atom_bond_set(
        OEChem::OEMolBase& mol, const OESelection& selection) {
    const OESelect selector(mol, selection);
    return atom_bond_set(selector);
}

OEChem::OEAtomBondSet atom_bond_set(
        OEChem::OEMolBase& mol, const std::string& selection_str) {
    const OESelection selection = OESelection::Parse(selection_str);
    return atom_bond_set(mol, selection);
}

}  // namespace OESel
```

- [ ] **Step 5: Wire the source into the build and umbrella header**

In `CMakeLists.txt`, add `src/AtomBondSet.cpp` to `OESELECT_SOURCES`. Change:
```cmake
    src/ResidueSelector.cpp
    src/CustomPredicates.cpp
)
```
to:
```cmake
    src/ResidueSelector.cpp
    src/CustomPredicates.cpp
    src/AtomBondSet.cpp
)
```

In `include/oeselect/oeselect.h`, add the include after the `ResidueSelector.h` include. Change:
```cpp
#include "oeselect/ResidueSelector.h"
#include "oeselect/CustomPredicates.h"
```
to:
```cpp
#include "oeselect/ResidueSelector.h"
#include "oeselect/CustomPredicates.h"
#include "oeselect/AtomBondSet.h"
```

- [ ] **Step 6: Build and run the tests to verify they pass**

Run:
```bash
cmake --preset default -DOESELECT_BUILD_PYTHON=OFF
cmake --build build --target oeselect_tests -j
ctest --test-dir build --output-on-failure -R AtomBondSet
```
Expected: all 7 `AtomBondSetTest.*` cases **PASS**.

- [ ] **Step 7: Commit**

```bash
git add include/oeselect/AtomBondSet.h src/AtomBondSet.cpp include/oeselect/oeselect.h CMakeLists.txt tests/cpp/test_selection.cpp
git commit -m "feat: add atom_bond_set to build an OEAtomBondSet from a selection"
```

> **Note on the commit:** `CMakeLists.txt` also carries the pre-existing unrelated cmake-openeye tag bump (`v1.2.0`→`v1.2.1`). Staging the whole file will include that line. If you must keep it out of this commit, use `git add -p CMakeLists.txt` and stage only the `src/AtomBondSet.cpp` hunk. Either way, do not revert the tag line.

---

## Task 2: SWIG bindings — native `OEAtomBondSet` return

**Files:**
- Modify: `swig/oeselect.i`

- [ ] **Step 1: Include the new header in the SWIG wrapper block**

In `swig/oeselect.i`, in the top `%{ ... %}` block, after `#include "oeselect/CustomPredicates.h"` add:
```cpp
#include "oeselect/AtomBondSet.h"
```

- [ ] **Step 2: Add the cross-runtime wrap helper**

In the same `%{ ... %}` block, immediately after the closing brace of `_oeselect_wrap_as_oe_grid(...)` (the function ending with `return oe_grid;` near `swig/oeselect.i:205`), add:

```cpp
// ---- OEAtomBondSet return-type helper (zero-copy pointer swap) ----
static PyObject* _oeselect_wrap_as_oe_atombondset(OEChem::OEAtomBondSet* abset) {
    if (!abset) {
        Py_RETURN_NONE;
    }
    PyObject* oechem_mod = PyImport_ImportModule("openeye.oechem");
    if (!oechem_mod) {
        delete abset;
        return NULL;
    }
    PyObject* abset_cls = PyObject_GetAttrString(oechem_mod, "OEAtomBondSet");
    Py_DECREF(oechem_mod);
    if (!abset_cls) {
        delete abset;
        return NULL;
    }
    PyObject* oe_abset = PyObject_CallNoArgs(abset_cls);
    Py_DECREF(abset_cls);
    if (!oe_abset) {
        delete abset;
        return NULL;
    }
    PyObject* thisAttr = PyObject_GetAttrString(oe_abset, "this");
    if (!thisAttr) {
        PyErr_Clear();
        Py_DECREF(oe_abset);
        delete abset;
        return NULL;
    }
    _SwigPyObjectCompat* swig_this = (_SwigPyObjectCompat*)thisAttr;
    delete reinterpret_cast<OEChem::OEAtomBondSet*>(swig_this->ptr);
    swig_this->ptr = abset;
    Py_DECREF(thisAttr);
    return oe_abset;
}
```

- [ ] **Step 3: Add the SWIG-only inline helper functions**

In the same `%{ ... %}` block, after the closing brace of `CountSelection(...)` (near `swig/oeselect.i:240`), add:

```cpp
// Helpers returning a heap OEAtomBondSet (wrapped to native by the out-typemap)
OEChem::OEAtomBondSet* AtomBondSetFromString(
    OEChem::OEMolBase& mol,
    const std::string& selection_str
) {
    return new OEChem::OEAtomBondSet(OESel::atom_bond_set(mol, selection_str));
}

OEChem::OEAtomBondSet* AtomBondSetFromSelection(
    OEChem::OEMolBase& mol,
    const OESel::OESelection& selection
) {
    return new OEChem::OEAtomBondSet(OESel::atom_bond_set(mol, selection));
}

OEChem::OEAtomBondSet* AtomBondSetFromSelect(
    const OESel::OESelect& selector
) {
    return new OEChem::OEAtomBondSet(OESel::atom_bond_set(selector));
}
```

- [ ] **Step 4: Add the return-type typemap**

After the existing `%typemap(out) OESystem::OEScalarGrid*` block (near `swig/oeselect.i:387-389`), add:

```cpp
// OEAtomBondSet return-type typemap (wraps C++ set as native openeye object)
%typemap(out) OEChem::OEAtomBondSet* {
    $result = _oeselect_wrap_as_oe_atombondset($1);
    if (!$result) SWIG_fail;
}
```

- [ ] **Step 5: Declare the helpers so SWIG wraps them**

In the "Bulk helper functions" section (after the `CountSelection(...)` *declaration*, following the `} // namespace OESel` close), add:

```cpp
OEChem::OEAtomBondSet* AtomBondSetFromString(
    OEChem::OEMolBase& mol,
    const std::string& selection_str
);

OEChem::OEAtomBondSet* AtomBondSetFromSelection(
    OEChem::OEMolBase& mol,
    const OESel::OESelection& selection
);

OEChem::OEAtomBondSet* AtomBondSetFromSelect(
    const OESel::OESelect& selector
);
```

- [ ] **Step 6: Add the module-level `atom_bond_set` Python dispatcher**

In the `%pythoncode %{ ... %}` module-level block, after the `selector_set(*args)` definition, add:

```python
def atom_bond_set(*args):
    """Build a native OEAtomBondSet from a selection (low-level SWIG layer).

    Accepts a raw OESelect, ``(mol, OESelection)``, or ``(mol, selection_str)``.
    The public ``oeselect.atom_bond_set`` wrapper unwraps the high-level
    OESelect before calling this.
    """
    if len(args) == 1:
        return _oeselect.AtomBondSetFromSelect(args[0])
    if len(args) == 2:
        mol, sele = args
        if isinstance(sele, OESelection):
            return _oeselect.AtomBondSetFromSelection(mol, sele)
        return _oeselect.AtomBondSetFromString(mol, str(sele))
    raise TypeError(
        f"atom_bond_set() takes 1 or 2 positional arguments but {len(args)} were given"
    )
```

- [ ] **Step 7: Commit**

```bash
git add swig/oeselect.i
git commit -m "feat: expose atom_bond_set in SWIG bindings returning native OEAtomBondSet"
```

---

## Task 3: Python public wrapper, export, and tests

**Files:**
- Modify: `python/oeselect/__init__.py` (import + public `atom_bond_set`)
- Test: `tests/python/test_oeselect.py` (new `TestAtomBondSet` class)

- [ ] **Step 1: Write the failing Python tests**

Insert a new test class into `tests/python/test_oeselect.py`, immediately before the `class TestPredicateType:` block (the module already guards OpenEye import with a module-level `pytest.skip`):

```python
class TestAtomBondSet:
    """Tests for atom_bond_set."""

    @staticmethod
    def _propane():
        from openeye import oechem

        mol = oechem.OEGraphMol()
        oechem.OESmilesToMol(mol, "CCC")  # atoms 0,1,2; bonds 0-1, 1-2
        return mol

    def test_atom_bond_set_all(self):
        """'all' includes every atom and bond, as a native OEAtomBondSet."""
        from openeye import oechem
        from oeselect import atom_bond_set

        mol = self._propane()
        abset = atom_bond_set(mol, "all")
        assert isinstance(abset, oechem.OEAtomBondSet)
        assert abset.NumAtoms() == 3
        assert abset.NumBonds() == 2

    def test_atom_bond_set_none_is_empty(self):
        """'none' yields an empty set."""
        from oeselect import atom_bond_set

        abset = atom_bond_set(self._propane(), "none")
        assert abset.IsEmpty()
        assert abset.NumAtoms() == 0
        assert abset.NumBonds() == 0

    def test_atom_bond_set_internal_bond(self):
        """Both endpoints selected -> the connecting bond is included."""
        from oeselect import atom_bond_set

        abset = atom_bond_set(self._propane(), "index 0-1")
        assert abset.NumAtoms() == 2
        assert abset.NumBonds() == 1

    def test_atom_bond_set_excludes_dangling_bond(self):
        """One endpoint selected -> the dangling bond is excluded."""
        from oeselect import atom_bond_set

        abset = atom_bond_set(self._propane(), "index 0")
        assert abset.NumAtoms() == 1
        assert abset.NumBonds() == 0

    def test_atom_bond_set_from_parsed_selection(self):
        """atom_bond_set accepts (mol, OESelection)."""
        from oeselect import atom_bond_set, parse

        abset = atom_bond_set(self._propane(), parse("index 0-1"))
        assert abset.NumAtoms() == 2
        assert abset.NumBonds() == 1

    def test_atom_bond_set_from_oeselect(self):
        """atom_bond_set accepts a molecule-bound OESelect."""
        from oeselect import OESelect, atom_bond_set

        mol = self._propane()
        pred = OESelect(mol, "index 0-2")
        abset = atom_bond_set(pred)
        assert abset.NumAtoms() == 3
        assert abset.NumBonds() == 2
```

- [ ] **Step 2: Run the tests to verify they fail**

Run:
```bash
pytest tests/python/test_oeselect.py -k AtomBondSet -v
```
Expected: **FAIL** with `ImportError: cannot import name 'atom_bond_set' from 'oeselect'` (the public symbol does not exist yet). If OpenEye is not installed in the interpreter, the whole module skips — in that case this task's Python verification cannot run; note the skip and rely on the C++ tests from Task 1.

- [ ] **Step 3: Import the SWIG-layer function in `__init__.py`**

In `python/oeselect/__init__.py`, in the `from .oeselect import ( ... )` block, add `atom_bond_set as _cpp_atom_bond_set` alongside the existing imports. Change:
```python
    select,
    count,
    parse,
    selector_set as _cpp_selector_set,
)
```
to:
```python
    select,
    count,
    parse,
    selector_set as _cpp_selector_set,
    atom_bond_set as _cpp_atom_bond_set,
)
```

- [ ] **Step 4: Define the public `atom_bond_set` wrapper**

In `python/oeselect/__init__.py`, immediately after the `def selector_set(*args):` function body, add:

```python
def atom_bond_set(*args):
    """Build a native OEAtomBondSet from a selection.

    The result contains every selected atom plus every bond whose begin and end
    atoms are both selected. Bonds with only one selected endpoint are excluded.

    Accepts a molecule-bound ``OESelect``, ``(mol, OESelection)``, or
    ``(mol, selection_str)``.

    :param args: ``OESelect``, ``(mol, selection)``, or ``(mol, selection_str)``.
    :returns: An ``openeye.oechem.OEAtomBondSet``. The molecule must outlive it.

    Example::

        from openeye import oechem
        from oeselect import atom_bond_set

        abset = atom_bond_set(mol, "ligand")
        print(abset.NumAtoms(), abset.NumBonds())
    """
    if len(args) == 1 and isinstance(args[0], OESelect):
        return _cpp_atom_bond_set(args[0]._cpp_select)
    return _cpp_atom_bond_set(*args)
```

- [ ] **Step 5: Rebuild the extension and run the tests**

Rebuild the SWIG extension/package using the project's standard Python build flow (scikit-build-core via `pip`), then:
```bash
pytest tests/python/test_oeselect.py -k AtomBondSet -v
```
Expected: all 6 `TestAtomBondSet` cases **PASS**. (If OpenEye is unavailable in the interpreter, the module skips — record that honestly.)

- [ ] **Step 6: Commit**

```bash
git add python/oeselect/__init__.py tests/python/test_oeselect.py
git commit -m "feat: expose atom_bond_set in the Python package"
```

---

## Task 4: Version bump 1.3.8 → 1.4.0

**Files (all enumerated by `vrzn.toml`):**
- Modify: `CMakeLists.txt`
- Modify: `include/oeselect/oeselect.h`
- Modify: `swig/oeselect.i`
- Modify: `pyproject.toml`
- Modify: `python/pyproject.toml`
- Modify: `python/oeselect/__init__.py`
- Modify: `python/oeselect/oeselect.py`
- Modify: `docs/conf.py`

- [ ] **Step 1: Bump the C/C++/CMake version locations**

- `CMakeLists.txt:8` — `project(oeselect VERSION 1.3.8 LANGUAGES CXX)` → `project(oeselect VERSION 1.4.0 LANGUAGES CXX)`
- `include/oeselect/oeselect.h` — `#define OESELECT_VERSION_MINOR 3` → `4`, and `#define OESELECT_VERSION_PATCH 8` → `0` (leave `MAJOR 1`).
- `swig/oeselect.i` (near line 429-431) — `#define OESELECT_VERSION_MINOR 3` → `4`, `#define OESELECT_VERSION_PATCH 8` → `0`.

- [ ] **Step 2: Bump the Python version locations**

- `pyproject.toml:7` — `version = "1.3.8"` → `version = "1.4.0"`
- `python/pyproject.toml:7` — `version = "1.3.8"` → `version = "1.4.0"`
- `python/oeselect/__init__.py:108` — `__version__ = "1.3.8"` → `"1.4.0"`
- `python/oeselect/__init__.py:109` — `__version_info__ = (1, 3, 8)` → `(1, 4, 0)`
- `python/oeselect/oeselect.py:729` — `__version__ = "1.3.8"` → `"1.4.0"`
- `swig/oeselect.i:737` — `__version__ = "1.3.8"` → `"1.4.0"`

- [ ] **Step 3: Bump the docs version locations**

- `docs/conf.py` — `release = '1.3.8'` → `release = '1.4.0'`, and `version = '1.3'` → `version = '1.4'`.

- [ ] **Step 4: Verify no stale 1.3.8 references remain in source-of-truth files**

Run:
```bash
grep -rn "1\.3\.8\|1, 3, 8\|VERSION_MINOR 3\|VERSION_PATCH 8" \
  CMakeLists.txt include/oeselect/oeselect.h swig/oeselect.i \
  pyproject.toml python/pyproject.toml python/oeselect/__init__.py \
  python/oeselect/oeselect.py docs/conf.py
```
Expected: **no output** (every location updated). The historical `CHANGELOG`/release-tag references and the `OPENEYE_BUILD_VERSION` runtime-check logic are unrelated and must not be touched.

- [ ] **Step 5: Rebuild C++ tests to confirm the version edits did not break the build**

Run:
```bash
cmake --build build --target oeselect_tests -j
ctest --test-dir build --output-on-failure -R AtomBondSet
```
Expected: build succeeds, `AtomBondSetTest.*` still **PASS**.

- [ ] **Step 6: Commit**

```bash
git add CMakeLists.txt include/oeselect/oeselect.h swig/oeselect.i pyproject.toml python/pyproject.toml python/oeselect/__init__.py python/oeselect/oeselect.py docs/conf.py
git commit -m "chore: bump version to 1.4.0"
```

---

## Task 5: README documentation

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Add an "Atom/Bond Sets" section**

Insert a new section after the "## Residue Selectors" section and before "## Selection Language Reference" (i.e., after line ~168, before `## Selection Language Reference`):

````markdown
## Atom/Bond Sets

`atom_bond_set` materializes a selection into an OpenEye `OEAtomBondSet`: every
selected atom plus every bond whose begin and end atoms are *both* selected.
Bonds with only one selected endpoint are excluded. The set holds pointers into
the molecule, so the molecule must outlive it.

### Python

```python
from openeye import oechem
from oeselect import OESelect, atom_bond_set, parse

# From a molecule and selection string
abset = atom_bond_set(mol, "ligand")
print(abset.NumAtoms(), abset.NumBonds())

# From a parsed selection
abset = atom_bond_set(mol, parse("protein and chain A"))

# From a molecule-bound OESelect
pred = OESelect(mol, "ligand around 5")
abset = atom_bond_set(pred)
```

### C++

```cpp
#include <oeselect/oeselect.h>

// From a molecule and selection string
OEChem::OEAtomBondSet abset = OESel::atom_bond_set(mol, "ligand");

// From a parsed selection
OESel::OESelection sele = OESel::OESelection::Parse("protein and chain A");
OEChem::OEAtomBondSet abset2 = OESel::atom_bond_set(mol, sele);

// From a molecule-bound OESelect
OESel::OESelect selector(mol, "ligand around 5");
OEChem::OEAtomBondSet abset3 = OESel::atom_bond_set(selector);
```
````

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: document atom_bond_set in README"
```

---

## Final verification

- [ ] **Step 1: Full C++ test suite passes**

Run:
```bash
cmake --build build --target oeselect_tests -j
ctest --test-dir build --output-on-failure
```
Expected: the entire suite passes, including the 7 new `AtomBondSetTest` cases.

- [ ] **Step 2: Python tests (if environment available)**

Run:
```bash
pytest tests/python/test_oeselect.py -v
```
Expected: existing tests plus the 6 new `TestAtomBondSet` cases pass. If OpenEye is unavailable, the module skips — record that.

- [ ] **Step 3: Confirm working tree is clean except intended changes**

Run:
```bash
git status --short
git log --oneline -5
```
Expected: 5 feature/chore/docs commits present; no stray uncommitted files beyond the intentionally-preserved cmake-openeye tag line if you chose to leave it unstaged.

---

## Self-Review Notes

- **Spec coverage:** O(N) two-pass algorithm (Task 1 source); both-endpoints/no-dangling semantics (Task 1 tests `DanglingBondIsExcluded`, `MiddleAtomAloneHasNoBonds`); three C++ overloads (Task 1); native Python `OEAtomBondSet` via pointer-swap (Task 2); public `atom_bond_set(*args)` mirror (Task 3); version bump 1.4.0 across all `vrzn.toml` locations (Task 4); README C++ & Python examples (Task 5). All spec sections mapped.
- **Type/name consistency:** C++ free function `atom_bond_set` (3 overloads); SWIG inline helpers `AtomBondSetFromString` / `AtomBondSetFromSelection` / `AtomBondSetFromSelect`; SWIG-layer python `atom_bond_set`; public python `atom_bond_set` importing the SWIG one as `_cpp_atom_bond_set`. Names are consistent across Tasks 1–3.
- **No placeholders:** every code/edit step contains complete content.
