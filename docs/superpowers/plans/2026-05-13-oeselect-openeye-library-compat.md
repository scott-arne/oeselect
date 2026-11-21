# OESelect OpenEye Library Compatibility Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make `oeselect` import reliably in read-only shared Python environments when the runtime OpenEye patch version has newer shared-library filenames than the wheel build used.

**Architecture:** Keep the existing filesystem-only OpenEye runtime discovery, but move compatibility aliases out of `site-packages/oeselect` and into a per-user cache under `$XDG_CACHE_HOME/oeselect` or `~/.cache/oeselect`. When aliases are needed, load a cached copy of `_oeselect` from the same cache directory so `$ORIGIN` resolves the expected-name aliases without mutating the installed package.

**Tech Stack:** Python package init code, `ctypes`, `importlib.metadata`, `importlib.util`, `importlib.machinery`, `hashlib`, `shutil`, `pathlib`, pytest, ruff, mypy.

**Execution Note:** Do not commit this plan or the implementation unless the user explicitly asks for a commit.

---

## File Structure

- Modify `python/oeselect/__init__.py`: replace package-directory symlink repair with cache-backed compatibility alias creation, preload path selection, and optional cached extension loading.
- Modify `tests/python/test_package_imports.py`: add fake-runtime tests for read-only package directories, cache alias creation, and clear failure when no compatible library exists.
- Do not modify build scripts in this first pass. Upstream/template porting is a later task after the oeselect-local behavior is verified.

---

### Task 1: Add Cache-Compatibility Import Tests

**Files:**
- Modify: `tests/python/test_package_imports.py`

- [ ] **Step 1: Add a shared fake-package builder**

Add a local helper near the top of `tests/python/test_package_imports.py`:

```python
def _write_stub_oeselect_package(source_dir, expected_libs):
    source_dir.mkdir(parents=True)
    shutil.copytree(
        "python/oeselect",
        source_dir,
        dirs_exist_ok=True,
        ignore=shutil.ignore_patterns("__pycache__", "_oeselect*.so", "_oeselect*.pyd"),
    )
    (source_dir / "_build_info.py").write_text(
        "OPENEYE_LIBRARY_TYPE = 'SHARED'\n"
        f"OPENEYE_EXPECTED_LIBS = {expected_libs!r}\n"
        "OPENEYE_BUILD_VERSION = '2025.2.1'\n"
    )
    (source_dir / "oeselect.py").write_text(
        "class _Stub:\n"
        "    def __init__(self, *args, **kwargs):\n"
        "        pass\n"
        "    def __call__(self, *args, **kwargs):\n"
        "        return None\n"
        "    def GetSelection(self):\n"
        "        return self\n"
        "    def ToCanonical(self):\n"
        "        return 'all'\n"
        "\n"
        "def __getattr__(name):\n"
        "    return _Stub\n"
    )
```

- [ ] **Step 2: Add a fake OpenEye package helper**

Add this helper below the package builder:

```python
def _write_fake_openeye_package(tmp_path, runtime_libs):
    fake_openeye = tmp_path / "openeye"
    fake_libs = fake_openeye / "libs"
    fake_runtime = fake_libs / "python3-linux-x64-g++10.x"
    fake_runtime.mkdir(parents=True)
    (fake_openeye / "__init__.py").write_text("")
    marker = tmp_path / "openeye_imported.txt"
    (fake_libs / "__init__.py").write_text(
        f"from pathlib import Path\nPath({str(marker)!r}).write_text('libs')\n"
    )
    (fake_openeye / "oechem.py").write_text(
        f"from pathlib import Path\nPath({str(marker)!r}).write_text('oechem')\n"
    )
    for lib_name in runtime_libs:
        (fake_runtime / lib_name).write_text("not a real library")
    return marker, fake_runtime
```

- [ ] **Step 3: Add a module cleanup helper**

Add this helper below the fake OpenEye package helper:

```python
def _clear_import_modules(monkeypatch, package="oeselect"):
    for module_name in list(sys.modules):
        if module_name == package or module_name.startswith(f"{package}."):
            monkeypatch.delitem(sys.modules, module_name, raising=False)
        if module_name == "openeye" or module_name.startswith("openeye."):
            monkeypatch.delitem(sys.modules, module_name, raising=False)
```

- [ ] **Step 4: Refactor the existing fresh-import test to use helpers**

Replace the setup body of `test_import_does_not_load_openeye_runtime_modules` with helper calls:

```python
package = "oeselect"
source_dir = tmp_path / package
_write_stub_oeselect_package(source_dir, ["liboechem-4.3.0.1.dylib"])
marker, fake_runtime = _write_fake_openeye_package(
    tmp_path,
    ["liboechem-4.3.0.1.dylib"],
)
```

