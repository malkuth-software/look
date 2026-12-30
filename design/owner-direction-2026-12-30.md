# The owner's direction, 2026-12-30

Given after the two usage studies. The owner's own words are quoted as given. The structure and the short glosses are the coordinator's.

## The measure

> "remember that the correct thing isnt always the thing we think it should be, but rather the thing we find ourselves reaching for intuitively."

## Ruled on

- **Near matching and symbol search: yes.** "near matching and symbol searching is a clear win- we have to find them anyway."
- **Worktree: yes.** "handle worktree - yes."
- **Host: no.** "host is always a ssh mini/nuc or local wrapping around the command- that way it's never on the wrong machine."
- **Hits past the cap and near names: yes, if concise.** "past-cap hits and near-names is good intuition, if concise."
- **No type filter.** "type filter shouldnt be a filter at all- i predicate that on the following probable scenario. code lives in some folders, notes in others if not immediately code relevant, and objects/logs elsewhere entirely. any correctly scoped command actually doesnt need to filter by file type at all- it just needs to clearly and concisely identify the files the match comes from."
- **Patterns are hard to write.** "patterning correctly as a regex or near-match search is sometimes hard."

## Looking from far to near

> "you dont know what you're looking for. so you ask, what's in the file? you could retrieve the entire file. sometimes easy. lets say the file is large."

> "there's another kind of documentation. it uses notes in and around code files along with extant documentation. it also calls gf behind the scenes."

> "you say "look folder". you get the tree and the files in it, as a concise output. you have an idea what you're looking for. so you now say- look file. if it fits in a single output window, you get the chunk. otherwise? what should you get? how do files without a main decide if they have an entry point or primary function? you may not have such clarity. what you would want is a single para telling you what it is for, along with the names of a the largest n methods in the file. that's a condensed summary. you then look method. then you get the code for the method."

> "you're going to want the name, what it wants, what it yields, for a handful of methods. the largest n. and the option to search for specific terms. but just running look ->tree -> give me such a summary on a dozen files here that all contain this term - > i know now with about a 70+% accuracy where the dang implementation is. I know then what i want to review in detail. Now i'm homed."

## Never mistake where you are

> "many such lookups are however epistemically not looking at the canon source. sure, this will work for source references. but for worktree comparisons between two versions, or for hunting and pecking in the checkout??"

> "i absolutely 100% need to not mess up where i am looking so i dont confuse main for the current head or the current head for my local checkout."

## The tracer

> "lets say you're fixing or changing the way a mechanism works or trying to find where its parameters are set. what you want is essentially an automatic tracer. its a bit semantic- you tell it what you want to know about, and it tells you what sets it and where if it's a value, tracing back to the beginning parameters that feed in. if its a method, it doesnt just tell you who calls it. it shows you the name of the source functions in the source files followed by the local logical scope(10 lines or less or immediate logical clause, ie, if b then call q). if there's more than 10 places its called, it just shows you the 10 in the largest 10 such methods."

> "this gives you an instant flow relevant to what you're working on. if done correctly, it produces a concise dag and you can then request chunks, gf style."

## Editing

> "this business of using cat to edit files is perilous for anything that isnt a total file creation. we do a good job, but look at how swiftedit preserves chunks and protects editing agents."

gf's `edit` verbs already reimplement SwiftEdit's command protocol (docs/COMMAND_PROTOCOL.md, protocol 1), under MIT: edits addressed by exact text, candidates with tokens, revisions, nothing saved until `edit save`. That is gf_edit.py in gf's engine.
