# OESelect C++ Implementation Plan

**Goal:** Implement a high-performance C++ version of the OESelect library (PyMOL selection language for OpenEye Toolkits) with Python bindings via SWIG.

**Architecture:** Parser built with PEGTL (header-only PEG library), predicate tree for evaluation, nanoflann k-d tree for spatial queries, per-molecule caching for performance. Immutable `OESelection` objects are thread-safe and shareable; `OESelect` wraps molecule-specific context with caches.

**Tech Stack:** C++17, CMake, PEGTL, nanoflann, OpenEye OEChem, GoogleTest, SWIG 4.0+, scikit-build-core

---

## Phase 1: Project Foundation

### Task 1: Create Project Scaffolding

**Files:**
- Create: `CMakeLists.txt`
- Create: `CMakePresets.json`
- Create: `pyproject.toml`
- Create: `cmake/FindOpenEye.cmake`

**Step 1: Create root CMakeLists.txt**

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.16)

if(POLICY CMP0144)
    cmake_policy(SET CMP0144 NEW)
endif()

project(oeselect VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Options
option(OESELECT_BUILD_TESTS "Build tests" ON)
option(OESELECT_BUILD_PYTHON "Build Python bindings" ON)
option(OESELECT_UNIVERSAL2 "Build universal2 binary for macOS" OFF)

if(APPLE AND OESELECT_UNIVERSAL2)
    set(CMAKE_OSX_ARCHITECTURES "x86_64;arm64" CACHE STRING "Build architectures" FORCE)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "Minimum macOS version" FORCE)
endif()

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

# Dependencies
find_package(OpenEye REQUIRED)

# Fetch header-only dependencies
include(FetchContent)

