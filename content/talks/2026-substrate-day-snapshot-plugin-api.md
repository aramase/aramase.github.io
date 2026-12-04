---
title: "Pause Here, Resume Anywhere: Inside Substrate's Snapshot Plugin API"
date: 2026-11-09
venue: "Agent Substrate Day 2026"
location: "Salt Lake City"
recording: "https://youtu.be/hYp9I8ytBUk"
image: "https://img.youtube.com/vi/hYp9I8ytBUk/maxresdefault.jpg"
year: 2026
tags: ["kubernetes", "agent-substrate", "snapshots", "storage"]
---

Agent Substrate lets you swap out where snapshots are stored through the objectstoresnapshot/v1 gRPC plugin API, which splits node and control providers in the spirit of CSI. In this talk I walk through the contract a plugin has to honor: the manifest is written last and acts as the commit marker, RPCs are idempotent, partial uploads get cleaned up, errors say whether a retry is safe, and plugin authorization stops a node from restoring another agent's snapshot. To prove the API is really pluggable, I show a plugin the project doesn't ship, running out of tree, that suspends an agent on one node and resumes it on another. I also cover what writing that plugin exposed in the API and close with a checklist for the next plugin author.
