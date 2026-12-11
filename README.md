# tigr-json

Bounded JSON object and array decoder for local configuration and diagnostics.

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

The parsers enforce a source-size limit and nesting limit. `parse_object` rejects duplicate keys in the top-level object. This release stops parsing at the first top-level closing delimiter and does not validate trailing input. Use it only when the input is already framed as one JSON object or array.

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
| `JsonObject.integer(key, fallback)` | Decode a signed decimal integer within Tigr's integer range. Other number forms, including fractional and exponent tokens, use the fallback. The conversion does not provide a separate overflow status. |
| `JsonObject.boolean(key, fallback)` | Decode `true` or `false`, or return the fallback for a missing or non-boolean value. |
| `JsonArray` | Holds `error_code` and `values: list[str]` containing the element tokens. |
| `JsonArray.size()` | Count elements after successful parsing. Return zero on parse error. |
| `JsonArray.raw(index, fallback)` | Read a zero-based element token, or return the fallback on parse error or out-of-range index. |

## Repository test

Run `daomai run --path . tests/json_probe.tg` from the checkout.


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