FetchContent_Declare(
    pegtl
    GIT_REPOSITORY https://github.com/taocpp/PEGTL.git
    GIT_TAG 3.2.7
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(pegtl)

FetchContent_Declare(
    nanoflann
    GIT_REPOSITORY https://github.com/jlblancoc/nanoflann.git
    GIT_TAG v1.5.5
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(nanoflann)

if(OESELECT_BUILD_PYTHON)
    find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
    find_package(SWIG 4.0)
endif()

# Library sources (empty for now, will populate)
set(OESELECT_SOURCES
    src/Selection.cpp
    src/Selector.cpp
    src/Context.cpp
    src/Parser.cpp
    src/Predicate.cpp
    src/Tagger.cpp
)

add_library(oeselect ${OESELECT_SOURCES})

set_target_properties(oeselect PROPERTIES POSITION_INDEPENDENT_CODE ON)

target_include_directories(oeselect
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

target_link_libraries(oeselect
    PUBLIC
        OpenEye::OEChem
    PRIVATE
        taocpp::pegtl
        nanoflann::nanoflann
)

# Tests
if(OESELECT_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()

# Python bindings
if(OESELECT_BUILD_PYTHON AND SWIG_FOUND)
    add_subdirectory(swig)
endif()

# Install
install(TARGETS oeselect
    EXPORT oeselect-targets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
)

install(DIRECTORY include/oeselect DESTINATION include)

install(EXPORT oeselect-targets
    FILE OESelectTargets.cmake
    NAMESPACE OESelect::
    DESTINATION lib/cmake/oeselect
)
```

**Step 2: Create CMakePresets.json**

```json
{
    "version": 6,
    "cmakeMinimumRequired": {
        "major": 3,
        "minor": 21,
        "patch": 0
    },
    "configurePresets": [
        {
            "name": "default",
            "displayName": "Default Config",
            "binaryDir": "${sourceDir}/build",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Release"
            }
        },
        {
            "name": "debug",
            "displayName": "Debug",
            "binaryDir": "${sourceDir}/build-debug",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Debug"
            }
        }
    ],
    "buildPresets": [
        {
            "name": "default",
            "configurePreset": "default"
        },
        {
            "name": "debug",
            "configurePreset": "debug"
        }
    ]
}
```

**Step 3: Create pyproject.toml**

```toml
[build-system]
requires = ["scikit-build-core>=0.8", "swig>=4.0"]
build-backend = "scikit_build_core.build"

[project]
name = "oeselect-lib"
version = "1.0.0"
description = "High-performance PyMOL selection language for OpenEye Toolkits"
license = "MIT"
license-files = ["LICENSE"]
authors = [
    {name = "Your Name", email = "your.email@example.com"}
]
keywords = ["chemistry", "molecular selection", "pymol", "openeye", "cheminformatics"]
classifiers = [
    "Development Status :: 4 - Beta",
    "Intended Audience :: Science/Research",
    "Topic :: Scientific/Engineering :: Chemistry",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Programming Language :: Python :: 3.13",
]
requires-python = ">=3.10"
dependencies = []

[project.optional-dependencies]
dev = ["pytest>=7.0"]

[tool.scikit-build]
cmake.version = ">=3.21"
cmake.build-type = "Release"
build.targets = ["oeselect_python"]
build-dir = "build/{wheel_tag}"
wheel.install-dir = "."
wheel.py-api = "cp310"
wheel.exclude = ["**.pyc", "**/__pycache__", "*.a", "CMakeFiles/**"]
logging.level = "INFO"
strict-config = false

[tool.scikit-build.cmake.define]
OESELECT_BUILD_TESTS = "OFF"
OESELECT_BUILD_PYTHON = "ON"
OPENEYE_USE_SHARED = "ON"
OESELECT_USE_STABLE_ABI = "ON"
OESELECT_UNIVERSAL2 = "ON"

[tool.pytest.ini_options]
testpaths = ["tests/python"]
python_files = ["test_*.py"]
addopts = "-v"
```

**Step 4: Copy FindOpenEye.cmake from oemmpa**

Run: `cp /Users/johnss51/Development/cpp/oemmpa/cmake/FindOpenEye.cmake /Users/johnss51/Development/cpp/oeselect/cmake/`

**Step 5: Create directory structure**

Run:
```bash
mkdir -p include/oeselect src swig tests/cpp tests/python python/oeselect_lib cmake
```

**Step 6: Verify directory structure exists**

Run: `ls -la /Users/johnss51/Development/cpp/oeselect`

Expected: All directories created

---

### Task 2: Create Stub Headers and Sources

**Files:**
- Create: `include/oeselect/oeselect.h`
- Create: `include/oeselect/Selection.h`
- Create: `include/oeselect/Selector.h`
- Create: `include/oeselect/Context.h`
- Create: `include/oeselect/Predicate.h`
- Create: `include/oeselect/Parser.h`
- Create: `include/oeselect/Tagger.h`
- Create: `include/oeselect/Error.h`

**Step 1: Create umbrella header**

```cpp
// include/oeselect/oeselect.h
#ifndef OESELECT_OESELECT_H
#define OESELECT_OESELECT_H

#define OESELECT_VERSION_MAJOR 1
#define OESELECT_VERSION_MINOR 0
#define OESELECT_VERSION_PATCH 0

namespace OESel {

class OESelection;
class OESelect;
class Context;
class Predicate;
class Tagger;

}  // namespace OESel

#include "oeselect/Error.h"
#include "oeselect/Predicate.h"
#include "oeselect/Selection.h"
#include "oeselect/Selector.h"
#include "oeselect/Context.h"
#include "oeselect/Parser.h"
#include "oeselect/Tagger.h"

#endif  // OESELECT_OESELECT_H
```

**Step 2: Create Error.h**

```cpp
// include/oeselect/Error.h
#ifndef OESELECT_ERROR_H
#define OESELECT_ERROR_H

#include <stdexcept>
#include <string>

namespace OESel {

/// Exception thrown for invalid selection syntax
class SelectionError : public std::runtime_error {
public:
    explicit SelectionError(const std::string& message)
        : std::runtime_error(message) {}

    SelectionError(const std::string& message, size_t position)
        : std::runtime_error(message), position_(position) {}

    size_t position() const { return position_; }

private:
    size_t position_ = 0;
};

}  // namespace OESel

#endif  // OESELECT_ERROR_H
```

**Step 3: Create Predicate.h with base class and PredicateType enum**

```cpp
// include/oeselect/Predicate.h
#ifndef OESELECT_PREDICATE_H
#define OESELECT_PREDICATE_H

#include <memory>
#include <string>
#include <vector>

namespace OEChem {
class OEAtomBase;
}

namespace OESel {

class Context;

/// Predicate type enumeration for introspection
enum class PredicateType {
    // Logical
    And, Or, Not, XOr,
    // Atom properties
    Name, Resn, Resi, Chain, Elem, Index, SecondaryStructure,
    // Molecular components
    Protein, Ligand, Water, Solvent, Organic, Backbone, Metal,
    // Atom types
    Heavy, Hydrogen, PolarHydrogen, NonpolarHydrogen,
    // Expansion
    ByRes, ByChain,
    // Distance
    Around, XAround, Box, XBox, Beyond,
    // Constants
    True, False
};

/// Base class for all predicates
class Predicate {
public:
    using Ptr = std::shared_ptr<Predicate>;

    virtual ~Predicate() = default;

    /// Evaluate predicate for an atom in context
    virtual bool Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const = 0;

    /// Get canonical string representation
    virtual std::string ToCanonical() const = 0;

    /// Get predicate type for introspection
    virtual PredicateType Type() const = 0;

    /// Get child predicates (for composite predicates)
    virtual std::vector<Ptr> Children() const { return {}; }
};

}  // namespace OESel

#endif  // OESELECT_PREDICATE_H
```

**Step 4: Create Selection.h**

```cpp
// include/oeselect/Selection.h
#ifndef OESELECT_SELECTION_H
#define OESELECT_SELECTION_H

#include <memory>
#include <string>

#include "oeselect/Predicate.h"

namespace OESel {

/// Immutable, thread-safe parsed selection
class OESelection {
public:
    /// Parse a selection string (throws SelectionError on failure)
    static OESelection Parse(const std::string& sele);

    /// Default constructor (creates empty/all selection)
    OESelection();

    /// Copy/move constructors
    OESelection(const OESelection& other);
    OESelection(OESelection&& other) noexcept;
    OESelection& operator=(const OESelection& other);
    OESelection& operator=(OESelection&& other) noexcept;
    ~OESelection();

    /// Get canonical string representation
    std::string ToCanonical() const;

    /// Check if selection contains a predicate of given type
    bool ContainsPredicate(PredicateType type) const;

    /// Access root predicate (for evaluation)
    const Predicate& Root() const;

    /// Check if selection is empty (matches all atoms)
    bool IsEmpty() const;

private:
    explicit OESelection(Predicate::Ptr root);

    struct Impl;
    std::unique_ptr<Impl> pimpl_;
};

}  // namespace OESel

#endif  // OESELECT_SELECTION_H
```

**Step 5: Create Selector.h**

```cpp
// include/oeselect/Selector.h
#ifndef OESELECT_SELECTOR_H
#define OESELECT_SELECTOR_H

#include <memory>
#include <string>

#include <openeye/oechem/oesystem.h>

#include "oeselect/Selection.h"

namespace OEChem {
class OEMolBase;
class OEAtomBase;
}

namespace OESel {

/// Molecule-bound selection evaluator (compatible with OpenEye predicates)
class OESelect : public OESystem::OEUnaryAtomPred {
public:
    /// Construct from molecule and parsed selection
    OESelect(OEChem::OEMolBase& mol, const OESelection& sele);

    /// Construct from molecule and selection string
    OESelect(OEChem::OEMolBase& mol, const std::string& sele);

    /// Copy constructor
    OESelect(const OESelect& other);
    OESelect& operator=(const OESelect& other);
    ~OESelect() override;

    /// Evaluate predicate for atom (OEUnaryAtomPred interface)
    bool operator()(const OEChem::OEAtomBase& atom) const override;

    /// Create copy for OpenEye compatibility
    OESystem::OEUnaryAtomPred* CreateCopy() const override;

    /// Access underlying selection
    const OESelection& GetSelection() const;

private:
    struct Impl;
    std::unique_ptr<Impl> pimpl_;
};

}  // namespace OESel

#endif  // OESELECT_SELECTOR_H
```

**Step 6: Create Context.h**

```cpp
// include/oeselect/Context.h
#ifndef OESELECT_CONTEXT_H
#define OESELECT_CONTEXT_H

#include <memory>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>

namespace OEChem {
class OEMolBase;
class OEAtomBase;
}

namespace OESel {

class OESelection;
class SpatialIndex;

/// Evaluation context with caching for a single molecule
class Context {
public:
    Context(OEChem::OEMolBase& mol, const OESelection& sele);
    ~Context();

    // Non-copyable
    Context(const Context&) = delete;
    Context& operator=(const Context&) = delete;

    /// Access molecule
    OEChem::OEMolBase& Mol();
    const OEChem::OEMolBase& Mol() const;

    /// Access selection
    const OESelection& Sele() const;

    /// Spatial index (lazy initialization)
    SpatialIndex& GetSpatialIndex();

    /// Residue membership cache
    const std::unordered_set<unsigned int>& GetResidueAtoms(const std::string& key);
    void SetResidueAtoms(const std::string& key, std::unordered_set<unsigned int> atoms);

    /// Chain membership cache
    const std::unordered_set<unsigned int>& GetChainAtoms(const std::string& key);
    void SetChainAtoms(const std::string& key, std::unordered_set<unsigned int> atoms);

    /// Distance cache
    const std::vector<bool>& GetAroundCache(const std::string& key);
    void SetAroundCache(const std::string& key, std::vector<bool> cache);
    bool HasAroundCache(const std::string& key) const;

private:
    struct Impl;
    std::unique_ptr<Impl> pimpl_;
};

}  // namespace OESel

#endif  // OESELECT_CONTEXT_H
```

**Step 7: Create Parser.h**

```cpp
// include/oeselect/Parser.h
#ifndef OESELECT_PARSER_H
#define OESELECT_PARSER_H

#include <string>

#include "oeselect/Predicate.h"

namespace OESel {

/// Parse a selection string into a predicate tree
Predicate::Ptr ParseSelection(const std::string& sele);

}  // namespace OESel

#endif  // OESELECT_PARSER_H
```

**Step 8: Create Tagger.h**

```cpp
// include/oeselect/Tagger.h
#ifndef OESELECT_TAGGER_H
#define OESELECT_TAGGER_H

#include <cstdint>

namespace OEChem {
class OEMolBase;
class OEAtomBase;
}

namespace OESel {

/// Component flags for molecular classification
enum class ComponentFlag : uint32_t {
    None     = 0,
    Protein  = 1 << 0,
    Ligand   = 1 << 1,
    Solvent  = 1 << 2,
    Cofactor = 1 << 3,
    Nucleic  = 1 << 4,
    Water    = 1 << 5,
};

/// Bitwise OR for ComponentFlag
inline ComponentFlag operator|(ComponentFlag a, ComponentFlag b) {
    return static_cast<ComponentFlag>(
        static_cast<uint32_t>(a) | static_cast<uint32_t>(b));
}

/// Bitwise AND for ComponentFlag
inline ComponentFlag operator&(ComponentFlag a, ComponentFlag b) {
    return static_cast<ComponentFlag>(
        static_cast<uint32_t>(a) & static_cast<uint32_t>(b));
}

/// Tag molecules with component classifications
class Tagger {
public:
    /// Tag all atoms in molecule (idempotent)
    static void TagMolecule(OEChem::OEMolBase& mol);

    /// Check if atom has component flag
    static bool HasComponent(const OEChem::OEAtomBase& atom, ComponentFlag flag);

    /// Get raw component flags for atom
    static uint32_t GetFlags(const OEChem::OEAtomBase& atom);

    /// Check if molecule has been tagged
    static bool IsTagged(const OEChem::OEMolBase& mol);
};

}  // namespace OESel

#endif  // OESELECT_TAGGER_H
```

---

### Task 3: Create Stub Source Files

**Files:**
- Create: `src/Selection.cpp`
- Create: `src/Selector.cpp`
- Create: `src/Context.cpp`
- Create: `src/Parser.cpp`
- Create: `src/Predicate.cpp`
- Create: `src/Tagger.cpp`

**Step 1: Create Selection.cpp stub**

```cpp
// src/Selection.cpp
#include "oeselect/Selection.h"
#include "oeselect/Parser.h"
#include "oeselect/Error.h"

namespace OESel {

// TruePredicate as default (matches all atoms)
class TruePredicate : public Predicate {
public:
    bool Evaluate(Context&, const OEChem::OEAtomBase&) const override {
        return true;
    }
    std::string ToCanonical() const override { return "all"; }
    PredicateType Type() const override { return PredicateType::True; }
};

struct OESelection::Impl {
    Predicate::Ptr root;

    Impl() : root(std::make_shared<TruePredicate>()) {}
    explicit Impl(Predicate::Ptr r) : root(std::move(r)) {}
};

OESelection OESelection::Parse(const std::string& sele) {
    if (sele.empty()) {
        return OESelection();
    }
    auto root = ParseSelection(sele);
    return OESelection(root);
}

OESelection::OESelection() : pimpl_(std::make_unique<Impl>()) {}

OESelection::OESelection(Predicate::Ptr root)
    : pimpl_(std::make_unique<Impl>(std::move(root))) {}

OESelection::OESelection(const OESelection& other)
    : pimpl_(std::make_unique<Impl>(*other.pimpl_)) {}

OESelection::OESelection(OESelection&& other) noexcept = default;

OESelection& OESelection::operator=(const OESelection& other) {
    if (this != &other) {
        pimpl_ = std::make_unique<Impl>(*other.pimpl_);
    }
    return *this;
}

OESelection& OESelection::operator=(OESelection&& other) noexcept = default;

OESelection::~OESelection() = default;

std::string OESelection::ToCanonical() const {
    return pimpl_->root->ToCanonical();
}

bool OESelection::ContainsPredicate(PredicateType type) const {
    // TODO: Implement tree traversal
    return pimpl_->root->Type() == type;
}

const Predicate& OESelection::Root() const {
    return *pimpl_->root;
}

bool OESelection::IsEmpty() const {
    return pimpl_->root->Type() == PredicateType::True;
}

}  // namespace OESel
```

**Step 2: Create Selector.cpp stub**

```cpp
// src/Selector.cpp
#include "oeselect/Selector.h"
#include "oeselect/Context.h"

#include <openeye/oechem/oechem.h>

namespace OESel {

struct OESelect::Impl {
    std::unique_ptr<Context> ctx;
    OESelection sele;

    Impl(OEChem::OEMolBase& mol, const OESelection& s)
        : ctx(std::make_unique<Context>(mol, s)), sele(s) {}
};

OESelect::OESelect(OEChem::OEMolBase& mol, const OESelection& sele)
    : pimpl_(std::make_unique<Impl>(mol, sele)) {}

OESelect::OESelect(OEChem::OEMolBase& mol, const std::string& sele)
    : OESelect(mol, OESelection::Parse(sele)) {}

OESelect::OESelect(const OESelect& other)
    : pimpl_(std::make_unique<Impl>(other.pimpl_->ctx->Mol(), other.pimpl_->sele)) {}

OESelect& OESelect::operator=(const OESelect& other) {
    if (this != &other) {
        pimpl_ = std::make_unique<Impl>(other.pimpl_->ctx->Mol(), other.pimpl_->sele);
    }
    return *this;
}

OESelect::~OESelect() = default;

bool OESelect::operator()(const OEChem::OEAtomBase& atom) const {
    return pimpl_->sele.Root().Evaluate(*pimpl_->ctx, atom);
}

OESystem::OEUnaryAtomPred* OESelect::CreateCopy() const {
    return new OESelect(*this);
}

const OESelection& OESelect::GetSelection() const {
    return pimpl_->sele;
}

}  // namespace OESel
```

**Step 3: Create Context.cpp stub**

```cpp
// src/Context.cpp
#include "oeselect/Context.h"
#include "oeselect/Selection.h"

#include <openeye/oechem/oechem.h>

namespace OESel {

// Forward declaration
class SpatialIndex {
public:
    SpatialIndex(OEChem::OEMolBase& mol) : mol_(mol) {}
private:
    OEChem::OEMolBase& mol_;
};

struct Context::Impl {
    OEChem::OEMolBase& mol;
    const OESelection& sele;
    std::unique_ptr<SpatialIndex> spatial_index;
    std::unordered_map<std::string, std::unordered_set<unsigned int>> residue_cache;
    std::unordered_map<std::string, std::unordered_set<unsigned int>> chain_cache;
    std::unordered_map<std::string, std::vector<bool>> around_cache;

    Impl(OEChem::OEMolBase& m, const OESelection& s) : mol(m), sele(s) {}
};

Context::Context(OEChem::OEMolBase& mol, const OESelection& sele)
    : pimpl_(std::make_unique<Impl>(mol, sele)) {}

Context::~Context() = default;

OEChem::OEMolBase& Context::Mol() { return pimpl_->mol; }
const OEChem::OEMolBase& Context::Mol() const { return pimpl_->mol; }
const OESelection& Context::Sele() const { return pimpl_->sele; }

SpatialIndex& Context::GetSpatialIndex() {
    if (!pimpl_->spatial_index) {
        pimpl_->spatial_index = std::make_unique<SpatialIndex>(pimpl_->mol);
    }
    return *pimpl_->spatial_index;
}

const std::unordered_set<unsigned int>& Context::GetResidueAtoms(const std::string& key) {
    return pimpl_->residue_cache[key];
}

void Context::SetResidueAtoms(const std::string& key, std::unordered_set<unsigned int> atoms) {
    pimpl_->residue_cache[key] = std::move(atoms);
}

const std::unordered_set<unsigned int>& Context::GetChainAtoms(const std::string& key) {
    return pimpl_->chain_cache[key];
}

void Context::SetChainAtoms(const std::string& key, std::unordered_set<unsigned int> atoms) {
    pimpl_->chain_cache[key] = std::move(atoms);
}

const std::vector<bool>& Context::GetAroundCache(const std::string& key) {
    return pimpl_->around_cache[key];
}

void Context::SetAroundCache(const std::string& key, std::vector<bool> cache) {
    pimpl_->around_cache[key] = std::move(cache);
}

bool Context::HasAroundCache(const std::string& key) const {
    return pimpl_->around_cache.find(key) != pimpl_->around_cache.end();
}

}  // namespace OESel
```

**Step 4: Create Parser.cpp stub**

```cpp
// src/Parser.cpp
#include "oeselect/Parser.h"
#include "oeselect/Error.h"

namespace OESel {

// Placeholder TruePredicate
class TruePredicateImpl : public Predicate {
public:
    bool Evaluate(Context&, const OEChem::OEAtomBase&) const override {
        return true;
    }
    std::string ToCanonical() const override { return "all"; }
    PredicateType Type() const override { return PredicateType::True; }
};

Predicate::Ptr ParseSelection(const std::string& sele) {
    if (sele.empty()) {
        return std::make_shared<TruePredicateImpl>();
    }
    // TODO: Implement PEGTL parser
    throw SelectionError("Parser not yet implemented: " + sele);
}

}  // namespace OESel
```

**Step 5: Create Predicate.cpp stub**

```cpp
// src/Predicate.cpp
#include "oeselect/Predicate.h"

// Predicate implementations will be added here as we build them
namespace OESel {

// Base class has no implementation needed (pure virtual)

}  // namespace OESel
```

**Step 6: Create Tagger.cpp stub**

```cpp
// src/Tagger.cpp
#include "oeselect/Tagger.h"

#include <openeye/oechem/oechem.h>

namespace OESel {

namespace {
    unsigned int g_component_tag = 0;
    unsigned int g_tagged_tag = 0;

    unsigned int GetComponentTag() {
        if (g_component_tag == 0) {
            g_component_tag = OEChem::OEGetTag(OEChem::OEStringTag, "OESel_Component");
        }
        return g_component_tag;
    }

    unsigned int GetTaggedTag() {
        if (g_tagged_tag == 0) {
            g_tagged_tag = OEChem::OEGetTag(OEChem::OEUnsignedTag, "OESel_Tagged");
        }
        return g_tagged_tag;
    }
}

void Tagger::TagMolecule(OEChem::OEMolBase& mol) {
    if (IsTagged(mol)) {
        return;  // Already tagged
    }

    // TODO: Implement component classification using OESplitMolComplex
    // For now, mark as tagged without classification
    mol.SetUnsignedData(GetTaggedTag(), 1);
}

bool Tagger::HasComponent(const OEChem::OEAtomBase& atom, ComponentFlag flag) {
    uint32_t flags = GetFlags(atom);
    return (flags & static_cast<uint32_t>(flag)) != 0;
}

uint32_t Tagger::GetFlags(const OEChem::OEAtomBase& atom) {
    return atom.GetUnsignedData(GetComponentTag());
}

bool Tagger::IsTagged(const OEChem::OEMolBase& mol) {
    return mol.HasData(GetTaggedTag());
}

}  // namespace OESel
```

---

### Task 4: Create Test Infrastructure

**Files:**
- Create: `tests/CMakeLists.txt`
- Create: `tests/cpp/test_main.cpp`
- Create: `tests/cpp/test_selection.cpp`

**Step 1: Create tests/CMakeLists.txt**

```cmake
# tests/CMakeLists.txt
include(FetchContent)

FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.14.0
)
FetchContent_MakeAvailable(googletest)

add_executable(oeselect_tests
    cpp/test_main.cpp
    cpp/test_selection.cpp
)

target_link_libraries(oeselect_tests
    PRIVATE
        oeselect
        GTest::gtest
        GTest::gtest_main
)

include(GoogleTest)
gtest_discover_tests(oeselect_tests)
```

**Step 2: Create test_main.cpp**

```cpp
// tests/cpp/test_main.cpp
#include <gtest/gtest.h>

int main(int argc, char** argv) {
    ::testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

**Step 3: Create test_selection.cpp with first failing test**

```cpp
// tests/cpp/test_selection.cpp
#include <gtest/gtest.h>

#include <oeselect/oeselect.h>
#include <openeye/oechem/oechem.h>

using namespace OESel;

class SelectionTest : public ::testing::Test {
protected:
    void SetUp() override {
        // Create a simple molecule for testing
        OEChem::OESmilesToMol(mol_, "CC(=O)OC1=CC=CC=C1C(=O)O");  // Aspirin
        OEChem::OEAssignAromaticFlags(mol_);
    }

    OEChem::OEGraphMol mol_;
};

TEST_F(SelectionTest, EmptySelectionMatchesAll) {
    OESelection sele = OESelection::Parse("");
    EXPECT_TRUE(sele.IsEmpty());
    EXPECT_EQ(sele.ToCanonical(), "all");
}

TEST_F(SelectionTest, OESelectMatchesAllAtoms) {
    OESelection sele = OESelection::Parse("");
    OESelect sel(mol_, sele);

    int count = 0;
    for (auto atom = mol_.GetAtoms(); atom; ++atom) {
        if (sel(*atom)) {
            count++;
        }
    }
    EXPECT_EQ(count, mol_.NumAtoms());
}
```

**Step 4: Build and run tests**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
cd build && ctest --output-on-failure
```

Expected: Tests pass (empty selection matches all atoms)

**Step 5: Commit foundation**

```bash
git add -A
git commit -m "$(cat <<'EOF'
feat: add project foundation with stub classes

- CMake build system with PEGTL and nanoflann
- Core headers: OESelection, OESelect, Context, Predicate
- Stub implementations for all source files
- GoogleTest infrastructure with initial tests
EOF
)"
```

---

### Task 5: Implement Name Predicate and Parser Basics

**Files:**
- Modify: `include/oeselect/Predicate.h`
- Create: `include/oeselect/predicates/NamePredicate.h`
- Modify: `src/Parser.cpp`
- Modify: `src/Predicate.cpp`
- Modify: `tests/cpp/test_selection.cpp`

**Step 1: Write failing test for name predicate**

Add to `tests/cpp/test_selection.cpp`:

```cpp
TEST_F(SelectionTest, NamePredicateExact) {
    OESelect sel(mol_, "name C1");

    int count = 0;
    for (auto atom = mol_.GetAtoms(); atom; ++atom) {
        if (sel(*atom)) {
            count++;
        }
    }
    EXPECT_EQ(count, 1);  // Only one atom named C1
}

TEST_F(SelectionTest, NamePredicateWildcard) {
    OESelect sel(mol_, "name C*");

    int count = 0;
    for (auto atom = mol_.GetAtoms(); atom; ++atom) {
        if (sel(*atom)) {
            count++;
        }
    }
    EXPECT_GT(count, 0);  // Multiple carbon atoms
}
```

**Step 2: Run test to verify it fails**

Run: `cd build && cmake --build . && ctest --output-on-failure -R NamePredicate`

Expected: FAIL with "Parser not yet implemented"

**Step 3: Create NamePredicate.h**

```cpp
// include/oeselect/predicates/NamePredicate.h
#ifndef OESELECT_PREDICATES_NAME_PREDICATE_H
#define OESELECT_PREDICATES_NAME_PREDICATE_H

#include "oeselect/Predicate.h"
#include <string>

namespace OESel {

/// Matches atoms by name with optional glob patterns
class NamePredicate : public Predicate {
public:
    explicit NamePredicate(std::string pattern);

    bool Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const override;
    std::string ToCanonical() const override;
    PredicateType Type() const override { return PredicateType::Name; }

private:
    std::string pattern_;
    bool has_wildcard_;
};

}  // namespace OESel

#endif  // OESELECT_PREDICATES_NAME_PREDICATE_H
```

**Step 4: Implement NamePredicate in Predicate.cpp**

Add to `src/Predicate.cpp`:

```cpp
#include "oeselect/predicates/NamePredicate.h"
#include "oeselect/Context.h"

#include <openeye/oechem/oechem.h>
#include <fnmatch.h>

namespace OESel {

NamePredicate::NamePredicate(std::string pattern)
    : pattern_(std::move(pattern))
    , has_wildcard_(pattern_.find('*') != std::string::npos ||
                    pattern_.find('?') != std::string::npos) {}

bool NamePredicate::Evaluate(Context&, const OEChem::OEAtomBase& atom) const {
    std::string name = atom.GetName();

    if (has_wildcard_) {
        return fnmatch(pattern_.c_str(), name.c_str(), 0) == 0;
    }
    return name == pattern_;
}

std::string NamePredicate::ToCanonical() const {
    return "name " + pattern_;
}

}  // namespace OESel
```

**Step 5: Implement basic PEGTL parser for 'name' keyword**

Replace `src/Parser.cpp`:

```cpp
// src/Parser.cpp
#include "oeselect/Parser.h"
#include "oeselect/Error.h"
#include "oeselect/predicates/NamePredicate.h"

#include <tao/pegtl.hpp>
#include <tao/pegtl/contrib/analyze.hpp>

namespace pegtl = tao::pegtl;

namespace OESel {
namespace Grammar {

// Whitespace
struct ws : pegtl::star<pegtl::space> {};

// Identifiers and patterns
struct glob_char : pegtl::sor<pegtl::alnum, pegtl::one<'*', '?', '_', '-'>> {};
struct glob_pattern : pegtl::plus<glob_char> {};
struct quoted_string : pegtl::seq<
    pegtl::one<'"'>,
    pegtl::star<pegtl::not_one<'"'>>,
    pegtl::one<'"'>
> {};
struct value : pegtl::sor<quoted_string, glob_pattern> {};

// Keywords
struct kw_name : TAO_PEGTL_ISTRING("name") {};

// Specifiers
struct name_spec : pegtl::seq<kw_name, ws, value> {};

// For now, just support name
struct specifier : name_spec {};
struct selection : pegtl::seq<ws, specifier, ws, pegtl::eof> {};

}  // namespace Grammar

// Parser state
struct ParserState {
    Predicate::Ptr result;
    std::string current_value;
};

// Actions
template<typename Rule>
struct Action : pegtl::nothing<Rule> {};

template<>
struct Action<Grammar::value> {
    template<typename ActionInput>
    static void apply(const ActionInput& in, ParserState& state) {
        std::string val = in.string();
        // Remove quotes if present
        if (val.size() >= 2 && val.front() == '"' && val.back() == '"') {
            val = val.substr(1, val.size() - 2);
        }
        state.current_value = val;
    }
};

template<>
struct Action<Grammar::name_spec> {
    template<typename ActionInput>
    static void apply(const ActionInput&, ParserState& state) {
        state.result = std::make_shared<NamePredicate>(state.current_value);
    }
};

Predicate::Ptr ParseSelection(const std::string& sele) {
    if (sele.empty()) {
        // Return TruePredicate for empty selection
        class TruePredicateImpl : public Predicate {
        public:
            bool Evaluate(Context&, const OEChem::OEAtomBase&) const override {
                return true;
            }
            std::string ToCanonical() const override { return "all"; }
            PredicateType Type() const override { return PredicateType::True; }
        };
        return std::make_shared<TruePredicateImpl>();
    }

    ParserState state;
    pegtl::memory_input input(sele, "selection");

    try {
        if (!pegtl::parse<Grammar::selection, Action>(input, state)) {
            throw SelectionError("Failed to parse selection: " + sele);
        }
    } catch (const pegtl::parse_error& e) {
        throw SelectionError(e.what(), e.positions().empty() ? 0 : e.positions().front().column);
    }

    if (!state.result) {
        throw SelectionError("No predicate created for: " + sele);
    }

    return state.result;
}

}  // namespace OESel
```

**Step 6: Update CMakeLists.txt to include predicates header directory**

The include is already set up via `include/oeselect`.

**Step 7: Run test to verify it passes**

Run: `cd build && cmake --build . && ctest --output-on-failure -R NamePredicate`

Expected: PASS

**Step 8: Commit**

```bash
git add -A
git commit -m "$(cat <<'EOF'
feat: implement name predicate with PEGTL parser

- NamePredicate with glob pattern support (*, ?)
- Basic PEGTL grammar for 'name <pattern>' syntax
- Case-insensitive keyword matching
EOF
)"
```

---

### Task 6: Implement Logical Operators (AND, OR, NOT)

**Files:**
- Create: `include/oeselect/predicates/LogicalPredicates.h`
- Modify: `src/Predicate.cpp`
- Modify: `src/Parser.cpp`
- Modify: `tests/cpp/test_selection.cpp`

**Step 1: Write failing test for logical operators**

Add to `tests/cpp/test_selection.cpp`:

```cpp
TEST_F(SelectionTest, AndOperator) {
    // Aspirin has carbons and oxygens
    OESelect sel(mol_, "name C* and name *1");

    int count = 0;
    for (auto atom = mol_.GetAtoms(); atom; ++atom) {
        if (sel(*atom)) {
            count++;
        }
    }
    EXPECT_GT(count, 0);
}

