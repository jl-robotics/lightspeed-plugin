# Lightspeed for Claude

Edit video, images and music in Claude with your team. Cut recordings, add captions and titles, clean up sound, and
make versions for every format. The work happens in a [Lightspeed](https://www.tolightspeed.com)
studio, a remote sandbox with a GPU, and sits on a shared board where you, your team and Claude
can edit and comment. What you make comes back as a link you can open and share.

## Install in Claude Code

```
/plugin marketplace add jl-robotics/lightspeed-plugin
/plugin install lightspeed@lightspeed
```

Then open `/mcp`, pick `lightspeed`, and sign in or create an account in your browser.

## Use

Ask for what you want:

- "Cut this recording down to a 30-second reel with captions"
- "Take out the pauses and clean up the voice"
- "Make square and vertical versions of this ad"
- "Put these three cuts on the board so my team can comment"

## What is in it

- **An MCP server**, `https://agents.tolightspeed.com/mcp`, run by Lightspeed. You sign in with
  OAuth.
- **A skill**, `lightspeed`, that tells Claude when to use Lightspeed and how to start.

The plugin has no hooks and runs no code on your computer.

## AI generation

Lightspeed is built around editing and working together, but the server this plugin connects to
also has tools that generate images, video, speech, music, sound effects and 3D models with AI
models, and the skill covers them. They cost credits.

## Data and cost

Files Claude uploads to a studio are stored on Lightspeed's servers, and anyone with a project's
link can open its files. Studio time and generative models use credits, which you manage at
[app.tolightspeed.com](https://app.tolightspeed.com/).

[Privacy](https://www.tolightspeed.com/privacy) · [Terms](https://www.tolightspeed.com/terms)

## License

The files in this repository are under the [MIT License](LICENSE). It does not cover the
Lightspeed service, its source code, or the Lightspeed name, logo and icon.
