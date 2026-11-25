# XVI File Format Specification

## 1. Overview

The **XVI** (`.xvi` / `.XVI`) format is an uncompressed, binary video/image-sequence container designed for storing raw electro-optical camera frames (such as SWIR and CMOS sensor recordings), optional per-frame embedded telemetry annotations, and optional per-frame millisecond timestamps.

Key characteristics:

- **Byte Order:** Little-endian (`<`) for all structured metadata fields (header and time tags).
- **Compression:** None (raw, row-major pixel arrays for constant-time random frame access).
- **Color Model:** Single-channel (grayscale) frames.
- **Bit Depths:** 8-bit unsigned (`uint8`) or >8 to 16-bit signed (`int16`, e.g. 10-bit, 12-bit, 14-bit, 16-bit).
- **Optional Sections:**
  - Embedded **frame annotation row** stored as the last row of each frame.
  - Appended **Time Tags** trailer at the end of the file containing an absolute start date/time and per-frame millisecond deltas.

---

## 2. High-Level File Layout

An XVI file consists of two mandatory sections followed by one optional trailer section:

```text
+-------------------------------------------------------------------+  Byte 0x0000 (0)
|                        FILE HEADER (1024 bytes)                   |
|  +-------------------------------------------------------------+  |
|  | Binary Header Fields: 8 x uint32 (<8I)           (32 bytes) |  |  0x0000 .. 0x001F
|  +-------------------------------------------------------------+  |
|  | Reserved / Padding (zero-filled)                (480 bytes) |  |  0x0020 .. 0x01FF
|  +-------------------------------------------------------------+  |
|  | Remarks: Null-terminated UTF-8 string           (512 bytes) |  |  0x0200 .. 0x03FF
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+  Byte 0x0400 (1024)
|                     FRAME DATA BLOCK                              |
|                (frame_count * frame_size bytes)                   |
|  +-------------------------------------------------------------+  |
|  | Frame 0     (height x width pixels, optional annotation row)|  |  1024 + 0 * frame_size
|  +-------------------------------------------------------------+  |
|  | Frame 1                                                     |  |  1024 + 1 * frame_size
|  +-------------------------------------------------------------+  |
|  | ...                                                         |  |
|  +-------------------------------------------------------------+  |
|  | Frame N-1   (N = frame_count)                               |  |  1024 + (N-1) * frame_size
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+  1024 + N * frame_size
|                  TIME TAGS TRAILER (OPTIONAL)                     |
|                    (32 + 4 * frame_count bytes)                   |
|  +-------------------------------------------------------------+  |
|  | Time Tags Header: 8 x uint32 (<8I)               (32 bytes) |  |  Marker = 0x13572468
|  +-------------------------------------------------------------+  |
|  | deltaFromFirstFrame: N x uint32 (<NI)         (4 * N bytes) |  |  ms offset per frame
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+  EOF
```

---

## 3. Constants

Defined in `XVI_General.py`:

| Constant | Value | Description |
|---|---|---|
| `XVI_HEADER_SIZE` | `1024` (`0x400`) | Fixed total size of the file header in bytes |
| `XVI_HEADER_REMARKS_POS` | `512` (`0x200`) | Byte offset of the `remarks` string inside the header |
| `HEADER_STRUCTURE_STR` | `'<8I'` | Python `struct` format for the binary header fields (32 bytes) |
| `TT_STRUCTURE_STR` | `'<8I'` | Python `struct` format for the time tags header fields (32 bytes) |
| `TT_MARKER_Idnt` | `0x13572468` | 32-bit magic marker identifying the start of the Time Tags section |

---

## 4. File Header (1024 Bytes)

The file header occupies bytes `0` through `1023` (`0x000`–`0x3FF`).

### 4.1 Binary Metadata Fields (Bytes `0`–`31`)

Packed as `<8I` (eight 32-bit unsigned little-endian integers):

