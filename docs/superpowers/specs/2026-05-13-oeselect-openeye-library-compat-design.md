# OESelect OpenEye Library Compatibility Design

## Summary

`oeselect` currently tolerates OpenEye patch-level shared-library filename drift by creating compatibility symlinks inside the installed `oeselect` package directory. That works in a personal writable environment, but it fails in shared Python environments where ordinary users can import packages but cannot modify `site-packages`.

The first fix should be implemented in `oeselect`. After the behavior is proven there, the same runtime-loading pattern can be ported upstream to the OpenEye SWIG template and helper infrastructure.

## Goals

- Preserve support for OpenEye toolkit patch drift within the same toolkit major/minor line, such as a wheel built against `2025.2.1` running with `openeye-toolkits 2025.2.3`.
- Avoid writing compatibility symlinks into `site-packages/oeselect`.
- Preserve the existing fresh-import behavior: importing `oeselect` must not eagerly import `openeye.libs` or `openeye.oechem`.
- Produce clear diagnostics when compatible runtime libraries cannot be found or when compatibility aliases cannot be created.
- Add focused regression coverage for read-only package directories and OpenEye patch-level runtime filename drift.

## Non-Goals

- Do not broaden compatibility across different OpenEye toolkit major/minor lines.
- Do not redesign the wheel build pipeline before the oeselect-local runtime behavior is validated.
- Do not import `openeye.libs` at package import time just to locate runtime libraries.
- Do not silently ignore failed compatibility setup when it is required for import success.

## Architecture

Replace the package-directory symlink repair with a small runtime compatibility layer in `python/oeselect/__init__.py`.

The layer should keep the current high-level sequence:

1. Read `_build_info.py`.
2. Discover the OpenEye runtime library directory by filesystem inspection of the `openeye` package.
3. Prepare OpenEye compatibility libraries when expected build-time filenames are missing from the runtime directory.
4. Preload OpenEye libraries with `ctypes.CDLL(..., RTLD_GLOBAL)`.
5. Import the SWIG wrapper.

The key change is step 3. Instead of writing aliases into `site-packages/oeselect`, `oeselect` should create expected-name aliases in a user-writable cache directory. The extension can then preload those aliases before `_oeselect` is imported.

## Cache Strategy

Use a deterministic per-user cache directory for compatibility aliases with standard-library-only logic:

- `$XDG_CACHE_HOME/oeselect` when `XDG_CACHE_HOME` is set.
- `~/.cache/oeselect` on POSIX when no platform-specific cache helper is available.

The cache subdirectory should include enough identity to avoid stale aliases crossing environments:

- OpenEye runtime library directory path hash.
- Build OpenEye toolkit version from `_build_info.OPENEYE_BUILD_VERSION`.
- Runtime `openeye-toolkits` distribution version from `importlib.metadata`.
- Expected library filename set hash.

The cache directory can contain symlinks named exactly like the expected build-time filenames, each pointing to the compatible runtime filename in the OpenEye runtime library directory.

## Compatibility Matching

For every expected filename in `_build_info.OPENEYE_EXPECTED_LIBS`:

1. If the exact filename exists in the OpenEye runtime library directory, use it directly.
2. Otherwise parse the expected library family, such as `liboebio` from `liboebio-4.3.0.1.so`.
3. Find exactly one runtime library in the same directory with the same family prefix.
4. Create or refresh a cache alias with the expected filename pointing to the runtime file.
5. Use the exact runtime file or cached alias as the path that gets preloaded.

If no compatible runtime file is found, or if multiple plausible matches are found, raise an `ImportError` that names the expected file, the runtime library directory, and the discovered candidates.

## Error Handling

Compatibility setup should remain a no-op when:

- `_build_info.py` is unavailable.
- `OPENEYE_LIBRARY_TYPE` is not `SHARED`.
- `OPENEYE_EXPECTED_LIBS` is empty.

When shared-library compatibility is required but cannot be prepared, fail early with an actionable `ImportError`. The error should explain that the wheel was built against one OpenEye toolkit patch version and the current environment provides another compatible-looking patch version, but the compatibility alias could not be created in the user cache.

Do not swallow `OSError` from required alias creation. Convert it to `ImportError` with context.

## Testing

Add focused Python tests that simulate the runtime loader without needing real OpenEye shared libraries:

- A read-only copied `oeselect` package with missing expected library filenames should not receive new symlinks or files during import.
- A fake `openeye` package containing a newer same-family runtime filename should lead to aliases being prepared outside the copied package.
- Import should continue not to import `openeye.libs` or `openeye.oechem`.
- A missing compatible runtime filename should raise a clear `ImportError`.

The existing import behavior test can be extended or split if that keeps the test readable.

## Upstream Port

After the `oeselect` implementation and tests pass, port the proven pattern to the OpenEye SWIG template and, where appropriate, `cmake-openeye` documentation or generated init template. The upstream port should preserve the same behavioral contract rather than introducing a different loading model.
