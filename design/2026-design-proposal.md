# Audible Adventure: 2026 Design Proposal

Status: proposal for discussion, December 7, 2026. Written by Lawrence, with help from Claude. Nothing here is final until Daniel and Lawrence have talked it over.

## Why this proposal

Daniel and I started Audible Adventure in 2022, and it's been a few years since either of us worked on it. In the meantime I've built two audio games of my own, an accessible survival game and an accessible running game, and learned a lot along the way. The biggest discovery was that every sound in a game can be made in code from sine waves, noise and filters, with no recorded audio at all. That's called procedural synthesis, and it means we don't need to hire a sound designer.

I'd love to pick Audible Adventure back up. This proposal describes how I'd like to modernize it, so Daniel can see the whole plan and say what he thinks before any code changes. It's a docs-only pull request on purpose. Nothing existing has been changed or removed.

## Where the project has been

Daniel's 2022 work is the foundation, and this proposal keeps it. The requirements document sets out goals that still hold up well. The Keyword class in aa_data.py, with its YAML loading and synonym cross-reference, is exactly what a command parser needs. The YAML scene experiments showed that game content can live in readable files, with room for ambient sound and audio next to each description.

Two things have changed since then.

The audio library. In 2022 we chose PySDL2. Installing it on Linux needed sudo, it crashed with segmentation faults, and the Raspberry Pi had ALSA trouble. Today, pygame-ce (the community edition of pygame) includes SDL2 inside a normal pip install, so all of those problems go away. Under the hood it's the same SDL2 engine we picked back then, just much easier to install.

The interface layer. I'm now designing a separate library called Soundstage Games, which handles everything about accessible game interfaces: the window, keyboard, speech, menus, dialogs, a command-line console, the audio mixer, and a built-in synthesizer. Audible Adventure would be built on top of it. A copy of the Soundstage Games design is in this folder as soundstage-games-design.md, so you can see the architecture underneath.

My settings.py experiment from December 2022 (screen reader friendly output and saved settings) has also grown up. Speech output and shared player settings are now part of Soundstage Games.

## The shape of the new design

Audible Adventure becomes mostly the game itself: a parser, a world, a story and its sounds. Soundstage Games handles everything else. Audible Adventure never imports pygame directly.

