# tools

## `xbx_convert.py`

Bidirectional converter between Xbox XPR0 (`.xbx`) textures and standard image formats. Useful for skin authors who want to view existing skin assets, or generate new ones from PNGs.

Requires Python 3 and Pillow (`pip install Pillow`).

### Usage

```bash
# Decode an .xbx texture to PNG
python3 tools/xbx_convert.py decode "Blue/screenshot.xbx" blue.png

# Encode a PNG to .xbx (default DXT1, lossy compressed)
python3 tools/xbx_convert.py encode my_icon.png my_icon.xbx

# Encode as uncompressed ARGB8888 (larger but lossless)
python3 tools/xbx_convert.py encode my_icon.png my_icon.xbx --format argb8888

# Print header info for an existing .xbx
python3 tools/xbx_convert.py info "Blue/screenshot.xbx"
```

### Format support

| Format | Decode | Encode |
|---|---|---|
| DXT1 | yes | yes (default) |
| DXT3 | yes | no |
| DXT5 | yes | no |
| A8R8G8B8 / X8R8G8B8 (swizzled and linear) | yes | yes (`--format argb8888`) |
| R5G6B5 / A1R5G5B5 / X1R5G5B5 | yes | no |
| A4R4G4B4 | yes | no |
| L8 / AL8 / A8 / P8 | yes | no |

The decoder ports the logic from UIX-Desktop's `platform/xbx_texture.h` and handles both swizzled (Morton/Z-order) and linear texture data, with the same NV2A 64-byte pitch alignment for linear formats.

The DXT1 encoder uses a simple min/max endpoint pick + nearest-color quantization. Quality is fine for icons and UI textures; for higher-quality results consider running the input through a dedicated DXT compressor (e.g. `nvtt_export`) and then wrapping it with this tool's header writer.
