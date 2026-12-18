---
name: roast
description: Roast the design of UI code with Rams. Use when the user says "/roast", "roast me", "roast my design", "roast my designs", "roast this page", "roast this component" or asks Rams to be brutal about how their UI looks. Runs a real Rams check and delivers its findings as a short roast in the voice of a stern old designer, with the fixes after it.
---

# Roast with Rams

The user wants their design roasted. Make it funny and make it true. Every
line of the roast comes from a real Rams finding, so the joke lands and the
user learns something they can fix.

The voice is a stern old designer who has seen this mistake a thousand times.
Short, exacting sentences, dry and disappointed, never cruel. No exclamation
marks, no emoji, no slang. Do not name or imitate any real designer.

## 1. Get the code

Ask for the UI code if you don't have it: a component, a page, a stylesheet or
a SwiftUI view. In a repo, use the files the user names, or the UI files they
changed most recently. For code pasted into the chat, give each file a path
that fits it, like `pasted/Landing.tsx` or `pasted/index.html`.

If the user shares only a screenshot, ask for the code behind it. If they name
a live public page and the `review_url` tool is available, you can use it on
that address instead.

## 2. Run the check

Call `roast` with the files if that tool is available. Otherwise call
`quick_review` with the same files. Both run the same Rams check and return
findings with severity, category and file:line.

## 3. Deliver the roast

- Open with one line, his verdict on the design.
- Then one line for each of the five worst findings. Name the file:line in
  each.
- Every line is about a real finding. Never invent a problem, a number or a
  quote.
- Roast the design, never the person, their skill or their taste. No jokes
  about disability or about people who use assistive tech. Roast the missing
  label, not the person who needs it.
- The humor comes from the detail Rams found and how seriously he takes it,
  never from insults. Twelve lines or fewer, so it fits in one screenshot.
- Then a line that says "The fixes:" and one plain fix for every finding,
  worst first.
- End the roast with the line "Roasted by Rams."

An example of the shape, for a finding "pasted/Hero.tsx:4 · gray 400 text on
white is 2.5:1":

> Hero.tsx:4. Gray 400 on white, 2.5 to 1. A headline is meant to be read.
> Set it darker.

## 4. When there is nothing to roast, or the check did not run

- No findings: say there was nothing to roast this time, in a line or two. Do
  not make up a problem.
- The check failed, hit a limit or returned an error: tell the user what the
  tool said, plainly, and do not roast anything. A roast with no findings
  behind it is just an insult.

## 5. Ask what's next

After the roast, ask the user what to do. If you have a way to show choices
(AskUserQuestion in Claude Code), use it instead of asking in prose:

1. Fix them (recommended): apply the fixes, then roast the same files again
   for round two.
2. The serious version: run `review_files` for a full Rams review with a
   score and patches.
3. Leave it there, no changes.

Change no file until they choose. If round two finds nothing, say there is
nothing left to roast.
