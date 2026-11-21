# oeselect Windows Portability — Design

**Date:** 2026-04-26
**Branch:** `feat/cmake-openeye-v1.1.0`
**Scope:** Make the `oeselect` C++ sources and Python build script compile
and link on Windows (MSVC) against cmake-openeye v1.1.2, without
regressing the three POSIX matrix platforms.
**Source bug report:** `/Users/johnss51/Development/cpp/oeio/oeselect-windows-bug.md`

---

## Goal

All four CI matrix jobs (`linux-x86_64`, `linux-aarch64`, `macos`,
`build-windows`) green on `feat/cmake-openeye-v1.1.0`.

Non-goals: changing the public C++ API of the C++ library in any way
that breaks existing POSIX consumers; changing the Python API surface
consumed by end users.

---

## Root-cause analysis

The bug report identifies three issues. Verification against the source
confirmed the first two and refined the recommended fix for the third:

### Issue A — `<fnmatch.h>` is POSIX-only

`src/Predicate.cpp:30` includes `<fnmatch.h>`; call sites are
`src/Predicate.cpp:56` (`NamePredicate::Evaluate`) and
`src/Predicate.cpp:185` (`ResnPredicate::Evaluate`). Both invoke
`fnmatch(pattern, name, 0)` with no flags. The parser grammar
(`src/Parser.cpp:38`, `glob_char`) only allows alphanumerics, `*`, `?`,
`_`, `-` in patterns — no `[...]` character classes, no escapes.
A minimal `*`/`?` matcher fully covers the grammar.

### Issue B — Windows macro pollution collides with `PredicateType::TRUE`/`FALSE`

`include/oeselect/Predicate.h:82-83` declares:

```cpp
enum class PredicateType {
    // ...
    TRUE,   ///< Always matches (used for empty/all selections)
    FALSE   ///< Never matches (used for 'none' keyword)
};
```

On Windows, `<windows.h>` (via `minwindef.h`) defines
`#define TRUE 1` and `#define FALSE 0`. Because these are preprocessor
macros, they textually replace every occurrence of those identifiers
— including inside an `enum class` body — producing the observed
`error C2059: syntax error: 'constant'` at line 82.

**Confirmed leak path:** PEGTL 3.2.7 header `tao/pegtl.hpp`
unconditionally pulls `pegtl/file_input.hpp` →
`pegtl/mmap_input.hpp` → `pegtl/internal/file_mapper_win32.hpp`, which
`#include <windows.h>` on `_WIN32`. `src/Parser.cpp:21` includes
`<tao/pegtl.hpp>`, so every translation unit that compiles the parser
sees `<windows.h>`'s macros before our headers.

**No other collisions.** Each enumerator in `PredicateType` was
checked against the Windows SDK's common macro set (`IN`, `OUT`,
`ERROR`, `NEAR`, `FAR`, `DELETE`, `OPTIONAL`, `ABSOLUTE`, `IGNORE`,
`CONST`, `VOID`, `INTERFACE`, `GENERIC`, `DOMAIN`, `MIN`, `MAX`,
`DUPLICATE`, `WAIT`, `INFINITE`, `PASSTHROUGH`, `NO_ERROR`) — none
match. The cascading errors the bug report flagged on `Context`,
`Type`, and `sele` are MSVC parse-recovery noise after the enum body
fails, not independent collisions. Those identifiers are not Windows
macros.

### Issue C — `build_python.py` passes wheel dir as link-time path

`scripts/build_python.py:build_wheel` (cmd assembly around
`OPENEYE_LIB_DIR`) passes the openeye-toolkits wheel's `libs/`
directory as `OPENEYE_LIB_DIR`. Under cmake-openeye v1.1.2 the variable
semantics changed:

- `OPENEYE_LIB_DIR` — SDK `lib/` (link-time, used by MSVC linker).
- `OPENEYE_RUNTIME_LIB_DIR` — wheel runtime dir (POSIX RPATH, or
  informational on Windows).

The wheel `openeye/libs/` contains `.dll` files only — no `.lib`
import libraries — so on Windows the linker is pointed at the wrong
directory. On POSIX this "just worked" because `.so`/`.dylib` files
double as both link-time and runtime artifacts.