| Offset (Dec) | Offset (Hex) | Size (Bytes) | Type | Field Name | Description |
|---:|---:|---:|---|---|---|
| 0 | `0x000` | 4 | `uint32` | `major_version` | Format major version number |
| 4 | `0x004` | 4 | `uint32` | `minor_version` | Format minor version number |
| 8 | `0x008` | 4 | `uint32` | `frame_size` | Size of a single frame in bytes (`width * height * pixel_size`) |
| 12 | `0x00C` | 4 | `uint32` | `bits_count` | Bit depth per pixel (e.g., `8`, `12`, `14`, `16`) |
| 16 | `0x010` | 4 | `uint32` | `width` | Frame width in pixels (number of columns) |
| 20 | `0x014` | 4 | `uint32` | `height` | Frame height in pixels (number of rows, including the annotation row if present) |
| 24 | `0x018` | 4 | `uint32` | `frame_rate` | Nominal capture frame rate in frames per second (FPS) |
| 28 | `0x01C` | 4 | `uint32` | `frame_count` | Total number of frames stored in the file |

### 4.2 Reserved Region (Bytes `32`–`511`)

- **Size:** `480` bytes (`0x020`–`0x1FF`).
- **Usage:** Reserved / unused padding. Writers leave this region zero-filled; readers skip directly from byte `32` to byte `512`.

### 4.3 Remarks Field (Bytes `512`–`1023`)

- **Offset:** `512` (`0x200`).
- **Size:** `512` bytes (`0x200`–`0x3FF`).
- **Encoding:** Null-terminated UTF-8 text string (`b'\x00'` terminated).
- **Reading rule:** Read all 512 bytes, split on the first `0x00` byte, and decode the leading slice as UTF-8.
- **Writing rule:** Truncate to at most 512 bytes and write the UTF-8 encoded bytes starting at offset `512`; remaining bytes up to `1023` remain `0x00`.

---

## 5. Frame Data Block

The frame data block begins immediately after the header at byte offset `1024` (`0x400`) and contains `frame_count` consecutive frames.

### 5.1 Random-Access Offset Calculation

Because frames are uncompressed and fixed-size, any frame `i` (`0 <= i < frame_count`) can be read directly via:

```text
byte_offset(i) = 1024 + i * frame_size
```

> **64-bit Offset Note:** Because raw video recordings frequently exceed 2 GiB / 4 GiB, implementations must compute `i * frame_size` using 64-bit integers (`int64` / `uint64`) to prevent 32-bit overflow.

### 5.2 Pixel Encoding and Bit Depth

The number of bytes per pixel is determined from `bits_count`:

```text
pixel_size = ceil(bits_count / 8)
```

Supported pixel encodings:

| `bits_count` | `pixel_size` (Bytes) | NumPy / Binary Type | Range / Notes |
|---|---:|---|---|
| `8` | `1` | `uint8` (`unsigned char`) | `0` to `255` |
| `9` .. `16` (e.g., `12`, `14`, `16`) | `2` | `int16` (signed 16-bit, little-endian `<i2`) | `-32768` to `32767` (12-bit/14-bit sensor data uses `0..4095` / `0..16383`) |
| Any other value | — | Unsupported | Raises `ValueError` in `XVI_Reader` and `XVI_Writer` |

### 5.3 Pixel Memory Ordering

- Pixels within each frame are stored in **row-major (C-contiguous)** order: row `0` left-to-right, followed by row `1` left-to-right, ..., through row `height - 1`.
- Reshaping the flat pixel buffer yields a 2D array of shape `(height, width)`.
- Expected pixel count per frame: `width * height`.
- Expected byte size per frame: `frame_size == width * height * pixel_size`.

---

## 6. Embedded Frame Annotation Row

Many XVI captures (such as multi-sensor SWIR/CMOS payloads) embed per-frame hardware and navigation telemetry in the **final row** of every frame (`frame[height - 1, :]`).

