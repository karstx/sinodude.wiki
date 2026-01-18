Sinolink is an official SinoWealth USB programmer.

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/953ea5ba-38e1-4754-aa55-bd7a4bc0ffa3" />

It is manufactured by SinoWealth and used with their proprietary programming software (ProWriter).

## Hardware

### USB Identification

| Property | Value |
|----------|-------|
| Vendor ID | `0x258a` |
| Product ID | `0x5007` |
| Interface | `0` |

### Power Supply

The Sinolink can provide power to the target device or use external power:

| Mode | Value | Description |
|------|-------|-------------|
| Internal 3.3V | `0x01` | Programmer supplies 3.3V to target |
| Internal 5V | `0x02` | Programmer supplies 5V to target |
| External | `0x03` | Target is powered externally |

## Protocol

### Endpoints

| Endpoint | Direction | Purpose |
|----------|-----------|---------|
| `0x81` | Bulk IN | Read data from target chip |
| `0x02` | Bulk OUT | Write data and configuration |

### Command Packet Structure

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

### Configuration Payload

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

### Status Check

The status command (request `0x40`) returns:

| Response | Meaning |
|----------|---------|
| `00 00 00 00` | Chip connected successfully |
| `09 11 22 00` | Chip not connected |
| `09 00 00 00` | Chip not connected |

### Device Information

The device provides firmware information including:
- Firmware build date (BCD format: YYYYMMDDHHMMSS)
- Version number (major.minor)
- Serial number

## Flash Operations

| Operation | Page Size |
|-----------|-----------|
| Read | 64 bytes |
| Write | 1024 bytes |

Write operations include status verification after each page.

## Official Software

The Sinolink is designed to work with SinoWealth's proprietary ProWriter software, which is available only for Windows.
