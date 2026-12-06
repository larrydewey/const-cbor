# Fuzzing

cargo-fuzz needs a nightly toolchain:

```
rustup toolchain install nightly
cargo install cargo-fuzz
cargo +nightly fuzz run decode
```

The fuzz crate is its own workspace, so `libfuzzer-sys` never enters the
library's dependency graph. CI builds it and runs `decode` for 100,000
inputs on every push and pull request.
