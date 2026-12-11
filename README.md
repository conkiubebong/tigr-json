# tigr-json

Bounded JSON object and array decoder for local configuration and diagnostics.

## Capabilities

- Validate one complete JSON object or array at a time, including nested syntax, with `parse_object` or `parse_array`.
- Inspect nested JSON without reserializing it. `JsonObject.raw` and `JsonArray.raw` preserve original value tokens.
- Read strings, booleans and signed 64-bit integers from an object. Unicode surrogate pairs decode to a single scalar. Integers outside the signed range return the supplied fallback.
- Limit input by UTF-8 byte length and nesting depth. Both APIs report errors through `error_code`.

Distribution `tigr-json` exposes import `tigr_json` with no Tigr module dependencies. The interpreter and native builds are tested on Windows x64 and glibc Linux x64.

## Value tree and writer (tigr_json_value)

`tigr_json_value` parses into a tree (`sj_parse`, `sj_parse_bytes`), builds values (`sj_map`, `sj_struct`, `sj_arr`, `sj_str`, `sj_int`...), writes compact or pretty text (`sj_dumps`, `sj_dumps_pretty`) exactly as serde_json does (sorted Map keys, struct field order, string escapes, shortest float text, 127-level depth limit), and offers serde-like typed readers (`SjDec`, `sj_dec_*`). Golden tests in `tests/` come from serde_json 1.0.

### Binary32 numbers and more typed readers (v0.3.0)

`sj_f32(x)` / `sj_f32_text(x)` write an `f32` the way serde_json 1.0.157 does (shortest text that reads back as the same f32: `1.7`, `100.0`, `0.000001`, `1e-7`, `1.5e+30`; NaN and infinities are `null`); `sj_f64(x)` does the same for an `f64`. `sj_dec_f32`, `sj_dec_float`, `sj_dec_u16`, `sj_dec_u8`, `sj_dec_usize`, `sj_dec_enum` (a unit-variant enum string, with the `#[serde(other)]` fallback) and `sj_is_null` (an `Option` field that is `None`) complete the derive(Deserialize) readers. Golden data for the f32 text (4,685 values) and the readers is produced by `tests/gen_f32` (serde_json 1.0.157). Not covered by design: a `usize` above 2^63-1, a struct read from a JSON array. `sj_dec_no_dups` rejects a repeated known field like serde (the parser records repeated keys in `SjVal.dups`).

Test: `powershell -ExecutionPolicy Bypass -File tests\run_tests.ps1 -BytesUtil <folder with hexcodec.tg>`.

## Install

```sh
daomai install tigr-json
```

## Import

The distribution `tigr-json` exposes `tigr_json.tg` as `tigr_json` and has no runtime module dependencies. Save as `app.tg` and run `daomai run app.tg` after installation.

```tigr
from tigr_json import JsonArray, JsonObject, parse_array, parse_object

doc: JsonObject = parse_object('{"enabled":true,"name":"view","note":null}')
assert doc.error_code == 0
assert doc.boolean("enabled", False)
assert doc.text("name", "") == "view"
assert doc.has("note") and doc.raw("note", "") == "null"
items: JsonArray = parse_array('[1,{"ready":true}]')
assert items.error_code == 0 and items.size() == 2
print(items.raw(1, ""))
```

This prints `{"ready":true}`. Check `error_code` first (`0` means success). A JSON `null` is a present member with raw token `"null"`. Typed accessors use the caller's fallback for `null`.

The parsers accept JSON whitespace after the closing delimiter and reject any other trailing input. They reject unpaired UTF-16 surrogates in escapes. `parse_object` also rejects duplicate decoded keys in the top-level object. Nested object values remain raw tokens. Parse a nested token separately if your application needs the same top-level duplicate-key policy for it. See [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html).

## License

MIT. See [LICENSE](LICENSE).
## API reference

Import `parse_object`, `parse_array`, `JsonObject` and `JsonArray` from `tigr_json`. Call the methods below on the corresponding parsed value.

| API | Behavior |
| --- | --- |
| `parse_object(source, max_bytes=1048576, max_depth=32)` | Decode a top-level object into `JsonObject`, storing member values as raw tokens. |
| `parse_array(source, max_bytes=1048576, max_depth=32)` | Decode a top-level array into `JsonArray`, storing element tokens in input order. |
| `JsonObject` | Holds `error_code` and `values: dict[str, str]`. Use accessors only after successful parsing. |
| `JsonObject.has(key)` | Check whether a member exists after successful parsing. |
| `JsonObject.raw(key, fallback)` | Read the original token, including quotes for strings, or the fallback for lookup failure. |
| `JsonObject.text(key, fallback)` | Decode a JSON string with escape processing, or return the fallback for a missing or non-string value. |
| `JsonObject.integer(key, fallback)` | Decode a signed decimal integer within the 64-bit range. Out-of-range, fractional, exponent, and non-integer tokens use the fallback. |
| `JsonObject.boolean(key, fallback)` | Decode `true` or `false`, or return the fallback for a missing or non-boolean value. |
| `JsonArray` | Holds `error_code` and `values: list[str]` containing the element tokens. |
| `JsonArray.size()` | Count elements after successful parsing. Return zero on parse error. |
| `JsonArray.raw(index, fallback)` | Read a zero-based element token, or return the fallback on parse error or out-of-range index. |

## Repository test

Run `daomai run --path . tests/json_probe.tg` from the checkout.


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

