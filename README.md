# Rally

Rally provides a bounded command builder for [Rattle](https://github.com/anthropics/rattle)
and a small typed parser for server configuration.

[Clap compatibility and remaining differences](PARITY.md)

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
  positionals follow declaration order unless you specify `Arg::index`. Use `--` to end option processing.
- Actions include `Set`, `SetTrue`, `SetFalse`, `Count`, `Append`, `Help`,
  `HelpShort`, `HelpLong` and `Version`.
  Set and Append values support `value_delimiter`. Values support byte
  text, booleans (`0`, `1`, `true`, `false`), inclusive decimal `u32`
  ranges and exact choices via `ValueParser::one_of(b"text,json")`.
- `required`, `requires_arg` and `conflicts_with` check explicit inputs.
  `required_if_eq(b"mode", b"file")` makes this argument mandatory when
  any explicit mode value is `file`. In the other direction, attach
  `requires_if(b"file", b"path")` to mode to require path for that value.
  Matching uses the original bytes of each CLI or environment value
  before typed conversion. For example, `01` differs from `1`. Defaults
  never trigger these rules. Repeated `required_unless_present(id)`
  calls allow any listed argument to satisfy the requirement. Rules
  reference argument IDs on the same command. The builder supports
  four rules per argument and 48 bytes per comparison value.
  See the [conditional argument tests](tests/conditions.rt).

  Unconditionally required arguments cannot declare defaults. Defaults include false for `SetTrue`, true for `SetFalse` and zero for
  `Count`. Use `value_source` to distinguish explicit and default values.
  `get_many(id).next()` returns each value in order or `Err(Missing {})`.
  `index_of` returns the first explicit value's zero-based byte offset.
- Nest commands with `subcommand`. Parent options precede the selected
  subcommand. Each level can require a child with `subcommand_required`.
  IDs, defaults, environment bindings and constraints are local by default.
  Siblings must have distinct names. Separate parents can reuse a name.
- Parsing returns `error::Error` with kind, command, argument and byte
  offset. Definition errors use offset zero except for invalid defaults,
  which use the offset within the default. Handle `DisplayHelp` and
  `DisplayVersion` in the caller. `render_usage`, `render_version`,
  `render_help` and `render_subcommand_help` leave short buffers unchanged.

A command tree holds the root plus eight subcommands in any arrangement.
Each command holds up to eight arguments and 24 values including defaults. Each definition string
or text value holds 48 bytes. A single argument can have one conflict
and one unconditional dependency, plus four conditional rules. Over-limit definitions fail validation. The builder
has no shell expansion, completion scripts or unbounded nesting. The
[builder tests](tests/builder.rt) cover both input modes and the limits.

## Help and version output

Use `Command::about` and `Arg::help` for summaries. Set `long_about`
and `long_help` for additional detail. The short flag `-h` selects the
summary and `--help` selects the detailed view. Use `hide_short_help`
or `hide_long_help` to omit an argument from just one view. The argument
still parses. For custom flags, `ArgAction::Help` follows the spelling,
while `HelpShort` and `HelpLong` force a view.

```rattle
let cmd = rally::builder::Command::new(b"tool")
    .about(b"Manage files").long_about(b"Manage files in the working directory")
    .version(b"1").long_version(b"1.2 release").propagate_version(true)
    .subcommand(rally::builder::Command::new(b"list").alias(b"ls"));
let mut out = [0u8; 512];
if let Err(e) = cmd.try_get_matches_from(b"tool ls --version") {
    // The first n bytes contain "tool-list 1.2 release" and a newline.
    let n = match cmd.render_display(&e, &mut out) { Ok(n) => n, Err(_) => return 1 };
}
```

`ArgAction::Version` uses the same selection as `-V` and `--version`.
Either version string can serve as a fallback. With `propagate_version`,
children inherit the two version strings independently. Explicit versions
win on each child. Configuring propagation or a version action without
a version is an invalid definition.

With subcommands, `tool help` and `tool help list` select detailed help.
The generated command takes no slot in the eight-child limit. Its path
accepts exact names and aliases. Disable it with
`disable_help_subcommand(true)` before defining your own `help` command.
This setting is inherited separately from `disable_help_flag`.

Pass a display outcome to `render_display` on the same command tree.
The stored command index distinguishes same-named children under
different parents. The renderer leaves undersized buffers unchanged
and returns unrelated errors unchanged. Use `error::Error::new` to
construct an error, and `..` when matching its fields. Explicit requests
report `exit_code() == 0` and `use_stderr() == false`. Missing-input help
and other failures report 2 and true. Rally never exits the process.

For direct output, use `render_help`, `render_long_help`,
`render_version` or `render_long_version`. The
[display tests](tests/display.rt) check mode selection and version bytes
against [Clap](https://github.com/clap-rs/clap/blob/master/clap_builder/src/parser/parser.rs).
Builder help groups commands, positional arguments and options by
default. Optional flags share an `[OPTIONS]` marker. Fixed arities repeat
the placeholder. For example, a pair of optional paths appears as
`[FILE] [FILE]`. `render_usage` omits the final newline and help ends in
one newline. For scripts that depend on the earlier basic layout, set
`compact_help(true)` on the root. The original port-number parser's
`Command::help` is unchanged.

`ValueParser::one_of(b"fast,very slow,safe")` shows the three choices in
help. `Arg::get_possible_values()` returns their names in declaration
order through `len`, `get` and `next`. The boolean parser advertises
`true` and `false` and also accepts `1` and `0`. Environment annotations
show names only. Use `hide_env(true)`, `hide_default_value(true)` and
`hide_possible_values(true)` to suppress individual annotations.
These settings preserve parsing and validation.
See [basic help tests](tests/basic_help.rt).

### Choices with aliases and help

```rattle
use rally::{Arg, PossibleValue, ValueParser};

fn mode() -> Arg {
    let choices = [
        PossibleValue::new(b"fast").alias(b"quick").help(b"Run quickly"),
        PossibleValue::new(b"very slow"),
        PossibleValue::new(b"safe").alias(b"test").hide(true),
    ];
    Arg::new(b"mode").long(b"mode").ignore_case(true)
        .value_parser(ValueParser::possible_values(&choices))
}
```

`--mode QUICK` returns the original text `QUICK`. Aliases and hidden
choices are accepted without appearing in the choice list. Short help
lists visible names. When a visible choice has a description, long help
prints a separate list with aligned descriptions. The iterator from
`get_possible_values()` includes hidden choices. Use `next_value()` to
read metadata and `get_name_and_aliases()` to inspect every spelling.
See [the tests](tests/basic_help.rt) for iteration and capacity checks.

Exhaustive matches on `ValueParser` must handle the new `Choices` variant.
Each name, alias and description holds up to 48 bytes. A choice has
room for six aliases. The table for one argument holds 256 bytes,
including four bytes per choice and one extra byte per alias in addition
to the text. `validate()` rejects an empty or overflowing table and
checks all declared defaults. During parsing only the selected source
is converted. A valid explicit argument or environment value can
override an invalid default. An invalid selected choice returns
`InvalidValue`.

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

## Process arguments

Use `Command::try_get_matches()` to read the process arguments and
`Parser::try_parse()` for a typed result. Both return errors to the caller
without printing or exiting. The executable path in `argv[0]` is skipped.
The configured command name is used for diagnostics. Options and values
are already separated, so spaces and empty arguments are preserved.

```rattle
use rally::Parser;

#[derive(rally::Parser)]
struct Listen { port: u16, verbose: bool }

fn main() -> u8 {
    match Listen::try_parse() {
        Ok(options) => if options.port > 0 { 0 } else { 1 },
        Err(_) => 2,
    }
}
```

These entry points read the immutable startup strings through the
`core::process` module in the standalone and Rokio bootstraps. Argument
storage holds 16,384 bytes including the executable path and NULs. Each
selected variable can contribute up to 4,096 input bytes before typed
validation. Byte offsets refer to the original argument or environment
block. Use the explicit-input methods for deterministic tests or to
supply your own environment policy.

## Environment values

Set `Arg::env(b"PORT")` to bind an argument to a variable. Native parsing
copies values only for configured options on the selected command path
when the command line supplied no value. Explicit parsing accepts a
caller-selected environment block.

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
  Explicit-input methods without `with_env` use an empty environment.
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

Inspect a command with `get_arguments()`, `get_name()`, `get_version()` and
`get_about()`. Argument metadata getters return `Err(Missing {})` for absent
flags and labels. On mutable matches, `remove_many(id)` takes all values in
input order. Use `next()`, `next_back()` and `len()` on the owned result.
`remove_one(id)` removes the argument and returns its first value.
`remove_occurrences(id)` preserves occurrence boundaries, including
delimiter-split values. The returned `RemovedOccurrences` owns its data.
Both the outer iterator and each group support `len`, `next` and
`next_back`. Missing IDs return `Err(Missing {})`.

`ids()` visits each matched argument and selected group once in insertion
order, including defaults. `args_present()` checks for an explicit argument
or group on the current command. Environment values count. Defaults and
the selection of a child command alone do not. Removing a member leaves
the selected group available until that ID is also removed.

Use `remove_subcommand()` to take the selected child's name and its own
`ArgMatches`, including descendants and inherited values. The parent keeps
its local and global arguments. An external subcommand with no forwarded
words still has one empty occurrence under the empty ID. See the
[match tests](tests/matches.rt).

## Build and test

Use the [self-hosted Rattle compiler at 3237c1496](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle#building-from-source)
on x86-64 Linux. Put its `rattle/build` directory on `PATH` and run these
commands in Bash from the repository root.

```bash
manifest=crates
mapfile -t inputs < <(sed 's/ /=/; s/ /,/g' "$manifest")
rattle build --unproved --crate-name app --output ./test-app \
    --library-crates core,os "${inputs[@]}" && ./test-app
```

A successful test exits with zero. This build skips proofs. Use trusted
local fixtures only.

For the [process test](tests/process.rt), build [crates-process](crates-process)
by setting `manifest=crates-process`. Set `RALLY_LABEL` to `dog=kiwi` and
`RALLY_DEBUG` to `true`. Run with these additional inputs. An empty
argument is a separate argument of length zero.

| RALLY_PORT | Arguments | Expected exit |
| --- | --- | --- |
| `8080` | One argument containing `two words` | 0 |
| `ignored` | `--port`, `42`, an empty argument | 0 |
| Unset | `file` | 10 |
| `bogus` | `file` | 11 |
| `65536` | `file` | 12 |
| `bad` | `--help` | 13 |
| Unset | One 17,000-byte argument | 14 |
| 5,000 zero digits | `file` | 15 |

For output tests keep the same label and debug settings, set `RALLY_PORT`
to `8080` and redirect all three standard streams away from terminals.
Run with one positional argument. With `COLUMNS=9` use `narrow`, with
`COLUMNS=0` use `tiny`, and with `COLUMNS=bad` use `wide`. Each exits
zero. With `print`, expect the two lines `Brief` and `More detail`.
Closing stdout before the print test yields exit 29.

Arguments accept up to six long aliases and six short aliases. Use
`alias`, `visible_alias`, `short_alias` and `visible_short_alias` on `Arg`.
Their plural forms accept a borrowed array of `Text` for long names or
ASCII bytes for short flags. All spellings resolve to the original ID.
Validation checks capacity and collisions. Help lists visible short
aliases first, then visible long aliases.

```rust
let arg = Arg::new(b"log").long(b"log").short(b'l')
    .aliases(&[Text::from(b"trace"), Text::from(b"logging")])
    .visible_short_aliases(b"vd").action(ArgAction::Count);
```

`get_all_aliases`, `get_aliases` and `get_visible_aliases` select all,
hidden and visible long aliases. `get_all_short_aliases` and
`get_visible_short_aliases` select short flags. An absent list returns
`Err(Missing)`. Filtering a configured list can return an empty snapshot.
`get_long_and_visible_aliases` and `get_short_and_visible_aliases` require
the primary spelling and put it first. Each `builder::Aliases<T>` snapshot
supports `len`, `is_empty`, `get`, `next` and `next_back` over the remaining
names in declaration order. See [the alias tests](tests/aliases.rt).

`get_many` supports `len` and `next_back`. `indices_of` returns explicit command-line byte offsets in both directions. These use the same byte coordinates as `index_of` and exclude environment values and defaults.

Apply `Arg::require_equals(true)` to a value option to require `--name=value` or `-n=value`. For required values, separated and directly attached forms return `ErrorKind::NoEquals` at the flag offset.

Use `Command::get_subcommands()` to iterate immediate children in declaration order. `find_subcommand` searches one level at a time. Each borrowed `Subcommand` view supports `get_name`, `has_subcommands`, `get_subcommands` and `find_subcommand` without copying the tree.

### Argument groups

```rattle
let source = rally::ArgGroup::new(b"source")
    .arg(b"file").arg(b"stdin").required(true);
let cmd = rally::builder::Command::new(b"tool")
    .arg(rally::Arg::new(b"file").long(b"file"))
    .arg(rally::Arg::new(b"stdin").long(b"stdin").action(rally::ArgAction::SetTrue))
    .group(source);
```

A group accepts at most one distinct member unless `multiple(true)`
is set. The example requires exactly one source. Look up `source` with
`get_one` or `get_many` to read the selected member IDs as `Value::Text`.
Repeated append and count occurrences contribute separate IDs. The
counter itself has one total at the last occurrence's byte offset.
Each grouped counter occurrence uses one of the 24 ordinary slots during
parsing. A selected group has no argument offset, so `indices_of` returns
an empty iterator and `index_of` returns `Err(Missing {})`. A delimiter-split
word contributes one. Defaults do not select a member. A selected group
can require another argument with `requires_arg` or exclude one with
`conflicts_with`. Groups refer to arguments on the same command only.

Each command stores up to four groups of eight members each. The original
24 ordinary match slots are separate from the space reserved for group
IDs. Usage lists required alternatives and spells out optional flags
individually where Clap may collapse them into `[OPTIONS]`.

### Repeated options

Use `Command::args_override_self(true)` for last-occurrence wins on
Set, SetTrue and SetFalse options in the command and its subcommands.
Append still accumulates and Count still increments. A replacement
discards all values from the previous occurrence, including those
split by `value_delimiter`. Positionals keep their usual rules.

`Arg::overrides_with(b"other")` makes two command-line options replace
each other in either order. Use the argument's own ID to allow repetition
for just that option. Chain up to four IDs per argument. Each target
must be an argument in the same command. After resolution, a missing
overridden option can receive its default. A required argument is waived
when its overriding or conflicting alternative is present.

### Global options

Mark an option with `Arg::global(true)` to make it available on the
declaring command and its descendants. `is_global_set()` reports the
setting. Inherited options appear in subcommand help and count toward
the eight-argument limit. An explicit local definition of the same ID
stops inheritance in that subtree. Global arguments must be optional
named options. Any referenced constraints must be valid at each level.

For a global `-v` count, `tool -vv build -v` reports one at both levels.
The deepest explicitly supplied occurrence wins, including the entire
list for Append. Command-line values and their original byte offsets
propagate before environment and default handling. A global option
declared by `build` stays out of the root and sibling matches.

### Multiple words per argument

For an option with an optional value, use
`Arg::new(b"color").long(b"color").num_args_range(0, 1).require_equals(true).default_value(b"auto").default_missing_value(b"always")`.
Omitting the option selects `auto`. A bare `--color` selects `always`
with command-line provenance. `--color=` supplies an empty string.
Without `require_equals`, a following value can also be a separate word.

Missing-value defaults use the configured delimiter and parser on each
occurrence. Their byte offsets point to the option. Without a missing-value
default a bare option still satisfies presence checks and contributes an
empty group to `get_occurrences`. Each empty group uses one of the 24
match slots. Zero minimum arity is supported for named value options.

Use `Arg::num_args(2)` for exactly two words or `num_args_range(2, 4)`
for two through four. These bounds apply per command-line occurrence.
For example, with `ArgAction::Append` and a comma delimiter,
`--pair 1,2 3,4 --pair 5 6` supplies two occurrences. Iterate
`matches.get_occurrences(b"pair")` with `next()` or `next_back()` to
read the two groups of four and two values. `get_many` yields all six.

The parser counts words before splitting delimiters. Attaching a value
with `=` or directly to a short flag ends the occurrence. A partial
occurrence returns `WrongNumberOfValues` for an exact count and
`TooFewValues` for a range. The bounds must be positive and at most 24.
The total limit of 24 values applies after splitting. Variable-length
positionals can precede a required single destination or a final `last(true)`
argument. A Set positional can also declare a terminator. Defaults and environment inputs remain single
strings with optional delimiter splitting. See [arity tests](tests/arity.rt).

### Subcommand aliases

Use `Command::alias` for a hidden spelling or `visible_alias` to also
list it in parent help. Each command accepts six aliases. Siblings
must have distinct names and aliases. Both `find_subcommand` and
`render_subcommand_help` understand aliases. Matches and usage retain
canonical names at every depth.

`infer_subcommands(true)` enables unambiguous prefixes for names and
aliases in the command and its descendants. An exact name or alias
takes priority. Prefixes do not affect `find_subcommand`. See the
[nested examples](tests/nested.rt).

### Subcommand flags

A child with `short_flag(b'Q').long_flag(b"query")` accepts `-Q` and
`--query` alongside its name. Use `short_flag_alias` and `long_flag_alias`
or their `visible_` forms, up to six of each kind. For batches, use
`aliases`, `short_flag_aliases`, `long_flag_aliases` or the corresponding
`visible_` builders. Commands and borrowed subcommands expose alias
snapshots directly, including empty lists. Use `get_name_and_visible_aliases`
to include the primary command name. Read the primary flags with
`get_short_flag` and `get_long_flag`. Short flags are single printable
ASCII bytes. Long flags use the same label limits as options.
`infer_subcommands(true)` also accepts unambiguous long flag prefixes.

In `-Qcc` both occurrences of `-c` belong to the child. A parent option
may precede a final command flag (`-aQ`). Use `-a -Qcc` when passing
child options too. As in Clap, `--query=value` selects the command and
ignores the suffix. Pass child arguments as separate words.

### Help and required arguments

`Command::arg_required_else_help(true)` reports
`DisplayHelpOnMissingArgumentOrSubcommand` when no explicit argument or
subcommand was provided. Environment values count, defaults do not.
The caller chooses how to render help. Explicit `--help` still returns
`DisplayHelp`. These settings apply separately on each command.

`Command::subcommand_negates_reqs(true)` waives the parent command's
required arguments, dependencies and required groups when a subcommand
is selected. Conflicts still apply. `Arg::exclusive(true)` rejects other
explicit argument IDs and waives ordinary required arguments. Required
groups are checked independently. See [the settings tests](tests/settings.rt).

### Multiple default values

Pass an array of `Text` values to set a list. Each item can have a
different length.

```rust
use rally::{Arg, ArgAction, Text};
use rally::builder::Command;

fn app() -> Command {
    let files = Arg::new(b"files").long(b"files").action(ArgAction::Append)
        .num_args_range(0, 1).require_equals(true).value_delimiter(b';')
        .default_values([Text::from(b"input"), Text::from(b"output")])
        .default_values_if(b"mode", b"test", [Text::from(b"fixture"), Text::from(b"log")])
        .default_missing_values([Text::from(b"a;b"), Text::from(b"c")]);
    Command::new(b"app").arg(Arg::new(b"mode").long(b"mode")).arg(files)
}
```

With no arguments, `files` contains `input` and `output`. Using
`--mode test` selects `fixture` and `log`. An explicit `--files` yields
one command-line occurrence containing `a`, `b` and `c`. An explicit
`--files=` supplies a single empty string. Repeated options keep their
own occurrence boundaries. A configured environment value replaces
the entire ordinary or conditional default list.

`get_default_values()` returns the raw unconditional list before
delimiter expansion. Use `len`, `is_empty` and zero-based `get`.
Each ordinary or missing-value setter replaces its previous list.
An empty array clears it. For multiple conditions, `default_values_ifs`
takes an array of `(Text, ArgPredicate, [Text; M])` tuples. The first
matching condition wins. Chain `default_values_if` for different lengths.

Each list holds up to 24 raw entries and 96 bytes in total. Each entry
has the standard 48-byte limit. Empty entries count. Delimiter expansion
also has to fit the command's 24-value limit. Invalid default offsets are
relative to the failing entry. Help quotes empty defaults and those
containing ASCII whitespace. See [the default tests](tests/defaults.rt).

### Conditional defaults

`Arg::default_value_if(b"mode", b"dev", b"1")` uses 1 when any matching
raw mode value equals dev. Use `builder::ArgPredicate::IsPresent` in the
second position for presence and `builder::DefaultValue::None` in the
third to suppress a fallback. The first matching condition wins.
Explicit CLI and environment values for the destination take priority.
A conditional value retains `ValueSource::DefaultValue`.

As in clap, earlier arguments' defaults are visible when evaluating a
later default. Required conditions still check explicit input only.
Conditional defaults share the four-rule limit with conditional
requirements. They apply to optional value-taking arguments, and the
builder validates even unused defaults against the destination parser.
See [the declaration order tests](tests/conditions.rt).

### Stopping a list of values

`Arg::value_terminator(b";")` consumes a separate matching token and
resumes parsing at the next argument. An attached value such as `-n;`
is literal. The terminator must be 1 to 48 bytes. A terminated Set
positional such as `find -type f ; target` can precede another positional.

`allow_negative_numbers(true)` admits negative integers, fractions and
unsigned exponents such as `-2e6` without admitting arbitrary options.
Like clap_lex this excludes `-.5`, `-1e` and `-1e-3`. The configured
value parser still validates each token. Use text to preserve the sign.
Rally continues to report byte offsets instead of clap's token indices.

### Original value spellings

`get_raw` returns a double-ended iterator over values before typed
conversion. For example, the parsed number 1 can retain the spelling
`01`. `get_raw_occurrences` groups these values by occurrence, keeping
delimiter-split values together. Absent IDs return Missing. Raw values
are borrowed Text. Iteration returns RawError::End at exhaustion.
A numeric spelling over 48 bytes still parses if it fits the numeric
range, but the raw iterator reports RawError::TooLong with its byte offset.

`Arg::ignore_case(true)` uses ASCII case folding for one_of choices
and conditional requirements. It preserves the spelling supplied by
the caller. Conditional defaults continue to match the original bytes
exactly. See [the parser tests](tests/conditions.rt).

For wrapper commands, `Arg::last(true)` reserves the final positional for
values after `--`, skipping any omitted optional positionals. Use
`Arg::trailing_var_arg(true)` on a final multi-value positional to pass
everything after its first value through as data, including flags and
literal `--`. With `allow_hyphen_values(true)`, an unrecognized switch
can start the tail. Recognized options still work before it. The usual
arity and 24-value limits apply. See [the boundary tests](tests/arity.rt).

`Command::infer_long_args(true)` enables unambiguous long-option prefixes
on the command and its descendants. Exact names and aliases take priority.
Several aliases on one argument count as one candidate. Built-in help
and version participate when present. Ambiguous prefixes return
`ErrorKind::UnknownArgument`. This is independent of subcommand inference.

### Help visibility and built-in flags

`Arg::hide(true)` and `Command::hide(true)` omit optional arguments and
subcommands from help. Hidden items still parse. Required arguments
remain in usage. `Arg::hide_default_value(true)` omits the displayed
default without changing the matched value. These options control help
only and do not protect sensitive input.

`Command::disable_help_flag(true)` and `disable_version_flag(true)`
free the built-in short and long names for custom arguments. These
settings apply to child commands regardless of builder order. Calling
`render_help` directly still works. See [nested tests](tests/nested.rt).

### Multiple argument rules

Repeated `conflicts_with` and `requires_arg` calls accumulate up to four
distinct targets each. For a list use `conflicts_with_all`, `requires_all`
or `overrides_with_all` with a borrowed array of `Text::from(b"id")`.
Use that same array form for `required_unless_present_all` and
`required_unless_present_any`. Either exemption can waive the requirement.
`required_if_eq_all` and `required_if_eq_any` take arrays of (ID, value)
pairs. `requires_ifs` takes (value, ID) pairs. Each pair or exemption
uses one of the four conditional slots. Unknown IDs and capacity overflow
produce `InvalidDefinition`. See [the combinations tested](tests/conditions.rt).

### External subcommands

`Command::allow_external_subcommands(true)` captures a name when neither
a built-in subcommand nor an available positional accepts the token.
`tool -- install foo` can explicitly bypass a built-in `install`. Read the
selected name through `subcommand()` and the remaining tokens through
the child's `get_raw(b"")` or `get_many(b"")`. The empty ID is present
even for an empty tail. The argv interface preserves empty values and
embedded spaces. Options after the name belong to the external command.
Only parsing is performed. No executable is launched.

Enable the setting separately on each parent. The external level accepts
up to 24 values including inherited globals, with 48 bytes per name and
argument. Values are raw bytes. No OS-string conversion is performed.

### Deciding between arguments and subcommands

`subcommand_precedence_over_arg(true)` lets a recognized child name or
alias stop a multi-value argument. An attached value such as `--item=run`
stays a value. With `args_conflicts_with_subcommands(true)`, the first
explicit argument selects argument parsing for that command. A remaining
child name can be consumed as a value or positional, otherwise it conflicts.
Selecting a child directly waives parent requirements. The
[settings tests](tests/settings.rt) exercise all four combinations against
Clap's command builder. Rally reports offsets in the original input bytes.

### Positional indices and omitted inputs

```rattle
let mut copy = Command::new(b"cp").allow_missing_positional(true).args([
    Arg::new(b"dst").index(2).required(true),
    Arg::new(b"src").index(1).default_value(b"src"),
]);
let matches = copy.try_get_matches_from_mut(b"cp out");
```

This uses the default source and assigns `out` to the destination. With
two values the source comes first. A single token before an option or
subcommand can fill the last slot. With `allow_missing_positional(true)`,
`--` jumps directly to the final positional even across several empty
slots. Required inputs are still checked. For variable-length sources,
reserve one token for a final required single-value destination.

Indices start at one and must be contiguous. An implicit index counts
only unindexed positionals. Duplicates, gaps, zero and indices on options
produce `InvalidDefinition`. `get_index()` reports the explicit setting.
`get_arguments()`, `get_positionals()` and `get_opts()` iterate in declaration
order in either direction. The last selects only value-taking options.
`args` takes a fixed array of Arg values within the eight-argument limit.
`try_get_matches_mut` and `try_get_matches_from_mut` reuse definitions
without retaining matches or writing inferred indices back to the builder.

### Custom help templates

Use a template to select the order and headings of the help sections.
Custom headings, subcommand placeholders, display ordering and width
settings take precedence over the optional compact layout.

```rattle
let app = Command::new(b"jobs")
    .next_help_heading(b"Network")
    .arg(Arg::new(b"host").long(b"host").help(b"Server address"))
    .arg(Arg::new(b"port").long(b"port").help(b"TCP port"))
    .arg(Arg::new(b"log").long(b"log").help_heading(b"Output"))
    .clear_next_help_heading()
    .subcommand_help_heading(b"Tasks").subcommand_value_name(b"TASK")
    .subcommand(Command::new(b"list").about(b"List jobs"));
```

`next_help_heading` affects subsequent arguments. `Arg::help_heading`
overrides it and `Arg::clear_help_heading` keeps a single argument in its
ordinary section. Empty heading bytes also clear the setting. A repeated
heading rejoins the first section of that name. Sections containing only
hidden arguments are omitted. Generated help and version options stay
under Options. The `{all-args}` tag groups arguments by heading. The
`{options}` and `{positionals}` tags ignore heading boundaries.

Use `display_order(n)` on individual arguments or subcommands, or use
`next_display_order(n)` to start a run of increasing ranks. Options and
subcommands advance the same counter. Positionals retain their parsing
indices. `clear_next_display_order()` disables automatic numbering.
Unranked entries then use 999 and ties sort by flag or name.
The counter saturates at the largest usize. Parsing and builder iteration
keep their original order. See [heading and ordering tests](tests/headings.rt).

```rust
let app = Command::new(b"pack").author(b"Tools team").version(b"1.0")
    .about(b"Build an archive")
    .before_help(b"Archive tools").after_help(b"See pack.example for details")
    .help_template(b"{before-help}{name} {version}\n{author-with-newline}{about-with-newline}\n{usage-heading} {usage}\n\n{all-args}{after-help}");
```

Use `display_name` for the title. The `{bin}` tag uses the command path.
`{author}` and `{about}` accept the suffixes `-with-newline` and
`-section`. A section adds a newline on either side of a present value.
Use `{options}`, `{positionals}` and `{subcommands}` to arrange lists
separately. `{tab}` inserts two spaces. Unknown tags stay literal.
`override_help` supplies literal text and takes precedence over a template.

`render_long_help` uses the long descriptions and separates argument
labels from their explanations. `before_long_help` and `after_long_help`
fall back to their short forms. For a separate line in short help, set
`next_line_help(true)` on the command or an argument. In a template a
single argument switches its whole section to that layout.
`render_display` uses short help for `--help` when no long descriptions
or visibility differences exist.

Templates and overrides hold 512 bytes per command. Individual metadata
fields hold 48 bytes each. Rendering uses the caller's buffer size as a
limit on intermediate text. Trailing whitespace removed by the renderer
can extend beyond this limit. Failure leaves the buffer untouched. Empty metadata counts as absent.
Styled output and full usage inference remain limited. See the
[template tests](tests/template.rt).

### Help width

Use `Command::term_width(40)` to wrap help at 40 columns. A fixed width
takes precedence over `max_term_width`, even when set to zero to disable
wrapping. Use `max_term_width(0)` for automatic wrapping, or set a
positive maximum to cap the detected width. Rally samples the terminal
once per render. It checks stdout, stderr and stdin in order, skipping
terminals with zero rows or columns. If all three checks fail, Rally
reads the initial `COLUMNS` environment variable. An absent or invalid
value selects 100 columns. A value of zero puts each word on its own line.
Both width settings propagate to subcommands. Parent settings take
precedence independently for each setting. Without either width setting
Rally keeps its existing layout and skips terminal detection.

```rattle
let app = Command::new(b"jobs").term_width(32)
    .arg(Arg::new(b"format").short(b'f').long(b"format")
        .help(b"Choose how to display the result")
        .default_value(b"plain"));
```

If a section's labels fit but use more than 40% of the columns and a
description would overflow, the section moves its descriptions below
the labels. Lines break at ASCII spaces. A word wider than the available
space stays intact. Explicit line breaks and `{n}` preserve indentation.
Usage lines and labels can exceed the configured width. Label alignment
counts bytes and word wrapping counts UTF-8 code points. Wide glyphs,
combining marks and terminal control sequences can differ from Clap.
See the [width and inheritance tests](tests/headings.rt).

### Print help or write to a sink

Call `Command::print_help()` or `print_long_help()` to print to stdout.
Both are synchronous and leave exit handling to the caller. To capture
the bytes, pass a mutable `builder::HelpWriter` to `write_help` or
`write_long_help`. Its `write(data, start, len)` returns the number of
bytes consumed from the requested range. A successful write sequence
ends with one `flush()`.

These methods render into 8,192 bytes before writing. A rendering error
returns `builder::OutputError::Render` and leaves the sink untouched.
Use `render_help` with your own buffer for larger output. Interrupted
writes retry and partial writes resume at the next byte. Zero progress
and excessive byte counts return `WriteZero` and `InvalidCount`.
Other write and flush failures return `Io` with the signed error code.
The sink may already contain a prefix. See [writer tests](tests/output.rt).
