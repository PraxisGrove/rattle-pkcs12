# rattle-pkcs12

RFC 7292 PKCS#12 (`.p12`/`.pfx`) keystore bundle codec, RFC 8018 PBES2 (`PBKDF2-HMAC-SHA256` + `AES-256-CBC` PKCS#7) & `HMAC-SHA256` MacData — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_pkcs12`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_pkcs12_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
