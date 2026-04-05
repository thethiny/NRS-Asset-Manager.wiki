# NRS Asset Manager

A Python toolkit for extracting and parsing game assets from **NetherRealm Studios** titles built on the custom UE3-based Midway engine.

## Supported Games

| Game | Codename | Engine Ver | Compression | External Data | Status |
|------|----------|-----------|-------------|---------------|--------|
| Injustice 2 (2017) | DCF2 | 732 | Oodle v4 | `.tfc` (Texture File Cache) | Full extraction |
| Mortal Kombat 11 (2019) | MK11 | 769 | Oodle v5 | `.psf` (Package Script File) | Full extraction |

## Quick Start

```bash
# Auto-detects game from file header and version
python main.py extract path/to/file.xxx

# Display file header (game, version, tables, compression)
python main.py header path/to/file.xxx

# List exports, imports, or names (or all three)
python main.py list path/to/file.xxx --exports
python main.py list path/to/file.xxx --imports
python main.py list path/to/file.xxx --names

# Extract a specific export by glob or regex
python main.py export path/to/file.xxx --name "*Body_Color*"
python main.py export path/to/file.xxx --name "Batman.*Texture" --regex

# Extract raw data (no handler processing)
python main.py export path/to/file.xxx --name "*.SkeletalMesh" --raw

# Create decompressed Midway UPK only
python main.py midway path/to/file.xxx --output out/

# Dump all raw exports
python main.py extract-all path/to/file.xxx

# Extract external bulk data (TFC/PSF)
python main.py bulk path/to/file.xxx
```

See [[Extraction Pipeline]] for the full architecture and [[How to Expand]] for adding new game support.

## Extraction Pipeline

All NRS games follow the same three-stage pipeline:

```
.xxx (Compressed Archive)
  → Midway Format (Decompressed UPK)
    → Exports (Individual game objects)
      → Handlers (Database→JSON, Texture2D→DDS/PNG, etc.)
```

See [[Extraction Pipeline]] for details.

## Project Structure

```
mk_utils/
├── nrs/
│   ├── ue3_common.py          # Shared base classes (GUID, ClassHandler, FileReader)
│   ├── compression/           # Oodle v4/v5 DLL wrappers
│   ├── localization_parser.py # Coalesced AES decryption (shared across all games)
│   └── <game>/                # Per-game implementation (mk11/, ij2/, ...)
│       ├── ue3_common.py      # Structs (header, tables, archive base)
│       ├── archive.py         # UE3Asset (.xxx parser + midway builder)
│       ├── midway.py          # MidwayAsset (table parsing, export reading)
│       ├── ue3_properties.py  # UE3 property deserializer
│       ├── enums.py           # Game-specific enums
│       └── class_handlers/    # Export processors (Database→JSON, Texture2D→DDS/PNG)
├── scripts/
│   └── <game>_extractors.py   # Per-game extraction entry point
└── utils/
    ├── filereader.py          # Memory-mapped file I/O
    └── structs.py             # ctypes binary struct wrapper
```

## Documentation

- **Architecture:** [[Extraction Pipeline]] · [[File Format Overview]] · [[How to Expand]]
- **Game Formats:** [[Injustice 2 Format]] · [[MK11 Format]] · [[Format Comparison]]
- **Game Knowledge:** [[IJ2 Inventory System]] · [[IJ2 Gear Randomization]]
- **Handlers:** [[Database Handler]] · [[Texture2D Handler]]
- **Reference:** [[UE3 Property Types]] · [[Enums Reference]] · [[Known Limitations]]
