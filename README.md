# Coaster Ride

A roller coaster game for the Atari 2600, in 4K. This repository holds the **demo**.

![Coaster Ride](images/coaster_ride_atariage.png)

Ride the cart along a track that is different every time. Jump the gaps, duck under the low beams, collect coins, and watch for the bomber and the swooper. The ride runs from day into night, with a gate between stages.

![Title screen](images/coaster_ride_title_screen.png)
![The bomber](images/coaster_ride_gameplay_bomber.png)
![The night ride](images/coaster_ride_gameplay_night.png)

## The demo

- `bin/coasterride-demo.bin` is the demo ROM (4096 bytes, NTSC). Its title reads COASTER DEMO.
- It plays the first four stages, then returns to the title screen with your score.
- `coasterride_demo.bin` in the top folder is the same file under its earlier name, kept so older links still work.

## Running it

Open the ROM in [Stella](https://stella-emu.github.io/), or copy it to a flash cartridge.

## Version

Build 5, 2026-12-12. Since build 1: a rare picture glitch when a bomb lands is fixed, the demo always ends properly at its last gate, a bomb's hole can no longer widen an older one, pause is removed, and a cart that rolls off an edge without jumping no longer catches the far side of a gap.

## About

By Robert Gremillion. Hand-written from 2019 and continued with AI assistance (Claude, by Anthropic) from November 2026.

The source code and the full game are not part of this repository.

## License

Free to play, share and hack, not to sell: [CC BY-NC-SA 4.0](LICENSE.md). For cartridges or any other commercial use, contact Robert Gremillion first.