TEST_F(SelectionTest, OrOperator) {
    OESelect sel(mol_, "name O1 or name O2");

    int count = 0;
    for (auto atom = mol_.GetAtoms(); atom; ++atom) {
        if (sel(*atom)) {
            count++;
        }
    }
    EXPECT_GE(count, 1);
}

TEST_F(SelectionTest, NotOperator) {
    OESelect all(mol_, "");
    OESelect notC(mol_, "not name C*");

    int all_count = 0, not_c_count = 0;
    for (auto atom = mol_.GetAtoms(); atom; ++atom) {
        if (all(*atom)) all_count++;
        if (notC(*atom)) not_c_count++;
    }
    EXPECT_LT(not_c_count, all_count);
}
```

**Step 2: Run tests to verify they fail**

Run: `cd build && cmake --build . && ctest --output-on-failure -R "And|Or|Not"`

Expected: FAIL

**Step 3: Create LogicalPredicates.h**

```cpp
// include/oeselect/predicates/LogicalPredicates.h
#ifndef OESELECT_PREDICATES_LOGICAL_PREDICATES_H
#define OESELECT_PREDICATES_LOGICAL_PREDICATES_H

#include "oeselect/Predicate.h"
#include <vector>
#include <algorithm>

namespace OESel {

/// AND predicate - all children must match
class AndPredicate : public Predicate {
public:
    explicit AndPredicate(std::vector<Ptr> children);

