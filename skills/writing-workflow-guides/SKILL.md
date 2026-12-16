---
name: writing-workflow-guides
description: Use when asked to write a guide, how-to, README section, or workflow page that a reader will follow to reproduce a task (obtain or build a dataset, train, evaluate, run a tool), especially in a repository with study runners, sealed artifact roots, or machine-specific paths. Also use when a reader asks "is there a guide or example for X".
---

# Writing Workflow Guides

For a lookup, point to the relevant guide or example. For a standalone
how-to, give a reader with a fresh clone one runnable path to the result.
For a partial edit, verify the affected steps and preserve the surrounding
structure. The format and length limits below apply to standalone how-tos.

## The page

1. **Title is the subject.** Name what the reader wants to do or obtain.
2. **Two-line purpose.** What the reader ends up with.
3. **What it is.** At most 120 words of prose, plus one table or one
   layout block. Name the file or data contract the subject follows so the
   reader knows what else can read it. Internals of the tools belong in
   "What happens", after the example.
4. **Numbered steps, from nothing.** Start with one accessible way to
   obtain the inputs. Name external dependencies and flag costly downloads
   or long runs. End at a result the reader can check.
5. **Exactly one script or command sequence.** Show it in full, including
   input preparation. Put settings at the top so readers can run it without
   assembling fragments or filling in missing files.
6. **What happens.** Explain what each stage writes. Link to implementation
   details only where they help the reader.
7. **Interpret the result.** For comparisons, identify the reference
   numbers and the conditions that make them comparable.
8. **Optional steps last.** Say who needs each alternative and link to
   its recipe. Keep the main script focused on the demonstrated result.

Budget: 800 words outside code blocks.

## Vocabulary

Backticked text outside code blocks is one of four things: a path the
reader opens, a command the reader types, a field name the reader reads or
writes, or a name that appears in the page's script. Finding IDs, contract
versions, helper and internal function names, subcommands the reader never
types, and document anchors are written as prose ("the maintained
evaluator", "the published tables") or not at all.

Paths are relative to the repository or to a `ROOT` the reader chooses.
Nothing outside the repository is assumed to exist. If the author's machine
holds a prebuilt input, the guide still tells the reader how to get one.
Instructions given to the author (environment paths, interpreter locations)
are not copied into the page.

## Verification

Run the example as written on the published inputs, at a reduced budget
where the real run is long.
Describe what ran, the budget and any unverified steps in the delivery
message. Keep details in the guide when readers need them to reproduce
or interpret the result.

## Before delivering

Measure the page; do not estimate it:

```bash
awk '/^```/{c=!c;next} !c' GUIDE.md | wc -w                       # under 800
awk '/^```/{c=!c;next} !c' GUIDE.md | grep -o '`[^`]*`' | sort -u  # read every item
grep -n '[A-Z][A-Z]*-[A-Z-]*[0-9][0-9][0-9]\b' GUIDE.md            # finding IDs: prints nothing
```

- Fresh clone on another machine: does every path and input resolve?
- Top to bottom: does the reader reach the result without leaving the page?
- Count the scripts: one. "What it is" prose: under 120 words.
- Every item the second command prints: opened, typed, read/written by the
  reader, or in the script? If not, prose or delete.
- Every step: required for the result? If not, Optional with its reason.
- Did the script run, as written?