- **With annotation (`with_annotation=True`):** The returned array has full dimensions `(height, width)`, where row `height - 1` holds packed binary telemetry words rather than image pixels.
- **Without annotation (`with_annotation=False`):** The last row is stripped (`frame[:-1, :]`), yielding an image of shape `(height - 1, width)`.
- When converting or saving a recording after stripping the annotation row, the output header must decrement `height` by `1` and update `frame_size` accordingly (`width * new_height * new_pixel_size`).

### 6.1 Defined Annotation Fields

`Annotation_Structure.json` specifies **80 ordered telemetry fields** grouped across six hardware/software subsystems:

#### Camera FPGA (`Cam_FPGA_*`, Indices 0–14)
| Index | Field Name | Typical Meaning |
|---:|---|---|
| 0 | `Cam_FPGA_Header` | Camera FPGA packet/sync header |
| 1 | `Cam_FPGA_FrmCnt` | Camera FPGA frame counter |
| 2 | `Cam_FPGA_FW_Ver` | Camera FPGA firmware version |
| 3 | `Cam_FPGA_FrmTT` | Camera FPGA frame time tag |
| 4 | `Cam_FPGA_UTC` | Camera FPGA UTC timestamp |
| 5 | `Cam_FPGA_Tint` | Camera FPGA integration time |
| 6 | `Cam_FPGA_CRC` | Frame/header CRC checksum |
| 7 | `Cam_FPGA_Sum` | Pixel/data checksum sum |
| 8–14 | `Cam_FPGA_Spare1` .. `Cam_FPGA_Spare7` | Reserved spare words |

#### Camera NIOS (`Cam_NIOS_*`, Indices 15–39)
| Index | Field Name | Typical Meaning |
|---:|---|---|
| 15 | `Cam_NIOS_SW_Ver` | Camera NIOS software version |
| 16 | `Cam_NIOS_NUC_ID1` | Non-Uniformity Correction (NUC) table ID 1 |
| 17 | `Cam_NIOS_NUC_ID2` | Non-Uniformity Correction (NUC) table ID 2 |
| 18 | `Cam_NIOS_Tint1` | Integration time 1 |
| 19 | `Cam_NIOS_Tint2` | Integration time 2 |
| 20 | `Cam_NIOS_FrmTime` | Frame period / frame time |
| 21 | `Cam_NIOS_ErrCode` | Camera NIOS error code |
| 22 | `Cam_NIOS_CtrlWord` | Camera control status word |
| 23 | `Cam_NIOS_SensorID` | Sensor identifier |
| 24–25 | `Cam_NIOS_Spare1`, `Cam_NIOS_Spare2` | Reserved spare words *(first block)* |
| 26 | `Cam_NIOS_Vdetcom` | Detector common voltage (`Vdetcom`) |
| 27 | `Cam_NIOS_Vref` | Reference voltage (`Vref`) |
| 28 | `Cam_NIOS_Vos` | Offset voltage (`Vos`) |
| 29 | `Cam_NIOS_Vref_Buf` | Buffered reference voltage (`Vref_Buf`) |
| 30 | `Cam_NIOS_ROIC_ctrl` | Readout Integrated Circuit (ROIC) control register |
| 31 | `Cam_NIOS_ROIC_temp` | ROIC temperature sensor reading |
| 32 | `Cam_NIOS_BoardTemp` | Camera board temperature reading |
| 33 | `Cam_NIOS_Inclinometer` | Inclinometer telemetry |
| 34 | `Cam_NIOS_Accelerometer` | Accelerometer telemetry |
| 35 | `Cam_NIOS_Gyro` | Gyroscope telemetry |
| 36–39 | `Cam_NIOS_Spare1` .. `Cam_NIOS_Spare4` | Reserved spare words *(second block)* |

