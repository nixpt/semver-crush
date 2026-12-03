# semver

Pure-Crush SemVer 2.0.0 parser, precedence comparator, range matcher (^, ~, >=, <), and sorter (zero capabilities).

## Use

Add it to your `capsule.toml`:

```toml
[[dependencies]]
name = "semver"
git  = "https://github.com/nixpt/semver-crush"
tag  = "v0.1.0"
```

then `import semver` in your program. The library needs no capabilities unless its
`capsule.toml` says otherwise.

## Tests

The tests are in `tests/`; run them with `crush run` (see the files there).

Part of the Crush capsule libraries, listed in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
