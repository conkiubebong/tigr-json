# JSON decoding

Parse already decoded Tigr strings. Keep document framing at the outer parser boundary, keep nested raw value tokens intact, and apply duplicate-key checks to decoded top-level names. Test escaped supplementary scalars and invalid surrogate sequences in both keys and values. Check the configurable UTF-8 byte limit independently from character count. The integer accessor preserves its caller-supplied fallback for overflow and non-integer forms.
