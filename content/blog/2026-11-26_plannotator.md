+++
title = "Plannotator: a convenient way to collaborate with an AI agent"
date = 2026-11-26
slug = "plannotator"
description = "Trying Plannotator: visual feedback on plans, documents, and code, sent directly to an AI agent."
[taxonomies]
tags = ["ai", "productivity", "tools", "development"]
+++

I tried [Plannotator](https://github.com/backnotprop/plannotator), and it is really convenient. It is a tool for reviewing plans, documents, and code that connects visual annotations to an AI agent's workflow. You open the material in your browser, mark the relevant passages, and send your feedback back to the agent.

This kind of interaction is often missing when working with AI. The agent has prepared a long plan, you agree with most of it, but you want to change a few specific points. In chat, you have to quote passages and explain exactly where each comment belongs. Plannotator lets you leave a comment right where the question comes up.

I used to do this in Zed: open a text file, add comments, and send them to the agent in the current session. With Plannotator, you can not only annotate specific parts of a document but also ask clarifying questions in a separate chat—for example, to explain an unfamiliar term or concept.

The agent replies in a small chat alongside the document without cluttering the main session's context. This is especially useful when working with specifications and project documentation. The same goes for diagrams: you can select an element and ask the agent to refine it or explain how it works.

<!-- more -->

## Not just another chat

The idea is simple: discuss the result right next to the result itself.

Instead of writing, "The second point in section three needs changing, and you misunderstood the requirement here," you can highlight the relevant passage and leave a comment on it. The comments go back to the agent, which continues working with your feedback in mind.

For me, that is the value of this tool: there is no need to turn my thoughts into another long prompt just to explain **exactly where a change is needed**.

## More than plans

The name suggests working with plans, but the tool goes further. According to the [project documentation](https://github.com/backnotprop/plannotator#readme), Plannotator lets you:

- annotate plans, specifications, and Markdown documents;
- review local changes and pull requests;
- leave feedback on HTML mockups and locally running web applications;
- send the collected feedback to an AI agent.

It integrates with several agent tools, including Claude Code, Codex, Kiro, and Pi. You do not have to switch your entire development environment just to use this approach to review.

## Faster generation does not replace discussion

AI makes writing code faster, but you still have to check whether it understood the task. A detailed plan can look convincing while solving a slightly different problem. The earlier you catch that, the less work you need to redo later.

That is why I am interested in tools not just for generation but also for meaningful interaction with agents: looking at the result, understanding it, pointing out a questionable part, and sending it back for revision. That is the part of the process Plannotator addresses.

My first impression: a handy tool. If you regularly read agents' plans and find yourself endlessly copying quotes back into chat, it is worth trying.
