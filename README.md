# Liquid Glass Context Menu

[![Windhawk Mod](https://img.shields.io/badge/Windhawk-liquid--glass--context--menu-a78bfa?style=flat-square&logo=windows&logoColor=white&labelColor=0d1117)](https://windhawk.net/)
[![Version](https://img.shields.io/badge/Version-1.0.0-38bdf8?style=flat-square&labelColor=0d1117)](liquid-glass-context-menu.wh.cpp)
[![Target](https://img.shields.io/badge/Target-explorer.exe-34d399?style=flat-square&labelColor=0d1117)](liquid-glass-context-menu.wh.cpp)

![Liquid Glass Context Menu Preview](https://raw.githubusercontent.com/neel0012-r/NotifyEnhanced/main/previews/Screen%20Recording%202026-12-20%20125537.gif)

Replaces classic Win32 right-click menus in `explorer.exe` with **Pure Optical Liquid Glass** or **Frosted Glass**, a **smooth refracting Liquid Glass hover pill**, **crisp DirectWrite typography**, and **Windows 11 style icons** — while leaving your Taskbar completely untouched.

## Features

- **Per-Context Glass Styles:** Use **Pure Liquid Glass** on the Desktop and **Frosted Glass** in File Explorer (both customizable) while keeping a refracting **Liquid Glass hover pill** and tactile press feedback in both modes.
- **Adaptive Black & White Contrast:** Automatically samples the live backdrop behind each menu and submenu when it opens to pick dark or light text.
- **Crisp DirectWrite Typography:** Renders smooth, normal-weight `Segoe UI` (or any custom installed font / `.ttf` / `.otf` file) with grayscale DirectWrite antialiasing.
- **Windows 11 Top Action Strip:** Quick-access bar with icons and labels for Cut, Copy, Paste, Rename, Share, and Delete (switchable between labeled, icon-only, or classic vertical list).
- **Real App & Official Fluent Icons:** Displays native 32-bit icons from Explorer and installed apps alongside official Windows Fluent / MDL2 shell icons, with smooth cascading submenus and automatic dismissal on `Alt+Tab` or focus change.
- **Zero Idle Overhead & Accessibility:** Hooks and timers run only while a context menu is open (`0%` idle CPU), and menus automatically fall back to native Windows menus when a screen reader is active.

## Notes

- **Windows 11:** Applies to classic Win32 Explorer menus (e.g. after clicking *Show more options* or when classic context menus are enabled) as well as standard Win32 popup menus inside `explorer.exe`.
- **Display Language:** Native app icons work in all languages; the top quick-action strip and Fluent shell icon matching currently rely on English display labels.
- **Backdrop:** The glass backdrop is captured once when each menu opens (static snapshot while open).

## Settings Overview

| Setting | Description |
| :--- | :--- |
| **Desktop / File Explorer Glass Style** | Pure Liquid Glass or Frosted Glass (hover pill is always Liquid Glass) |
| **Glass & Text Contrast Mode** | Auto (adaptive black/white text), Force Dark, or Force Light |
| **Liquid Refraction Strength (%)** | Optical edge ray-bending intensity (`40`–`160`) |
| **RGB Prism Dispersion** | Subtle prismatic edge split along curved edges and hover lens |
| **Icon Style** | Windows 11 Full (App + Fluent), Native App Icons Only, or Text Only |
| **Custom Font / `.ttf` / Weight** | Use any installed font or custom `.ttf`/`.otf` file with weight control |
| **Top Quick-Action Strip** | Labeled, Compact (icons only), or Off |
| **Animation Feel** | Snappy, Normal, or Fluid |

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Create a new mod in Windhawk and paste [`liquid-glass-context-menu.wh.cpp`](liquid-glass-context-menu.wh.cpp) (or install it from the Windhawk catalog once published).
3. Click **Compile Mod** and enable it.