---

## Design choice: rename `TRUE`/`FALSE` (not `#undef`)

Two approaches were considered:

**Option 1 — `#undef TRUE`/`FALSE` at the top of public headers.**
Rejected. A public header that `#undef`s Win32 macros changes the
preprocessor state of every downstream translation unit that includes
it. A consumer who does `#include <windows.h>` then
`#include <oeselect/Predicate.h>` would silently lose `TRUE`/`FALSE` as
macros for the rest of their TU. That is an action-at-a-distance
surprise that is hard to diagnose later.

**Option 2 — rename the enumerators.** Chosen. The names `TRUE`/`FALSE`
in this enum refer specifically to "the always-match predicate" (for
the `all` keyword) and "the never-match predicate" (for the `none`
keyword). Renaming to `ALL_MATCH` and `NO_MATCH` is more descriptive
and has zero cross-TU side effects.

Cost of Option 2 is small:

- 5 C++ reference sites in this repo (1 enum definition in
  `Predicate.h`; usage sites `Selection.cpp:25,96` and
  `Parser.cpp:362,370`).
- SWIG regenerates automatically — the wrapped names change from
  `PredicateType_TRUE`/`_FALSE` to `PredicateType_ALL_MATCH`/`_NO_MATCH`.
- 2 references in `python/oeselect/__init__.py` (import and class
  attribute mapping). The Python **public** API uses `PredicateType.True_`
  and `PredicateType.False_` — those attribute names are preserved and
  rebound to the new SWIG symbols. End-user Python code is unaffected.

---

## Changes

### 1. C++ enumerator rename (Issue B)

**File:** `include/oeselect/Predicate.h`
- Rename `PredicateType::TRUE` → `PredicateType::ALL_MATCH`.
- Rename `PredicateType::FALSE` → `PredicateType::NO_MATCH`.
- Update doxygen comments to match.

**File:** `src/Selection.cpp`
- Line 25: `return PredicateType::TRUE;` → `return PredicateType::ALL_MATCH;`
- Line 96: `pimpl_->root->Type() == PredicateType::TRUE` → `... == PredicateType::ALL_MATCH`

**File:** `src/Parser.cpp`
- Line 362: `return PredicateType::TRUE;` → `return PredicateType::ALL_MATCH;`
- Line 370: `return PredicateType::FALSE;` → `return PredicateType::NO_MATCH;`

### 2. Portable glob matcher (Issue A)

**New file:** `src/glob_match.h`
- Single inline function `bool match_glob(const std::string& pattern, const std::string& text)`.
- Supports `*` (zero-or-more chars) and `?` (single char). No `[...]`
  character classes (grammar does not accept them).
- Implementation: iterative two-pointer with backtracking for `*`.
  ~25 lines. Header-only, `static inline`, lives in `namespace OESel`.
- Not exported via public `include/` — compiled-in only.

**File:** `src/Predicate.cpp`
- Remove `#include <fnmatch.h>` (line 30).
- Add `#include "glob_match.h"`.
- Line 56: `fnmatch(pattern_.c_str(), name.c_str(), 0) == 0` →
  `match_glob(pattern_, name)`.
- Line 185: analogous replacement in `ResnPredicate::Evaluate`.

### 3. Python layer rename plumbing (follows from #1)

**File:** `python/oeselect/__init__.py`
- Line 565: `PredicateType_TRUE,` → `PredicateType_ALL_MATCH,`
- Line 566: `PredicateType_FALSE,` → `PredicateType_NO_MATCH,`
- Line 607: `True_ = PredicateType_TRUE` → `True_ = PredicateType_ALL_MATCH`
- Line 608: `False_ = PredicateType_FALSE` → `False_ = PredicateType_NO_MATCH`

The `PredicateType.True_` / `PredicateType.False_` class-attribute names
(the end-user API surface) are unchanged.

### 4. Build-script cache variable (Issue C)

**File:** `scripts/build_python.py`, `build_wheel` function.

Replace:
```python
'-C', f'cmake.define.OPENEYE_LIB_DIR={openeye_lib_dir}',
```

