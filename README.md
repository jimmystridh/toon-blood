# toon (Blood)

A port of [toon-rs](https://github.com/jimmystridh/toon-rs) to [Blood](https://github.com/anomalyco/blood) 0.0.19: TOON v3.0 encoder, decoder and CLI.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test
blood build toon.main -o toon
./toon data.json          # JSON to TOON
./toon --decode data.toon # TOON to JSON
```

`fixtures/` holds the 358 test cases of the TOON specification (MIT, see `fixtures/LICENSE`).
`regression_tests.blood` holds documents that `toon-rs` before 3.1 corrupted or refused.

## Differences from toon-rs

- An array header without a key is refused inside an object. `toon-rs` gives it an empty key.
- The syntax from before v3.0 (`@` tables, headers without a colon) is not read.
- `--no-strict` turns strict decoding off.

## License

MIT