    bool Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const override;
    std::string ToCanonical() const override;
    PredicateType Type() const override { return PredicateType::And; }
    std::vector<Ptr> Children() const override { return children_; }

private:
    std::vector<Ptr> children_;
};

/// OR predicate - any child must match
class OrPredicate : public Predicate {
public:
    explicit OrPredicate(std::vector<Ptr> children);

    bool Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const override;
    std::string ToCanonical() const override;
    PredicateType Type() const override { return PredicateType::Or; }
    std::vector<Ptr> Children() const override { return children_; }

private:
    std::vector<Ptr> children_;
};

/// NOT predicate - inverts child
class NotPredicate : public Predicate {
public:
    explicit NotPredicate(Ptr child);

    bool Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const override;
    std::string ToCanonical() const override;
    PredicateType Type() const override { return PredicateType::Not; }
    std::vector<Ptr> Children() const override { return {child_}; }

private:
    Ptr child_;
};

/// XOR predicate - exactly one child must match
class XOrPredicate : public Predicate {
public:
    explicit XOrPredicate(std::vector<Ptr> children);

    bool Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const override;
    std::string ToCanonical() const override;
    PredicateType Type() const override { return PredicateType::XOr; }
    std::vector<Ptr> Children() const override { return children_; }

private:
    std::vector<Ptr> children_;
};

}  // namespace OESel

