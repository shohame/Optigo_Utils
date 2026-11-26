# OptigoUtils Custom Agent Instructions

## Project Overview

**OptigoUtils** is a Python utility library containing two primary modules:

1. **XVI Module** (`OptigoUtils/XVI/`): Handles binary video/image-sequence container format for raw electro-optical camera frames
2. **opptx Module** (`OptigoUtils/opptx/`): PowerPoint generation utilities built on `python-pptx`

The project is published as a pip-installable package (version 3.3).

---

## XVI Format Context

The XVI format is a **binary, uncompressed container** for storing:
- Raw camera frames (SWIR, CMOS sensors, etc.) with 8-bit or 9-16 bit grayscale depth
- Optional embedded frame annotation rows containing hardware telemetry (80 fields: camera FPGA, NIOS, IPB FPGA, DSP, control unit, algorithm data)
- Optional time-tags trailer with per-frame millisecond timestamps

### Key XVI Module Files

| File | Purpose |
|------|---------|
| `XVI_General.py` | Constants: `XVI_HEADER_SIZE=1024`, `TT_MARKER_Idnt=0x13572468`, header/trailer struct formats |
| `XVI_Header.py` | Parse/write 1024-byte file header (8 uint32 fields + remarks string) |
| `XVI_Reader.py` | Main class: sequential/random frame reading with bit-depth handling (uint8, int16) |
| `XVI_Writer.py` | Main class: sequential frame writing with optional annotation stripping |
| `XVI_TimeTags.py` | Parse optional time-tags trailer (base timestamp + per-frame ms deltas) |
| `XVI_Annotation.py` | *Stub/prototype*: annotation row decoding (not fully implemented) |
| `XVI_Split_XVI.py` | Utility: split XVI file into multiple files by frame count or size |
| `XVI_FORMAT.md` | Complete specification (397 lines): file layout, structures, worked examples |
| `Annotation_Structure.json` | JSON schema for 80 telemetry fields |

### XVI Implementation Notes

- **Byte Order:** Little-endian (`<`) throughout
- **Pixel Encoding:** `uint8` (8-bit) or native-endian `int16` (9-16 bit)
- **Large File Handling:** Frame offsets use `np.int64` to prevent 32-bit overflow on files > 2 GiB
- **Annotation Row:** Optional last row per frame; stripping updates `height` and `frame_size` in header
- **Time Tags:** Optional trailer (marker `0x13572468` + 8 uint32 date/time fields + per-frame deltas)
- **Known Gaps:** `XVI_Writer` lacks `WriteTimeTag()` method; `XVI_Annotation.py` only stubs row stripping

---

## Code Style & Conventions

### Python Conventions
- **Package Structure:** Flat namespace `OptigoUtils.XVI` and `OptigoUtils.opptx` (no nested sub-packages)
- **Imports:** Relative imports within packages (e.g., `from .XVI_Header import XVI_Header`)
- **NumPy Usage:** NumPy array operations for frame data; little-endian dtypes explicitly in struct/buffer operations
- **Comments:** Minimal; code is self-documenting. Reserve comments for non-obvious logic.
- **Type Hints:** Not currently used; legacy-style code without annotations
- **Naming:** Snake_case for functions/variables; PascalCase for classes (e.g., `XVI_Reader`, `PPTX_Generator`)

### File Organization
- **Package-Level Init:** `__init__.py` files exist but are minimal
- **Resource Files:** JSON schemas bundled in package; `setup.py` has `package_data={'': ['**/*.json']}`
- **Tests:** Separate test files at repo root (`test_XVI_File_Read.py`, `test_opptx.py`)

---

## Development Workflow

### Installation & Testing

```bash
# Install in development mode
pip install -e .

# Run tests
python test_XVI_File_Read.py
python test_opptx.py
```

### Building & Publishing

```bash
python build_package.py  # Builds distribution packages
python setup.py sdist    # Source distribution
python setup.py bdist_wheel  # Binary wheel
```

### Dependencies
- **Core:** `numpy` (required for array operations)
- **opptx Module:** `python-pptx` (required)
- **No external XVI dependencies** (pure binary I/O + NumPy)

See `requirements.txt` for pinned versions.

---

## Common XVI Tasks & Patterns

### Reading a XVI File
```python
from OptigoUtils.XVI import XVI_Reader

reader = XVI_Reader("input.xvi")
header = reader.GetHeader()
frame = reader.ReadFrame(0, with_annotation=False)  # numpy array (H, W)
time_tags = reader.GetTimeTags()
reader.Close()
```

### Writing a XVI File
```python
from OptigoUtils.XVI import XVI_Writer
import numpy as np

writer = XVI_Writer("output.xvi", width=640, height=512, bits_count=12, frame_rate=30)
frame = np.zeros((512, 640), dtype=np.int16)
writer.WriteFrame(frame)
writer.Close()
```

### Splitting a XVI File
```python
from OptigoUtils.XVI import XVI_Split_XVI
XVI_Split_XVI.SplitXVI_ByFrameCount("input.xvi", 1000)  # Split into 1000-frame chunks
```

