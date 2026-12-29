---
"ilib-loctool-webos-c": patch
"ilib-loctool-webos-cpp": patch
"ilib-loctool-webos-dart": patch
"ilib-loctool-webos-javascript": patch
"ilib-loctool-webos-qml": patch
"ilib-loctool-webos-rust": patch
---

Fix the key missing from the `name` attribute in the generated xliff files when a string is used with an explicit key.
- (js) Only the `$L({key: ..., value: ...})` form was affected.