#### IPB FPGA (`IPB_FPGA_*`, Indices 40–54)
| Index | Field Name | Typical Meaning |
|---:|---|---|
| 40 | `IPB_FPGA_Header` | Image Processing Board (IPB) FPGA header |
| 41 | `IPB_FPGA_FrmCnt` | IPB FPGA frame counter |
| 42 | `IPB_FPGA_FW_Ver` | IPB FPGA firmware version |
| 43 | `IPB_FPGA_FrmTT` | IPB FPGA frame time tag |
| 44 | `IPB_FPGA_UTC` | IPB FPGA UTC timestamp |
| 45 | `IPB_FPGA_Tint` | IPB FPGA integration time |
| 46 | `IPB_FPGA_CRC` | IPB FPGA CRC |
| 47 | `IPB_FPGA_Sum` | IPB FPGA checksum sum |
| 48 | `IPB_FPGA_ErrCode` | IPB FPGA error code |
| 49 | `IPB_FPGA_Channel` | Video/sensor channel identifier |
| 50–54 | `IPB_FPGA_Spare1` .. `IPB_FPGA_Spare5` | Reserved spare words |

#### IPB NIOS & DSP (`IPB_NIOS_*`, `IPB_DPS_*`, `IPB_DSP_*`, Indices 55–65)
| Index | Field Name | Typical Meaning |
|---:|---|---|
| 55 | `IPB_NIOS_SW_Ver` | IPB NIOS software version |
| 56 | `IPB_DPS_SW_Ver` | IPB DSP software version *(spelled `DPS` in JSON)* |
| 57 | `IPB_DSP_ConfigFile_Ver` | DSP configuration file version |
| 58 | `IPB_DSP_Unit_Number` | Hardware unit serial/ID number |
| 59 | `IPB_DSP_Swir_Tint_S` | SWIR short integration time |
| 60 | `IPB_DSP_Swir_Tint_L` | SWIR long integration time |
| 61 | `IPB_DSP_Swir_Tec_Set_Point` | SWIR Thermo-Electric Cooler (TEC) temperature set point |
| 62 | `IPB_DSP_Swir_Vertical_Offset` | SWIR vertical readout offset |
| 63 | `IPB_DSP_Cmos_Tint_S` | CMOS short integration time |
| 64 | `IPB_DSP_Cmos_Tint_L` | CMOS long integration time |
| 65 | `IPB_DSP_Frame_Time` | DSP frame time |

#### IPB Control Unit / Navigation (`IPB_CU_*`, Indices 66–72)
| Index | Field Name | Typical Meaning |
|---:|---|---|
| 66 | `IPB_CU_Sensor_Id` | Control Unit sensor ID |
| 67 | `IPB_CU_TimeTag` | Control Unit time tag |
| 68 | `IPB_CU_MuTimeDiff` | Microsecond time difference |
| 69 | `IPB_CU_Yaw_Roll` | Platform yaw and roll |
| 70 | `IPB_CU_Pitch_TurretAngle` | Platform pitch and turret angle |
| 71 | `IPB_CU_Vel_North_East` | North and East velocity components |
| 72 | `IPB_CU_Vel_Down` | Downward velocity component |

#### IPB Algorithm (`IPB_Algo_*`, Indices 73–79)
| Index | Field Name | Typical Meaning |
|---:|---|---|
| 73 | `IPB_Algo_SW_Ver` | Processing algorithm software version |
| 74–79 | `IPB_Algo_Spare1` .. `IPB_Algo_Spare6` | Reserved algorithm spare words |

> **Note:** Exact per-field bit widths and scaling factors for decoding the annotation row are not yet implemented in `XVI_Annotation.py` (currently a stub). Also note that `Annotation_Structure.json` contains duplicate names (`Cam_NIOS_Spare1` and `Cam_NIOS_Spare2` appear at indices 24–25 and 36–37) and the spelling `IPB_DPS_SW_Ver` at index 56.

---

## 7. Optional Time Tags Trailer

If present, the Time Tags block starts immediately after the last frame at:

```text
tt_offset = 1024 + frame_count * frame_size
```

