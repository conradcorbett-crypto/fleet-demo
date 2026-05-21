# Fleet Quickstart: Build Your First Agent

Welcome! This repo is a guided, 5-minute walkthrough for building your first production-ready agent in **LangSmith Fleet**.

By the end, you'll have a custom agent that builds polished, on-brand product presentations on demand — and a feel for how quickly Fleet lets you go from idea to working agent.

---

## What you'll build

A **Product Deck Builder** agent that:

- Researches LangChain products (LangGraph, Deep Agents, LangSmith, Fleet, and more)
- Produces self-contained, LangChain-branded HTML slide decks
- Uses skills for brand styling and presentation structure, plus a subagent for product research

A finished version of this agent is included under [`Product_Deck_Builder-Export/`](./Product_Deck_Builder-Export) as a reference.

---

## Prerequisites

- Access to a LangSmith Fleet workspace
- A few minutes

---

## Step 1 — Add the LangChain Docs MCP server

In the Fleet UI, go to **Settings → MCP Servers** and add the LangChain docs MCP server (if it isn't already configured).

This gives your agent up-to-date knowledge of LangChain products to draw from.

## Step 2 — Add the included skills

In the Fleet UI, add both skills from [`Product_Deck_Builder-Export/skills/`](./Product_Deck_Builder-Export/skills):

- **`langchain-brand-skill`** — official LangChain visual identity, palette, and typography
- **`presentation-builder`** — structure and rendering rules for Fleet's presentation viewer

These will be available to any agent you build in your workspace.

## Step 3 — Create the agent

In the Fleet main chat, ask the agent-builder to scaffold your new agent. Paste this prompt:

> I am a pre-sales engineer at LangChain. I frequently need to create presentations on LangChain products — LangGraph, Deep Agents, LangChain, LangSmith, LangSmith Deployments, Fleet, etc. These are typically product overviews that highlight key features. I'd like an agent that builds these presentations for me.

Fleet will design the agent, wire up the relevant skills, and propose any subagents it needs.

## Step 4 — Review the architecture

Once the agent is created, open it and review the generated architecture. It should look similar to this:

![Product Deck Builder architecture](image.png)

## Step 5 — Set the agent's identity

On the agent's settings page, set **Identity** to **User Credentials**. This lets the agent act on your behalf when calling tools.

## Step 6 — Test it

Send your new agent a prompt like:

> Build a presentation that gives an overview of Fleet, showcasing its features.

You should get back a polished, branded HTML deck ready for your next pre-sales conversation.

---

## Reference: the finished agent

The [`Product_Deck_Builder-Export/`](./Product_Deck_Builder-Export) directory contains a complete export of the finished agent, including:

- `AGENTS.md` — the agent's instructions and behavior spec
- `config.json` — model and runtime configuration
- `skills/` — brand and presentation skills
- `subagents/` — the `product_researcher` subagent
- `tools.json` — tool configuration

Use it as a reference, or import it directly into Fleet to skip the build steps above.

---

## Next steps

- Try asking the agent for decks on different products or audiences
- Adapt the skills and subagents to your own brand and content workflows
- Bring your own MCP servers and tools to extend what the agent can do

Questions or feedback? Reach out to your LangChain contact.
