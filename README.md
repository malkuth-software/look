# look

A local shell tool for inspecting, poking and retrieving from files, folders and trees.
One call carries several instructions. The tool parses the whole string itself, so no shell
reads its words first, and each instruction answers on its own.

look is built on gf's engine and runs independently of it. It is not an MCP server.

## Status

Study first. The study (study/) looks at every shell call agents made on this machine,
the ones that worked as well as the ones that failed, to find the common requests and where
the shell limits them. The design follows from the study.

## Fixed so far

- `;` divides instructions.
- Boolean logic is conditional fusion.
- `|` is a pipe. Chaining has its own operator, so a call reads as one shared system.
- look is local. On another host it is installed there and called through `sh`.

## Licence

MIT. See LICENSE.
