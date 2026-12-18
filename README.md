# Rally

Rally provides a bounded command builder for [Rattle](https://github.com/anthropics/rattle)
and a small typed parser for server configuration.

## Building commands

Import `rally::builder::Command` for the general builder. The original
`rally::Command` still provides the typed server parser.

```rattle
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
- Nest commands with `subcommand`. Parent options precede the selected
  subcommand. Each level can require a child with `subcommand_required`.
  IDs, defaults, environment bindings and constraints belong to one scope.
  Siblings must have distinct names. Separate parents can reuse a name.
- Parsing returns `error::Error` with kind, command, argument and byte
  offset. Definition errors use offset zero except for invalid defaults,
  which use the offset within the default. Handle `DisplayHelp` and
  `DisplayVersion` in the caller. `render_usage`, `render_version`,
  `render_help` and `render_subcommand_help` leave short buffers unchanged.

A command tree holds the root plus eight subcommands in any arrangement.
Each command holds up to eight arguments and 24 values including defaults. Each definition string
or text value holds 48 bytes. A single argument can have one conflict
and one dependency. Over-limit definitions fail validation. The builder
has no shell expansion, direct OS argument or environment access,
completion scripts or unbounded nesting. The
[builder tests](tests/builder.rt) cover both input modes and the limits.

## Nested commands

```rattle
use rally::builder::Command;
use rally::Arg;

let app = Command::new(b"tool")
    .subcommand(Command::new(b"dogs").subcommand_required(true)
        .subcommand(Command::new(b"show").arg(Arg::new(b"id").required(true))));
let result = app.try_get_matches_from(b"tool dogs show kiwi");
```

Use `matches.subcommand_matches(b"dogs")` for the first child or
`matches.subcommand_matches(b"dogs show")` for its child. The path omits
the executable. `subcommand()` still returns the immediate child and its
values. `command_at(level)` returns the name and values at any selected
level, from zero for the root through `depth()`. Use the same path with
`app.render_subcommand_help(b"dogs show", &mut out)`. The usage line
shows all parent names and the list of commands includes only direct
children. See the [nested tests](tests/nested.rt) for repeated names,
NUL-separated arguments, help buffers and the eight-command bound.

## Environment values

Set `Arg::env(b"PORT")` to bind an argument to a variable. Pass only
the environment values the application wants the command to see.

```rattle
use rally::{Arg, ValueParser};
use rally::builder::Command;

let cmd = Command::new(b"serve").arg(Arg::new(b"port").long(b"port")
    .env(b"PORT").value_parser(ValueParser::range(1, 65535)).default_value(b"80"));
let result = cmd.try_get_matches_from_with_env(b"serve", b"PORT=8080\0");
```

- Pass a NUL-separated block of `NAME=value` entries. The final NUL
  is optional. The last matching name wins. Lookup is case-sensitive.
  Values may contain spaces or additional equals signs.
- Use `try_get_matches_from_prefix_with_env` or
  `try_get_matches_from_argv_with_env` for checked input lengths. Both take
  the argument buffer, its length, the environment buffer and its length.
  Ordinary parse methods use an empty environment.
- Explicit command-line inputs override environment values, which override
  defaults. `ValueSource::EnvVariable` distinguishes the middle case.
  `index_of` reports command-line indices only. Environment validation
  errors use byte offsets into the environment block.
- Environment values count toward requirements and conflicts. Value
  parsers and append delimiters still apply. Boolean actions parse
  `true`, `false`, `1` and `0`. Count actions accept decimal `u32` values.
  See the [environment tests](tests/environment.rt).

## Deriving typed commands

Import `rally::Parser` for `try_parse_from`, `try_parse_from_argv` and
`command()`. The derive builds the same `builder::Command` used by the
manual API. Both struct names and field IDs become lower-case words
separated by dashes. A boolean becomes a switch. Text, unsigned integers
(`u8`, `u16`, `u32`) and derived value enums become required long options.

```rattle
use rally::Parser;

#[derive(Drop, rally::ValueEnum)]
enum Mode { Fast, ReadOnly }

#[derive(Drop, rally::Parser)]
struct StartServer {
    listen_port: u16,
    mode: Mode,
    verbose: bool,
}

fn main() -> u8 {
    let result = StartServer::try_parse_from(
        b"start-server --listen-port 80 --mode read-only --verbose"
    );
    match result {
        Ok(server) => if server.listen_port == 80 && server.verbose { 0 } else { 1 },
        Err(_) => 2,
    }
}
```

- Derive `Args` on a reusable group to get `augment_args` and
  `from_arg_matches`. A `Parser` derive includes these. Derive `Subcommand`
  on an enum of unit variants or one-field variants holding `Args`.
  Call `Action::augment_subcommands(command)` to register the alternatives
  and `Action::from_subcommand(&matches)` to recover the typed selection.
- Derive `ValueEnum` on unit variants for validated choices. The combined
  comma-separated spelling of all choices must fit 48 bytes. Implement
  `FromArg` for custom field types.
- For builder overrides, declare a struct inside `rally::parser! { ... }`.
  The macro accepts `#[command(name = b"serve", version = b"1.0")]` on
  the struct and `#[arg(short = b'p', default_value = b"8080")]` on a
  field. A default makes the field optional. `positional_only = true`
  removes the automatic long option. Helper attributes are local to
  this macro. Each field extracts one value. Use the builder and
  `get_many` for repeated values.

The [derive tests](tests/derive.rt) include custom spellings, generated
help, NUL-separated input, typed subcommands and invalid values. The
standalone bootstrap core includes the string language items required
for field and variant names.

## Typed server parser

Rally parses a command with a required decimal port and an optional
verbosity flag into a typed [Rattle](https://github.com/anthropics/rattle)
value. One borrowed definition supplies the command name, option spellings
and inclusive port range to both the parser and the help generator.

```rattle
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

## Build and test

All executable source, including the tests, is Rattle. The [crates](crates)
file lists crate roots and their dependencies in the format read by the
[pinned Rattle Stage 0 compiler](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/reference/stage0).

Build AnTT for that revision. Set `ANTT` to its absolute executable path
and `X86_MODEL` to the checkout’s `x86-model` directory. Use paths without
spaces and a fresh `WORK` directory for each build. Point `SKIPPED` and
`UNCOMPILED` at an empty file so unsupported items fail the build.

From the repository root, invoke the compiler as
`stage0.sh --unproved crates ./test-app`. Check that the compiler reports
`skipped`, `uncompiled` and `stubs` are empty. Run `./test-app` on x86-64
Linux or `qemu-x86_64 -cpu max ./test-app` on ARM Linux. A zero exit
status means the tests passed. Stage 0 does not verify source contracts
or borrowing. Use trusted local fixtures only.
