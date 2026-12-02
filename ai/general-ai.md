# AI

Artificial Intelligence links and observations.

- [Models.dev](https://models.dev/)
  a comprehensive open-source database of AI model specifications, pricing, and features.

  Models, providers, authors (labs).

  Has JSON end-points for all the data, so it may be used to investigate best prices.

- [Rows](https://rows.com/)

2023-06-22
I thought it has AI integrated, but no, you connect with an AI API Gateway, so
I connected Open AI, but I have to pay. So I couldn't do a thorough test on
the formatting capabilities.

While it seems to have many integrations and cool stuff, I didn't find it
useful for my current tasks.

- [There's an AI for that](https://theresanaiforthat.com/)

To search for AI services.

- [v0 by @Vercel](https://v0.dev/)

Generate React code with AI. I guess it's a tunned AI, so it's worth a try.

- [Nougat](https://facebookresearch.github.io/nougat/)

An open-source OCR model that accurately scans books with heavy math/scientific notations. Ages ahead of other open OCR options.

- [HyperFrames](https://github.com/heygen-com/hyperframes)
  Write HTML. Render video. Built for agents.

## General chat AI

- [Aria](https://www.opera.com/features/aria)
  There's no link (I haven't looked for it thoroughfully) to use Aria from the web, it comes integrated with Opera Browser.

- [Devian](https://devinai.ai/)
  Claims to be "The First AI Software Engineer Cognition". An autonomous AI software engineer, you can give it not so much deep-explained request and it will take care of everything.

  **2024-03-27:** haven't used yet, but subscribed to the waiting queue. They show on its YouTube channel amazing things being done with it, but so far I couldn't testd it.

  Wait, now there's a "Try it for free" that leads to a different domain where you can see chats from other people (examples) and I think one can start a new chat too. Gonna try it later.

- [Arena](https://arena.ai/)
  Allows you to compare two models reply, head-to-head, for the same prompt. Also has a "battle" mode, that I don't know what it does.

## Premade instructions

- [Skills](https://skills.sh/)
  Reusable capabilities for AI agents. Install them with a single command to enhance your agents with access to procedural knowledge.

  I found that it promises too much or mislead you with the names of the skills, for example, `frontend-code-review` is a joke. Better use Anthropic resources which are much more accurate, and even define which model to use, using tiny ones for simpler tasks, thus reducing costs.

## Tools for AI

- [GitIngest](https://gitingest.com/)
  Turn any Git repository into a simple text digest of its codebase.
  This is useful for feeding a codebase into any LLM.

  No entendí como usarlo. Le pasás un enlace de github y te da un texto que parece ser el código concatenado y con algunas observaciones, pero no sabría como pasárselo a un LLM.

- [RTK](https://github.com/rtk-ai/rtk)
  CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies

- [CodeGraph](https://github.com/colbymchenry/codegraph)
  Pre-indexed code knowledge graph, auto syncs on code changes, for Claude
  Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes
  Agent — fewer tokens, fewer tool calls, 100% local.

  This is the one selected by gentle-ai and can be installed with it, under Community Tools/Plugins.

  **This is better for agents.**

- [CodeGraphContext](https://github.com/CodeGraphContext/CodeGraphContext)
  An MCP server plus a CLI tool that indexes local code into a graph database to provide context to AI assistants.

  Looks the same as CodeGraph, haven't tested it.

  **This is better for manual exploration, although it supports agents. Choose CodeGraph always.**
  Just did the analysis and CGC is not worth my attention, but keeping it here,
  because I probably will find it again in the future and ask myself the same
  question again.

## Application design

Not sure how to call this category or where to put it, but this is basically for SDD (Spec Driven Development) right now.

- [OpenSpec](https://openspec.dev/)

- [OpenDesign](https://github.com/nexu-io)
  The creators of several cool stuff, including OpenGame

## Compare

- [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models)
  Compares models.

## Free models

- [Awesome Free LLM APIs](https://github.com/mnfst/awesome-free-llm-apis/)