### 7.1 Time Tags Header (32 Bytes)

Packed as `<8I` (eight 32-bit unsigned little-endian integers):

| Relative Offset (Dec) | Relative Offset (Hex) | Size (Bytes) | Type | Field Name | Description |
|---:|---:|---:|---|---|---|
| 0 | `0x00` | 4 | `uint32` | `Marker` | Magic identifier; **must** equal `0x13572468` (`TT_MARKER_Idnt`) |
| 4 | `0x04` | 4 | `uint32` | `Year` | Base recording timestamp year (e.g. `2025`) |
| 8 | `0x08` | 4 | `uint32` | `Month` | Base recording timestamp month (`1`–`12`) |
| 12 | `0x0C` | 4 | `uint32` | `Day` | Base recording timestamp day (`1`–`31`) |
| 16 | `0x10` | 4 | `uint32` | `Hour` | Base recording timestamp hour (`0`–`23`) |
| 20 | `0x14` | 4 | `uint32` | `Min` | Base recording timestamp minute (`0`–`59`) |
| 24 | `0x18` | 4 | `uint32` | `Second` | Base recording timestamp second (`0`–`59`) |
| 28 | `0x1C` | 4 | `uint32` | `MiliSec` | Base recording timestamp millisecond (`0`–`999`) |

### 7.2 Per-Frame Delta Array (`4 * frame_count` Bytes)

Immediately following the 32-byte Time Tags header (at relative offset `0x20`):

| Relative Offset | Size (Bytes) | Type | Field Name | Description |
|---|---:|---|---|---|
| `32` (`0x20`) | `4 * frame_count` | `uint32[frame_count]` (`<{N}I`) | `deltaFromFirstFrame` | Elapsed time in **milliseconds** from the base timestamp / first frame for each frame `0 .. frame_count - 1` |

The absolute timestamp of frame `i` is therefore:

```text
timestamp(i) = BaseTimestamp(Year, Month, Day, Hour, Min, Second, MiliSec) + deltaFromFirstFrame[i] ms
```

Total Time Tags trailer size:

```text
time_tags_size = 32 + 4 * frame_count
```

If the file ends at `tt_offset` (no trailer) or the first 4 bytes do not equal `0x13572468`, the file is treated as having no time tags.

---

## 8. File Size Validation & Worked Example

### 8.1 File Size Formulas

Let `pixel_size = ceil(bits_count / 8)`:

- **Without Time Tags:**
  ```text
  file_size_no_tt   = 1024 + frame_count * width * height * pixel_size
  ```
- **With Time Tags:**
  ```text
  file_size_with_tt = 1024 + frame_count * width * height * pixel_size + 32 + 4 * frame_count
  ```

When opening a file, `XVI_Header.read_header()` checks the actual file size on disk against both `file_size_no_tt` and `file_size_with_tt`, emitting a warning if neither matches.

### 8.2 Worked Example

Suppose we record **100 frames** from a **640 × 512** 12-bit SWIR sensor with **1 annotation row** and **Time Tags enabled**:

- `width = 640`
- `height = 513` (512 image rows + 1 annotation row)
- `bits_count = 12` → `pixel_size = ceil(12 / 8) = 2` bytes (`int16`)
- `frame_size = 640 * 513 * 2 = 656,640` bytes
- `frame_count = 100`

Byte layout:

| Section | Start Offset | Size (Bytes) | End Offset (Inclusive) |
|---|---:|---:|---:|
| File Header | `0` | `1,024` | `1,023` |
| Frame 0 | `1,024` | `656,640` | `657,663` |
| Frame 1 | `657,664` | `656,640` | `1,314,303` |
| ... | ... | ... | ... |
| Frame 99 | `65,008,384` | `656,640` | `65,665,023` |
| Time Tags Header (`0x13572468` + date/time) | `65,665,024` | `32` | `65,665,055` |
| Time Tags Deltas (`100 x uint32`) | `65,665,056` | `400` | `65,665,455` |
| **Total File Size** | — | **`65,665,456`** | — |