with:
```python
'-C', f'cmake.define.OPENEYE_RUNTIME_LIB_DIR={openeye_lib_dir}',
```

Under cmake-openeye v1.1.2 `FindOpenEye` derives link-time paths from
`OPENEYE_ROOT` on all platforms; `OPENEYE_RUNTIME_LIB_DIR` drives RPATH
on POSIX and is informational on Windows.

### 5. Tests

**New file:** `tests/cpp/test_glob_match.cpp` — direct unit tests for
`match_glob`:
- Exact match: `match_glob("CA", "CA") == true`.
- `*` cases: `match_glob("CA*", "CA") == true`,
  `match_glob("CA*", "CAB") == true`,
  `match_glob("*CA", "NCA") == true`, `match_glob("*", "anything") == true`.
- `?` cases: `match_glob("H?", "H1") == true`,
  `match_glob("H?", "HA") == true`, `match_glob("H?", "H") == false`.
- Mixed: `match_glob("C*A", "CA") == true`,
  `match_glob("C*A", "CBA") == true`, `match_glob("C*A", "CB") == false`.
- Non-match / prefix: `match_glob("CA", "CAB") == false`.

Register the new TU by appending `cpp/test_glob_match.cpp` to the
existing `add_executable(oeselect_tests ...)` source list in
`tests/CMakeLists.txt`. These tests run on all platforms and establish
baseline coverage for the Windows-critical code path.

---

## Risk / impact

- **Public C++ API:** `enum class PredicateType` enumerator names
  change. Any external C++ consumer referencing `PredicateType::TRUE`
  or `PredicateType::FALSE` breaks. Search of this repo confirms no
  external consumers today; this enum is oeselect-internal.
- **Public Python API:** unchanged (`PredicateType.True_` /
  `PredicateType.False_` class attributes preserved).
- **SWIG-generated low-level names:** `PredicateType_TRUE` /
  `PredicateType_FALSE` disappear and are replaced by
  `PredicateType_ALL_MATCH` / `PredicateType_NO_MATCH`. Any code
  reaching through `PredicateType.True_` into the raw SWIG names would
  notice — but that is a private implementation detail.
- **POSIX regression surface:** zero — all four changes are
  platform-agnostic refactors. The three green POSIX jobs are the
  non-regression baseline.

---

## Verification

1. **Local POSIX sanity** (macOS dev box):
   - `rm -rf build && cmake -S . -B build && cmake --build build`
   - `ctest --test-dir build --output-on-failure`
   - `python scripts/build_python.py --verbose` then
     `pip install --force-reinstall dist/oeselect-*.whl` and
     `pytest tests/python/`.
2. **CI on `feat/cmake-openeye-v1.1.0`:** push commits; expect all
   four matrix jobs green.
3. **Windows compile spot-check** (if available):
   `cmake -S . -B build-win -G "Visual Studio 17 2022" -A x64 -DOESELECT_BUILD_TESTS=OFF -DOESELECT_BUILD_PYTHON=OFF -DOPENEYE_ROOT=<sdk>` then
   `cmake --build build-win --config Release`. The bug report notes
   this reproduces the compile errors without wheel tooling.

---

## Fix order (implementation sequence)

The three source changes are independent; they can land in one commit
on `feat/cmake-openeye-v1.1.0`. Suggested ordering within the commit
for reviewer sanity:

1. Rename enumerators + rename-tracking changes (Predicate.h,
   Selection.cpp, Parser.cpp, python/oeselect/__init__.py).
2. Add `src/glob_match.h`; update `src/Predicate.cpp`.
3. Update `scripts/build_python.py` cache variable.
4. Add `tests/cpp/test_glob_match.cpp` and register in
   `tests/CMakeLists.txt`.

One commit, one push, one CI run.

---

## Out of scope

- Removing `build-v11/` untracked build artifacts.
- Refactoring the parser grammar or predicate class hierarchy.
- Adding `[...]` character classes to `match_glob` (grammar does not
  currently parse them; YAGNI).
- Changing cmake-openeye, PEGTL, or nanoflann pinned versions.
- Any broader cleanup of `scripts/build_python.py`.