Keep the existing `meta_path`, `syspath_prepend`, import, and assertions. Keep `fake_runtime` assigned so the setup is explicit even if the variable is not otherwise used.

- [ ] **Step 5: Add the read-only package cache-alias regression**

Add this test:

```python
def test_import_uses_user_cache_for_openeye_patch_library_drift(monkeypatch, tmp_path):
    package = "oeselect"
    source_dir = tmp_path / package
    expected_name = "liboechem-4.3.0.1.so"
    runtime_name = "liboechem-4.3.0.3.so"
    _write_stub_oeselect_package(source_dir, [expected_name])
    marker, _ = _write_fake_openeye_package(tmp_path, [runtime_name])
    cache_home = tmp_path / "cache"

    _clear_import_modules(monkeypatch, package)
    monkeypatch.syspath_prepend(str(tmp_path))
    monkeypatch.setenv("XDG_CACHE_HOME", str(cache_home))
    importlib.invalidate_caches()

    importlib.import_module(package)

    assert not marker.exists()
    assert "openeye.libs" not in sys.modules
    assert "openeye.oechem" not in sys.modules
    assert not (source_dir / expected_name).exists()
    cached_aliases = list(cache_home.glob(f"oeselect/openeye-libs/**/{expected_name}"))
    assert len(cached_aliases) == 1
    assert cached_aliases[0].is_symlink()
    assert cached_aliases[0].resolve().name == runtime_name
```

- [ ] **Step 6: Add the missing-compatible-library failure regression**

Add this test:

```python
def test_import_raises_clear_error_when_compatible_openeye_library_is_missing(
    monkeypatch,
    tmp_path,
):
    package = "oeselect"
    expected_name = "liboechem-4.3.0.1.so"
    source_dir = tmp_path / package
    _write_stub_oeselect_package(source_dir, [expected_name])
    _write_fake_openeye_package(tmp_path, ["liboebio-4.3.0.3.so"])

    _clear_import_modules(monkeypatch, package)
    monkeypatch.syspath_prepend(str(tmp_path))
    monkeypatch.setenv("XDG_CACHE_HOME", str(tmp_path / "cache"))
    importlib.invalidate_caches()

    with pytest.raises(ImportError, match=expected_name):
        importlib.import_module(package)
```

- [ ] **Step 7: Run the focused tests and verify the new tests fail**

Run:

```bash
/Users/johnss51/Applications/miniforge3/envs/main/bin/python -m pytest tests/python/test_package_imports.py -q
```

Expected: the existing fresh-import test passes, and the new cache-drift test fails because the implementation still writes package-local symlinks or does not create cache aliases.

---

### Task 2: Implement Cache-Backed Alias Preparation

**Files:**
- Modify: `python/oeselect/__init__.py`

- [ ] **Step 1: Add imports used by the loader helpers**

Extend the import section:

```python
import hashlib
import importlib.machinery
import importlib.util
import shutil
import sys
from importlib import metadata
from pathlib import Path
```

- [ ] **Step 2: Add module-level compatibility state**

Add below `__version_info__`:

```python
_OPENEYE_COMPAT_PRELOAD_PATHS = []
_OPENEYE_COMPAT_EXTENSION_DIR = None
```

- [ ] **Step 3: Add standard-library cache path helpers**

Add these helpers before `_find_openeye_runtime_lib_dir`:

```python
def _user_cache_root():
    cache_home = os.environ.get("XDG_CACHE_HOME")
    if cache_home:
        return Path(cache_home) / "oeselect"
    return Path.home() / ".cache" / "oeselect"


def _runtime_openeye_version():
    try:
        return metadata.version("openeye-toolkits")
    except metadata.PackageNotFoundError:
        return "unknown"


def _cache_key(oe_lib_dir, expected_libs, build_version, runtime_version):
    key_data = "\n".join(
        [
            os.path.realpath(oe_lib_dir),
            build_version or "unknown",
            runtime_version or "unknown",
            *sorted(expected_libs),
        ]
    )
    return hashlib.sha256(key_data.encode("utf-8")).hexdigest()[:16]
```

- [ ] **Step 4: Add library-family and alias helpers**

Add these helpers before `_ensure_library_compat`:

