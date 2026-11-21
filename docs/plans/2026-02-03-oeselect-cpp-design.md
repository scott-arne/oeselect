# OESelect C++ Implementation Design

**Date:** 2026-02-03
**Status:** Approved

## Overview

High-performance C++ implementation of the OESelect library (PyMOL selection language subset for OpenEye Toolkits), with Python bindings via SWIG. Modeled on the oemmpa project structure.

## Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Primary driver | Raw performance | Selection evaluation is a bottleneck in tight loops (millions of atoms) |
| Parser | PEGTL (compile-time PEG) | Header-only, fast, zero runtime dependencies |
| Usage pattern | Mixed workload | Both interactive queries and batch processing |
| Distance operators | Spatial indexing (nanoflann) | Efficient for large molecules, k-d tree queries |
| Caching | Per-molecule cache | Simple, thread-safe with proper scoping |
| API style | C++-idiomatic with familiar names | OESelection, OESelect class names preserved |
| Error handling | Exceptions | Clean code paths, maps to Python exceptions |
| Threading | Thread-safe selections, independent contexts | Parse once, evaluate in parallel |
| Scope | Full feature parity | All 30+ predicates from Python version |

## Project Structure

```
oeselect/
├── CMakeLists.txt              # Root build configuration
├── CMakePresets.json           # Build presets (Debug, Release, etc.)
├── pyproject.toml              # scikit-build-core configuration
├── LICENSE
├── README.md
│
├── include/oeselect/           # Public C++ headers
│   ├── oeselect.h              # Umbrella header
│   ├── Selection.h             # Parsed selection (immutable, shareable)
│   ├── Selector.h              # Molecule-bound evaluator with cache
│   ├── Predicate.h             # Predicate base class + all predicates
│   ├── Parser.h                # PEGTL grammar + parse function
│   ├── Context.h               # Evaluation context (caches, spatial index)
│   └── Tagger.h                # Design unit component tagging
│
├── src/                        # Implementation files
│   ├── Selection.cpp
│   ├── Selector.cpp
│   ├── Parser.cpp
│   ├── Predicate.cpp
│   ├── Context.cpp
│   └── Tagger.cpp
│
├── swig/                       # SWIG interface + CMakeLists.txt
│   ├── CMakeLists.txt
│   └── oeselect.i
│
├── python/oeselect_lib/        # Python package destination
│   └── __init__.py
│
├── tests/
│   ├── CMakeLists.txt
│   ├── cpp/                    # GoogleTest tests
│   │   ├── test_parser.cpp
│   │   ├── test_predicates.cpp
│   │   ├── test_logical_ops.cpp
│   │   ├── test_distance_ops.cpp
│   │   ├── test_expansion_ops.cpp
│   │   ├── test_tagger.cpp
│   │   ├── test_canonical.cpp
│   │   ├── test_threading.cpp
│   │   └── test_integration.cpp
│   └── python/                 # pytest tests
│       ├── conftest.py
│       ├── test_bindings.py
│       ├── test_compatibility.py
│       └── test_performance.py
│
└── cmake/
    └── FindOpenEye.cmake       # Reuse from oemmpa
```

## Dependencies

| Dependency | Type | Purpose |
|------------|------|---------|
| PEGTL | Header-only (FetchContent) | PEG parser generator |
| nanoflann | Header-only (FetchContent) | Spatial indexing (k-d tree) |
| OpenEye OEChem | Required | Molecular toolkit integration |
| GoogleTest | FetchContent | C++ unit testing |
| SWIG 4.0+ | Required for Python | Python binding generation |

## Core Classes

### OESelection (Immutable, Thread-Safe)

```cpp
namespace OESel {

class OESelection {
public:
    static OESelection Parse(const std::string& sele);  // Throws on error

    std::string ToCanonical() const;
    bool ContainsPredicate(PredicateType type) const;
    const Predicate& Root() const;
};

}  // namespace OESel
```

### OESelect (Molecule-Bound Evaluator)

