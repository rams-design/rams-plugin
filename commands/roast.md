---
description: Roast the design of your UI code with Rams
---

# /roast

Roast the design of the UI code below with Rams, following the `roast` skill.

- If `$ARGUMENTS` names files, roast those.
- If `$ARGUMENTS` is empty, roast the UI files changed in the working tree
  (`git diff --name-only HEAD` plus untracked files: components, pages, CSS,
  SwiftUI views). If there are none, ask the user which file to roast.
- Send at most 20 files.

Call the `roast` tool if it is available, otherwise `quick_review`, with each
file's real path and full content. Then deliver the roast:

- The voice of a stern old designer who has seen this mistake a thousand
  times: short, exacting sentences, dry and disappointed, never cruel. No
  exclamation marks, no emoji, no slang. Name or imitate no real designer.
- One opening line, his verdict on the design.
- One line for each of the five worst findings, each naming its file:line.
- Only real findings. Never invent a problem, a number or a quote.
- Roast the design, never the person. No jokes about disability or assistive
  tech.
- Twelve lines or fewer, so it fits in one screenshot.
- Then "The fixes:" with one plain fix for every finding, worst first.
- End the roast with "Roasted by Rams."

Then ask what's next, with your choice tool (AskUserQuestion) if you have one:
fix them and roast the same files again for round two (recommended), the
serious version with `review_files` (a score and patches), or leave it there.
Change no file until they choose.

If Rams finds nothing, say there was nothing to roast. If the tool fails or
hits a limit, say what it said and roast nothing.
