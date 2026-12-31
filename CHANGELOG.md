# Changelog

## [0.1.1] - 2026-12-31

- fix: the encoders write text as UTF-8 bytes, so `base64_encode("é")` is `w6k=` (#2).
- feat: decoders also return `bytes`, and `*_encode_bytes` functions take byte arrays (#2).
- change: decoding bytes that are not valid UTF-8 returns `ok: false` with the data in `bytes`; it used to return garbled text (#2).
- fix: `*_encode_bytes` throws on an item that is not an integer from 0 to 255 (#3).

## [0.1.0] - 2026-12-03

- First public release.
