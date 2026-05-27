# Edit Premiere Pro with Claude — Setup Guide

This guide gets you a working setup where **Claude Code can directly drive Adobe Premiere Pro** — cutting silences, removing mistakes, applying effects, building sequences, and more, all from a chat prompt.

It works by connecting Claude Code to Premiere through an open-source **MCP server** + a small **CEP panel** that runs inside Premiere. Once it's wired up, you just talk to Claude and it edits your timeline.

> ⏱️ **Time to set up:** ~20–30 minutes
> 💻 **Works on:** macOS and Windows
> 💵 **Cost:** Free (you need a Claude account for Claude Code)

---

## How it works (the 30-second version)

```
You (chat)  ⇄  Claude Code  ⇄  MCP server  ⇄  shared temp folder  ⇄  CEP panel in Premiere  ⇄  your timeline
```

- The **MCP server** translates Claude's requests into editing commands.
- Those commands are dropped as small files into a **shared temp folder**.
- A **CEP panel** running inside Premiere reads those files, performs the edit, and writes the result back.

The single most common reason setups fail is the temp folder not matching on both sides — there's a whole step on that below. Don't skip it.

---

## Prerequisites

Before you start, make sure you have:

1. **Adobe Premiere Pro** (the regular release build — **not** the Beta build).
   - The Beta build may have dropped CEP support, which this depends on. Use the standard version.
