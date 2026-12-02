# The Kill Board

Five advisors tear down your own case for continuing a venture and hand back a committed verdict: double down, pivot, or kill, with dated kill criteria.

**What you bring.** The venture, how long you have been at it, the real numbers, what you have already tried, and your honest case for continuing.

**Who is in the room.** Annie Duke, Eric Ries, Jerry Colonna, Paul Graham, and Seth Godin, plus per-case seats built for your venture.

## Three ways to run it

1. **Any chat tool, no install.** Open [setup-sheet.md](setup-sheet.md), fill in the brackets, paste the block into Claude, ChatGPT, or Gemini. Type "continue" between rounds. This is the version to hand students. On a free account or short on time? [setup-sheet-light.md](setup-sheet-light.md) runs a smaller room in two replies.
2. **Claude Code.** Copy `claude-code/skills/killboard/` into `~/.claude/skills/` (or run `./install.sh` from the repo root), then type `/killboard` in a folder that holds the thing you want reviewed. The advisors run in parallel and the board writes its deliverables to `./boardroom-runs/`. Steps in [claude-code/SETUP.md](claude-code/SETUP.md).
3. **Codex, Gemini/Antigravity, or GitHub Copilot.** Sequential ports in `codex/`, `gemini/`, and `copilot/`, each with its own SETUP.md.

## What comes back

See [example-run.md](example-run.md) for a full, unedited run from the setup sheet on an invented student venture at week 14: the vote opened at kill 2, pivot 2, double down 1 and closed at pivot 3, kill 2, with three stop rules that end the venture without another vote.

The rebuilt artifact, a change log that names which advisor drove each change, and a board report with the verdict tally and the sharpest fights. The board runs in rounds: teardown, fight, final call, with an exit condition and a safety valve so it never loops.

## Notes

The named advisors are simulated perspectives built from each person's published work. They are not the people, and nothing here is endorsed by them. The board is designed to be adversarial; if the verdicts feel harsh, that is the design. Keep what is right for your case.

Full advisor profiles, with sources, are in [advisors/](advisors/). The Claude Code command reads them; the setup sheet carries a compressed version of each seat.

Built for the overwhelmed teacher who wants a room full of experts without the budget for one. The live, free version of this work is Teacher Workflows Live: https://doanwinkel.com/webinars?src=github
