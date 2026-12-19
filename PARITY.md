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

## Remaining differences

* Each command has room for eight arguments and 24 values. Check
  `validate()` when constructing a command dynamically. Short flags are
  ASCII bytes. Each alias list holds six entries.
* Match access uses Rally values and explicit missing-value results.
  The derive macros cover selected field and command attributes. Arbitrary
  Rust parser closures and custom value types require Rattle adapters.
* Basic help uses a compact layout. Heading or display settings select
  grouped help. Terminal-width wrapping, color, usage inference and
  diagnostic suggestions can differ. Test the rendered output when it
  forms part of a command's public interface.

## Reproducing the checks

Follow the README for the manifests and any fixtures. The linked Rattle tests
exercise this port. The Rust links identify the reference behavior. The
self-hosted compiler's `--unproved` mode compiles these tests without
verifying source contracts. Run the resulting programs to check behavior.
