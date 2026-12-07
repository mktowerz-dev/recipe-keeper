# AI Log

A record of how I used AI (Claude Code) on this project: what I asked for, what it
produced, and what I kept, changed, or caught. The rest of the story, including more
times the AI got something wrong, is in my presentation and demo video.

Template for each entry:

```
## Entry N - YYYY-MM-DD - Tool
**Prompt (exact):**
**What I used it for:**
**What the AI produced:**
**What I kept / changed / rejected, and why:**
**Did the AI get something wrong?** (yes/no - what and how I caught it)
```

---

## Entry 1 - 2026-11-16 - Claude Code

**Prompt (summary):** I shared my project instructions, my professor's announcement, and
my proposal, and asked Claude to help me get everything set up so I could start.

**What I used it for:** Getting my tools and project set up. I had never used GitHub or
built a GUI program before. My professor suggested adding a graphical interface to my
Recipe Keeper proposal.

**What the AI produced:**
- Checked my computer: Git and Visual Studio (with C++ tools) were already installed.
- Recommended Dear ImGui as the GUI library and created a starter project
  (`CMakeLists.txt`, `src/main.cpp`) that opens a window with a text box and a button.
- Created `README.md`, `.gitignore`, and this AI log, and set up a Git repository.

**What I kept / changed / rejected, and why:** I kept the setup and Dear ImGui, since it
let me build buttons, text boxes, and tabs with simple code. I changed where the project
lives after the first build failed (see below).

**Did the AI get something wrong?** The first build failed with
`error C1083: Cannot open source file: 'CMakeCXXCompilerId.cpp'`. The cause was the
project sitting in a folder with a very long path (Windows has a ~260 character path
limit). Fix: I moved the project to a short path, `C:\Users\Miguel\dev\recipe-keeper`.
