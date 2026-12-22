<h1 align="center">Scrapybara - Cloud Browser Automation Agent Runner on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6366f1?style=flat" alt="Release 2026"></p>
​
<p align="center"><i>Scrapybara, browser automation, AI agents, virtual desktops, Windows automation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Scrapybara on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://deployteampixel93.github.io/scrapybara/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

An automation engineer at a small e-commerce operations team, using Scrapybara for about fourteen months to run AI agents against supplier portals and internal dashboards, mostly overnight batch work and weekly price checks.

## Opening question

> Q: What does a normal working day with Scrapybara actually look like for you?

Most mornings start with a quick review of the agent runs that finished overnight. I open the instance log, scan for failed steps, and replay any run that dropped out mid-task. The replay view is the part I lean on most, since watching an agent redo its steps on the virtual desktop tells me far more than a stack trace ever did.
​
## On the workflow

> Q: How do you start a new project or task in Scrapybara?

I usually begin by spinning up a fresh instance from the dashboard and picking a base desktop image. Then I write the task prompt in the agent console, attach any credentials through the secrets vault, and do a dry run with step-by-step confirmation turned on. That confirmation mode has saved me from a few embarrassing clicks.

> Q: What does the middle of a session look like, when things get messy?

Mid-session is mostly babysitting. If an agent stalls on a login wall or a cookie banner, I take over the live desktop stream, fix the page state by hand, and hand control back to the agent. The session recording is useful here because I can scrub back and see exactly which element confused it.

> Q: How do you finish and deliver the results?

At the end I pull outputs from the instance's file browser, usually CSVs or screenshots the agent saved along the way. For recurring jobs I save the whole run as a reusable task template with the same schedule, so delivery is just a matter of checking the output folder the next morning.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Live view | worth watching during the first week |
| Step confirmation | best kept on for new tasks |
| Parallel instances | overrated until your prompts are stable |
| Session recordings | worth learning early |
| Scheduled runs | best kept at defaults |

## Closing question

> Q: What would you tell someone starting with Scrapybara today?

Turn on step confirmation from day one and leave it on until your prompts stop surprising you. It slows the first few runs down, but you learn what the agent actually does instead of what you assumed it would do, and that gap is where most early failures hide.

## Notes

Scrapybara is a product of its respective vendor, and all trademarks belong to their owners. Interface details and behavior may differ between releases, so check the official documentation for the version you are running.

<!-- m:4ab4de5b2d -->