#endif  // OESELECT_PREDICATES_LOGICAL_PREDICATES_H
```

**Step 4: Implement logical predicates in Predicate.cpp**

Add to `src/Predicate.cpp`:

```cpp
#include "oeselect/predicates/LogicalPredicates.h"

namespace OESel {

// AndPredicate
AndPredicate::AndPredicate(std::vector<Ptr> children)
    : children_(std::move(children)) {}

bool AndPredicate::Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const {
    for (const auto& child : children_) {
        if (!child->Evaluate(ctx, atom)) {
            return false;  // Short-circuit
        }
    }
    return true;
}

std::string AndPredicate::ToCanonical() const {
    if (children_.empty()) return "all";
    if (children_.size() == 1) return children_[0]->ToCanonical();

    std::vector<std::string> parts;
    for (const auto& child : children_) {
        parts.push_back(child->ToCanonical());
    }
    std::sort(parts.begin(), parts.end());

    std::string result = "(" + parts[0];
    for (size_t i = 1; i < parts.size(); ++i) {
        result += " and " + parts[i];
    }
    return result + ")";
}

// OrPredicate
OrPredicate::OrPredicate(std::vector<Ptr> children)
    : children_(std::move(children)) {}

bool OrPredicate::Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const {
    for (const auto& child : children_) {
        if (child->Evaluate(ctx, atom)) {
            return true;  // Short-circuit
        }
    }
    return false;
}

std::string OrPredicate::ToCanonical() const {
    if (children_.empty()) return "none";
    if (children_.size() == 1) return children_[0]->ToCanonical();

    std::vector<std::string> parts;
    for (const auto& child : children_) {
        parts.push_back(child->ToCanonical());
    }
    std::sort(parts.begin(), parts.end());

    std::string result = "(" + parts[0];
    for (size_t i = 1; i < parts.size(); ++i) {
        result += " or " + parts[i];
    }
    return result + ")";
}

// NotPredicate
NotPredicate::NotPredicate(Ptr child) : child_(std::move(child)) {}

bool NotPredicate::Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const {
    return !child_->Evaluate(ctx, atom);
}

std::string NotPredicate::ToCanonical() const {
    return "not " + child_->ToCanonical();
}

// XOrPredicate
XOrPredicate::XOrPredicate(std::vector<Ptr> children)
    : children_(std::move(children)) {}

bool XOrPredicate::Evaluate(Context& ctx, const OEChem::OEAtomBase& atom) const {
    int match_count = 0;
    for (const auto& child : children_) {
        if (child->Evaluate(ctx, atom)) {
            match_count++;
            if (match_count > 1) return false;  // Early exit
        }
    }
    return match_count == 1;
}

std::string XOrPredicate::ToCanonical() const {
    if (children_.size() < 2) return children_.empty() ? "none" : children_[0]->ToCanonical();

    std::vector<std::string> parts;
    for (const auto& child : children_) {
        parts.push_back(child->ToCanonical());
    }
    std::sort(parts.begin(), parts.end());

    std::string result = "(" + parts[0];
    for (size_t i = 1; i < parts.size(); ++i) {
        result += " xor " + parts[i];
    }
    return result + ")";
}

}  // namespace OESel
```

**Step 5: Update Parser.cpp with operator precedence grammar**

Update `src/Parser.cpp` to add logical operators (full rewrite):

```cpp
// src/Parser.cpp
#include "oeselect/Parser.h"
#include "oeselect/Error.h"
#include "oeselect/predicates/NamePredicate.h"
#include "oeselect/predicates/LogicalPredicates.h"

