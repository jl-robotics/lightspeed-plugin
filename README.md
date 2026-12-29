# Lightspeed for Claude

Make and edit video, images, audio and 3D models from Claude. The work happens in a
[Lightspeed](https://www.tolightspeed.com) studio, a remote sandbox with a GPU, and what you
make comes back as a link you can open and share.

## Install in Claude Code

```
/plugin marketplace add jl-robotics/lightspeed-plugin
/plugin install lightspeed@lightspeed
```

Then open `/mcp`, pick `lightspeed`, and sign in or create an account in your browser.

## Use

Ask for what you want:

- "Cut this recording down to a 30-second reel with captions"
- "Generate a product photo of this mug on a wooden table"
- "Make a voice-over for this script and put music under it"
- "Design a wall bracket for a 25 mm pipe that I can 3D print"

## What is in it

- **An MCP server**, `https://agents.tolightspeed.com/mcp`, run by Lightspeed. You sign in with
  OAuth.
- **A skill**, `lightspeed`, that tells Claude when to use Lightspeed and how to start.

The plugin has no hooks and runs no code on your computer.

## Data and cost

Files Claude uploads to a studio are stored on Lightspeed's servers, and anyone with a project's
link can open its files. Studio time and generative models use credits, which you manage at
[app.tolightspeed.com](https://app.tolightspeed.com/).

[Privacy](https://www.tolightspeed.com/privacy) · [Terms](https://www.tolightspeed.com/terms)

## License

The files in this repository are under the [MIT License](LICENSE). It does not cover the
Lightspeed service, its source code, or the Lightspeed name, logo and icon.
