# Custom ROM OTA Updates

This repository hosts the update metadata JSON used by a custom ROM's OTA
updater. The updater reads the JSON to find the latest ROM package and its
download details.

## Example

```json
[
  {
    "datetime": 1735689600,
    "filename": "custom-rom-1.0-device.zip",
    "id": "<sha256-of-the-ROM-zip>",
    "romtype": "official",
    "size": 1234567890,
    "url": "https://example.com/ota/custom-rom-1.0-device.zip",
    "version": "1.0"
  }
]
```

The example shows one update entry in a JSON array. Replace its values with
details for your ROM package:

- `datetime`: build time as a Unix timestamp in seconds.
- `filename`: ROM ZIP filename.
- `id`: SHA-256 checksum of the ROM ZIP.
- `romtype`: release channel, such as `official` or `unofficial`.
- `size`: ROM ZIP size in bytes.
- `url`: direct download link for the ROM ZIP.
- `version`: ROM release version.

Keep the JSON valid and make sure the download URL, filename, size, and
checksum all refer to the same package. Field names and value formats vary
between OTA updater apps, so match the schema expected by your ROM's updater.
