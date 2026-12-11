# Module map

## Capabilities

Distribution `tigr-json` installs with `daomai install tigr-json` and exposes `import tigr_json`. The source is `tigr_json.tg` and has no module dependencies. See the [README consumer example](README.md#import).

| Capability | Public API | Verified targets |
| --- | --- | --- |
| Validate complete JSON containers and enforce UTF-8 size and nesting bounds | `parse_object`, `parse_array` | Windows x64, glibc Linux x64 |
| Decode Unicode strings and signed integers with a caller-provided fallback | `JsonObject.text`, `JsonObject.integer`, `JsonObject.boolean` | Windows x64, glibc Linux x64 |
| Inspect raw nested tokens and enumerate array size | `JsonObject.has`, `JsonObject.raw`, `JsonArray.raw`, `JsonArray.size` | Windows x64, glibc Linux x64 |

The source signatures below were generated from the .tg source tree for **tigr-json**.

- Distribution/import identifiers: `tigr_json`

## Source ownership

- `tigr_json.tg`

## Public API

- `tigr_json.tg` â€” `boolean(self, key: str, fallback: bool)`
- `tigr_json.tg` â€” `has(self, key: str)`
- `tigr_json.tg` â€” `integer(self, key: str, fallback: int)`
- `tigr_json.tg` â€” `parse_array(source: str, max_bytes: int = 1048576, max_depth: int = 32)`
- `tigr_json.tg` â€” `parse_object(source: str, max_bytes: int = 1048576, max_depth: int = 32)`
- `tigr_json.tg` â€” `raw(self, index: int, fallback: str)`
- `tigr_json.tg` â€” `raw(self, key: str, fallback: str)`
- `tigr_json.tg` â€” `size(self)`
- `tigr_json.tg` â€” `text(self, key: str, fallback: str)`

## Dependencies

- No import edges found.

- `tigr_json_value.tg`: JSON value tree, serde_json-compatible parser and compact/pretty writer, typed readers (import `tigr_json_value`).
- `tigr_json_value.tg` binary32 and typed-reader additions: `sj_f32`, `sj_f32_text`, `sj_f64`, `sj_dec_float`, `sj_dec_f32`, `sj_dec_u16`, `sj_dec_u8`, `sj_dec_usize`, `sj_dec_enum`, `sj_is_null`.
