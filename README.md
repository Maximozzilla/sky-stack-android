# NoPop Sky Stack (Android)

A family-friendly timing game for Android: a block slides back and forth
above your tower — tap to drop it, and any overhang is trimmed away. Line
blocks up perfectly to grow the tower wider again and stack all the way
from daybreak, through sunset, into the stars. **15 levels plus an endless
mode.** Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**
> AD-FREE GAMES AND APPS

NoPop games are **free and ad-free** — no ad banners, no popups in the
middle of your game, no accounts, no lives, no energy timers, and no
network needed. They work fully **offline** and never interrupt play to
sell you something. Sky Stack is part of the NoPop family of ad-free
games and apps; every NoPop title keeps this promise.

## Features

- **15 levels in 3 sky themes** (5 levels each): Daybreak, Sunset Glow and
  Starry Space. Target heights rise from 8 to 30 blocks, blocks slide
  faster, and starting widths shrink as you climb. Finish a level to
  unlock the next; locked levels are greyed out with a lock, and any
  unlocked level can be replayed at any time.
- **Stars**: ★ for reaching the target height, ★★ for keeping at least
  45% of your starting width (or landing 2 perfect drops), and ★★★ for
  keeping at least 65% of the width with 3 or more perfect drops.
  Progress, stars and best heights are saved on-device.
- **Perfect drops**: align a block within a whisker of the one below for
  a "Perfect!" — the block grows a little wider again, and chained
  perfects build a combo. Sloppy drops are trimmed and the overhang
  tumbles away, so the tower narrows until a perfect drop widens it.
- **Endless mode**: no target — just stack as tall as you can. The block
  speeds up every 5 blocks, the sky darkens into space as you climb, and
  your best height is saved.
- **Look & feel**: glossy gradient blocks, a parallax sky with drifting
  clouds and twinkling stars, a smooth camera that follows the tower up,
  a dashed target-height marker, a menu and level select with stars and
  locks, and a small dimmed corner HUD (level, height, combo) — no
  popups in the middle of the screen during play. The pause screen only
  appears when you tap pause; the results screen appears only after a
  level ends.
- **Touch-first**: tap anywhere to drop, haptic feedback, and synthesized
  sounds (the place "thock" rises in pitch with your combo) with a mute
  toggle. No zoom, no scrolling, no network.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/SkyStack-v1.0.apk`.

## Install

[⬇ Download SkyStack-v1.0.apk](https://github.com/minhasar/sky-stack-android/releases/download/v1.0/SkyStack-v1.0.apk)
on your phone and open it. Android may ask you to allow installs from your
browser once. New games and apps are added daily at
[minhasar.github.io/nopop](https://minhasar.github.io/nopop/).

NoPop by Maximozzilla.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, pick any
   unlocked level from **Levels**, or tap **Endless** for a no-target run.
2. Watch the block slide above the tower, then **tap anywhere** (or press
   Space) to drop it into place.
3. Overhanging parts are trimmed off and fall away. Perfect alignment
   grows the block slightly wider again — chain perfects for a combo.
4. Reach the target height to finish the level and earn up to ★★★.
   Miss the tower completely and the level ends — no lives lost, just
   tap **Retry**.
