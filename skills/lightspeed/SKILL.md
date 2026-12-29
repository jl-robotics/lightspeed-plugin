---
name: lightspeed
description: Use Lightspeed whenever the person wants to make, edit, render or generate video, images, audio or 3D models, such as a reel, an ad, captions, a thumbnail, a product photo, music, a voice-over or a part to 3D print, even if they don't mention Lightspeed. Do not use it only to look at or describe a file. Lightspeed keeps work in projects, each with a studio, a remote Linux sandbox with a GPU, preloaded with ffmpeg, Blender, Chrome, tub (the video editor), CAD and a 3D-printing slicer, and transcription. Every file in one has a link that plays in a browser. Read before the first Lightspeed tool call of a task, and when Lightspeed needs signing in to.
---

# Lightspeed

## When to use it

**Use it for** making, editing, rendering or generating video, images, audio or 3D models:

- **Video:** making, cutting or captioning a video, or several versions of one
- **Images:** generating, editing or resizing an image
- **Audio:** music, a voice-over, or cleaning up a recording
- **3D:** a model or part to 3D print, sliced for the person's printer, or a 3D model to render

**Don't use it for** describing or viewing a file, or for writing text on its own (a script,
a post, a caption for a social media post).

## How it works

Lightspeed keeps work in projects. Each has a studio and a board, and the tools take its
`project_id`. A studio is an isolated Linux container on Lightspeed's servers, with a GPU and a
persistent `/workspace`, that you run shell commands in with `exec`. Every project has a `url`:
its files over HTTP, read-only, which anyone with the link can open in a browser.

Do media work in the studio, not on the person's computer. Files you upload to a studio leave
their computer, so upload only what the task needs.

## Sign in

This plugin connects to the Lightspeed MCP server, `https://agents.tolightspeed.com/mcp`. The
person signs in with their own account, in their browser; there is no key to copy.

If the Lightspeed tools (`create_project`, `list_projects`, `exec`) are missing, or a call
returns an error that starts with `Unauthorized`, ask the person to sign in: in Claude Code,
open `/mcp`, pick the `lightspeed` server and authenticate; in the Claude apps, connect
Lightspeed in the connector settings. You can't do this for them. Then call `list_projects`:
an empty list means connected.

Studio time and generative models use credits. The person adds credits and sees their usage at
https://app.tolightspeed.com/, signed in with the same account.

## Work in a project

1. To continue earlier work, call `list_projects`, then `read_board`, and read the project's
   `NOTES.md`. Otherwise call `create_project`.
2. Before anything else in the project, `exec` `cat /skills/working-in-a-studio/SKILL.md`. It
   says how to run long commands, ask before a costly job, move files in and out, give the
   person links and clean up.
3. How to use each application is in `/skills` inside the studio. Find it with
   `grep -i <words> /skills/INDEX.tsv`, then `cat` the `SKILL.md` it names before the first
   command that uses it. To make or edit a video, including one drawn in code or clips only
   cut and joined, that is tub: `/skills/tub/SKILL.md`.
