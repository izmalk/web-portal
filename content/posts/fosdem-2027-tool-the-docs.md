---
title: "Speaking at FOSDEM 2027: Tool the Docs devroom"
date: 2026-12-08T00:00:00Z
draft: false
description: "My talk on automating tutorial testing by regenerating end-to-end tests from Markdown sources has been accepted for the Tool the Docs devroom at FOSDEM 2027."
tags: ["fosdem", "documentation", "testing", "automation"]
---

Some exciting news to share: my talk proposal, **"Turning a tutorial’s own commands into an end-to-end test"**, has been accepted for the **Tool the Docs** devroom at **FOSDEM 2027**!

It's a 30-minute talk, and I couldn't be happier to bring this topic to the open-source documentation community at FOSDEM.

<!--more-->

## Why tutorials drift out of date

Tutorials are deceptively fragile. A reader can follow every single step carefully and still get stuck because a docs edit introduced a small typo in a command, or because a new product release subtly changed a command's behaviour.

Working through a substantial walkthrough manually is slow work. Even when you already know the product well, running through something like the [Charmed Apache Kafka tutorial](https://canonical.com/data/kafka/docs/4/tutorial/) takes me around three hours or more because the cluster takes a long time to stabilise after each change. I want automated testing to catch regressions before a reader runs into them.

The trouble is that a separate test script creates a second source of truth. If you fix a failing command in the test script and forget to update the tutorial page, you get a comforting green CI run while readers still hit the broken instruction.

## A quick teaser of the talk

In the session, I'll show how I avoid that split by regenerating the end-to-end tests straight from the Markdown tutorial sources using [STAT]({{< ref "/portfolio/stat" >}}) (Spread Tutorial Automated Testing, available on [GitHub](https://github.com/izmalk/stat)).

Here is a glimpse of what I'll cover:

- **One source of truth in practice:** changing a command directly on a tutorial page and watching that edit carry through into the regenerated test automatically.
- **Hidden test controls:** using lightweight comments inside the Markdown source to tell the test what to wait for and how to verify results, without cluttering what readers see.
- **Deterministic regeneration:** setting up the extractor once (with an AI agent able to help with that initial setup), so the same tutorial source produces the same test script on every run.

When a command needs fixing, you only have to edit the tutorial itself.

If you're planning to be at FOSDEM 2027 or following the Tool the Docs devroom, I'd love to see you there and chat about docs testing and automation!
