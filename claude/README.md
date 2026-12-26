# ORBIT for Claude

ORBIT (https://orbit-research.app) helps researchers get a paper from draft to submission. This package connects your assistant to ORBIT's connector at https://mcp.orbit-research.app/mcp and gives it a guide to ORBIT's tools, including the exact steps for tools that are used on the website.

## Install

In Claude Code (2.1.275 or later):

```
/plugin install orbit-research-app --marketplace orbit-research-app/orbit-plugin
```

In Claude, open Plugins, choose Add, then Upload plugin, and pick a zip of this folder.

Then connect ORBIT when asked: sign in on ORBIT's own page and choose Allow.

## Example prompts

- Find journals in ORBIT for my title and abstract, with their publishing fees
- Search ORBIT for papers on my topic and draft related work that cites only them
- Check my reference list with ORBIT and tell me the price before you run it

## What it sends

The titles, abstracts, search words, reference lists and files you ask it to work on go to ORBIT. Your assistant's maker handles the conversation under its own terms. The package holds no scripts, hooks or keys. One request is written out in `skills/orbit/references/file-jobs.md`: it sends the Word file you name to ORBIT and saves the finished file in your Downloads folder. Credits are spent only after you agree to the price.

## Links

- Docs: https://orbit-research.app/docs/connector/
- Privacy: https://orbit-research.app/privacy/
- Terms: https://orbit-research.app/terms/
- Support: https://orbit-research.app/contact/

The files here are under the MIT licence. The ORBIT service, name and logo are not part of it.
