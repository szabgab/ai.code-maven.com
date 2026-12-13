---
title: "Turning on the lights in dark factories"
timestamp: 2026-12-13T09:30:01
author:
published: true
description:
tags:
---


Coding agents now write code faster than people can review it. Green tests and an approving AI reviewer don't tell you what the system actually did. A cache that silently stops being used still passes every check. This talk follows one real example. It shows how Blackbox, the open-source system-testing framework that Omer Morad and Codo built, turns runtime behavior into evidence you can review. Each test gets a fresh sandbox from Testcontainers and Docker Compose, written as plain Playwright tests. OpenTelemetry traces show which components were really called. A short contract states what must happen. System tests used to be slow and expensive to set up, and now they're cheap enough to run on every change. That changes what code review means once agents write the code.

## Bio

[Doron Tsur](https://www.linkedin.com/in/doron-tsur/) is a System Architect and Partner at Codo, an engineering consultancy in Tel Aviv. He has spent 15 years building large-scale search, data pipelines, event-driven systems and the infrastructure as code beneath them. He has worked at Wix, Bit, Tikal, Cloudinary, HoneyBook (where he led the AI task force), Astrix Security and Dazl. He spoke at NodeTLV 2025 about real integration tests with Testcontainers, and he founded Kraft Dev, a community about engineering craft in the age of AI agents.


<a class="button is-primary" href="https://luma.com/gqdhe5d7">register</a>

## Short

Agents write more code than people can review, and green checks don't prove the system did the right thing. With Blackbox, Testcontainers and OpenTelemetry, system tests become cheap, and you review evidence of what ran instead of every line an agent generated.

## Bio

[Doron Tsur](https://www.linkedin.com/in/doron-tsur/) is a System Architect and Partner at Codo and the founder of Kraft Dev. He has spent 15 years building platforms, search and distributed systems, at Wix, Cloudinary, HoneyBook and others, and now works on keeping confidence in systems when agents write the code.

