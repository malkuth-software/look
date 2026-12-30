# look: the usage study

## Why

The owner, 2026-12-30: "lets treat this, even if it is tiny, with as much sincerity as we do gui.forms itself." look will be a local shell tool for inspecting, poking and retrieving from files, folders and trees. Agents will use it in place of chained zsh one-liners. Its goal is a syntax that feels natural and is "extremely flexible to the typical kinds of requests to inspect, poke, or retrieve information from files, folders, or trees, and more importantly is intuitive, easy to use, extremely rapid, and robust."

The trigger is that zsh's "no matches found" was the month's most frequent mistake: about 360 transcript lines on 29 of 31 days. One wrong word in a chained call loses the whole chain. But "we're not seeing the calls that went through." This study looks at **every** shell call: the ones that worked, the ones that failed, and the ones that worked but were retried or followed up because the answer was wrong or too large.

## The corpus

- On the M4, under `/Volumes/Storage/look-study/transcripts/`: a copy of every Claude Code transcript from the laptop, `.jsonl` files, one folder per project.
- The study runs on the M4 only (`ssh m4mini`). The owner's rule: no scans on the laptop. Python on the M4 is `/opt/homebrew/bin/python3`.
- Each line is a JSON object. Tool calls are `tool_use` blocks under `message.content`, with `name` (`Bash`, `Grep`, `Glob`, `Read`, `mcp__gf__cli`, …) and `input`. Results are `tool_result` blocks with a matching `tool_use_id`. Subagent transcripts are in subfolders. A message can repeat across resumed or compacted sessions, so remove duplicates by `tool_use` id.
- The transcripts hold private data. Nothing from them leaves the M4 except your report, and the report quotes commands, not the content of files.

## What to find

1. **The requests.** Group the calls by what the agent wanted to know or do, not by command name. For example:
   - where a text or symbol occurs;
   - a range of lines of one file;
   - which files exist under a path, by type;
   - counts;
   - what changed in git;
   - the state of a build or log;
   - comparing two files or trees;
   - reading a JSON or TOML value;
   - checking a remote host.

   Give each group its share of all calls, with three to five real commands as examples.
2. **The chains.** How many questions one call carries, what joins them (`;`, `&&`, `|`, `||`, subshells, loops, heredocs), and how the output of one part feeds the next. Separate real pipes (data flowing into the next part) from chaining (independent questions put together to save calls).
3. **The failures.** Every class of failure:
   - zsh refusals: NOMATCH, history modifiers, word splitting;
   - quoting errors;
   - guessed paths;
   - commands that don't exist;
   - output too large or cut off by `head`;
   - a pattern that matched nothing because it was written wrong;
   - timeouts.

   For each class, give the count, the share of chained calls where one failure cost the rest, and what the retry was.
4. **The waste that isn't a failure.** Calls that worked but were followed at once by a near-identical call, a wider or narrower search, or a read of the same file. Calls whose output was mostly cut off. Repeated reads of the same range.
5. **Calls per answer.** For typical questions, how many calls it took from asking to having the answer, and what one ideal call would have carried.
6. **What the dedicated tools did.** Where Grep, Glob, Read and gf were used instead of the shell, whether they did better or worse for the same kind of request, and why agents went back to the shell.
7. **Remote calls.** Commands sent to the NUC and M4 over ssh: what share they are, and what they ask for. look will be local, and "installed there and chain-called through sh", so the study should say what that means for these calls.

## The owner's rulings so far, which the design must keep

- `;` divides instructions.
- "boolean logic is conditional fusion simple".
- "| is a pipe operator not a chaining operator. it ruins the intuition that the entire call is a shared system where we are chaining instructions. we need a chaining operator."
- look is local; on another host it is installed there and called through `sh`.
- It is based on gf's engine (`~/Developer/work/gf-proto/pocket_reference/tools/gf` on the laptop; copy it to the M4 if you need to read it), but runs independently and is not MCP. "it is a shell tool, where the string is parsed inside the tool."

Don't design the syntax. Do end with a section on what the study means for the design:
- the requests the syntax must make one call;
- which operators the real chains need;
- how the call string should reach look so that zsh can't touch it (an argument in single quotes, stdin from a quoted heredoc, or something else), with the cases from the corpus where each one would have broken.

## The report

- Write `/Volumes/Storage/look-study/STUDY-look-usage.md` on the M4, and copy it to `~/Developer/look/study/STUDY-look-usage.md` on the laptop.
- Plain language. Numbers with how they were counted. Real commands as examples, with home paths shortened to `~`.
- Keep your scripts in `/Volumes/Storage/look-study/scripts/` and name them in the report, so the counts can be rerun.
- When it's done, enrol the report in gf with one call: `enroll ~/Developer/look/study/STUDY-look-usage.md [study] [look] from look-study`.
