---
name: brothers-in-arms
description: Use before you share a pull or merge request link or call it ready to merge.
---

Use GPT 6.2 Sol through Codex with medium effort. When Codex is out of quota, use Grok 4.7 with high effort instead, and stay on Grok 4.7 for the rest of the review loop. Never use a Claude model as the reviewer.

Because Codex can hang on an empty 5h quota instead of failing fast, start the Codex reviewer with a short initial wait (`mode: "wait"`, `timeoutMs: 45000`). If that wait times out, read the child thread's activity once: when it has started working (left `starting` and emitted reasoning, tool calls or messages), let it finish asynchronously without polling; when it is still `starting`, has no activity beyond the prompt, or is stuck retrying a rate limit, cancel it and switch to Grok 4.7.

The first review covers the whole PR, and later ones only the new commits plus the findings you declined and why. Skip a review when the new commits were dictated by the user or don't change behavior, and say so.

Ask for problems that can realistically happen given how the code is called and deployed, each with a concrete failure scenario, for breaks of the instruction files with the rule named, and for code, tests or guards the change doesn't need. Pass the AGENTS.md and CLAUDE.md paths, since a reviewer from another provider won't load them, and the screenshots for visual changes.

Treat each confirmed bug as a class of mistake, so look for siblings on the paths the intended change exercises, cover the class with a test and recheck the paths the fix touches. Prefer the smallest fix, ideally one that deletes or narrows code. Fix every break the change causes, including in other consumers, and tell the user about real problems it didn't cause in your report instead of fixing them. Loop until you both agree it's ready, where a timeout or an empty reply isn't agreement, and bring a disagreement or anything open after three rounds to the user. A substantial change the user asks for resets the count.

Share the link only after that agreement, with a short note on what the review changed.