```python
def _library_family(lib_name):
    match = re.match(r"(lib\w+?)(-[\d.]+)?(\.[\d.]*\w+)$", lib_name)
    if match is None:
        return None
    return match.group(1)


def _candidate_runtime_libraries(oe_lib_dir, expected_name):
    family = _library_family(expected_name)
    if family is None:
        return []
    candidates = []
    for file_name in os.listdir(oe_lib_dir):
        if file_name.startswith(f"{family}-") or file_name.startswith(f"{family}."):
            candidates.append(os.path.join(oe_lib_dir, file_name))
    return sorted(candidates)


def _compatible_library_path(oe_lib_dir, expected_name):
    exact_path = os.path.join(oe_lib_dir, expected_name)
    if os.path.exists(exact_path):
        return exact_path, False

    candidates = _candidate_runtime_libraries(oe_lib_dir, expected_name)
    if len(candidates) != 1:
        candidate_names = ", ".join(os.path.basename(path) for path in candidates) or "none"
        raise ImportError(
            f"Could not find a compatible OpenEye runtime library for {expected_name!r} "
            f"in {oe_lib_dir!r}. Candidates: {candidate_names}."
        )
    return candidates[0], True


def _ensure_cache_alias(cache_dir, expected_name, target_path):
    alias_path = cache_dir / expected_name
    if alias_path.is_symlink():
        if alias_path.resolve() == Path(target_path).resolve():
            return alias_path
        alias_path.unlink()
    elif alias_path.exists():
        raise ImportError(
            f"Cannot create OpenEye compatibility alias {alias_path}: "
            "a non-symlink file already exists at that path."
        )

    try:
        alias_path.symlink_to(target_path)
    except OSError as exc:
        raise ImportError(
            f"Could not create OpenEye compatibility alias {alias_path} -> {target_path}: {exc}"
        ) from exc
    return alias_path
```

- [ ] **Step 5: Replace `_ensure_library_compat`**

Replace the package-local symlink implementation with cache preparation:

```python
def _ensure_library_compat():
    """Prepare compatibility aliases when OpenEye library filenames drift."""
    global _OPENEYE_COMPAT_EXTENSION_DIR, _OPENEYE_COMPAT_PRELOAD_PATHS

    _OPENEYE_COMPAT_PRELOAD_PATHS = []
    _OPENEYE_COMPAT_EXTENSION_DIR = None

    try:
        from . import _build_info
    except ImportError:
        return False

    if getattr(_build_info, "OPENEYE_LIBRARY_TYPE", "STATIC") != "SHARED":
        return False

    expected_libs = getattr(_build_info, "OPENEYE_EXPECTED_LIBS", [])
    if not expected_libs:
        return False

    oe_lib_dir = _find_openeye_runtime_lib_dir(expected_libs)
    if oe_lib_dir is None or not os.path.isdir(oe_lib_dir):
        return False

    build_version = getattr(_build_info, "OPENEYE_BUILD_VERSION", None)
    runtime_version = _runtime_openeye_version()
    cache_dir = (
        _user_cache_root()
        / "openeye-libs"
        / _cache_key(oe_lib_dir, expected_libs, build_version, runtime_version)
    )

    preload_paths = []
    needs_cached_origin = False
    for expected_name in expected_libs:
        actual_path, needs_alias = _compatible_library_path(oe_lib_dir, expected_name)
        if needs_alias:
            try:
                cache_dir.mkdir(parents=True, exist_ok=True)
            except OSError as exc:
                raise ImportError(
                    f"Could not create OpenEye compatibility cache directory {cache_dir}: {exc}"
                ) from exc
            preload_paths.append(str(_ensure_cache_alias(cache_dir, expected_name, actual_path)))
            needs_cached_origin = True
        else:
            preload_paths.append(actual_path)

    _OPENEYE_COMPAT_PRELOAD_PATHS = preload_paths
    if needs_cached_origin:
        _OPENEYE_COMPAT_EXTENSION_DIR = cache_dir
    return needs_cached_origin
```

---

### Task 3: Load the Extension from Cache When Aliases Are Needed

**Files:**
- Modify: `python/oeselect/__init__.py`

- [ ] **Step 1: Add extension file helpers**

Add these helpers before `_preload_shared_libs`:

```python
def _extension_suffixes():
    return tuple(importlib.machinery.EXTENSION_SUFFIXES)


def _find_extension_module_path(pkg_dir):
    for suffix in _extension_suffixes():
        candidate = Path(pkg_dir) / f"_oeselect{suffix}"
        if candidate.is_file():
            return candidate
    for candidate in Path(pkg_dir).glob("_oeselect*"):
        if candidate.is_file() and str(candidate).endswith(_extension_suffixes()):
            return candidate
    return None


def _copy_if_stale(source_path, target_path):
    if (
        target_path.exists()
        and target_path.stat().st_size == source_path.stat().st_size
        and target_path.stat().st_mtime_ns == source_path.stat().st_mtime_ns
    ):
        return
    shutil.copy2(source_path, target_path)
```

- [ ] **Step 2: Add package sidecar copying**

