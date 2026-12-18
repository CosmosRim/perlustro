# Perlustro

English · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/menubar-dark.png">
  <img alt="Perlustro in the menu bar: CPU and GPU load, fan speeds, memory, network speed and battery" src="docs/media/menubar-light.png" width="600">
</picture>

Perlustro Pro is a system monitor for the macOS menu bar. It shows CPU and GPU load, fan speeds,
memory, network speed and battery charge there. Click an item for a card with charts of the last
ten minutes, where the power goes, and the processes using the most.

**[Download the latest version](https://github.com/CosmosRim/perlustro/releases/latest)** · macOS 14 or later, Apple silicon

## The card

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/card-en-dark.png">
  <img alt="The card for battery and energy: power flowing from the adapter to the system, its history, and the battery" src="docs/media/card-en-light.png" width="460">
</picture>

Each menu bar item opens a card. The energy flow shows how many watts come in from the adapter or
the battery and where they go: the chip, the display, connected devices and the rest. The battery
card has its health, cycle count, the adapter's rating and the charge over the day.

## Compact or detailed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/card-expand-en-dark.gif">
  <img alt="Clicking the energy flow card switches it between compact and detailed" src="docs/media/card-expand-en-light.gif" width="460">
</picture>

Click a card, or the arrow at its bottom, to switch it between compact and detailed. Detailed cards
add a third column to the energy flow, a chart with a scale, and the processes using the most.
The double arrow at the bottom expands or collapses all of them.

## Arranging the menu bar

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/guide-arrange-en-dark.gif">
  <img alt="Network is dragged next to CPU and memory, and their two cards become one" src="docs/media/guide-arrange-en-light.gif" width="640">
</picture>

Hold ⌘ and drag an item to move it anywhere in the menu bar. Items placed right next to each other
open one card together; leave a gap to keep their cards apart.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/guide-reorder-en-dark.gif">
  <img alt="A card dragged from the bottom to the top of the menu bar card" src="docs/media/guide-reorder-en-light.gif" width="640">
</picture>

Drag a card up or down to change the order. The order can also be set on the Layout page.

## The main window

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/window-energy-en-dark.png">
  <img alt="The Energy & Battery page of the main window" src="docs/media/window-energy-en-light.png" width="700">
</picture>

Every metric has a page of its own, sized to the window, with a longer list of processes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/window-cpu-en-dark.png">
  <img alt="The CPU page: frequency, temperature and load, ten minutes of usage, and the apps using the most" src="docs/media/window-cpu-en-light.png" width="700">
</picture>

The CPU, GPU, memory and network pages list the apps using the most, with each app's own processes
under it; any of them can be quit from there. The Layout page picks which items show in the menu bar
and the order of the cards, and General has the language, appearance, refresh interval and updates.

## Install

1. Download the disk image (.dmg) from the [latest release](https://github.com/CosmosRim/perlustro/releases/latest)
   and open it. In its window, drag Perlustro Pro onto the Applications folder.
2. The first time you open it, macOS may say it can't verify the developer. Open
   System Settings › Privacy & Security, click "Open Anyway" near the bottom, and confirm.
   It opens normally after that.

Perlustro checks for new versions once a day and installs them when you click Install and Restart.
Each update is signed, and the app installs only one whose signature checks out.

## Trial and activation

Pro is free for 7 days from the first launch. It is by invitation for now: enter your code under
General › License › Activate…. A code activates up to 3 Macs, and a Mac can be deactivated to free
its place.

## Languages

English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Français, Español.

## Support

support@perlustro.app