---

## 9. Minimal Reference Reader & Writer (Python)

### Reading Header, Frames, and Time Tags

```python
import math
import struct
import numpy as np

XVI_HEADER_SIZE = 1024
XVI_HEADER_REMARKS_POS = 512
TT_MARKER = 0x13572468

with open("sample.xvi", "rb") as f:
    # 1. Read 32-byte binary header
    (major_ver, minor_ver, frame_size, bits_count,
     width, height, frame_rate, frame_count) = struct.unpack("<8I", f.read(32))

    # 2. Read remarks (bytes 512..1023)
    f.seek(XVI_HEADER_REMARKS_POS)
    remarks = f.read(XVI_HEADER_SIZE - XVI_HEADER_REMARKS_POS).split(b"\x00", 1)[0].decode("utf-8")

    # 3. Read frame i
    dtype = np.uint8 if bits_count == 8 else np.dtype("<i2")
    frame_idx = 0
    f.seek(XVI_HEADER_SIZE + int(frame_idx) * frame_size)
    raw = f.read(frame_size)
    frame = np.frombuffer(raw, dtype=dtype).reshape((height, width))
    image_only = frame[:-1, :]  # if an annotation row is present

    # 4. Read optional Time Tags
    f.seek(XVI_HEADER_SIZE + int(frame_count) * frame_size)
    tt_hdr = f.read(32)
    if len(tt_hdr) == 32:
        marker, year, month, day, hour, minute, sec, ms = struct.unpack("<8I", tt_hdr)
        if marker == TT_MARKER:
            deltas_ms = struct.unpack(f"<{frame_count}I", f.read(4 * frame_count))
```

### Writing an XVI File (Standard Sequence)

1. Open the file in binary write mode (`"wb"`).
2. Seek to byte `1024` (`XVI_HEADER_SIZE`), reserving space for the header.
3. For each frame, validate `frame.size == width * height`, convert to C-contiguous `uint8` (`bits_count == 8`) or `<i2` (`8 < bits_count <= 16`), and write raw bytes sequentially.
4. *(Optional)* Immediately after the last frame, write the 32-byte Time Tags header (`<8I` starting with `0x13572468`) followed by `deltaFromFirstFrame` (`<{frame_count}I`).
5. Seek back to byte `0` and write the 32-byte header with the final `frame_count`.
6. Seek to byte `512` and write up to 512 bytes of UTF-8 encoded `remarks`.
7. Close the file.

---

## 10. Implementation Notes (`OptigoUtils.XVI`)

When working with the current Python modules in this directory, keep the following implementation details in mind:

- **16-bit Pixel Endianness:** `XVI_Reader.py` and `XVI_Writer.py` use native-endian `np.int16`. On x86/x64 Windows and Linux this is little-endian (`<i2`), matching the rest of the format; on big-endian hosts, explicitly use `np.dtype('<i2')`.
- **Signed 16-bit Interpretation:** Pixels with `8 < bits_count <= 16` are read and written as signed `int16`. For 10/12/14-bit unsigned sensors this is lossless, but true unsigned 16-bit values above `32767` will appear negative unless reinterpreted as `uint16`.
- **Time Tags Writing (`XVI_TimeTags.py` / `XVI_Writer.py` / `XVI_Split_XVI.py`):**
  - `WriteTimeTag` in `XVI_TimeTags.py` is currently defined at module scope rather than indented inside `class XVI_TimeTags`.
  - `XVI_Writer` does not yet define a `WriteTimeTag` method (even though `XVI_Split_XVI.py` calls `hXVI_dest.WriteTimeTag(tt_dest)` and references `sTimeTags`).
- **Annotation Decoding (`XVI_Annotation.py`):** Currently a stub/prototype; only raw row stripping (`with_annotation=False`) and the field name list (`Annotation_Structure.json`) are implemented.

