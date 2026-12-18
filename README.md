# Rally

Rally parses a command with a required decimal port and an optional
verbosity flag into a typed [Rattle](https://github.com/anthropics/rattle)
value. One borrowed definition supplies the command name, option spellings
and inclusive port range to both the parser and the help generator.

```rust
use rally::serve;

fn main() -> u8 {
    let spec = serve();
    let command = match spec.parse(b"serve --port 8080 --verbose") {
        Ok(c) => c,
        Err(_) => return 1,
    };
    if command.port != 8080 || !command.verbose { return 2; }
    let mut usage = [0u8; 64];
    if let Err(_) = spec.help(&mut usage) { return 3; }
    0
}
```

The default usage line is `serve --port <1..65535> [--verbose]`.
`help` returns the byte count including the newline, without a trailing NUL.
If the line does not fit, the output remains unchanged.

Use `Command::new(b"run", b"--listen", b"--debug", 10, 99)` to customize
the definition. Labels must be printable ASCII without spaces. The flags
must be distinct and each must start with `--` followed by at least one
character.

- `parse` reads a complete byte array. `parse_prefix` reads the first
  `len` bytes of a larger buffer.
- Arguments are separated by spaces, tabs, carriage returns or newlines.
  Either flag can come first. Each can appear once.
- This parser expects the command itself first. It has no shell quoting,
  variable expansion or direct access to process arguments.

Errors carry zero-based byte offsets. A missing value points to the port
flag, a missing required port points to the end of input, and an invalid
digit points to that byte. Range errors point to the start of the number.

The [tests](tests/main.rt) cover valid commands, revised names and ranges,
both boundaries, unknown and repeated flags, missing values, invalid
digits, long numbers and bounded help output.

## Reproduce the checks

Use Linux, Rustup, Git, Bash, GNU utilities, Python 3 and a C toolchain.
On ARM Linux install x86-64 QEMU user mode.
Use paths without whitespace. From this checkout, set up the sibling
Rattle tree once, then run the checks.

```bash
git clone https://github.com/anthropics/rattle.git ../rattle
git -C ../rattle checkout --detach 3237c1496bb7566637d2bacf51c67d8c984d4e56
rustup toolchain install nightly-2026-08-15 --profile minimal
(cd ../rattle/antt && cargo +nightly-2026-08-15 build --locked --release -p antt \
  --config profile.release.lto=false --config profile.release.codegen-units=16)
bash tools/test.sh ../rattle
```

The tests execute x86-64 Linux programs produced by Rattle Stage 0 with a
minimal bootstrap core. Stage 0 uses `--unproved` and does not verify source
contracts or borrows. Restrict this experiment to trusted local inputs.