#include <tao/pegtl.hpp>
#include <stack>

namespace pegtl = tao::pegtl;

namespace OESel {
namespace Grammar {

// Whitespace
struct ws : pegtl::star<pegtl::space> {};
struct ws_req : pegtl::plus<pegtl::space> {};

// Values
struct glob_char : pegtl::sor<pegtl::alnum, pegtl::one<'*', '?', '_', '-'>> {};
struct glob_pattern : pegtl::plus<glob_char> {};
struct quoted_string : pegtl::seq<pegtl::one<'"'>, pegtl::star<pegtl::not_one<'"'>>, pegtl::one<'"'>> {};
struct value : pegtl::sor<quoted_string, glob_pattern> {};

// Keywords
struct kw_name : TAO_PEGTL_ISTRING("name") {};
struct kw_and : pegtl::sor<TAO_PEGTL_ISTRING("and"), pegtl::one<'&'>> {};
struct kw_or : pegtl::sor<TAO_PEGTL_ISTRING("or"), pegtl::one<'|'>> {};
struct kw_not : pegtl::sor<TAO_PEGTL_ISTRING("not"), pegtl::one<'!'>> {};
struct kw_xor : pegtl::one<'^'> {};

// Specifiers
struct name_spec : pegtl::seq<kw_name, ws_req, value> {};
struct specifier : name_spec {};

// Expression grammar with operator precedence
struct expression;
struct atom_expr : pegtl::sor<
    pegtl::seq<pegtl::one<'('>, ws, expression, ws, pegtl::one<')'>>,
    specifier
> {};
struct not_expr : pegtl::seq<pegtl::opt<pegtl::seq<kw_not, ws>>, atom_expr> {};
struct and_expr : pegtl::list<not_expr, pegtl::seq<ws, kw_and, ws>> {};
struct or_expr : pegtl::list<and_expr, pegtl::seq<ws, kw_or, ws>> {};
struct xor_expr : pegtl::list<or_expr, pegtl::seq<ws, kw_xor, ws>> {};
struct expression : xor_expr {};
struct selection : pegtl::seq<ws, expression, ws, pegtl::eof> {};

}  // namespace Grammar

// Parser state
struct ParserState {
    std::stack<Predicate::Ptr> operands;
    std::string current_value;
    bool negate_next = false;
};

// Actions
template<typename Rule>
struct Action : pegtl::nothing<Rule> {};

template<>
struct Action<Grammar::value> {
    template<typename ActionInput>
    static void apply(const ActionInput& in, ParserState& state) {
        std::string val = in.string();
        if (val.size() >= 2 && val.front() == '"' && val.back() == '"') {
            val = val.substr(1, val.size() - 2);
        }
        state.current_value = val;
    }
};

template<>
struct Action<Grammar::name_spec> {
    template<typename ActionInput>
    static void apply(const ActionInput&, ParserState& state) {
        auto pred = std::make_shared<NamePredicate>(state.current_value);
        state.operands.push(pred);
    }
};

template<>
struct Action<Grammar::kw_not> {
    template<typename ActionInput>
    static void apply(const ActionInput&, ParserState& state) {
        state.negate_next = true;
    }
};

template<>
struct Action<Grammar::not_expr> {
    template<typename ActionInput>
    static void apply(const ActionInput&, ParserState& state) {
        if (state.negate_next && !state.operands.empty()) {
            auto child = state.operands.top();
            state.operands.pop();
            state.operands.push(std::make_shared<NotPredicate>(child));
            state.negate_next = false;
        }
    }
};

template<>
struct Action<Grammar::and_expr> {
    template<typename ActionInput>
    static void apply(const ActionInput& in, ParserState& state) {
        // Count 'and' keywords in input to determine operand count
        std::string text = in.string();
        size_t count = 1;
        for (size_t pos = 0; (pos = text.find("and", pos)) != std::string::npos; ++count, pos += 3);
        // Also count '&'
        for (char c : text) if (c == '&') count++;
        count = std::min(count, state.operands.size());

        if (count > 1) {
            std::vector<Predicate::Ptr> children;
            for (size_t i = 0; i < count && !state.operands.empty(); ++i) {
                children.push_back(state.operands.top());
                state.operands.pop();
            }
            std::reverse(children.begin(), children.end());
            state.operands.push(std::make_shared<AndPredicate>(std::move(children)));
        }
    }
};

template<>
struct Action<Grammar::or_expr> {
    template<typename ActionInput>
    static void apply(const ActionInput& in, ParserState& state) {
        std::string text = in.string();
        size_t count = 1;
        for (size_t pos = 0; (pos = text.find(" or ", pos)) != std::string::npos; ++count, pos += 4);
        for (char c : text) if (c == '|') count++;
        count = std::min(count, state.operands.size());

        if (count > 1) {
            std::vector<Predicate::Ptr> children;
            for (size_t i = 0; i < count && !state.operands.empty(); ++i) {
                children.push_back(state.operands.top());
                state.operands.pop();
            }
            std::reverse(children.begin(), children.end());
            state.operands.push(std::make_shared<OrPredicate>(std::move(children)));
        }
    }
};

// TruePredicate for empty selections
class TruePredicateImpl : public Predicate {
public:
    bool Evaluate(Context&, const OEChem::OEAtomBase&) const override { return true; }
    std::string ToCanonical() const override { return "all"; }
    PredicateType Type() const override { return PredicateType::True; }
};

Predicate::Ptr ParseSelection(const std::string& sele) {
    if (sele.empty()) {
        return std::make_shared<TruePredicateImpl>();
    }

    ParserState state;
    pegtl::memory_input input(sele, "selection");

    try {
        if (!pegtl::parse<Grammar::selection, Action>(input, state)) {
            throw SelectionError("Failed to parse selection: " + sele);
        }
    } catch (const pegtl::parse_error& e) {
        throw SelectionError(e.what());
    }

    if (state.operands.empty()) {
        throw SelectionError("No predicate created for: " + sele);
    }

    return state.operands.top();
}

}  // namespace OESel
```

**Step 6: Run tests to verify they pass**

Run: `cd build && cmake --build . && ctest --output-on-failure`

Expected: All tests pass

**Step 7: Commit**

```bash
git add -A
git commit -m "$(cat <<'EOF'
feat: implement logical operators (AND, OR, NOT, XOR)

- AndPredicate with short-circuit evaluation
- OrPredicate with short-circuit evaluation
- NotPredicate for negation
- XOrPredicate for exclusive or
- PEGTL grammar with proper operator precedence
EOF
)"
```

---

## Phase 1 Complete - Checkpoint

At this point we have:
- Project scaffolding (CMake, pyproject.toml)
- Core classes (OESelection, OESelect, Context, Predicate)
- PEGTL parser foundation
- Name predicate with glob support
- Logical operators (AND, OR, NOT, XOR)
- GoogleTest infrastructure

**Remaining Phase 1 tasks:**
- Task 7: Add remaining atom property predicates (resn, resi, chain, elem, index)
- Task 8: Create SWIG bindings skeleton
- Task 9: Create Python package structure

**Phase 2-5 tasks (to be added in subsequent plan updates):**
- Molecular component predicates (protein, ligand, water, etc.)
- Distance operators (around, beyond, box)
- Expansion operators (byres, bychain)
- Selection macros (//chain/resi/name)
- Full Python bindings
- Compatibility tests

---

Continue with Task 7 or pause here for review?
