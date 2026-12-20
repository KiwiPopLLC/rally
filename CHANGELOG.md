# Rally release notes

## v0.1.0-preview.1

Build bounded command definitions and parse typed server options. This is the first coordinated Rattle libraries developer preview.
Use the same tag for sibling libraries and the [pinned compiler](https://github.com/Abreto/rattle-prebuilt/releases/tag/build-3237c1496) on x86-64 Linux with AVX2.
API and manifest changes are possible before 1.0. Test with local, disposable data.

### Verification

The default [test manifest](crates) compiled and ran. The executable uses
`--unproved`. Separate AnTT theorem and typing checks passed for the following scope.

- Separator and label validation.
- The full command parser, help generation and process input remain outside these checks.

The compiler binary and the behavior of the linked executable are outside the claim.
See the [preview guide](https://github.com/KiwiPopLLC/raxum/tree/v0.1.0-preview.1/docs) for the suite matrix, reproducible install and examples.
