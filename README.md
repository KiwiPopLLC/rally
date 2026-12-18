# Rally

Rally is a planned command-line parser for [Rattle](https://github.com/anthropics/rattle). A single command definition will describe arguments, validate input, and generate help text.

**Status** — Design stage. No implementation has been released.

## First milestone

Parse `serve --port 8080 --verbose` into a typed command. Generate help from the same definition and test how the parser handles unknown flags, missing values, and ports outside the allowed range.
