# oeselect Windows Portability Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the `oeselect` C++ sources and Python build script compile and link under MSVC (Windows) against cmake-openeye v1.1.2, without regressing the three green POSIX CI jobs.

**Architecture:** Three independent source changes land in one commit on `feat/cmake-openeye-v1.1.0`:
(1) rename `PredicateType::TRUE`/`FALSE` to `ALL_MATCH`/`NO_MATCH` to escape `<windows.h>` macro collision (leak source: PEGTL 3.2.7's `file_mapper_win32.hpp`);
(2) replace POSIX `fnmatch()` with a small header-only `match_glob()` supporting the two metacharacters the parser grammar actually accepts (`*`, `?`);
(3) swap `OPENEYE_LIB_DIR` → `OPENEYE_RUNTIME_LIB_DIR` in `scripts/build_python.py` so MSVC's linker finds `.lib` files under the SDK instead of `.dll`-only wheel dirs.

**Tech Stack:** C++17 (MSVC 2022 / Clang / GCC), CMake 3.16, PEGTL 3.2.7, nanoflann 1.5.5, GoogleTest 1.14, scikit-build-core, SWIG 4.0, cmake-openeye v1.1.2.

**Spec:** `docs/superpowers/specs/2026-04-26-oeselect-windows-portability-design.md`

---

## Pre-flight

Before starting: verify you are on branch `feat/cmake-openeye-v1.1.0` with a clean working tree (untracked `build-v11/` is fine — ignore it).

- [ ] **Step 0.1: Verify branch and tree state**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
git status
git rev-parse --abbrev-ref HEAD
```

Expected: branch is `feat/cmake-openeye-v1.1.0`; `build-v11/` may appear as untracked (ignore); no staged or modified tracked files.

- [ ] **Step 0.2: Baseline POSIX build + tests (non-regression reference)**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
rm -rf build
cmake -S . -B build -DOESELECT_BUILD_TESTS=ON -DOESELECT_BUILD_PYTHON=OFF
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Expected: all configure, build, and ctest steps succeed. Record the passing test count; the end-of-plan verification must match or exceed it.

---

## Task 1: Rename `PredicateType::TRUE`/`FALSE` → `ALL_MATCH`/`NO_MATCH`

**Purpose:** Eliminate the only real Windows macro collision. `<windows.h>` (leaked in through PEGTL) defines `TRUE`/`FALSE` as object-like macros, which textually substitute our enumerators and produce MSVC's `C2059: syntax error: 'constant'`. Renaming is the cleanest fix; the only in-repo users are `Selection.cpp`, `Parser.cpp`, and the Python `__init__.py` shim.

**Files:**
- Modify: `include/oeselect/Predicate.h:82-83`
- Modify: `src/Selection.cpp:25,96`
- Modify: `src/Parser.cpp:362,370`
- Modify: `python/oeselect/__init__.py:565,566,607,608`

- [ ] **Step 1.1: Rename the enumerators in the public header**

Edit `include/oeselect/Predicate.h`, lines 82-83, replacing:

```cpp
    // Constants
    TRUE,   ///< Always matches (used for empty/all selections)
    FALSE   ///< Never matches (used for 'none' keyword)
```

with:

```cpp
    // Constants
    ALL_MATCH,  ///< Always matches (used for 'all' keyword and empty selections)
    NO_MATCH    ///< Never matches (used for 'none' keyword)
```

Rationale for the names: they describe the predicate's *behavior* (match-all vs. match-none), avoid all reserved identifiers on every platform, and read more clearly at call sites than `TRUE`/`FALSE`.

- [ ] **Step 1.2: Update usage in `src/Selection.cpp`**

Apply two edits to `src/Selection.cpp`:

- Line 25:
  ```cpp
      [[nodiscard]] PredicateType Type() const override { return PredicateType::TRUE; }
  ```
  becomes:
  ```cpp
      [[nodiscard]] PredicateType Type() const override { return PredicateType::ALL_MATCH; }
  ```

- Line 96:
  ```cpp
      return pimpl_->root->Type() == PredicateType::TRUE;
  ```
  becomes:
  ```cpp
      return pimpl_->root->Type() == PredicateType::ALL_MATCH;
  ```

- [ ] **Step 1.3: Update usage in `src/Parser.cpp`**

Apply two edits to `src/Parser.cpp`:

- Line 362:
  ```cpp
      [[nodiscard]] PredicateType Type() const override { return PredicateType::TRUE; }
  ```
  becomes:
  ```cpp
      [[nodiscard]] PredicateType Type() const override { return PredicateType::ALL_MATCH; }
  ```

- Line 370:
  ```cpp
      [[nodiscard]] PredicateType Type() const override { return PredicateType::FALSE; }
  ```
  becomes:
  ```cpp
      [[nodiscard]] PredicateType Type() const override { return PredicateType::NO_MATCH; }
  ```

- [ ] **Step 1.4: Update Python layer to track the SWIG name changes**

When SWIG regenerates `python/oeselect/oeselect.py` during build it will now expose `PredicateType_ALL_MATCH` and `PredicateType_NO_MATCH` instead of `PredicateType_TRUE`/`_FALSE`. The hand-written shim in `python/oeselect/__init__.py` imports those symbols and exposes them as class attributes `PredicateType.True_` / `PredicateType.False_` — we keep the public attribute names (so user code keeps working) but retarget them at the renamed SWIG symbols.

Apply four edits to `python/oeselect/__init__.py`:

- Line 565:
  ```python
      PredicateType_TRUE,
  ```
  becomes:
  ```python
      PredicateType_ALL_MATCH,
  ```

- Line 566:
  ```python
      PredicateType_FALSE,
  ```
  becomes:
  ```python
      PredicateType_NO_MATCH,
  ```

- Line 607:
  ```python
      True_ = PredicateType_TRUE
  ```
  becomes:
  ```python
      True_ = PredicateType_ALL_MATCH
  ```

- Line 608:
  ```python
      False_ = PredicateType_FALSE
  ```
  becomes:
  ```python
      False_ = PredicateType_NO_MATCH
  ```

- [ ] **Step 1.5: Grep to confirm no stragglers**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
grep -rnE "PredicateType::(TRUE|FALSE)\b" include/ src/ tests/ 2>/dev/null
grep -rnE "PredicateType_(TRUE|FALSE)\b" python/oeselect/__init__.py swig/ 2>/dev/null
```

Expected: both greps emit **zero** lines. (The generated `python/oeselect/oeselect.py` will still contain the old names — that file is rewritten by SWIG at build time; do not edit it by hand.)

- [ ] **Step 1.6: Rebuild and run the C++ test suite**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Expected: build succeeds; all tests pass. Selection/ContainsPredicate tests exercise the renamed type values via `PredicateType::ALL_MATCH` at the C++ level through the `all`/`none` parser keywords.

- [ ] **Step 1.7: Commit the rename**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
git add include/oeselect/Predicate.h src/Selection.cpp src/Parser.cpp python/oeselect/__init__.py
git commit -m "fix(win): rename PredicateType::TRUE/FALSE to ALL_MATCH/NO_MATCH

<windows.h> defines TRUE/FALSE as object-like preprocessor macros,
which textually substitute our enumerator names inside enum class
PredicateType and produce MSVC C2059 errors. The windows.h leak
arrives via PEGTL 3.2.7 (file_mapper_win32.hpp). Rename is cleaner
than a public-header #undef because it has zero cross-TU side
effects on downstream consumers.

Python public API (PredicateType.True_ / .False_ class attributes)
is preserved by rebinding to the renamed SWIG symbols."
```

---

## Task 2: Replace `fnmatch()` with a portable `match_glob()` helper

**Purpose:** `<fnmatch.h>` is POSIX-only, so `src/Predicate.cpp` currently fails to include on MSVC. Replace the dependency with a ~25-line header-only matcher supporting only the two metacharacters the parser grammar actually accepts (`*` and `?`). This is driven by test-first development.

The parser grammar (`src/Parser.cpp:38-39`) is:
```cpp
struct glob_char : pegtl::sor<pegtl::alnum, pegtl::one<'*', '?', '_', '-'>> {};
struct glob_pattern : pegtl::plus<glob_char> {};
```
Only `*`, `?`, alnum, `_`, `-` reach the matcher — no `[...]` classes, no escape sequences.

**Files:**
- Create: `src/glob_match.h`
- Modify: `src/Predicate.cpp:30,56,185`
- Create: `tests/cpp/test_glob_match.cpp`
- Modify: `tests/CMakeLists.txt`

- [ ] **Step 2.1: Write the failing test file**

Create `tests/cpp/test_glob_match.cpp` with this exact content:

```cpp
// tests/cpp/test_glob_match.cpp
// Unit tests for the portable match_glob helper used by Name/Resn predicates.

#include <gtest/gtest.h>

#include "glob_match.h"

using OESel::match_glob;

TEST(GlobMatch, ExactStringMatches) {
    EXPECT_TRUE(match_glob("CA", "CA"));
    EXPECT_FALSE(match_glob("CA", "CB"));
    EXPECT_FALSE(match_glob("CA", "CAB"));
    EXPECT_FALSE(match_glob("CA", ""));
    EXPECT_FALSE(match_glob("", "CA"));
    EXPECT_TRUE(match_glob("", ""));
}

TEST(GlobMatch, StarMatchesZeroOrMoreChars) {
    EXPECT_TRUE(match_glob("*", ""));
    EXPECT_TRUE(match_glob("*", "anything"));
    EXPECT_TRUE(match_glob("CA*", "CA"));
    EXPECT_TRUE(match_glob("CA*", "CAB"));
    EXPECT_TRUE(match_glob("CA*", "CAlpha"));
    EXPECT_FALSE(match_glob("CA*", "C"));
    EXPECT_FALSE(match_glob("CA*", "XCA"));
    EXPECT_TRUE(match_glob("*CA", "CA"));
    EXPECT_TRUE(match_glob("*CA", "NCA"));
    EXPECT_TRUE(match_glob("*CA", "XXCA"));
    EXPECT_FALSE(match_glob("*CA", "CAX"));
}

TEST(GlobMatch, QuestionMarkMatchesExactlyOneChar) {
    EXPECT_TRUE(match_glob("H?", "H1"));
    EXPECT_TRUE(match_glob("H?", "HA"));
    EXPECT_FALSE(match_glob("H?", "H"));
    EXPECT_FALSE(match_glob("H?", "HAB"));
    EXPECT_TRUE(match_glob("?", "A"));
    EXPECT_FALSE(match_glob("?", ""));
    EXPECT_FALSE(match_glob("?", "AB"));
}

TEST(GlobMatch, MixedStarAndQuestion) {
    EXPECT_TRUE(match_glob("C*A", "CA"));
    EXPECT_TRUE(match_glob("C*A", "CBA"));
    EXPECT_TRUE(match_glob("C*A", "ChainA"));
    EXPECT_FALSE(match_glob("C*A", "CB"));
    EXPECT_TRUE(match_glob("?*", "A"));
    EXPECT_TRUE(match_glob("?*", "ABC"));
    EXPECT_FALSE(match_glob("?*", ""));
}

TEST(GlobMatch, BiologicalAtomNames) {
    // Real-world patterns the parser sees for PDB atom names.
    EXPECT_TRUE(match_glob("CA", "CA"));
    EXPECT_TRUE(match_glob("H*", "HA"));
    EXPECT_TRUE(match_glob("H*", "HB1"));
    EXPECT_TRUE(match_glob("HD?", "HD1"));
    EXPECT_TRUE(match_glob("HD?", "HD2"));
    EXPECT_FALSE(match_glob("HD?", "HE1"));
}
```

- [ ] **Step 2.2: Register the new TU in `tests/CMakeLists.txt`**

Edit `tests/CMakeLists.txt`. In the `add_executable(oeselect_tests ...)` block (currently lines 10-14), append one source file. Before:

```cmake
add_executable(oeselect_tests
    cpp/test_main.cpp
    cpp/test_selection.cpp
    cpp/test_spatial_index.cpp
)
```

After:

```cmake
add_executable(oeselect_tests
    cpp/test_main.cpp
    cpp/test_selection.cpp
    cpp/test_spatial_index.cpp
    cpp/test_glob_match.cpp
)
```

Also add an include directory so the test TU can `#include "glob_match.h"` from `src/` (the header is intentionally internal, not under `include/`). Immediately after the `add_executable(...)` call, add:

```cmake
target_include_directories(oeselect_tests PRIVATE ${CMAKE_SOURCE_DIR}/src)
```

- [ ] **Step 2.3: Run the tests — expect FAIL (header not yet present)**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
cmake --build build -j 2>&1 | tail -20
```

Expected: compilation fails with `fatal error: 'glob_match.h' file not found` (or MSVC `C1083`). This confirms the test file compiles in the test executable context and is driving the implementation.

- [ ] **Step 2.4: Write the minimal implementation**

Create `src/glob_match.h` with this exact content:

```cpp
/**
 * @file glob_match.h
 * @brief Minimal portable wildcard matcher for atom/residue name predicates.
 *
 * Supports only the two metacharacters the parser grammar accepts:
 *  - `*` matches zero or more characters.
 *  - `?` matches exactly one character.
 *
 * No character classes, no escapes — the grammar (src/Parser.cpp glob_char)
 * cannot produce them. This header is private to the library (src/ only)
 * and is not installed.
 */

#ifndef OESELECT_GLOB_MATCH_H
#define OESELECT_GLOB_MATCH_H

#include <string>

namespace OESel {

/**
 * @brief Match a string against a wildcard pattern.
 *
 * :param pattern: Pattern containing literal chars plus `*` and `?`.
 * :param text: String to test.
 * :returns: ``true`` if the pattern matches the entire text.
 */
inline bool match_glob(const std::string& pattern, const std::string& text) {
    const size_t np = pattern.size();
    const size_t nt = text.size();
    size_t pi = 0;
    size_t ti = 0;
    size_t star_pi = std::string::npos;  // position in pattern after last '*'
    size_t star_ti = 0;                  // position in text when we saw that '*'

    while (ti < nt) {
        if (pi < np && (pattern[pi] == '?' || pattern[pi] == text[ti])) {
            ++pi;
            ++ti;
        } else if (pi < np && pattern[pi] == '*') {
            star_pi = ++pi;
            star_ti = ti;
        } else if (star_pi != std::string::npos) {
            pi = star_pi;
            ti = ++star_ti;
        } else {
            return false;
        }
    }
    while (pi < np && pattern[pi] == '*') {
        ++pi;
    }
    return pi == np;
}

}  // namespace OESel

#endif  // OESELECT_GLOB_MATCH_H
```

- [ ] **Step 2.5: Run glob_match tests — expect PASS**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
cmake --build build -j
ctest --test-dir build --output-on-failure -R GlobMatch
```

Expected: build succeeds; all `GlobMatch.*` tests pass.

- [ ] **Step 2.6: Wire the matcher into `Predicate.cpp` — swap out fnmatch**

Edit `src/Predicate.cpp`:

- Line 30 (remove the POSIX-only include):
  ```cpp
  #include <fnmatch.h>
  ```
  Delete the entire line.

- Immediately after the remaining oeselect includes and before `#include <oechem.h>` (so this block lands around the existing line 22-28), add:
  ```cpp
  #include "glob_match.h"
  ```
  Place the include after the `oeselect/*` project headers and before the system `<oechem.h>` / STL headers to keep the include-order convention consistent with the other `.cpp` files in `src/`.

- Line 56 (inside `NamePredicate::Evaluate`):
  ```cpp
          return fnmatch(pattern_.c_str(), name.c_str(), 0) == 0;
  ```
  becomes:
  ```cpp
          return match_glob(pattern_, name);
  ```

- Line 185 (inside `ResnPredicate::Evaluate`):
  ```cpp
          return fnmatch(pattern_.c_str(), resn.c_str(), 0) == 0;
  ```
  becomes:
  ```cpp
          return match_glob(pattern_, resn);
  ```

- [ ] **Step 2.7: Confirm fnmatch is gone**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
grep -rn "fnmatch" src/ include/
```

Expected: zero matches.

- [ ] **Step 2.8: Rebuild and run the full test suite**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Expected: build succeeds; every test passes — including the existing wildcard-using selection tests (`name CA*`, `resn HOH*`, etc., in `tests/cpp/test_selection.cpp`) which now route through `match_glob` instead of `fnmatch`.

- [ ] **Step 2.9: Commit**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
git add src/glob_match.h src/Predicate.cpp tests/cpp/test_glob_match.cpp tests/CMakeLists.txt
git commit -m "fix(win): replace POSIX fnmatch() with portable match_glob() helper

<fnmatch.h> is POSIX-only and not available under MSVC. The parser
grammar (glob_char in Parser.cpp) only produces patterns containing
'*' and '?' plus literal alnum/_/-, so a ~25-line header-only
matcher fully covers what Name/Resn predicates need.

src/glob_match.h is private (not under include/); it is compiled in
directly and not exposed to downstream consumers."
```

---

## Task 3: Fix the build script's CMake cache variables

**Purpose:** Under cmake-openeye v1.1.2 the variable semantics split — `OPENEYE_LIB_DIR` is the *link-time* SDK `lib/` path, and `OPENEYE_RUNTIME_LIB_DIR` is the runtime wheel `libs/` path. `scripts/build_python.py:420` currently passes the wheel `libs/` dir (which contains only `.dll` files on Windows — no `.lib` import libraries) as `OPENEYE_LIB_DIR`, so MSVC's linker looks in the wrong directory and would fail with `LNK1181: cannot open input file 'oechem.lib'` once the C++ sources start compiling. Let `FindOpenEye` derive link paths from `OPENEYE_ROOT` and pass the wheel dir as the runtime variable.

**Files:**
- Modify: `scripts/build_python.py:420`

- [ ] **Step 3.1: Swap the cache variable**

Edit `scripts/build_python.py`, line 420. Before:

```python
        '-C', f'cmake.define.OPENEYE_LIB_DIR={openeye_lib_dir}',
```

After:

```python
        '-C', f'cmake.define.OPENEYE_RUNTIME_LIB_DIR={openeye_lib_dir}',
```

No other code in `build_python.py` references `OPENEYE_LIB_DIR`; no other edits are needed.

- [ ] **Step 3.2: Sanity-check the change**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
grep -n "OPENEYE_LIB_DIR\|OPENEYE_RUNTIME_LIB_DIR" scripts/build_python.py
```

Expected: exactly one matching line, using `OPENEYE_RUNTIME_LIB_DIR`. The previous `OPENEYE_LIB_DIR` cache define is gone.

- [ ] **Step 3.3: Rebuild the wheel on POSIX to verify cmake-openeye v1.1.2 still accepts the new variable**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
rm -rf dist
python scripts/build_python.py --clean --verbose 2>&1 | tail -60
```

Expected: wheel builds successfully into `dist/oeselect-1.2.0-*.whl`. The build log should show the new `-C cmake.define.OPENEYE_RUNTIME_LIB_DIR=...` argument; no `OPENEYE_LIB_DIR` CMake warnings.

- [ ] **Step 3.4: Install and smoke-test the wheel**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
/Users/johnss51/Applications/miniforge3/envs/main/bin/pip install --force-reinstall --no-deps dist/oeselect-*.whl
/Users/johnss51/Applications/miniforge3/envs/main/bin/python -c "
from openeye import oechem
from oeselect import OESelect, PredicateType, select, count
mol = oechem.OEGraphMol()
oechem.OESmilesToMol(mol, 'CC(=O)OC1=CC=CC=C1C(=O)O')
print('select(elem C) =', select(mol, 'elem C'))
print('count(all)    =', count(mol, 'all'))
print('True_ value   =', PredicateType.True_)
print('False_ value  =', PredicateType.False_)
"
```

Expected: no errors, reasonable integer outputs for `select` / `count`, and `PredicateType.True_` / `.False_` print as integer enumerator values (proves the renamed SWIG symbols wired through correctly).

- [ ] **Step 3.5: Re-run the Python test suite**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
/Users/johnss51/Applications/miniforge3/envs/main/bin/pytest tests/python/ -q
```

Expected: all tests pass. `test_oeselect.py::test_contains_predicate` specifically exercises `PredicateType.Name`, `.Protein`, `.Chain`, `.And` — this proves the Python `PredicateType` class attributes still dereference correctly after the rename.

- [ ] **Step 3.6: Commit**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
git add scripts/build_python.py
git commit -m "build(python): pass wheel dir as OPENEYE_RUNTIME_LIB_DIR, not OPENEYE_LIB_DIR

cmake-openeye v1.1.2 split the two: OPENEYE_LIB_DIR is the link-time
SDK lib/ directory, OPENEYE_RUNTIME_LIB_DIR is the runtime wheel dir.
The openeye-toolkits wheel's libs/ only contains DLLs on Windows,
so using it as OPENEYE_LIB_DIR points MSVC's linker at a directory
with no .lib import libraries.

Letting FindOpenEye derive link paths from OPENEYE_ROOT works on
all platforms; the runtime variable still drives POSIX RPATH and
is informational on Windows."
```

---

## Task 4: Push and verify CI

**Purpose:** All three source fixes are in place and tested locally on macOS. Push the branch, monitor CI, and confirm the Windows job is green alongside the existing POSIX jobs.

- [ ] **Step 4.1: Confirm the commit log before pushing**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
git log --oneline -5
```

Expected: three new commits on top of `33c0e7e` (or whatever the pre-plan HEAD was):
- `build(python): pass wheel dir as OPENEYE_RUNTIME_LIB_DIR...`
- `fix(win): replace POSIX fnmatch() with portable match_glob() helper`
- `fix(win): rename PredicateType::TRUE/FALSE to ALL_MATCH/NO_MATCH`

- [ ] **Step 4.2: Push the branch**

Run:
```bash
cd /Users/johnss51/Development/cpp/oeselect
git push origin feat/cmake-openeye-v1.1.0
```

Expected: push succeeds; GitHub triggers CI on all four matrix platforms (`linux-x86_64`, `linux-aarch64`, `macos`, `build-windows`).

- [ ] **Step 4.3: Watch the Windows CI job**

Run:
```bash
gh run list --branch feat/cmake-openeye-v1.1.0 --limit 3
# Once a run appears, watch it:
gh run watch $(gh run list --branch feat/cmake-openeye-v1.1.0 --limit 1 --json databaseId -q '.[0].databaseId')
```

Expected: all four matrix jobs complete successfully. The `build-windows` job should now compile, link, and package the wheel without the `C1083` / `C2059` / `LNK1181` errors that characterized the previous failing run.

If `build-windows` fails: download the failing job log with `gh run view <run-id> --log-failed` and diagnose against the spec's root-cause analysis. A new collision exposed by removing the `TRUE`/`FALSE` one is handled by extending Task 1 (add another rename); a new link error is handled by revisiting the `OPENEYE_RUNTIME_LIB_DIR` decision against the cmake-openeye docs at `https://github.com/scott-arne/cmake-openeye` v1.1.2.

- [ ] **Step 4.4: Final non-regression check**

Run the same baseline commands from Step 0.2 against the post-fix tree to confirm POSIX is still green:

```bash
cd /Users/johnss51/Development/cpp/oeselect
rm -rf build
cmake -S . -B build -DOESELECT_BUILD_TESTS=ON -DOESELECT_BUILD_PYTHON=OFF
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Expected: the same test count as Step 0.2 **plus** the 5 new `GlobMatch.*` cases, all passing.

---

## Rollback

If any task needs to be unwound (e.g., CI surfaces a requirement that invalidates a design decision), each task is one commit — `git revert <sha>` is clean.
