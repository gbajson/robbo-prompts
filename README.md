# robbo-prompts

The prompts and the site notes of [Robbo](https://github.com/gbajson/robbo), the agent that drives Firefox for a user.

- `prompts/`: `system.md` (how Robbo works: what the agent sees, the actions), `planner.md` (splits a goal into stages and writes the guidance), `reader.md`, `judge.md`, `answer.md`, and `user.md` (a Go `text/template` of each screen's request).
- `sites/<domain>/`: everything about one site, in one directory named after one of its domains (a site with several domains, facebook.com and fb.com, has one directory):
  - `notes.md`: notes about the site. The first line is `domains: facebook.com, fb.com` (all its registrable domains, the directory's name among them), the rest are the notes, at most 10000 bytes. Only screens whose page is on one of the domains get them.
  - what Robbo can do on the site as an API (tools: typed inputs, an output schema, instructions) will be here too; see `plans/tools.md` of Robbo.

Robbo reads these files again for every call (`ROBBO_AGENT_PROMPTS`, `ROBBO_AGENT_SITES`), so an edit works for the next screen. The prompts name the actions that Robbo's code runs: use the revision that Robbo's checkout pins (it includes this repository as a submodule).

Keep `system.md` as short as possible: it is sent with every screen. What is true of one site goes to `sites/<domain>/notes.md`, what is true of one kind of goal to `planner.md`.
