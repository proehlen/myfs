# Myfs — Terminal File Explorer Design Document

## Overview

- The tool is called **Myfs**, executed via the command `myfs`. It is pronounced like "myths", but by someone who pronounces "th" combinations as "f"s.
- By default, Myfs opens in the current directory; optionally, a path argument can be given to open at another location.

## Layout

- Two predominant panels separated by a vertical line:
  - **Left panel:** a listing of the contents of the directory being viewed.
  - **Right panel:** a basic welcome panel with how to get help until a file is selected, at which point it shows the file contents.
    - **Preview behavior:** binary files show "binary data" plus the file size by default; developers can configure a hex viewer instead. Very large files are handled by **paging** in the preview (paging removes the need for a hard size limit).
- A full-width status bar spans both panels. The whole file path is clearly visible at all times, shown in a prominent color as the first item (far left) of the status bar.
- **Decision:** the status bar shows the path only, always in that position, for now. Additional fields (e.g., git details) may be added later, possibly via user configuration or plugins — but this is deferred, since designing for extensibility up front could get in the way of users adding their own fields. Revisit later.

### Status Bar Messages

- Messages (e.g., errors such as left-arrow at the root) appear on the **far right** of the status bar in an "error" color — red, respecting the user's terminal theme.
- Ideally the terminal beeps and the message briefly "flashes" to draw attention.
- Any subsequent input dismisses the message; if the user stops interacting entirely, it clears after 15 seconds.

## File List Ordering

- **Decision:** start with `ls`-like defaults: locale-aware alphabetical sort by name, directories interleaved (not grouped first), hidden (dot) files hidden by default. (Note: the case-insensitive ordering comes from the locale — `LANG=en_US.UTF-8` here; under `LC_ALL=C` it is byte-order.)

## Scrolling & Resize (starting defaults)

- Long lists scroll minimally — just enough to keep the selected file visible.
- Entering a directory resets the selection to the top of the list.
- On window resize, the selection is re-scrolled into view; if the window is too narrow, the right panel degrades/hides first.

## Navigation (left panel active)

- Alphanumeric keystrokes and characters that are legal in *nix file names move the selection to the first file whose name begins with that character; repeated presses cycle to subsequent matching files.
- The up and down keys also navigate through the file list.
- Enter on a directory name navigates into that directory, and the file list updates to show its contents.
- Left-arrow navigates up to the next highest folder in the path, assuming you aren't at the root.
- Right-arrow, or Enter while a directory is selected, navigates into that directory.

## Commands

- The forward slash character `/` — not legal in file names on common *nix file systems — opens a command input (not single-keypress commands); the command is then executed.
- Starting command list (non-exhaustive): `/quit`, `/help`.
- The command input shows suggested autocomplete: if you start typing `/q` and only one command starts with `q`, Enter accepts that suggestion.
- **Command input UI:** a modal overlay centered in the window, with the list of matching commands shown below the input (limited to 5–10 entries). Dismissed with Esc; Enter confirms the highlighted suggestion or the entered command. No OK/Cancel buttons. Errors (e.g., unknown command) show at the bottom right of the status bar with a bell and flash, per Status Bar Messages.

## Opening Files

- Pressing Enter on a file name that is not a directory opens it in an external tool. For example, a text file might open in an editor like vim, an image in an image editor or viewer configured by the user.
- **Decision (mechanics):** a user-configured mapping by extension/MIME type takes precedence; otherwise fall back to `xdg-open` (which works without a desktop environment, via generic MIME lookup in the XDG data dirs); if that fails, show a message in the status bar. Useful defaults where possible.
- **Decision:** Myfs suspends while the external tool runs and resumes when it exits.

## Configuration

- User configuration lives at `~/.config/myfs/config.toml` (extension/MIME → external tool mapping, hex viewer option, etc.).

## Packaging & Installation

- Follow the `~/mygit` pattern: `pyproject.toml` with the hatchling build backend, `src/` layout, and a `[project.scripts]` entry point (`myfs = "myfs.cli:main"`).
- Install with `uv tool install --editable <source dir>`, putting `myfs` on PATH (`~/.local/bin/myfs`) so code changes are reflected immediately in subsequent runs from any folder.

## Tech Stack

- **Decision:** Python + Textual (used with success in another project on this machine). Performance mitigations to apply: virtualized file list, directory reads and previews off the main thread, debounced key handling, capped preview size.
- A switch to another language (e.g., Go or Rust) will only be considered if real-world use reveals it is desirable enough to try for more speed.

## Terminal Capabilities

- Minimum terminal requirement should be very minimal indeed, unless there is a problem with that.
- Aim for best functionality and gracefully degrade based on what is available: in the best conditions, use as many colors as the terminal supports and even show embedded images in the file preview; detect capabilities at runtime and fall back accordingly.

## Open Questions

1. ~~**Command syntax:** which commands follow `/`, and how entered~~ **Resolved:** command input opened by `/`, with autocomplete; starts with `/quit`, `/help` (see Commands).
2. ~~**Help:** what "how to get help" means~~ **Resolved:** `/help` command (welcome panel should point to it).
3. ~~**Right panel preview:** binary/large file behavior~~ **Resolved:** binary → "binary data" + file size (hex viewer configurable); large files → size limit or paging (see Layout).
4. ~~**External open mechanics:** xdg-open vs configured mapping; block or suspend~~ **Resolved:** configured mapping first, `xdg-open` fallback, status-bar message on failure; Myfs suspends during external tool (see Opening Files).
5. ~~**File list ordering:** alphabetical / dirs first / hidden files / case~~ **Resolved:** `ls`-like defaults — locale-aware alphabetical, dirs interleaved, dotfiles hidden (see File List Ordering).
6. ~~**Status bar contents:** Path only, or also selection info, file count, permissions?~~ **Resolved:** path only, always far left; extensibility deferred (see Layout).
7. ~~**Edge cases:** left-arrow at root and unmatched character → status-bar message (see Status Bar Messages); scrolling/resize defaults recorded (see Scrolling & Resize)~~ **Resolved.**
8. ~~**Tech stack:** language and TUI library~~ **Resolved:** Python + Textual, with a language switch only if real use justifies it (see Tech Stack). ~~Minimum terminal requirements~~ **Resolved:** minimal, with runtime capability detection and graceful degradation (see Terminal Capabilities).
