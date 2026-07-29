# PnID2Graphics — Pipeline Guide

All scripts live in `symbols_annotation_ocr/`. Run from the repo root.  
`{ROOT}` = `c:\Users\sailee.mogale\Workspace\pnid2graphics\`

---

## Recommended Run Order

```
00 → 01 → 02 → 03 → 04
                      → 05   (OCR instruments)
                      → 09a  (classify instruments)
                      → 10   (classify lines)
                      → 13   (filter connected lines)
                      → 15   (export master JSON)
                      → 18   (filter to ISA scenarios)
                      → 19   (extract equipment items first)
                      → 20   (connect process lines, skipping equipment-body lines)
                      → 16   (validation images)
                      → 14   (OCR SVG-annotated, if needed)
```

---

## Step-by-Step Data Flow

### 00 — PDF to PNG
```
python symbols_annotation_ocr/00_pdf_to_png.py
```
- IN:  `input/*.pdf`
- OUT: `output/pdf_images/page_*.png`

---

### 01 — Crop
```
python symbols_annotation_ocr/01_crop.py
```
- IN:  `output/pdf_images/page_*.png`
- OUT: `output/pdf_cropped_images/*.png`

---

### 02 — Upscale
```
python symbols_annotation_ocr/02_upscale.py
```
2× upscales cropped images for better CV and OCR accuracy.
- IN:  `output/pdf_cropped_images/*.png`
- OUT: `output/pdf_upscaled_images/*.png`  ← used by all downstream scripts

---

### 03 — Annotate Instruments
```
python symbols_annotation_ocr/03_annotate_instruments.py
```
Detects instrument symbols (circles, diamonds, squares, triangles, etc.) using contour analysis.
- IN:  `output/pdf_upscaled_images/*.png`
- OUT: `output/annotated_images/*_instruments.json`
       `output/annotated_images/*_annotated.png`

---

### 04 — Extract Process Lines
```
python symbols_annotation_ocr/04_extract_process_lines.py
```
Detects straight line segments using Hough transform.
- IN:  `output/pdf_upscaled_images/*.png`
       `output/annotated_images/*_instruments.json`
- OUT: `output/process_lines/*_lines.json`
       `output/process_lines/*_lines.png`

---

### 05 — OCR Instruments
```
python symbols_annotation_ocr/05_ocr_and_map_instruments.py
```
Crops each detected instrument, runs Tesseract OCR, writes enriched JSON with `ocr_text` and `ocr_confidence`.
- IN:  `output/annotated_images/*_instruments.json`
       `output/pdf_upscaled_images/*.png`
- OUT: `output/annotated_images/*_instruments_ocr.json`  ← used by step 09a
       `output/instrument_crops/*_<shape>_<id>.png`
       `output/instruments_master.csv`

---

### 09a — Classify Instruments
```
python symbols_annotation_ocr/09_a_classify_instruments.py
python symbols_annotation_ocr/09_a_classify_instruments.py page_1   # single page
```
Classifies each instrument using `instrument_classifier.py` rule engine (18 categories: DCS indicators/controllers, ESD valves/alarms, valves, pumps). Includes contextual refinement passes (valve proximity, pump sub-components). **No API key required.**

Classification categories: `DCS Indicator`, `DCS Controller`, `DCS-L Indicator`, `DCS Flow Indication with Totalizer`, `ESD Indicator`, `ESD Digital Alarm`, `ESD Valve (FO/FC)`, `DCS SOV (FC)`, `DCS MOV`, `Pump`, `On-Off Valve Typical 01A`, and more.

- IN:  `output/annotated_images/*_instruments_ocr.json`  ← from step 05
- OUT: `output/classified/*_classified.json`
       `output/classified/*_classified_filtered.json`  (unknown types removed)
       `output/classified/*_classified.png`

---

### 10 — Classify Lines
```
python symbols_annotation_ocr/10_classify_lines.py
python symbols_annotation_ocr/10_classify_lines.py page_1           # single page
```
Classifies each line segment by type using pixel sampling on the upscaled image. **No API key required.**

| Line type | Visual pattern | Fill ratio |
|---|---|---|
| `process_line` | solid | ≥ 0.80 |
| `control_line` | long dashes | ≥ 0.45 |
| `impulse_line` | short dots | ≥ 0.20 |
| `soft_line` | dot-dash | < 0.20 |

- IN:  `output/process_lines/*_lines.json`  ← from step 04
       `output/pdf_upscaled_images/*.png`
- OUT: `output/line_classified/*_line_types.json`
       `output/line_classified/*_line_types.png`

---

### 13 — Filter Connected Lines
```
python symbols_annotation_ocr/13_filter_connected_lines.py
python symbols_annotation_ocr/13_filter_connected_lines.py page_1   # single page
```
Keeps only line segments whose endpoints touch at least one instrument bounding box (within 40 px). Adds `isRelevance: true` to connected segments.
- IN:  `output/line_classified/*_line_types.json`          ← from step 10
       `output/classified/*_classified_filtered.json`      ← from step 09a
       `output/pdf_upscaled_images/*.png`
- OUT: `output/connected_lines/*_connected.json`
       `output/connected_lines/*_connected.png`

---

### 15 — Export Master JSON
```
python symbols_annotation_ocr/15_export_master_csv.py
python symbols_annotation_ocr/15_export_master_csv.py page_1   # single page
```
Produces one master JSON per page combining instruments (OCR + classification) and lines (type + metrics). Every instrument and line entry includes `"is_relevant": true`.

- IN:  `output/classified/<page>_classified.json`      ← from step 09a
       `output/line_classified/<page>_line_types.json`  ← from step 10 (preferred)
       `output/process_lines/<page>_lines.json`         ← fallback if step 10 not run
- OUT: `output/pid_master/<page>_master.json`

```json
{
  "page": "page_1",
  "instruments": [
    { "id", "shape_type", "bounding_box", "centroid",
      "ocr_text", "ocr_confidence", "full_tag", "tag_top", "tag_bottom",
      "instrument_type", "category", "confidence", "crop_path",
      "is_relevant" }
  ],
  "lines": [
    { "line_id", "start", "end", "length", "angle", "orientation",
      "line_type", "fill_ratio", "avg_dash_len", "avg_gap_len",
      "dash_count", "cv_dash", "is_relevant" }
  ],
  "summary": { "total_instruments", "total_lines",
               "by_instrument_type", "by_line_type", "line_source" }
}
```

> `line_type` is populated only when `10_classify_lines.py` has been run. If only step 04 output exists, lines are included but `line_type` will be `null`.

---

### 18 — Filter ISA Instruments
```
python symbols_annotation_ocr/18_filter_isa_instruments.py
python symbols_annotation_ocr/18_filter_isa_instruments.py page_1   # single page
```
Filters `_master.json` to keep only instruments that match one of the 20 Yokogawa ISA categorisation scenarios, plus process lines only (`line_type == "process_line"`). Instruments without OCR text, or with single-character OCR, are dropped. Instruments that cannot be matched to any scenario are dropped.

Matching logic (priority order):
1. ISA function code in OCR/tag (e.g. `LI` → DCS-L Indicator, `ZT` → ESD Valve FO with ZT)
2. Shape + proximity context (e.g. triangle near `FC` text → DCS SOV)

OCR quality filters applied before matching:
- Null `ocr_text` → dropped
- Single-alphabet `ocr_text` → dropped

Supported ISA scenarios:

| Scenario | Primary signal |
|---|---|
| DCS Indicator | tag ends in `I` (e.g. PI, TI, AI) |
| DCS-L Indicator | FC = `LI` or `LIT` |
| DCS Flow Indicator - Rotometer | FC = `FI` or `FIC` |
| DCS Flow Indication with Totalizer | FC = `FQI` |
| DCS Status Indication | FC = `XL` |
| DCS Controller | FC ends in `C` (PC, TC, FC, …) |
| DCS-L Controller | FC = `LC` |
| DCS MOV | FC = `MOV` or `MV` |
| DCS SOV (FC) | triangle + `FC`/`SOV` nearby |
| DCS Control Valve (Fail to Open) | triangle + `FO` nearby |
| DCS Controlled Motorized Choke Valve | triangle + `WM`/`M` in tag |
| ESD Digital Alarm | FC = `XA` |
| ESD-L Indicator | FC = `LS`/`LSDL` + diamond/square/rectangle |
| ESD Valve (Fail to Open) with ZT | FC = `ZT` |
| ESD Valve (Fail to Close) with ZT | FC = `ZI` |
| ESD Valve (Fail to Open - FO) | triangle/diamond + `FO`/`SDV`/`ESDV` nearby |
| On-Off Valve Typical 01A | tag contains `01A` |
| Pump Typical 04 | tag `04` + `TYP`/`TYPICAL` nearby |

Each kept instrument gains three extra fields:
- `isa_scenario` — matched scenario name
- `isa_confidence` — `"high"` / `"medium"` / `"low"`
- `isa_match_basis` — what triggered the match (for debugging)

- IN:  `output/pid_master/<page>_master.json`   ← from step 15
- OUT: `output/pid_master/<page>_isa_filtered.json`

---

### 19 — Extract Equipment
```
python symbols_annotation_ocr/19_extract_equipment.py
python symbols_annotation_ocr/19_extract_equipment.py page_1   # single page
```
Extracts major equipment items (pumps, compressors, tanks, vessels, heat exchangers, etc.) that are not captured by ISA instrument detection. Runs **before step 20** so that equipment bounding boxes are known when process lines are connected — lines that form equipment shapes (e.g. the four sides of a tank rectangle) are excluded from the line-connection pass.

Uses three complementary sources:

- **Source A** — Equipment list region (optional datasheet crop, set `EQUIP_LIST_REGION`)
- **Source B** — Two-pass OCR on the drawing:
  - Pass 1: standard OCR (catches clean text)
  - Pass 2: 2× upscale + threshold + uppercase whitelist (catches italic/styled tags like `T-6301`)
- **Source C** — Symbol detection:
  - Pumps/compressors → HoughCircles, nearest circle to label centroid
  - Tanks/vessels → HoughLinesP rectangle detection, containment test (label inside rect)

Equipment tag format: `<PREFIX>-<NUMBER>` (e.g. `P-6301`, `T-6301`, `V-6301`)

| Prefix | Equipment type |
|---|---|
| `P` | pump |
| `PM` | pump_motor_package |
| `T`, `TK` | tank |
| `V` | vessel |
| `E` | heat_exchanger |
| `C`, `K` | compressor |
| `F` | filter |
| `M` | mixer |
| `G` | generator |
| `ST` | storage_tank |

Each equipment entry includes: `tag`, `equip_type`, `label_centroid`, `label_bbox`, `symbol_found`, `symbol_centroid`, `symbol_bbox`, `symbol_shape`, `ocr_conf`, `source`.

- IN:  `output/pid_master/<page>_isa_filtered.json`   ← from step 18
       `output/pdf_upscaled_images/<page>.png`
- OUT: `output/pid_master/<page>_with_equipment.json`
       `output/pid_master/<page>_equipment_debug.png`

---

### 20 — Connect Process Line Segments
```
python symbols_annotation_ocr/20_connect_process_lines.py
python symbols_annotation_ocr/20_connect_process_lines.py page_1   # single page
```
Repairs the broken/fragmented process line segments. Runs **after step 19** so it can exclude lines whose midpoints fall inside a known equipment bounding box (tanks, vessels, pumps are drawn with lines that must not be merged into process paths).

Three passes:

1. **Snap** — merges endpoint pairs within `SNAP_PX=15` to a shared midpoint (closes near-miss gaps)
2. **Fill** — inserts short gap-fill connector segments between aligned endpoints within `FILL_PX=200` (bridges visible gaps along the same direction)
3. **Merge** — fuses collinear segments that share an exact endpoint and are within `MERGE_TOL=10°` (removes internal joints in long straight runs)

Visual output: green = original segments with endpoint dots, blue = gap-fill connectors.

- IN:  `output/pid_master/<page>_with_equipment.json`   ← from step 19
- OUT: `output/pid_master/<page>_connected_lines.json`
       `output/pid_master/<page>_connected_lines.png`

---

### 16 — Validation Images
```
python symbols_annotation_ocr/16_validate_master_json.py                        # all pages, both modes
python symbols_annotation_ocr/16_validate_master_json.py page_1                 # single page, both modes
python symbols_annotation_ocr/16_validate_master_json.py page_1 overlay         # overlay on source image only
python symbols_annotation_ocr/16_validate_master_json.py page_1 schematic       # white-canvas schematic only
python symbols_annotation_ocr/16_validate_master_json.py page_1 isa             # ISA-filtered, both modes
python symbols_annotation_ocr/16_validate_master_json.py page_1 isa schematic   # ISA-filtered, schematic only
python symbols_annotation_ocr/16_validate_master_json.py page_1 isa overlay     # ISA-filtered, overlay only
```

Two rendering modes, two data sources:

**Data source flag (optional):**
- *(default)* — reads `_master.json` (all instruments, `instrument_type` colours)
- `isa` — reads `_isa_filtered.json` (ISA-scenario instruments, `isa_scenario` colours)

**Rendering modes:**

| Mode | What is drawn | Output file |
|---|---|---|
| `overlay` | Coloured bounding boxes + typed lines overlaid on the source PNG | `<page>_validation.png` / `<page>_isa_validation.png` |
| `schematic` | Clean white canvas; actual shape geometry (circle/diamond/triangle/polygon) + connectivity junction dots + connector lines to linked instruments | `<page>_schematic.png` / `<page>_isa_schematic.png` |

Both modes draw:
- Lines coloured by type: process (green solid), control (orange dashed), impulse (cyan dotted), soft (magenta dot-dash)
- Legend top-left: instrument types + line types with counts
- Stats bar bottom: totals

Schematic mode additionally draws:
- Connectivity: dark junction dot at each line endpoint that touches an instrument; thin grey connector line to the instrument centroid (reads `output/connected_lines/<page>_connected.json`)

- IN:  `output/pid_master/<page>_master.json`          ← from step 15 (default)
       `output/pid_master/<page>_isa_filtered.json`    ← from step 17 (with `isa` flag)
       `output/pdf_upscaled_images/<page>.png`         ← overlay mode only
       `output/connected_lines/<page>_connected.json`  ← schematic mode only
- OUT: `output/pid_master/<page>_validation.png`
       `output/pid_master/<page>_schematic.png`
       `output/pid_master/<page>_isa_validation.png`   (with `isa` flag)
       `output/pid_master/<page>_isa_schematic.png`    (with `isa` flag)

---

### 14 — OCR SVG-Annotated Entries *(conditional)*
```
python symbols_annotation_ocr/14_ocr_svg_annotated.py
python symbols_annotation_ocr/14_ocr_svg_annotated.py page_1        # single page
```
Run only when instruments have been manually annotated from SVG (flag `annotatedFromSvg: true`). Crops the coordinate region, runs OCR with expand-and-retry, classifies, then updates the JSON with `graphicalRelevance: true` and `annotatedFromSvg: false`.
- IN:  `output/classified/*_annotated_from_svg.json`
- OUT: same file updated in-place
       `output/svg_annotated_crops/`  (debug crop images)

---

## Full Run (single page example)

```bash
python symbols_annotation_ocr/00_pdf_to_png.py
python symbols_annotation_ocr/01_crop.py
python symbols_annotation_ocr/02_upscale.py
python symbols_annotation_ocr/03_annotate_instruments.py
python symbols_annotation_ocr/04_extract_process_lines.py
python symbols_annotation_ocr/05_ocr_and_map_instruments.py
python symbols_annotation_ocr/09_a_classify_instruments.py  page_1
python symbols_annotation_ocr/10_classify_lines.py          page_1
python symbols_annotation_ocr/13_filter_connected_lines.py  page_1
python symbols_annotation_ocr/15_export_master_csv.py       page_1
python symbols_annotation_ocr/18_filter_isa_instruments.py  page_1
python symbols_annotation_ocr/19_extract_equipment.py       page_1
python symbols_annotation_ocr/20_connect_process_lines.py   page_1
python symbols_annotation_ocr/16_validate_master_json.py    page_1 isa schematic
# optional — validate full (unfiltered) master:
python symbols_annotation_ocr/16_validate_master_json.py    page_1
# optional — SVG-annotated OCR:
python symbols_annotation_ocr/14_ocr_svg_annotated.py       page_1
```

---

## Output Folder Map

```
output/
├── pdf_images/              00 — raw PNG pages
├── pdf_cropped_images/      01 — cropped pages
├── pdf_upscaled_images/     02 — 2x upscaled pages (used by all steps)
├── annotated_images/        03 + 05 — instrument detections + OCR
├── instrument_crops/        05 — per-instrument crop images
├── process_lines/           04 — raw line segments
├── classified/              09a — classified instruments
├── line_classified/         10 — classified line types
├── connected_lines/         13 — lines connected to instruments
├── pid_master/              15 + 16 + 18 + 19 + 20 — master JSON, ISA-filtered JSON,
│                                           connected lines, equipment, validation images
└── svg_annotated_crops/     14 — debug crops for SVG-annotated entries
```

**Files produced in `pid_master/`:**

| File | Produced by | Contents |
|---|---|---|
| `<page>_master.json` | step 15 | All instruments + lines, `is_relevant: true` |
| `<page>_isa_filtered.json` | step 18 | ISA-matched instruments + process lines only |
| `<page>_with_equipment.json` | step 19 | ISA-filtered data + equipment items |
| `<page>_equipment_debug.png` | step 19 | Debug: equipment labels, symbol boxes, link lines |
| `<page>_connected_lines.json` | step 20 | Process lines after snap/fill/merge (equipment lines excluded) |
| `<page>_connected_lines.png` | step 20 | Debug: green original, blue gap-fill connectors |
| `<page>_validation.png` | step 16 overlay | Bounding boxes over source image |
| `<page>_schematic.png` | step 16 schematic | Shape geometry on white canvas |
| `<page>_isa_validation.png` | step 16 isa overlay | ISA instruments over source image |
| `<page>_isa_schematic.png` | step 16 isa schematic | ISA instruments on white canvas |

---

## Skipped / Superseded Scripts

| Script | Reason |
|--------|--------|
| `06_merge_pid.py` | Feeds old `pid_merged` branch — not used by active steps |
| `07_extract_instrument_text.py` | Requires NVIDIA API key — replaced by step 05 |
| `08_ocr_process_lines.py` | Pipe spec label OCR — optional, not required for classification |
| `09_classify_instruments_vision.py` | Requires NVIDIA API key — replaced by `09_a` |
| `11_clean_merged_pid_json.py` | Cleans `pid_merged` JSON — branch not used |
| `12_classify_pid.py` | Superseded by `09_a` (instruments) + `10` (lines) |

---

## Requirements

```bash
pip install opencv-python pytesseract numpy pandas
```

Tesseract must be installed and on PATH:
- Windows: https://github.com/UB-Mannheim/tesseract/wiki
- Mac: `brew install tesseract`
