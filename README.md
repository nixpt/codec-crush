# codec

Pure-Crush RFC 4648 encoders/decoders (zero capabilities): Hex, Base64, Base64URL, and Base32.

## Use

Add it to your `capsule.toml`:

```toml
[[dependencies]]
name = "codec"
git  = "https://github.com/nixpt/codec-crush"
tag  = "v0.1.1"
```

then `import codec` in your program. The library needs no capabilities unless its
`capsule.toml` says otherwise.

## Text and bytes

Encoders take a string and encode its UTF-8 bytes, so `base64_encode("é")` is `w6k=` (the bytes
`C3 A9`), as every other RFC 4648 implementation gives. For binary data, pass the bytes as an array
of integers 0-255 (anything else throws a catchable error naming the item): `hex_encode_bytes`,
`base64_encode_bytes`, `base64url_encode_bytes`, `base32_encode_bytes`.

Decoders return `{ok, value, bytes, error}`. `bytes` is the decoded bytes; `value` is their text.
When the bytes are not valid UTF-8 (binary data, overlong forms, surrogates, truncated sequences),
`ok` is `false`, `value` is `""` and `bytes` still holds the data. A malformed input (bad character,
bad length) gives `ok: false` with an empty `bytes`.

## Tests

The tests are in `tests/`; run them with `crush run` (see the files there).

Part of the Crush capsule libraries, listed in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
