# DCM Remote

A small phone web app for running DCM away from the PC: questions waiting on Anthony, and (since Dec 2026) the **New tools** tab, where the Monday Tool Watch's new Claude features wait for one answer each: Builder job, Test with me, or Skip. The lane tabs (status, checked merges, starting lanes) date from the PC lanes, retired 13 Nov 2026.

- It holds no keys or data. Each phone stores its own GitHub fine-grained token in its own browser storage.
- It talks only to the GitHub API. Requests go as comments on dream-culture-movement issue #714; the DCM Hub watcher on Anthony's PC carries them out and replies there.
- New tools needs no PC: Builder job approves the issue and adds it to the builders' queue (#935); Test with me labels it attended-waiting; Skip closes it as not planned.
- The phone never merges by itself: a "yes" asks the PC to run the checked merge, which merges only if the checks pass.

Served by GitHub Pages from `main`.
