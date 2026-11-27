---
title: Bit Depth
description: >-
  A music visualiser for the Apple TV that draws whatever’s playing in the style of the games consoles I grew up with, starting with the PlayStation’s Sound Scope.
date: '2026-11-27'
hidden: true
tags:
  - Making things
---

Did anyone else put an audio CD in their original PlayStation and just… watch it? Not play a game, just sit there watching the Sound Scope, the CD player’s built-in visualiser, wobbling its Gouraud-shaded shapes around every time the kick drum hit. [Your own memory here: where the PlayStation lived, which CD was in it.]

So for the last few weeks I’ve been building something to scratch that itch. It’s called **Bit Depth** and it’s a music visualiser for the Apple TV that draws whatever’s playing in the room in the style of successive console eras.

[Screenshot or short clip of Polygon ’97 here.]

The name is pretty much the whole pitch. Every console generation had hard limits (how many colours, how many pixels, how often it could redraw the screen) and those limits are why games from each era *look* like their era. Bit Depth plays your music back by one generation’s rules at a time. *Polygon ’97* is the PlayStation one: 15-bit colour, a 320×180 picture scaled up with scanlines, 30 updates a second, borrowing techniques (not assets!) from the Sound Scope. *Parallax ’92* is the 16-bit era, with the Mega Drive’s colour rules and a healthy dose of Amiga demo scene. *HighDef ’06*, the PS2 to Xbox 360 years with MilkDrop-style effects, is still in progress.

The music drives everything. Hits jolt the patterns, the sections of a song (verse, build, drop) choose what’s on screen, and a flash limiter keeps it all safe to watch.

The rule I set myself on day one was that it shouldn’t need any special hardware. Plenty of people already have a WLED box, a cheap little ESP32 LED controller running open source firmware, and with its AudioReactive add-on it listens to the room and broadcasts a summary of the sound (volume, a beat flag and 16 frequency bands) about 45 times a second. That’s a lovely tiny stream of data to visualise from, but it had to work with *anyone’s* box as it comes, not just mine. No custom firmware, as few setting changes as possible, and every box treated as an unknown. The app finds the box on the network by itself and, if you say yes, switches its audio sync on. No typing IP addresses with a Siri Remote, which nobody deserves. No WLED box? There’s a companion iPhone app, Bit Depth Mic, that does the listening instead.

A few things caught me out along the way…

Wi-Fi is properly bursty in a way I’d never noticed. The box sends a packet every 24ms or so, nice and evenly, but over Wi-Fi they turn up in clumps of about nine, five or so times a second, with the odd gap of nearly a second (I think the access point is holding multicast traffic back for its beacons). Plug the Apple TV into Ethernet and they arrive one at a time, exactly as sent. You can’t ask people to reconfigure their router for a visualiser, so the app smooths it out itself, at the cost of a bit of latency on Wi-Fi. I’m still tuning that one.

Every box hears differently too. On mine the mids clip at full scale whilst the top bands read zero in every single packet. Rather than change people’s settings, the app reads them and adapts, and there’s an optional *Tune my box* screen that plays test sounds, measures what the box actually hears and offers to fix things (with a way to put them back).

And honesty beats faking it. Early on, with no sound coming in, the app played a made-up demo track so the screen was never boring. I took that out. Now it rests at a gentle pace and tells you why. A visualiser that pretends to hear music it can’t hear is worse than one that admits it, I think.

Most of the hard thinking happened in a little web test bed on my Mac before anything was ported to Swift for the Apple TV, and I’ve written down every significant decision along the way, with the reasons and the alternatives I turned down. There are 76 of them now. Sounds like bureaucracy for a hobby project, I know, but it means I’ve rarely argued with myself about something I’d already settled. [How you built it: if Claude Code was in the mix, this is the place to say so. ~400 commits in three weeks is a story in itself.]

None of it is original in isolation of course. The packets come from WLED, Polygon ’97 owes everything to Sony’s Sound Scope, Parallax ’92 leans on Amiga demos like Spaceballs and HighDef ’06 is learning a lot from Ryan Geiss’s MilkDrop. They’re all credited in the app.

Next up is finishing HighDef ’06, adding radio as a third sound source and getting it into other people’s hands. [TestFlight? App Store? How readers can follow along.]
