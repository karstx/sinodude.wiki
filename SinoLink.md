Sinolink is an official SinoWealth USB programmer.

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/953ea5ba-38e1-4754-aa55-bd7a4bc0ffa3" />

## Device Identification

| Property | Value |
|----------|-------|
| Vendor ID | `0x258a` |
| Product ID | `0x5007` |
| Interface | `0` |

## Power Settings

The Sinolink supports three power configurations:

| Setting | Value | Description |
|---------|-------|-------------|
| `3v3` | `0x01` | 3.3V internal power |
| `5v` | `0x02` | 5V internal power |
| `external` | `0x03` | External power supply |

## CLI Usage

### Reading Flash

```bash
sinodude read <output_file> -c sinolink -p <part> -t <power_setting>
```

Example:
```bash
sinodude read firmware.hex -c sinolink -p sh68f90 -t 3v3
```

### Writing Flash

```bash
sinodude write <input_file> -c sinolink -p <part> -t <power_setting>
```

Example:
```bash
sinodude write firmware.hex -c sinolink -p sh68f90 -t 5v
```

## Communication Protocol

### Endpoints

| Endpoint | Direction | Purpose |
|----------|-----------|---------|
| `0x81` | IN | Bulk read from chip |
| `0x02` | OUT | Bulk write to chip and configuration |

### Command Structure

Commands are sent as 16-byte packets:

| Offset | Size | Description |
|--------|------|-------------|
| 0 | 1 | Reserved (0x00) |
| 1 | 1 | Mode 1 (operation mode) |
| 2-3 | 2 | Address (little-endian) |
| 4-6 | 3 | Reserved |
| 7 | 1 | Mode 2 (operation sub-mode) |
| 8-13 | 6 | Reserved |
| 14-15 | 2 | Length (little-endian) |

### Status Check

The status command (request `0x40`) returns:
- `00 00 00 00` - Chip successfully connected
- `09 11 22 00` or `09 00 00 00` - Chip not connected

## Configuration Payload

A 1024-byte configuration payload is sent during initialization:

| Offset | Size | Description |
|--------|------|-------------|
| 0-1 | 2 | Header (`0x7887`) |
| 2 | 1 | Checksum |
| 3 | 1 | Chip type identifier |
| 5 | 1 | Power setting |
| 14-15 | 2 | Custom and product block values |
| 47-54 | 8 | Default code options |
| 162-167 | 6 | Chip model information |
| 181-185 | 5 | Part number |
| 1008-1013 | 6 | Timestamp (BCD format) |

## Flash Operations

### Reading

Flash is read in 64-byte pages. The entire flash contents are returned as a single buffer.

### Writing

Flash is written in 1024-byte pages with status verification after each page.

## Limitations

- The Sinolink programmer may not work correctly with all chip variants due to limited public documentation
- Only read and write operations are currently supported (no standalone erase command)

## See Also

- [sinodude-serial](sinodude-serial) - Alternative Arduino-based programmer with more features
