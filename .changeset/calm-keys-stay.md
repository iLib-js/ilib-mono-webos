---
"ilib-loctool-webos-c": patch
"ilib-loctool-webos-cpp": patch
"ilib-loctool-webos-dart": patch
"ilib-loctool-webos-javascript": patch
"ilib-loctool-webos-qml": patch
"ilib-loctool-webos-rust": patch
---

Keep the key given in the source code when writing the xliff files. The key was marked as generated from the source string, so it was not written as the `name` of the unit, and strings with the same source but different keys could not be told apart. This happens with loctool 2.34.1 or later, which writes `name` based on `autoKey`. In the JavaScript plugin, only the `$L({key: ..., value: ...})` form was affected.
