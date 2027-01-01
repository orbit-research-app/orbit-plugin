<p align="center">
  <a href="https://orbit-research.app"><img src="assets/banner.png" alt="ORBIT: research tools for your AI assistant" width="100%"></a>
</p>

<p align="center">
  <a href="https://orbit-research.app">Website</a> ·
  <a href="https://orbit-research.app/docs/connector/">Docs</a> ·
  <a href="https://orbit-research.app/docs/connector/prompts/">Example prompts</a> ·
  <a href="https://orbit-research.app/contact/">Support</a>
</p>

# ORBIT for AI assistants

ORBIT helps researchers get a paper from draft to submission. With this plugin, your AI assistant can search papers and datasets, match your paper to journals, check a reference list for retractions and wrong DOIs, and format a Word file to a journal template.

It works in Claude, Claude Code, Cursor and Antigravity, and in any app that takes a remote MCP server.

## What is inside

- **The connector:** ORBIT's MCP server at `https://mcp.orbit-research.app/mcp`, with 17 tools. You sign in on ORBIT's own page, and you can disconnect at any time.
- **The guide:** a plain-text skill that tells your assistant which tool to use, what it costs, when to ask you first and how to check what comes back.

No scripts, no hooks, no keys. One request is written out in the guide: it sends the Word file you name to ORBIT and saves the finished file in your Downloads folder.

## Install

**Claude Code, connector and guide**

```
/plugin marketplace add orbit-research-app/orbit-plugin
/plugin install orbit-research-app@orbit
```

**Claude**

1. Open claude.ai/directory, search for ORBIT Papers and add ORBIT. Sign in on ORBIT's own page and choose Allow.
2. If you cannot see it there, open Connectors in Claude's settings, choose Add, then Add custom connector, paste the address and press Connect.

```
https://mcp.orbit-research.app/mcp
```

**Claude Code, connector only**

1. Run this once. Then type /mcp in Claude Code, pick orbit and sign in. Sign in on ORBIT's own page and choose Allow.

```
claude mcp add --transport http --scope user orbit https://mcp.orbit-research.app/mcp
```

**Codex**

1. Run both lines, one after the other. Sign in on ORBIT's own page and choose Allow.

```
codex mcp add orbit --url https://mcp.orbit-research.app/mcp
codex mcp login orbit
```

**Cursor**

1. Put this in the file .cursor/mcp.json in your home folder. Then open Customize in Cursor, find orbit and sign in. Sign in on ORBIT's own page and choose Allow.

```
{ "mcpServers": { "orbit": { "url": "https://mcp.orbit-research.app/mcp" } } }
```

**Antigravity**

1. Open Plugins, then Installed. Under MCP Servers press the plus button, add a custom server and paste the address. Then press Authenticate.
2. Sign in on ORBIT's own page and choose Allow. Antigravity then shows a code: copy the code back into Antigravity within 3 minutes.

```
https://mcp.orbit-research.app/mcp
```

More apps and help with sign-in: [the docs](https://orbit-research.app/docs/connector/).

## Tools

### Papers and topics

| Tool | Ask your assistant | Cost |
|---|---|---|
| **Search papers** | Search ORBIT for papers since 2022 on federated learning in hospitals that are free to read. | 1 monthly search |
| **Papers linked to a paper** | Which papers cite the second result? Use ORBIT. | Free |
| **Find growing research topics** | Use ORBIT to find growing research topics in skin cancer detection. | 1 monthly search |
| **Save papers to the Library** | Save the first three papers to my ORBIT Library. | Starter and Ultra |

### Journals and conferences

| Tool | Ask your assistant | Cost |
|---|---|---|
| **Match journals to a paper** | Find journals in ORBIT for this title and abstract. Only ones that are free to publish in. | 1 monthly search |
| **Look up a journal** | Look up PLOS ONE in ORBIT. What does it charge, and is it in DOAJ? | Free |
| **Journal history** | Show the history of that journal in ORBIT: papers a year, fees and retractions. | Free |
| **Conference deadlines** | Which NLP conference deadlines are in the next 60 days? Use ORBIT. | Free |

### Datasets

| Tool | Ask your assistant | Cost |
|---|---|---|
| **Search datasets** | Find open datasets on urban flood sensors with ORBIT, and tell me each licence. | 1 monthly search |
| **Dataset details** | What does the licence of that dataset let me do? Check it in ORBIT. | Free |
| **Where to deposit data** | Where can I deposit biology data and get a DOI? Ask ORBIT. | Free |

### Paid jobs

| Tool | Ask your assistant | Cost |
|---|---|---|
| **Price of a paid job** | What would it cost to check my references in ORBIT? | Free |
| **Check a reference list** | Check this reference list with ORBIT. Tell me the price first. | 1 credit |
| **List journal templates** | Which journal templates does ORBIT have? | Free |
| **Format a paper or make slides** | Format paper.docx to the IEEE template with ORBIT. Tell me the price first. | 1 credit |

### Your account and the website

| Tool | Ask your assistant | Cost |
|---|---|---|
| **Plan and credits** | How many ORBIT credits do I have left? | Free |
| **Open a tool on ORBIT** | Open ORBIT's Readiness Check for me. | Free |

An account is free. ORBIT tells you the price of a paid job, and nothing is spent until you agree.

## Your data

Titles, abstracts, search words, reference lists and files you ask it to work on go to ORBIT. Your assistant's maker handles the conversation under its own terms. The connector cannot change your account, see your saved AI keys or delete anything. Read the [privacy policy](https://orbit-research.app/privacy/).

## Other AI models

The connector's tools look things up in scholarly databases or follow fixed rules, and use no AI model. Some tools on ORBIT's website do: another AI model writes the result in Submission Letters, narrated slides, diagrams from text, the Smart Reviewer, the Research Gap Finder, posters shortened by AI, and the ranking and summaries in literature and topic search. That model runs on your own key, at the company you chose on your ORBIT profile: OpenAI, Anthropic, Groq or OpenRouter. Reading a journal's guidelines from a link or a PDF uses a model at Groq or OpenRouter, on ORBIT's account.

## Folders

| Folder | For |
|---|---|
| `claude/` | Claude and Claude Code |
| `cursor/` | Cursor |
| `antigravity/` | Google Antigravity |

These files are generated from ORBIT's own guide, so please report a mistake instead of sending a pull request: [hello@mail.orbit-research.app](mailto:hello@mail.orbit-research.app).

## Licence

The files here are under the MIT licence. The ORBIT service, name and logo are not part of it. Made by [Aditya Singh](https://github.com/adisingh-cs).