```cpp
namespace OESel {

class OESelect : public OESystem::OEUnaryAtomPred {
public:
    OESelect(OEChem::OEMolBase& mol, const OESelection& sele);
    OESelect(OEChem::OEMolBase& mol, const std::string& sele);

    bool operator()(const OEChem::OEAtomBase& atom) const override;
    OESystem::OEUnaryAtomPred* CreateCopy() const override;

    const OESelection& GetSelection() const;

private:
    Context ctx_;
};

}  // namespace OESel
```

### Context (Caches & Spatial Index)

```cpp
namespace OESel {

class Context {
public:
    Context(OEChem::OEMolBase& mol, const OESelection& sele);

    OEChem::OEMolBase& Mol();
    const OESelection& Sele() const;

    SpatialIndex& GetSpatialIndex();
    ResidueCache& GetResidueCache();
    ChainCache& GetChainCache();
};

}  // namespace OESel
```

## Predicate Hierarchy

### Base Class

```cpp
class Predicate {
public:
    virtual ~Predicate() = default;
    virtual bool Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const = 0;
    virtual std::string ToCanonical() const = 0;
    virtual PredicateType Type() const = 0;
};
```

### Predicate Categories

**Logical Operators:**
- `AndPredicate` - Flattened children, short-circuit
- `OrPredicate` - Flattened children, short-circuit
- `NotPredicate`
- `XOrPredicate`

**Atom Properties:**
- `NamePredicate` - name CA, name C* (glob)
- `ResnPredicate` - resn ALA, resn GL* (glob)
- `ResiPredicate` - resi 100, resi 50-75, resi > 100
- `ChainPredicate` - chain A
- `ElemPredicate` - elem C, elem Fe
- `IndexPredicate` - index 0, index 10-20
- `SecondaryStructurePredicate` - ss H/S/L/U

**Molecular Components:**
- `ProteinPredicate`, `LigandPredicate`, `WaterPredicate`
- `SolventPredicate`, `OrganicPredicate`, `BackbonePredicate`
- `MetalPredicate`

**Atom Types:**
- `HeavyPredicate`, `HydrogenPredicate`
- `PolarHydrogenPredicate`, `NonpolarHydrogenPredicate`

**Expansion Operators:**
- `ByResPredicate` - Expand to complete residues
- `ByChainPredicate` - Expand to complete chains

**Distance Operators:**
- `AroundPredicate` - True distance within radius
- `XAroundPredicate` - Around excluding reference
- `BoxPredicate` - Bounding box approximation
- `XBoxPredicate` - Box excluding reference
- `BeyondPredicate` - Outside radius

**Constants:**
- `TruePredicate`, `FalsePredicate`

## Parser (PEGTL Grammar)

```cpp
namespace OESel::Grammar {

using namespace tao::pegtl;

// Keywords (case-insensitive)
struct kw_and : sor<istring<'a','n','d'>, one<'&'>> {};
struct kw_or : sor<istring<'o','r'>, one<'|'>> {};
struct kw_not : sor<istring<'n','o','t'>, one<'!'>> {};

// Specifiers
struct name_spec : seq<kw_name, ws, sor<quoted_string, glob_pattern>> {};
struct resi_spec : seq<kw_resi, ws, sor<seq<comp_op, ws, number>, seq<number, opt<seq<one<'-'>, number>>>>> {};

// Expression grammar (operator precedence)
struct not_expr : seq<opt<seq<kw_not, ws>>, atom_expr> {};
struct and_expr : list<not_expr, seq<ws, kw_and, ws>> {};
struct or_expr : list<and_expr, seq<ws, kw_or, ws>> {};
struct xor_expr : list<or_expr, seq<ws, kw_xor, ws>> {};
struct selection : xor_expr {};

}  // namespace OESel::Grammar
```

## Spatial Indexing (nanoflann)

