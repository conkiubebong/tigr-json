# JSON compatibility

The reference grammar and Unicode escape rules are in [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html). The independent corpus is [JSONTestSuite at 1ef36fa](https://github.com/nst/JSONTestSuite/tree/1ef36fa01286573e846ac449e8683f8833c5b26a/test_parsing).

| Area | Verified behavior |
| --- | --- |
| Container syntax | Complete top-level objects and arrays with nested values. Trailing JSON whitespace is allowed and a second value is rejected. |
| Strings | Decode valid escaped Unicode scalar values, including supplementary characters represented by UTF-16 pairs. Reject unpaired surrogates to avoid runtime-dependent string behavior. |
| Limits and numbers | Enforce source UTF-8 bytes and nesting depth. Keep JSON number tokens raw and return the fallback when an integer accessor cannot represent a value. |
| Object names | Reject duplicate decoded keys in a parsed top-level object. Nested container tokens retain the original text. |
| Corpus scope | 246 applicable required-accept/reject UTF-8 container fixtures on Windows x64 and glibc Linux x64. Exclude scalar roots, invalid UTF-8 input outside the Tigr string API, implementation-defined cases and the two positive top-level duplicate-key cases. |