2. **Node.js** (v18 or newer) — download from [nodejs.org](https://nodejs.org).
3. **Git** — download from [git-scm.com](https://git-scm.com).
4. **Claude Code** — Anthropic's CLI. Install instructions: [claude.com/claude-code](https://claude.com/claude-code).
5. A terminal you're comfortable with (Terminal on macOS, PowerShell on Windows).

> 🧠 You don't need to be a developer. If you can copy/paste commands into a terminal, you can do this.

---

## Step 1 — Get the MCP server

Open a terminal, navigate to wherever you keep your projects, and clone the server:

```bash
git clone https://github.com/leancoderkavy/premiere-pro-mcp.git
cd premiere-pro-mcp
```

Then install dependencies and build it:

```bash
npm install
npm run build
```

This creates the runnable server at `premiere-pro-mcp/dist/index.js`. Keep this folder where it is — you'll point Claude at it shortly.

---

## Step 2 — Install the CEP panel into Premiere

The CEP panel is the piece that lives *inside* Premiere. From the same `premiere-pro-mcp` folder, run:

```bash
npm run install-cep
```

This installs (symlinks) the panel into Premiere's extensions folder:

- **macOS:** `~/Library/Application Support/Adobe/CEP/extensions/MCPBridgeCEP`
- **Windows:** `%APPDATA%\Adobe\CEP\extensions\MCPBridgeCEP`

---

## Step 3 — Allow the unsigned panel to load

Because this panel isn't signed through Adobe's store, you have to enable "debug mode" so Premiere will load it. This is a one-time setting.

### macOS

Run these commands (they cover several Premiere versions):

```bash
for v in 8 9 10 11 12 13 14; do
  defaults write com.adobe.CSXS.$v PlayerDebugMode 1
done
```

### Windows

Open the Registry Editor (`regedit`) and for each key below, add a **String value** named `PlayerDebugMode` set to `1`:

```
HKEY_CURRENT_USER\Software\Adobe\CSXS.8
HKEY_CURRENT_USER\Software\Adobe\CSXS.9
HKEY_CURRENT_USER\Software\Adobe\CSXS.10
HKEY_CURRENT_USER\Software\Adobe\CSXS.11
HKEY_CURRENT_USER\Software\Adobe\CSXS.12
HKEY_CURRENT_USER\Software\Adobe\CSXS.13
HKEY_CURRENT_USER\Software\Adobe\CSXS.14
```

(You only strictly need the version matching your Premiere install, but setting them all is harmless and saves guessing.)

**Restart Premiere Pro** after this step.

---

## Step 4 — Register the MCP server with Claude Code

Tell Claude Code about the server. Run this from inside the `premiere-pro-mcp` folder (adjust the path to `dist/index.js` if needed):

```bash
claude mcp add premiere-pro \
  --env PREMIERE_TEMP_DIR=/tmp/premiere-mcp-bridge \
  -- node ./premiere-pro-mcp/dist/index.js
```

On **Windows**, use a temp path like `C:\Temp\premiere-mcp-bridge` instead of `/tmp/premiere-mcp-bridge`, and make sure that folder exists.

> ⚠️ **MCP tools only load when a Claude Code session starts.** After registering, **fully restart your Claude Code session** — opening the `/mcp` menu is not enough.

---

## Step 5 — Open the panel and FIX THE TEMP FOLDER ⚠️

**This is the #1 thing people get wrong.** Read it carefully.

1. In Premiere, open the panel: **Window → Extensions → MCP Bridge**.
2. The panel has a **Temp Directory** field. By default it points at the system temp folder (on macOS that's a hidden `/var/folders/.../T/...` path, **not** `/tmp`).
3. **The temp folder in the panel MUST exactly match the `PREMIERE_TEMP_DIR` you set in Step 4.**
   - Type `/tmp/premiere-mcp-bridge` into the field (or your Windows path, e.g. `C:\Temp\premiere-mcp-bridge`).
4. Click **Save Config**.
5. Click **Stop Bridge**, then **Start Bridge**.

When it's right, the panel's status line reads:

```
Running — polling /tmp/premiere-mcp-bridge
```

### Why this matters

If the two sides point at different folders, the panel will say **"Running"** but never actually respond. Claude's commands pile up unread in one folder while the panel watches a different one. Everything *looks* fine but nothing happens. If your edits silently do nothing, **this is almost always the cause** — come back and recheck this step.

---

## Step 6 — Verify the connection

1. Make sure Premiere is **open with a project and a sequence loaded** (the timeline tools need something to act on).
2. Start a fresh Claude Code session in your editing project folder.
3. Ask Claude something simple, like:

   > *"Are you connected to Premiere Pro? What's in my timeline?"*

If it reports your Premiere version, project name, and timeline contents — **you're done.** 🎉

If it times out, see Troubleshooting below.

---

## Using it — example prompts

Once connected, you just describe what you want. Some ideas:

- *"Cut out all the silences in this video."*
- *"Remove the long pauses but leave anything over 20 seconds alone."*
- *"Add a cross dissolve between every clip on V1."*
- *"What clips are on my timeline and how long is each?"*
- *"Apply a Lumetri color preset to the selected clip."*
- *"Find all the gaps on the timeline and close them."*

Claude will tell you what it's about to do. For anything aggressive (like removing 70% of a video as silence), it's worth letting it show you the plan first — and remember **Cmd+Z / Ctrl+Z in Premiere undoes its edits** just like your own.

> 💡 **Tip:** Always work on a copy of your project, or duplicate your sequence before big automated edits, until you trust the workflow.

---

## Troubleshooting

| Symptom | Likely cause & fix |
|---|---|
| Claude says it can't reach Premiere / times out | Premiere isn't open, no project/sequence loaded, or the panel's bridge isn't started. Open the panel and click **Start Bridge**. |
| Panel says **"Running"** but edits do nothing | **Temp folder mismatch (Step 5).** Make the panel's Temp Directory exactly match `PREMIERE_TEMP_DIR`, Save Config, Stop + Start Bridge. |
| `Window → Extensions` has no **MCP Bridge** entry | Panel didn't install, or debug mode isn't set. Re-run `npm run install-cep`, redo Step 3, and **restart Premiere**. |
| Claude doesn't show any Premiere tools at all | You didn't restart the Claude Code session after registering the server (Step 4). Quit and reopen the session. |
| Worked before, broke after a Premiere update | Re-check that you're on the **release build, not Beta**, and that debug mode survived the update (redo Step 3). |

---

## Good to know

- **CEP is being phased out by Adobe.** This works great today on current release builds, but a future Premiere version may require a different approach. Stick to the standard (non-Beta) build for now.
- The server exposes **hundreds of editing tools** — cutting, effects, transitions, color, audio levels, markers, exporting, and more. If you can describe an edit, there's a good chance Claude can do it.
- Everything runs **locally on your machine**. Your footage isn't uploaded anywhere by this setup.

---

## Quick checklist

- [ ] Node.js + Git + Claude Code installed
- [ ] Using the **release** build of Premiere (not Beta)
- [ ] `git clone` + `npm install` + `npm run build`
- [ ] `npm run install-cep`
- [ ] Debug mode enabled (Step 3) + Premiere restarted
- [ ] MCP server registered with Claude Code + session restarted
- [ ] **Panel Temp Directory matches `PREMIERE_TEMP_DIR`** + bridge started
- [ ] Project + sequence open in Premiere
- [ ] "Are you connected to Premiere?" returns your project info

You're set. Happy (much faster) editing. ✂️

---

## Prompts Aidan Used In The Video

Here are five genuinely cool things you can do with the Premiere ⇄ Claude connection — all things we either just did or that the 260+ tools support directly:

  1. Silence + dead-air removal (we just did this)
  Point Claude at a screen recording or talking-head and it'll detect silences via the actual audio waveform, ripple-cut them out, and even clean up the frame/sample-rounding
  gaps afterward.

  - "Cut all the silences over 0.7s, but trim long pauses to half a second instead of removing them."

  2. Auto social-media reframing
  Turn one 16:9 (or your ultrawide 3840×1080) edit into vertical 9:16 for Reels/Shorts/TikTok with subject tracking, without re-editing.

   - "Auto-reframe this sequence to 9:16 and keep me centered."

  3. Scene-detection assembly of raw footage
  Drop in a long unbroken clip and have Claude run scene-edit detection, split it into individual shots, and lay them out as a rough cut — a huge head start on montages or B-roll.

  - "Run scene detection on this clip, cut it at every scene, and build a sequence from the pieces."

  4. Batch operations across the whole timeline
  The boring stuff that eats your evening: add transitions between every clip, normalize audio levels, apply the same Lumetri/LUT look to a whole track, color-label or rename
  clips in bulk.

  - "Add a cross dissolve between every clip on V1 and bring all dialogue to around -16 LUFS."

  5. Transcript-driven editing (the retake remover)
  Claude can transcribe your audio, map words back to the timeline, find where you repeated yourself, and cut to the best take — or build a caption track from the same transcript.

  - "Transcribe the timeline, remove my flubbed retakes keeping the last take, then generate a caption track."

  Bonus that makes all of these safer: because it's just talking to Premiere, every edit is a normal Cmd+Z away, and you can ask Claude to "duplicate the sequence first" before any aggressive pass.
