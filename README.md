# Rally

Rally provides a bounded command builder for [Rattle](https://github.com/anthropics/rattle)
and a small typed parser for server configuration.

## Building commands

Import `rally::builder::Command` for the general builder. The original
`rally::Command` still provides the typed server parser.

```rust
use rally::{Arg, ArgAction, Value, ValueParser};
use rally::builder::Command;

fn main() -> u8 {
    let spec = Command::new(b"serve")
        .arg(Arg::new(b"port").short(b'p').long(b"port")
            .value_parser(ValueParser::range(1, 65535)).default_value(b"80"))
        .arg(Arg::new(b"verbose").short(b'v').action(ArgAction::Count));
    let args = match spec.try_get_matches_from(b"serve -vvp8080") {
        Ok(m) => m,
        Err(_) => return 1,
    };
    if args.get_count(b"verbose") != 2 { return 2; }
    match args.get_one(b"port") { Ok(Value::U32(8080)) => 0, _ => 3 }
}
```

`try_get_matches_from` splits ASCII whitespace. Use
`try_get_matches_from_prefix(bytes, len)` for a partially filled buffer
or `try_get_matches_from_argv(bytes, len)` for NUL-separated arguments
that preserve spaces and empty values. Include the command name first.
Parsing and rendering borrow the definition. Matches own their values.

- Give options a short or long spelling. Combine short flags, attach a
  value to the last one, or pass `--name=value`. Use `allow_hyphen_values`
  to accept a separate option value starting with a dash. Unnamed
  positionals follow declaration order. Use `--` to end option processing.
- Actions include `Set`, `SetTrue`, `SetFalse`, `Count` and `Append`.
  Appended values can also use `value_delimiter`. Values support byte
  text, booleans (`0`, `1`, `true`, `false`), inclusive decimal `u32`
  ranges and exact choices via `ValueParser::one_of(b"text,json")`.
- `required`, `requires_arg` and `conflicts_with` check explicit inputs.
  Required arguments cannot declare defaults. Defaults include false for `SetTrue`, true for `SetFalse` and zero for
  `Count`. Use `value_source` to distinguish explicit and default values.
  `get_many(id).next()` returns each value in order or `Err(Missing {})`.
  `index_of` returns the first explicit value's zero-based byte offset.
- Add one level of subcommands with `subcommand`. Parent options precede
  the subcommand. Access child matches with `subcommand_matches(name)`.
  Each scope has independent IDs and constraints.
- Parsing returns `error::Error` with kind, command, argument and byte
  offset. Definition errors use offset zero except for invalid defaults,
  which use the offset within the default. Handle `DisplayHelp` and
  `DisplayVersion` in the caller. `render_usage`, `render_version`,
  `render_help` and `render_subcommand_help` leave short buffers unchanged.

Each command holds up to eight arguments and three child commands.
Each scope stores 24 values including defaults. Each definition string
or text value holds 48 bytes. A single argument can have one conflict
and one dependency. Over-limit definitions fail validation. The builder
has no shell expansion, direct OS argument or environment access, derive
macros, completion scripts or unbounded nesting. The
[builder tests](tests/builder.rt) cover both input modes and the limits.

## Typed server parser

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