Add:

```python
def _copy_package_shared_sidecars(pkg_dir, cache_dir, extension_path):
    for candidate in Path(pkg_dir).iterdir():
        name = candidate.name
        if not candidate.is_file() or candidate == extension_path:
            continue
        if (
            ".so" not in name
            and not name.endswith(".dylib")
            and not name.endswith(".dll")
            and not name.endswith(".pyd")
        ):
            continue
        _copy_if_stale(candidate, cache_dir / name)
```

- [ ] **Step 3: Add cached extension loading**

Add:

```python
def _load_cached_extension_if_needed():
    cache_dir = _OPENEYE_COMPAT_EXTENSION_DIR
    if cache_dir is None:
        return

    module_name = f"{__name__}._oeselect"
    if module_name in sys.modules:
        return

    pkg_dir = os.path.dirname(__file__)
    extension_path = _find_extension_module_path(pkg_dir)
    if extension_path is None:
        return

    cached_extension_path = cache_dir / extension_path.name
    try:
        cache_dir.mkdir(parents=True, exist_ok=True)
        _copy_if_stale(extension_path, cached_extension_path)
        _copy_package_shared_sidecars(pkg_dir, cache_dir, extension_path)
    except OSError as exc:
        raise ImportError(
            f"Could not prepare cached oeselect extension in {cache_dir}: {exc}"
        ) from exc

    spec = importlib.util.spec_from_file_location(module_name, cached_extension_path)
    if spec is None or spec.loader is None:
        raise ImportError(f"Could not create import spec for {cached_extension_path}")

    module = importlib.util.module_from_spec(spec)
    sys.modules[module_name] = module
    try:
        spec.loader.exec_module(module)
    except Exception:
        sys.modules.pop(module_name, None)
        raise
```

- [ ] **Step 4: Update import-time sequence**

Insert cached extension loading after bundled library preload and before importing `.oeselect`:

```python
_ensure_library_compat()
_preload_shared_libs()
_preload_bundled_libs()
_load_cached_extension_if_needed()
_check_openeye_version()
```

---

### Task 4: Rework Shared-Library Preload to Use Prepared Paths

**Files:**
- Modify: `python/oeselect/__init__.py`

- [ ] **Step 1: Update `_preload_shared_libs` path selection**

Replace the `pkg_dir` and local symlink fallback loop with:

```python
    paths = _OPENEYE_COMPAT_PRELOAD_PATHS
    if not paths:
        paths = [
            os.path.join(oe_lib_dir, lib_name)
            for lib_name in expected_libs
            if os.path.exists(os.path.join(oe_lib_dir, lib_name))
        ]

    for path in paths:
        if os.path.exists(path) or os.path.islink(path):
            try:
                ctypes.CDLL(path, mode=ctypes.RTLD_GLOBAL)
            except OSError:
                pass
```

- [ ] **Step 2: Remove package-directory symlink writes**

Confirm `python/oeselect/__init__.py` no longer calls `os.symlink` with `pkg_dir` or creates aliases inside `os.path.dirname(__file__)`.

Run:

```bash
rg -n "pkg_dir.*symlink|os\\.symlink|_ensure_library_compat" python/oeselect/__init__.py
```

Expected: `os.symlink` appears only in `_ensure_cache_alias`; no package-local symlink creation remains.

---

### Task 5: Verify and Clean Up

**Files:**
- Modify: `python/oeselect/__init__.py`
- Modify: `tests/python/test_package_imports.py`

- [ ] **Step 1: Run focused import tests**

Run:

```bash
/Users/johnss51/Applications/miniforge3/envs/main/bin/python -m pytest tests/python/test_package_imports.py -q
```

Expected: all tests in `tests/python/test_package_imports.py` pass.

- [ ] **Step 2: Run package tests**

Run:

```bash
PYTHONPATH=python /Users/johnss51/Applications/miniforge3/envs/main/bin/python -m pytest tests/python -q
```

Expected: Python tests pass or skip OpenEye-dependent cases according to the existing environment.

- [ ] **Step 3: Run static checks**

Run:

```bash
/Users/johnss51/Applications/miniforge3/envs/main/bin/ruff check scripts python tests/python
/Users/johnss51/Applications/miniforge3/envs/main/bin/mypy scripts python tests/python
```

Expected: both checks pass with no new issues.

- [ ] **Step 4: Run whitespace check**

Run:

```bash
git diff --check
```

Expected: no whitespace errors.

- [ ] **Step 5: Confirm planning files remain uncommitted and ignored**

Run:

```bash
git status --short
git status --short --ignored docs/superpowers
```

Expected: only implementation files appear in normal status; `docs/superpowers` appears only as ignored.
