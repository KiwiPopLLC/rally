# Compatibility with Clap

[Reference source](https://github.com/clap-rs/clap/tree/275db34ea9ac56b0f07bba784ab77a535bb492cc/clap_builder/src) · [Upstream tests](https://github.com/clap-rs/clap/tree/275db34ea9ac56b0f07bba784ab77a535bb492cc/tests/builder) · [Build and test](README.md#build-and-test)

## Parsing and help

| Workflow | Rally checks |
| --- | --- |
| Build commands, derive typed inputs and read process arguments | [Builder](tests/builder.rt), [derive](tests/derive.rt), [process input](tests/process.rt) |
| Resolve names, prefixes, short clusters and nested subcommands | [Aliases](tests/aliases.rt), [nested commands](tests/nested.rt), [globals](tests/globals.rt) |
| Handle repeated values, missing values, environment defaults and constraints | [Occurrences](tests/matches.rt), [defaults](tests/defaults.rt), [conditions](tests/conditions.rt), [groups](tests/groups.rt) |
| Render short and long help, version output and templates | [Display](tests/display.rt), [templates](tests/template.rt), [headings and order](tests/headings.rt) |

Prefer `try_get_matches` for process input. `try_get_matches_from` also
accepts a bounded byte command line. Use the process fixture to check
arguments containing spaces and explicit empty values.

Compared 4,608 short and long help outputs with Clap. The cases cover
repeated headings, explicit resets, hidden options, mixed positional
and option sections, empty descriptions, subcommand labels and tied
display ranks. The rendered bytes matched across these cases.

Compared 10,368 short and long help outputs and 3,630 subcommand
outputs with Clap 4.6.10 using `wrap_help`. All matched byte for byte.
The checks cover fixed and capped widths, zero and narrow widths,
long words, aliases, defaults, explicit line breaks and inherited
settings. The [width tests](tests/headings.rt) include Clap's
[final word case](https://github.com/clap-rs/clap/blob/275db34ea9ac56b0f07bba784ab77a535bb492cc/tests/builder/help.rs#L1089)
and a buffer that cannot hold the wrapped output.

Compared 18,560 rendered help messages and 7,680 stdout messages with
Clap using pseudoterminals and redirected descriptors. Cases included
different dimensions for each stream, zero dimensions, `COLUMNS` parsing,
caps and fixed overrides. See [process tests](tests/process.rt) and
[writer failures](tests/output.rt).

## Default help

Compared 10,496 outputs with Clap 4.6.10 using plain commands without
a width setting or template. The 4,096 basic comparisons cover hidden
flags, required positionals, subcommands, long descriptions and versions.
Another 5,120 check annotations, visibility and quoting. The final
1,280 include fixed and ranged arities, append actions and arguments
after `--`. Short and long help, usage and enabled help flags matched
byte for byte. See [default rendering](tests/basic_help.rt) and
[Clap's help renderer](https://github.com/clap-rs/clap/blob/275db34ea9ac56b0f07bba784ab77a535bb492cc/clap_builder/src/output/help_template.rs).

[Choice metadata](tests/basic_help.rt) follows
[PossibleValue](https://github.com/clap-rs/clap/blob/275db34ea9ac56b0f07bba784ab77a535bb492cc/clap_builder/src/builder/possible_value.rs).
Compared 3,200 parses including case folding, hidden values, aliases
containing commas and invalid defaults overridden by explicit or
environment values. The returned spelling or error kind matched Clap.
A further 10,240 help and usage comparisons matched byte for byte,
including wrapped descriptions at widths 20, 32, 46 and 68.

## Remaining differences

* Each command has room for eight arguments and 24 values. Check
  `validate()` when constructing a command dynamically. Short flags are
  ASCII bytes. Each alias list holds six entries.
* Match access uses Rally values and explicit missing-value results.
  The derive macros cover selected field and command attributes. Arbitrary
  Rust parser closures and custom value types require Rattle adapters.
* Environment annotations match Clap with `hide_env_values(true)`.
  Rally never prints the resolved environment value. Choice metadata
  fits 256 bytes per argument. Matching folds ASCII case. An empty
  help string behaves like an absent description.
  Automatic wrapping requires `max_term_width`.
  The writer methods have an 8,192-byte rendering limit.
  Unicode width, color, usage inference and
  diagnostic suggestions can differ. Test the rendered output when it
  forms part of a command's public interface.

## Reproducing the checks

Follow the README for the manifests and any fixtures. The linked Rattle tests
exercise this port. The Rust links identify the reference behavior. The
self-hosted compiler's `--unproved` mode compiles these tests without
verifying source contracts. Run the resulting programs to check behavior.