### Key Method Signatures
- `XVI_Reader(filename)` → `.GetHeader()`, `.ReadFrame(idx, with_annotation=bool)`, `.GetTimeTags()`, `.Close()`
- `XVI_Writer(filename, width, height, bits_count, frame_rate, remarks)` → `.WriteFrame(frame)`, `.Close()`
- `XVI_Header.read_header(file_obj, file_size)` → parses 1024-byte header; warns on size mismatch
- `XVI_TimeTags.ReadTimeTags()` → list of per-frame ms offsets or None

---

## Common PPTX (PowerPoint) Tasks

### Creating a Presentation
```python
from OptigoUtils.opptx import PPTX_Generator

gen = PPTX_Generator(p_size='16:9')
slide = gen.create_slide_template('template.json')
gen.add_slide(slide)
gen.save('output.pptx')
```

### Slide Templates
- Defined as JSON (see `PPTX_Slide` for structure)
- Layouts: `SLIDE_LAYOUT_ONLY_TITLE=5`, `SLIDE_LAYOUT_EMPTY=6`
- Slide sizes: `'16:10'`, `'16:9'`, `'4:3'`

---

## Code Review & Quality Checklist

### For XVI Changes
- ✅ **Byte Order:** All struct packing/unpacking uses little-endian (`<`)
- ✅ **Large Files:** Frame offset calculations use `np.int64(frame_idx) * frame_size`
- ✅ **Bit Depth:** Validate `bits_count` ∈ {8, 9..16}; raise `ValueError` for unsupported depths
- ✅ **Header Validation:** File size check against `1024 + frame_count * frame_size ± (32 + 4*frame_count)`
- ✅ **Annotation Handling:** `with_annotation=False` strips last row; header updates `height` → `height - 1`
- ✅ **Time Tags:** Only parse if marker == `0x13572468`; handle missing trailer gracefully
- ✅ **NumPy Compatibility:** Use `np.frombuffer()` for zero-copy frame parsing

### For opptx Changes
- ✅ **python-pptx Compatibility:** Verify with current version
- ✅ **Slide Layouts:** Use only layouts 5 (title-only) or 6 (empty)
- ✅ **Template JSON:** Validate against `PPTX_Slide` expected structure
- ✅ **Image Handling:** Test with various formats (PNG, JPG, TIFF)

### General
- ✅ **Tests:** Add/run `test_XVI_File_Read.py` or `test_opptx.py` for affected modules
- ✅ **Documentation:** Update `XVI_FORMAT.md` if file format changes; keep inline comments minimal
- ✅ **Version:** Bump version in `setup.py` for releases
- ✅ **Package Data:** Ensure `package_data` in `setup.py` includes new JSON/resource files

---

## Known Limitations & TODOs

| Issue | Location | Status |
|-------|----------|--------|
| Annotation decoding not implemented | `XVI_Annotation.py` | ⚠️ Stub/prototype only |
| `XVI_Writer.WriteTimeTag()` method missing | `XVI_Writer.py` | ⚠️ Referenced by `XVI_Split_XVI.py` but undefined |
| `WriteTimeTag` function indentation error | `XVI_TimeTags.py` | ⚠️ Module-scope instead of class method |
| Big-endian host support untested | `XVI_Reader.py` comment | ⚠️ Uses native endian for int16; needs explicit `<i2` on big-endian |
| Signed 16-bit interpretation | Pixel encoding | ⚠️ Unsigned 16-bit values > 32767 appear negative without reinterpretation |

---

## Useful Commands for Agents

### Code Inspection
```bash
# Find all XVI file operations
grep -r "open.*xvi" OptigoUtils/XVI/*.py

# Check struct format strings
grep -r "struct.unpack\|struct.pack" OptigoUtils/XVI/*.py

# List all test files
find . -name "test_*.py" -type f
```

### Quick Tests
```bash
python -m pytest test_XVI_File_Read.py -v
python test_XVI_File_Read.py  # Run as script if no pytest
```

### Package Management
```bash
pip install -e .  # Editable install
pip freeze | grep -i optigo  # Check installation
```

---

## References

- **XVI Format Spec:** See `OptigoUtils/XVI/XVI_FORMAT.md` (397 lines, comprehensive)
- **Annotation Schema:** `OptigoUtils/XVI/Annotation_Structure.json` (80 fields)
- **Dependencies:** `requirements.txt` → numpy, python-pptx
- **Build:** `setup.py` (setuptools, version 3.3)
- **Git History:** Latest commit `Add XVI Format description`; maintained on `main` branch

---

## For Agents: When to Ask for Help

- **Ambiguous bit depth or pixel encoding:** Clarify sensor type (8-bit uint8 vs. 10/12/14/16-bit signed)
- **Large file performance:** Discuss frame buffering strategy vs. sequential I/O
- **Annotation row interpretation:** Refer to incomplete `XVI_Annotation.py` and `Annotation_Structure.json`
- **PPTX template structure:** Provide or confirm JSON template schema before generating slides
- **Cross-module changes:** XVI format changes impact Reader, Writer, Header, and potentially Split_XVI; coordinate updates

