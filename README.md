# tigr-json

Bounded JSON decode and a full serde_json-compatible value tree for safe Tigr applications. Supports Windows x64 (verified).

## Install

```
daomai install tigr-json
```

## Quick start

```tigr
import tigr_json
import tigr_json_value

# Bounded object decode
obj = tigr_json.parse_object('{"name":"Alice","age":30}')
if obj.error_code == 0:
    print(obj.text("name", ""))    # "Alice"
    print(obj.integer("age", 0))   # 30

# Full value tree (serde_json::Value work-alike)
result = tigr_json_value.sj_parse('{"x":1,"tags":["a","b"]}')
if result.ok:
    root = result.val
    x_val = tigr_json_value.sj_get(root, "x")  # SjVal with kind SJ_INT

# Build and serialize
obj2 = tigr_json_value.sj_map()
tigr_json_value.sj_set(obj2, "greeting", tigr_json_value.sj_str("hello"))
tigr_json_value.sj_set(obj2, "count", tigr_json_value.sj_int(42))
print(tigr_json_value.sj_dumps(obj2))  # {"count":42,"greeting":"hello"}
```

## API

### `parse_object(source: str, max_bytes: int = 1048576, max_depth: int = 32) -> JsonObject`
Parse a bounded top-level JSON object. `error_code` is non-zero on failure.

### `parse_array(source: str, max_bytes: int = 1048576, max_depth: int = 32) -> JsonArray`
Parse a bounded top-level JSON array into raw element tokens.

### `JsonObject`
Decoded JSON members stored as raw tokens. Methods: `has(key)`, `raw(key, fallback)`, `text(key, fallback)`, `integer(key, fallback)`, `boolean(key, fallback)`.

### `JsonArray`
Decoded JSON array. Methods: `size()`, `raw(index, fallback)`.

### `sj_parse(text: str) -> SjResult`
Parse any JSON value (serde_json::from_str equivalent). Check `result.ok` before using `result.val`.

### `sj_parse_bytes(data: list[u8]) -> SjResult`
Parse JSON from raw bytes, rejecting invalid UTF-8 and NUL bytes.

### `sj_dumps(v: SjVal) -> str`
Compact JSON serialization (serde_json::to_string).

### `sj_dumps_pretty(v: SjVal) -> str`
Pretty JSON serialization with two-space indent (serde_json::to_string_pretty).

### `sj_null() -> SjVal`
Create a JSON null value.

### `sj_bool(b: bool) -> SjVal`
Create a JSON boolean value.

### `sj_int(i: int) -> SjVal`
Create a JSON integer value.

### `sj_str(s: str) -> SjVal`
Create a JSON string value.

### `sj_f32(x: float) -> SjVal`
Create a JSON number from an f32 value; NaN and infinities become null.

### `sj_f64(x: float) -> SjVal`
Create a JSON number from an f64 value.

### `sj_arr() -> SjVal`
Create an empty JSON array.

### `sj_map() -> SjVal`
Create a JSON object whose keys print in sorted order (serde_json Map).

### `sj_struct() -> SjVal`
Create a JSON object that prints keys in insertion order (derive(Serialize) struct).

### `sj_push(arr: SjVal, v: SjVal) -> None`
Append a value to a JSON array.

### `sj_set(obj: SjVal, key: str, v: SjVal) -> None`
Insert or replace a member in a JSON object.

### `sj_get(obj: SjVal, key: str) -> SjVal`
Get the member at `key`, or JSON null when absent.

### `sj_has(obj: SjVal, key: str) -> bool`
True when the member exists.

### `SjVal`
A JSON value node. `kind` is one of `SJ_NULL`, `SJ_BOOL`, `SJ_INT`, `SJ_FLOAT`, `SJ_STR`, `SJ_ARR`, `SJ_OBJ`.

### `SjResult`
Result of `sj_parse` / `sj_parse_bytes`. Fields: `ok: bool`, `val: SjVal`.

### `SjDec`
Accumulates typed field decode failures. Use `sj_dec_str`, `sj_dec_bool`, `sj_dec_u32`, `sj_dec_u64`, `sj_dec_float` helpers.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ❌ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