```cpp
struct MoleculePointCloud {
    OEChem::OEMolBase& mol;
    std::vector<const OEChem::OEAtomBase*> atoms;

    size_t kdtree_get_point_count() const;
    float kdtree_get_pt(size_t idx, size_t dim) const;
};

class SpatialIndex {
public:
    using KDTree = nanoflann::KDTreeSingleIndexAdaptor<
        nanoflann::L2_Simple_Adaptor<float, MoleculePointCloud>,
        MoleculePointCloud, 3>;

    SpatialIndex(OEChem::OEMolBase& mol);
    std::vector<size_t> FindWithinRadius(const float* point, float radius) const;
};
```

## Component Tagging

```cpp
enum class ComponentFlag : uint32_t {
    None     = 0,
    Protein  = 1 << 0,
    Ligand   = 1 << 1,
    Solvent  = 1 << 2,
    Cofactor = 1 << 3,
    Nucleic  = 1 << 4,
    Water    = 1 << 5,
};

class Tagger {
public:
    static void TagMolecule(OEChem::OEMolBase& mol);
    static bool HasComponent(const OEChem::OEAtomBase& atom, ComponentFlag flag);
};
```

## SWIG Bindings

```cpp
// swig/oeselect.i
%module(directors="1") oeselect

%exception {
    try {
        $action
    } catch (const OESel::SelectionError& e) {
        PyErr_SetString(PyExc_ValueError, e.what());
        SWIG_fail;
    }
}

%import "oechem.i"

namespace OESel {
    class OESelection;
    class OESelect;
}

%extend OESel::OESelect {
    bool __call__(const OEChem::OEAtomBase& atom) const {
        return (*$self)(atom);
    }
}
```

## Implementation Phases

### Phase 1: Foundation
- Project scaffolding (CMakeLists.txt, pyproject.toml)
- FindOpenEye.cmake, PEGTL, nanoflann integration
- Basic OESelection, OESelect classes
- Parser for atom properties (name, resn, resi, chain, elem, index)
- Logical operators (and, or, not, xor)
- Basic SWIG bindings
- Initial test suite

### Phase 2: Molecular Components
- Tagger implementation
- Component predicates: protein, ligand, water, solvent, organic, backbone, metals
- Atom type predicates: heavy, hydrogen, polar_hydrogen, nonpolar_hydrogen
- Secondary structure predicate

### Phase 3: Distance & Expansion Operators
- SpatialIndex with nanoflann
- Distance predicates: around, xaround, box, xbox, beyond
- Expansion predicates: byres, bychain
- Caching infrastructure

### Phase 4: Advanced Features
- Selection macros (//chain/resi/name)
- Comparison operators (>, <, >=, <=)
- Range syntax (resi 50-75)
- ToCanonical() for all predicates
- Predicate introspection

### Phase 5: Polish & Release
- Complete Python bindings with docstrings
- Performance benchmarks
- Compatibility tests vs. Python OESelect
- Documentation

## Threading Model

- `OESelection` is immutable after parsing - safe to share across threads
- Each thread creates its own `OESelect` with independent `Context`
- No locking required during evaluation
- Pattern: parse once, evaluate in parallel

## Usage Examples

**C++:**
```cpp
#include <oeselect/oeselect.h>

// Parse once, reuse
auto sele = OESel::OESelection::Parse("protein and not backbone");

// Evaluate per-molecule
OESel::OESelect sel(mol, sele);
for (auto& atom : mol.GetAtoms(sel)) {
    // process atom
}
```

**Python:**
```python
from oeselect_lib import OESelection, OESelect

# Parse once, reuse
sele = OESelection.Parse("protein and not backbone")

# Evaluate per-molecule
sel = OESelect(mol, sele)
for atom in mol.GetAtoms(sel):
    # process atom
```

## Performance Targets

- Parser: < 1ms for typical selections
- Predicate evaluation: < 100ns per atom for simple predicates
- Distance queries: O(log n) via k-d tree
- Memory: Per-molecule cache overhead < 1MB for 100K atom systems
