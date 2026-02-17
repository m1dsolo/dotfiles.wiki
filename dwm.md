## Table of Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Shortcuts](#shortcuts)
    - [Quick Reference](#quick-reference)
    - [Launchers](#launchers)
    - [Window Management](#window-management)
    - [Tags (Workspaces)](#tags-workspaces)
    - [Multi-Monitor](#multi-monitor)
    - [Screenshots & Recording](#screenshots--recording)
    - [Volume](#volume)
    - [System](#system)
    - [Mouse Controls](#mouse-controls)

## Introduction

See more in [dwm website](https://dwm.suckless.org/) .

Currently using version 6.5 with patches:
1. [hide vacant tags](https://dwm.suckless.org/patches/hide_vacant_tags/)
2. [actualfullscreen](https://dwm.suckless.org/patches/actualfullscreen/)
3. [scratchpads](https://dwm.suckless.org/patches/scratchpads/)
4. [fullgaps](https://dwm.suckless.org/patches/fullgaps/)
5. [barpadding](https://dwm.suckless.org/patches/barpadding/)
6. [alpha.fixboarders](https://dwm.suckless.org/patches/alpha/)
7. [swallow](https://dwm.suckless.org/patches/swallow/)
8. [statuscmd](https://dwm.suckless.org/patches/statuscmd/)

## Installation

```bash
cd ./.local/src/dwm
sudo make clean install
```

## Shortcuts

A quick reference guide for DWM window manager shortcuts.

### Quick Reference

| Shortcut | Action |
|----------|--------|
| `Win + d` | Open dmenu (app launcher) |
| `Win + Return` | Open terminal |
| `Win + ?` | Show this help |

### Launchers

| Shortcut | Action |
|----------|--------|
| `Win + d` | Open dmenu (application launcher) |
| `Win + Return` | Open terminal (`st`) |
| `Win + Shift + Return` | Toggle floating terminal (`spterm`) |
| `Win + '` | Open markdown notes |
| `Win + p` | Open power menu |
| `Win + w` | Open browser |
| `Win + v` | Open vpn client |
| `Win + Shift + w` | Open network manager (`nmtui`) |
| `Win + m` | Open music player (`ncmpcpp`) |

### Window Management

| Shortcut | Action |
|----------|--------|
| `Win + j` | Focus next window |
| `Win + k` | Focus previous window |
| `Win + f` | Toggle fullscreen |
| `Win + space` | Zoom/focus current window |
| `Win + Tab` | View previous tag |
| `Win + q` | Close focused window |
| `Win + Shift + f` | Toggle floating mode |
| `Win + b` | Toggle statusbar |

### Tags (Workspaces)

DWM provides 9 tags (workspaces).

| Shortcut | Action |
|----------|--------|
| `Win + [1-9]` | Switch to tag [1-9] |
| `Win + Shift + [1-9]` | Move window to tag [1-9] |

### Multi-Monitor

| Shortcut | Action |
|----------|--------|
| `Win + ,` | Focus left monitor |
| `Win + .` | Focus right monitor |
| `Win + Shift + ,` | Move window to left monitor |
| `Win + Shift + .` | Move window to right monitor |
| `Win + \` | Open monitor selector (`dm-monitor`) |

### Screenshots & Recording

| Shortcut | Action |
|----------|--------|
| `Print` | Take screenshot |
| `Win + Shift + a` | Interactive screenshot |
| `Win + a` | Toggle recording |

### Volume

| Key | Shortcut | Action |
|----------|----------|--------|
| `Volume Up` | `Win + -` | Decrease volume |
| `Volume Down` | `Win + =` | Increase volume |
| `Mute` | `Win + Shift + m` | Toggle mute |
| `Prev` | | Previous track (`mpc prev`) |
| `Next` | | Next track (`mpc next`) |
| `Play/Pause` | | Play/Pause (`mpc pause`) |

### System

| Shortcut | Action |
|----------|--------|
| `Win + Shift + q` | Quit DWM |

### Mouse Controls

| Click Area | Button | Action |
|------------|--------|--------|
| Window | Left + Drag | Move window |
| Tag Bar | Left | View tag |
| Tag Bar | Win + Left | Move window to tag [1-9] |