Dependencies: soundstage-games (which brings in pygame-ce, pyttsx3, NumPy and SciPy) and PyYAML. The project would be set up the modern way, with a pyproject.toml managed by uv, the code in a src/audible_adventure folder (Python can't import a folder name with a dash in it), pytest for tests, and ruff for formatting and checking code. Ruff formats code the same way black does, so Daniel's black notes still apply.

License: Audible Adventure stays GPL version 3. Soundstage Games is MIT licensed, and MIT code can be used inside a GPL project.

The game has three parts that don't know anything about windows or keyboards, so they can be built and tested on their own.

The parser turns what the player types into a command. It builds on Daniel's Keyword class: synonyms like "ascend", "upward" and "up" all become the keyword "u". To start with, it understands the classic two-word style, a verb and a noun, like "take lantern" or "go north", plus single words like "look", "inventory" and the directions. It can grow from there.

The world model loads rooms, objects and actions from YAML files and keeps track of the game state: where the player is, what they're carrying, and what has changed.

The sound recipes make the game's sounds using Soundstage's synthesizer, registered by name with a caption for each one.

A thin layer connects these to Soundstage Games. The game runs in a Console screen: the player types a command and presses Enter, the game answers, the answer is spoken and added to the output, and the right sounds play. Up Arrow brings back earlier commands, and Tab moves to the output so the player can reread what the game said. Escape opens a pause menu with Save Game.

## Sound design

Sound has four layers, a bit like the stems in a music mix. They map onto Soundstage's mixer buses.

Ambient beds, on the ambience bus. Every location has a looping background sound that tells you where you are before a single word is spoken: water dripping into a pool, wind through trees, a stream. The loops are seamless, and when the player moves, the old room's bed fades out as the new one fades in.

Room acoustics. Every location has a reverb size, small and dry for a narrow tunnel, huge and echoey for a cavern. The same footstep sounds different in every room, which is a lovely way to sense a space by ear.

Foley and objects, on the effects bus. Footsteps come built into Soundstage Games, on surfaces like rocks, wood, metal, tile, grass and concrete, so each room just says what its floor is made of. Objects get their own sounds: a lantern's hum, a door creaking, keys jingling.

Interface sounds, on the UI bus. Soundstage provides the basics, like the command submit sound and the error sound. Audible Adventure adds a few of its own, like picking something up, dropping it, and scoring points.

Exit tones. When the game lists a room's exits, it can play a short tone for each one, placed with Soundstage's positional audio. West comes from your left, east from your right, up is higher in pitch and down is lower. You hear the shape of the room. Soundstage's mono assist adds spoken callouts for players who can't use stereo.

Captions. Every sound gets a short caption, like "Water drips slowly somewhere in the dark." Captions appear in Soundstage's caption view for deaf and hard-of-hearing players, and they also become the descriptions in the "Learn game sounds" menu that Soundstage builds automatically.

Recorded audio is still welcome. Soundstage's mixer plays WAV files as well as synthesized sounds, so composed music, voice acting or real foley can be added later, room by room, without changing the design.

## Game data

Content lives in YAML, as Daniel designed. The big change is that a sound is described by a recipe name and a few settings, not a file name. Here is a sample room. The format will change as we build it.

```yaml
- !Room
  key: cellar_steps
  name: Cellar steps
  summary: on the cellar steps.
  description: >
    Worn stone steps spiral down into cool darkness.
    Somewhere below, water is dripping into a pool.
  floor: rocks
  reverb: large
  ambient:
    recipe: cave_drips
    seed: 12
    density: 0.3
    caption: Water drips slowly somewhere in the dark.
  exits:
    up: ruined_chapel
    down: flooded_cellar
  objects:
    - lantern
```

The keyword file Daniel started, keywords.yaml, stays as it is and keeps growing.

An original world. Daniel's requirements describe the game as "Adventure-like", and I'd like us to write our own world and story in that classic style instead of rebuilding Colossal Cave's map and text. It's more fun, it's ours to show off, and it doesn't copy someone else's game. The room text in the YAML experiments came from the original, so I'd treat it as placeholder data and replace it over time. Don Knuth's version in the reference folder is still a great guide for how the parser and game logic work.

## Meeting the 2022 requirements

Here's how the new design meets each requirement in Daniel's requirements document.

Written in Python: yes.

Open source with a copyleft license: yes, it stays GPL version 3.

Playable without a screen reader: yes. Soundstage Games speaks everything itself with pyttsx3, and players can switch to their own screen reader later if they want.

Playable by deaf and hard-of-hearing players through text: yes. Soundstage's caption view shows every spoken line, and sound captions describe every sound.

Text and audio run in parallel, with an option to turn either off: yes. Soundstage's text-only mode turns speech off and the caption view on, and the default is audio with no visuals.

Text as the main input, like a chat: yes, through the Console screen. Daniel's idea of presenting it as a conversation with the player's character still fits nicely, and could be a story choice.

No significant graphics, nothing that requires sight, and no required video: yes. The window is blank unless the caption view is turned on.

International text and emoji: Python and YAML handle Unicode well. How speech pronounces emoji depends on each platform's voice, and the caption view needs a font that can show them, so these are things to test.

Runs on Linux, macOS and the Raspberry Pi, and maybe Windows: yes. Soundstage Games is designed and tested for all four.

Well documented, with readable game scripts: yes. Game data is YAML, docs are Markdown, and there's a guide for anyone (or any AI assistant) writing code for the project.

Multiple mixed audio channels: yes, through Soundstage's buses, with separate volume for music, effects, interface sounds and ambience.

Music, ambient sound, object sounds, foley, voice acting, text descriptions and captions: all supported. Most sounds start out synthesized, and recorded audio can be added any time.

Interactive, not linear: yes.

The two "nice to have" goals are still goals, just for later. Speech recognition could be added as another way to type commands into the Console. Running on iOS is the hardest one, because pygame-ce doesn't support iOS well, so that one would need its own research.

## Roadmap

Much of Audible Adventure doesn't need Soundstage Games at all, so work can start right away while Soundstage is being built.

Stage one, housekeeping. Set up uv and pyproject.toml, move the code into src/audible_adventure, add ruff and pytest, write the first tests for the Keyword class, and fix a small bug in it: when the same keyword is loaded twice, merging the synonym lists crashes, because Python's list extend method changes the list in place and returns nothing.

Stage two, the core. The parser, the world model and the YAML loader, plus three to five original rooms, with moving around, looking, taking and dropping things, and an inventory. While Soundstage isn't ready yet, a tiny plain-terminal loop lets us play-test the core with a screen reader. It's only a developer tool, not the real interface.

Stage three, sounds. Ambient beds, room acoustics, exit tones and object sounds, written with Soundstage's synthesizer once it exists (Soundstage phase two).

Stage four, the real game. Connect everything to the Soundstage Console once it's ready (Soundstage phase seven). Audible Adventure is planned as the first real test of the Console.

Stage five onward: objects, actions, puzzles, scoring, saving, and most of all, the story.

## Questions for Daniel

Are you happy with this direction, and with Audible Adventure being built on Soundstage Games?

Would you like me to keep working through branches and pull requests on your repository, so you can see changes and comment whenever you have time? Or would you rather I move the project to my own account and keep you credited?

Is it alright to write new docs in Markdown, next to your Org files? I'd leave your Org files as they are.

Are you good with replacing the Colossal Cave room text with an original world?

And most of all, would you like to stay involved, even just as a reviewer now and then? Your notes on my code back in 2022 were really helpful, and they'd be very welcome any time.
