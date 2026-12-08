# Soundstage Games: Accessible Games Framework Design

Status: brainstorm draft, version 0.6, December 7, 2026. Sections marked "Open question" are things we still need to decide together.

About this copy: the main copy of this design lives with the Soundstage Games project. This copy sits in Audible Adventure's design folder so anyone reading the Audible Adventure proposal can see the architecture it's built on. If the two ever disagree, the Soundstage Games copy wins.

## AI-Assisted brainstorming session with Claude

Edited December 5, 2026 by Lawrence. Version 0.6 edited December 7, 2026 by Lawrence, with Claude.

## What changed in version 0.6

The Sound Kit is new. Soundstage Games now ships its own synthesizer, so games can build sounds from noise, sweeps, tones and filters by calling one class instead of writing the math themselves. It also ships a full set of built-in sounds: walking and running footsteps on several ground surfaces, plus menu, dialog, edit box and other interface sounds. Every sound is registered by name and loaded automatically when the game starts.

The Console screen is new. It works like a command line: type a command, press Enter, and the game answers. Up Arrow brings back earlier commands so you can repeat one over and over, and Tab moves to the output so you can read back what the game said. Text adventures, chat-style games and MUD clients all need this.

Sound captions are new. Every registered sound can carry a short caption, like "water drips somewhere in the dark", which the caption view shows when the sound plays. Together with a new text-only setting, this lets deaf and hard-of-hearing players follow along too.

The roadmap has been reordered to fit the Sound Kit and the Console, and new open questions have been added.

## Project basics

Name: Soundstage Games. Repository: currently accessible_games on Lawrence's personal GitHub account (lawrenceper), which started as a small speech and pygame helper module. It will grow into Soundstage Games, and the repository will move to the allegretto-tech GitHub organization, home of Lawrence's accessibility and music work under his DJ Allegretto branding, and be renamed to match. License: MIT, so other developers can freely build their own games on it. That works fine alongside the dependencies, since pygame-ce is LGPL, pyttsx3 is MPL, and NumPy and SciPy are BSD, and all of these allow use from an MIT project.

PyPI note, checked December 5, 2026: the plain name "soundstage" is already taken on PyPI by an unrelated project for spatial sound rendering in Blender. "soundstage-games" was free when checked. Decided: publish on PyPI as soundstage-games, and import it in code as soundstage_games, which avoids clashing with the other package. The full name stays at Soundstage Games, with no extra "Accessible" in front.

## The big idea

One shared Python package owns every line of pygame-ce code. Games built on top of it never import pygame. A game author (Lawrence, or Claude Code working for him) only writes accessible objects, menus, dialogs, game logic and sounds. The framework handles the window, the event loop, keyboard input, speech, focus and audio.

The goal is speed and clarity. A card game should be buildable from menus and dialogs alone. A survival game should be a game area plus game logic Lawrence can read and understand, without pygame boilerplate in the way. A game shouldn't have to invent its own menu clicks or footsteps either: they come built in, and sound good out of the box.

## Design principles

Speech first. Every object knows how to describe itself in words before anything else. Visuals are optional and secondary.

No pygame leaks. Games see framework types only: key names, sounds, objects and callbacks. If a game ever needs to import pygame, that's a gap in the framework to fix.

One base class. Every accessible thing inherits shared screen reader traits, so behaviour stays consistent across every game.

Predictable keys. The same keys do the same things everywhere: Tab moves focus, Enter activates, Escape goes back, arrows navigate.

Sound out of the box. Every control and screen has a built-in sound, and every sound can be replaced. A game with no sound code at all still sounds finished.

Testable without sound. Every screen can run headless with a fake speaker that records what would have been said, so tests (and Claude) can check exactly what a blind player would hear.

## Architecture layers

Layer one is the Engine. It starts pygame-ce, opens the window, runs the main loop and the clock, turns raw pygame events into framework key events, and shuts everything down cleanly. Nothing above this layer touches pygame.

Layer two is Speech. It wraps pyttsx3 behind a Speaker interface so the backend can be swapped later.

Layer three is Audio. It has two parts. The Mixer plays WAV files and NumPy arrays. The Sound Kit makes sounds: the synthesizer, the sound registry, and the built-in sound library.

Layer four is the Accessible UI: the base object, controls, dialogs, menus, the help reader, the console and the game area.

Layer five is the game itself, written by Lawrence.

## The Engine and screens

The Engine keeps a stack of screens. A screen is one of: Menu, Dialog, HelpReader, Console or GameArea. Only the top screen gets keyboard input. Pushing a screen speaks its title. Popping a screen returns focus to the screen underneath and re-announces where you are.

A game's entire startup might look like creating an App, pushing a main menu, and calling run. That's the whole thing.

Visual text display (decided): the window stays blank by default. An optional setting turns on a caption view that shows the last few spoken lines in large, high-contrast text, plus the name of the focused object. It's for sighted friends or family following along, low-vision players, deaf and hard-of-hearing players, and anyone helping debug. It's built into the Engine, so games get it for free and never draw anything themselves. The same spoken-line history also feeds the headless test speaker.

Sound captions in the caption view (new in 0.6): when a sound with a caption plays, the caption view shows it in square brackets, like "[Water drips somewhere in the dark]", the same way closed captions on TV describe sounds. A setting turns sound captions on or off separately from spoken lines.

Text-only mode (new in 0.6): a setting turns speech off and the caption view on, so a deaf player can play the whole game by reading. Sound effects keep playing unless the player also turns them down. The opposite, audio-only, is simply the default: speech on and caption view off.

## Speech layer

pyttsx3 is the first backend. pyttsx3's runAndWait call blocks, so the framework doesn't use it. Instead it uses pyttsx3's external event loop mode, which Lawrence already got working in an earlier project: start the engine loop once with the driver loop turned off, then pump it once per frame from the Engine's main loop, right next to the clock tick. That keeps speech on the main thread with no extra threads, so it never fights with pygame.

Interrupt rules, carried over from Lawrence's earlier working code: pressing Control silences speech right away, like a real screen reader, and every navigation key (the arrows and Tab) calls engine stop before speaking the new item, so arrowing quickly through a menu never piles up old announcements.

Platforms: fully cross-platform, so macOS, Windows and Linux, including the Raspberry Pi. Each one uses a different pyttsx3 driver underneath (nsss on Mac, sapi5 on Windows, espeak on Linux), so every speech feature gets tested on all three.

Knowing when speech has finished: Lawrence hasn't found a reliable way to tell when pyttsx3 is done talking, so the design doesn't depend on it. Queuing leans on pyttsx3 itself: calling say several times already lines the messages up inside the engine, and calling stop cuts off the current one and clears that queue. So the framework doesn't need its own "is it done yet" check just to queue and interrupt.

Where knowing the end really helps (for example, timing the control hint pause), there are two layers. First, pyttsx3 can report events through its connect method, including a started-utterance event and a finished-utterance event, and in external loop mode those fire during the per-frame pump. Whether finished-utterance fires reliably, especially after a stop, differs by driver, so testing that is a phase one task. Second, as a fallback, the Speaker estimates how long a message should take from its word count and the current speech rate, and treats it as done once that time passes. Most features only need a rough answer, so the estimate is fine even when events aren't trustworthy.

The control hint doesn't need either one to be exact. It uses a simple timer that starts when focus lands on an object, waits for the estimated length of the name plus a short pause, and then speaks the hint. If the player presses a key first, the timer gets cancelled.

Things to verify early in phase one: that the pump works on every platform we care about (the macOS, Windows and Linux espeak drivers have each had their own quirks with the external loop), that stop cuts speech off cleanly mid-sentence on each, and that speech doesn't stutter if the frame rate drops during heavy audio work. On macOS, also test with VoiceOver running, since VoiceOver can grab some key combinations before the game ever sees them.

Every speak call takes the text plus an interrupt flag. Interrupt true means stop whatever is talking and say this now, which is the default for focus changes. Interrupt false means queue it after the current speech, useful for things like game events.

The Speaker interface means we can later add other backends without changing any game code: the macOS say command, a direct VoiceOver or NVDA output library, or a silent test speaker that records text into a list.

Player settings: speech rate, volume, voice, and a verbosity level (for example, whether to say "button" after every button name).

Screen reader output (decided): pyttsx3 is the default and the only backend built at first. Sending speech straight to the player's own screen reader is a later, optional backend, added behind the same Speaker interface so no game code changes. Notes for whoever builds it (likely Claude Code): on Windows, libraries such as accessible_output2 or Tolk can send text to NVDA and JAWS; on Linux, speech-dispatcher can do this. macOS is the hard one, because there's no clean, supported way for Python to make VoiceOver speak, so the Mac may stay on pyttsx3 or the say command. If a screen reader backend can't be found at runtime, the framework falls back to pyttsx3 automatically. Players pick their backend in the shared settings.

## AccessibleObject, the base class

This part follows Lawrence's existing design for accessible windows. The core idea is a hierarchy: everything is built as a tree of objects. Qt is mentioned below only as an example of the same general idea, since it also builds windows as a tree. The framework doesn't copy Qt's code or API and doesn't depend on Qt. The classes, names and behaviour are designed fresh for audio-first games. Everything is an AccessibleObject: not just the small controls like the edit box, button, combo box, slider and checkbox, but also the containers, meaning the dialog, the menu, the help reader, the console and the game area. Because they all inherit from the same class, they all get the same screen reader traits for free.

Shared screen reader traits:

The name, which is spoken first, like "Start Game". The role, like button, edit box, combo box, slider, menu, menu item or dialog. The control hint, which explains how to use the control, like "press Enter to activate" or "use left and right arrows to adjust." The value, if it has one, like "50 percent" or the current text. The description, which is optional extra info about what the control is for. The state, which covers enabled or disabled, checked or unchecked, and expanded or collapsed. The position in its parent, spoken as "3 of 7".

The object tree: every AccessibleObject can have a parent and a list of children. A dialog's children are its controls, a menu's children are its menu items, and a group can hold related controls. Because there's no visual layout, the tree doesn't decide where things go on screen. It decides two things instead: focus order (Tab follows the children in the order they were added, like a vertical stack in Qt or SwiftUI) and announcements (entering a container speaks its name, like "Audio settings, group").

A Group container lets a big settings dialog organize controls into named sections without needing separate dialogs.

The control hint is spoken after a short pause when an object gets focus, but only while the player is still sitting on it, so fast arrowing never hears hints. Hints can be turned off in settings for experienced players, and the help key, F1, always speaks them on demand.

Shared behaviour:

A method that builds the spoken announcement from those traits, respecting the verbosity setting. Focus and blur hooks, each of which plays the object's built-in sound by default (see the Sound Kit), which a game can change or turn off. A key handling method that returns true if the object used the key and false to pass it up to its parent. An on_change callback for anything with a value, and an on_activate callback for anything you can press.

A standard "where am I" key - the F2 key - re-speaks the current object at any time, along with its parent path, like "Audio settings, in Settings dialog." A "help" key - F1 - speaks the control hint and description.

## Controls

Button: Enter or Space activates it.

TextBox: typing echoes characters, with optional word echo. Left and right arrows move the cursor and speak the character under it. Home and End on Windows and Linux, or Command plus Left Arrow and Command plus Right Arrow on macOS, move the cursor to the start or end. Backspace speaks the deleted character. Up and down could read the whole contents or lines at a time. The usual select all, copy, and paste keys that work in the OS work in this text box too. A password mode speaks "star" instead of characters.

Slider: has a minimum, maximum and step. Left and right (or up and down) change it by one step. Page Up and Page Down on Windows and Linux, or Command plus Up Arrow and Command plus Down Arrow on macOS, change it by a bigger step. Home and End on Windows and Linux, or Command plus Left Arrow and Command plus Right Arrow on macOS, jump to the minimum and maximum. It speaks the new value every time, and can optionally play a pitch that rises with the value, or a click that's panned in the stereo field.

ComboBox: up and down cycle through the options and speak each one. First-letter typing jumps to matching options.

Checkbox: Space toggles it and speaks "checked" or "unchecked". This one wasn't on the original list but it's small and very common in settings screens.

Every control plays its built-in sounds from the Sound Kit: a key click while typing, a tick on each slider step, a two-note up or down sound on checkboxes, and so on.

## Dialog

A Dialog holds a list of controls (edit boxes, buttons, sliders, checkboxes, and so on). Tab and Shift Tab move focus forward and back, wrapping around. Opening a dialog speaks its title, then the first focused control. Enter triggers the default button if the focused control doesn't use Enter itself. Escape cancels. When it closes, the dialog returns a result to the game, such as the button pressed plus the value of every control.

Results (decided): dialogs never block. Each button gets its own function passed in when it's created, for example an OK button with a start game function and a Cancel button with a go back function. When the player presses a button, the framework calls that button's function and passes it the dialog's current values (every text box, slider, combo box and checkbox, looked up by name), so the function doesn't have to dig through controls itself. By default, pressing a button closes the dialog before the function runs. A button can be set to keep the dialog open instead, which is handy for things like a "Test Voice" button in a speech settings dialog. Escape counts as pressing the Cancel button if there is one.

Opening a dialog speaks "{name} dialog". "Dialog closed" is only spoken when the player leaves with Escape. When a button closes the dialog and opens something new, the framework stays quiet and lets the new screen speak, so announcements never pile up or delay the game. For example, a map editing screen says "map edit dialog" when it appears, and "dialog closed" only if the player escapes out of it.

Dialogs play a built-in open sound and close sound, so players hear the dialog appear before the title is even spoken.

## Menu

Much simpler than a dialog. It's just a list of menu items. Up and down move between items and speak each one with its position. Enter activates. Escape goes back or closes. Home and End on Windows and Linux, or Command plus Left Arrow and Command plus Right Arrow on macOS, jump to the first and last items. First-letter navigation jumps to items. Submenus are just menu items that push another menu. Submenus can be opened by pressing the Right Arrow key or the Enter key, just like in a real GUI app, since a submenu is just another menu in the object hierarchy.

Wrapping (decided): menus wrap around. Pressing down on the last item goes to the first item, and pressing up on the first item goes to the last. A short, quiet wrap sound plays when this happens, so players can tell they jumped from the bottom to the top instead of just landing on another item. The position announcement ("1 of 5") backs that up. The wrap sound can be turned off in settings. Tab in dialogs wraps the same way.

Menus are announced the same way as dialogs: "{title} menu" when the menu opens, and "menu closed" only when the player leaves with Escape. For example, a main menu says "main menu" when it opens. Choosing Start Game says nothing extra, and the game area speaks next.

Menu sounds come from the Sound Kit: moving, wrapping, selecting, opening a submenu and going back each have their own built-in sound.

## HelpReader

A reading view for game help, rules and stories, designed like a mini document reader for blind players. Text loads from a string or a file, maybe Markdown so headings carry meaning.

Up and down move by line. Control/Command plus up and down move by paragraph. H or shift H jumps between headings. Number keys work like NVDA and JAWS: pressing 1 through 6 jumps to the next heading at that level (so 2 jumps to the next level-two heading), and Shift plus a number jumps to the previous one. Home and End on Windows or Linux, or Command plus Left Arrow and Command plus Right Arrow on macOS, go to the start and end. Space reads everything from the current spot, and pressing it again stops reading. Escape closes it.

Opening the help viewer speaks "help window opened", and closing it with Escape speaks "help window closed".

The reading part of the HelpReader is built as its own reusable piece, so the Console's output area can use the same reading keys (see Console).

## GameArea

Where the actual game happens. When a GameArea is on top of the stack, keyboard events go straight to a callback the game supplies. The game receives framework key events with friendly key names, not pygame constants, plus whether the event was a press or a release.

The GameArea also offers an update callback called every frame with the time since the last frame, for real-time games like the runner and survival games. Turn-based games can simply ignore it. Games can also ask whether a key is currently held, which helps with movement.

The GameArea gets a speak method and a play sound method so the game logic stays short. Playing a sound only needs its registered name, like play("footstep.walk.wood").

Escape in a GameArea (decided): by default, the framework owns Escape. Pressing it pauses the game (stopping the update callback and pausing game sounds) and opens a built-in pause menu with Resume, Settings and Quit to Main Menu. Pressing Escape again while the pause menu is open quits, so Lawrence's old "Escape means exit" habit still works, just as a double press, and an accidental bump mid-run never kills the game. A game can switch this off with a setting and get instant exit on Escape instead, or handle Escape entirely itself. Games can also add their own items to the pause menu, such as Save Game.

## Console (new in 0.6)

A Console is a GameArea with a command line built in, for games where you type what you want to do: text adventures, chat-style games, MUD clients, or a debug console. It keeps everything a GameArea has, including the update callback, speak, play sound and the Escape pause menu, so ambient sounds can keep playing while the player thinks.

A Console has two parts, and Tab moves between them: the command line, where you type, and the output, a growing transcript of everything the game has said.

The command line works like a terminal prompt. It's a one-line TextBox, so typing, echo, cursor movement, Backspace, Home, End, select all, copy and paste all work the same way they do everywhere else. Enter sends the command to a callback the game supplies, plays a built-in submit sound, and clears the line. Pressing Enter on an empty line does nothing, so a stray press never sends a blank command.

Command history: Up Arrow brings back the previous command, and pressing it again goes further back, so repeating the same command over and over is just Up Arrow then Enter. Down Arrow moves forward again. Going past the newest command brings back whatever you had half-typed before you started going through history, so nothing gets lost. Each recalled command is spoken. When you reach the oldest command, an edge sound plays and the command is spoken again. Pressing Enter on a command that's the same as the last one doesn't add a duplicate to the history. The history is kept per game and can be saved between sessions through the settings helper.

The output: Tab moves focus from the command line to the output and speaks "output", then the newest line. It reads like the HelpReader. Up and down move by line. Control (or Command on macOS) plus up and down move by message, where one message is everything the game said in answer to one command. Home and End jump to the oldest and newest lines. Space reads everything from the current spot. Tab, or Shift Tab, goes back to the command line and speaks "command line". The output is read-only.

New output: when the game answers a command, the answer is spoken right away and added to the output. If the player is reading the output when new text arrives, it's still spoken, but the reading position stays put, so the player doesn't lose their place.

The game writes to the Console with a print-style method that both speaks the text and adds it to the output, so game code never has to do both.

## Mixer

The mixer accepts two kinds of sound sources. The first is a WAV file path, loaded and cached. The second is a NumPy array plus a sample rate, which covers procedural synthesis.

Arrays can be mono or stereo, in float form between negative one and one, or in 16-bit integer form. The mixer converts everything to the format pygame's mixer was started with, resampling if the sample rate doesn't match.

Each playing sound returns a handle the game can use to stop it, change volume, change stereo pan, or check if it's still playing. Sounds can loop.

Buses (groups) give separate volume controls for music, sound effects, UI sounds and ambience, so players can turn down music without losing important cues.

Stereo panning matters a lot for audio games, since it tells you where things are. A simple helper could take a position from hard left to hard right, plus a distance, and set pan and volume for you.

Positional audio (decided): the mixer goes beyond left and right. A sound placed in the game world gets stereo pan for left and right, volume for distance, and extra cues for front and back. For example, sounds behind the player can be slightly muffled with a low-pass filter, and front sounds stay bright. Games just give a sound source and listener position, and the mixer does the math, so game code never handles panning numbers directly.

Lawrence's accessible running game already has a working version of this, built with Claude Code. The plan is to lift that code into the framework instead of starting from scratch. Action item: share the runner's audio code (just the source package is fine) when we reach phase three.

Mono assist (from the running game): a framework-wide setting for players with one ear, hearing loss, or no good headphones. It folds audio to mono and adds short spoken or tonal left and right callouts for important positional sounds, so no game ever depends on stereo alone to be playable.

Captions (new in 0.6): every sound the mixer knows can have an optional caption, a short phrase describing it. When the sound plays and sound captions are on, the caption view shows it. Looping sounds show their caption once when they start, not on every loop.

## Sound Kit (new in 0.6)

The Sound Kit means games don't have to be sound designers. It has three parts: the synthesizer, the sound registry, and the built-in sound library. It needs NumPy and SciPy, which become dependencies of the framework.

### The synthesizer

One class, Synth, wraps all the building blocks that Lawrence's running and survival games each wrote for themselves, so games call methods instead of writing the math. The plan is to lift these from the running game's synth.py rather than starting over.

The building blocks: tones (sine, plus harmonics), seeded noise, filters (low-pass, high-pass and band-pass), envelopes (a quick attack then a fade, or a swell that rises and falls), pitch sweeps (a boing, a whoosh, a falling whistle), bells and chimes (a sine plus a slightly out-of-tune overtone, which is what makes it sound like metal instead of a beep), stereo spread (each ear gets its own noise, so a sound feels wide), placing sounds at a time offset and mixing them together, a seamless loop maker (crossfades a sound's end into its start so a loop never clicks), and a simple reverb (a fading tail of noise blended with the sound, small for a closet and huge for a cave).

Every recipe that uses noise takes a seed, so the same sound comes out exactly the same every time the game runs. That matters because players learn to recognize sounds.

A Synth knows the mixer's sample rate, so its output is always ready to play.

### The sound registry

Games register sounds by name, along with how to make them: a WAV file path, an array, or a recipe function that uses the Synth. Each registration can also give a caption, a short description for the sound tutorial, a bus (UI, effects, ambience or music), a volume, and a number of variants.

Variants: some sounds get boring if they're identical every time, footsteps most of all. A sound registered with variants is rendered several times with different seeds, and each play picks one at random while avoiding the last few played, so it never repeats and never forms a loop your ear can learn. This comes straight from the running game.

Loaded automatically: when the game starts, the framework renders every registered sound once and hands it to the mixer. Games never load sounds themselves, they just play them by name.

Names use dots to group related sounds, like "ui.menu.move" or "footstep.run.grass". A game can register a sound with the same name as a built-in one to replace it, so a spooky game can have its own spooky menu sounds without changing any menu code.

The sound tutorial for free: since every sound has a name, a caption and a description, the framework can build a "Learn game sounds" menu automatically. It lists every sound the game uses, speaks what it means, and Enter plays it exactly as you'll hear it in the game. Both of Lawrence's earlier games built this by hand. Now every game gets it, and the game chooses where it appears, usually the main menu.

### The built-in sound library

Built-in sounds are designed to be soft, short and easy to tell apart, and they're all made with the Synth, so there are no audio files to ship.

Interface sounds: menu move, menu wrap, menu select, submenu open, menu back, dialog open, dialog close, button press, checkbox checked and unchecked, slider tick (with a pitch that can follow the value), combo box change, edge bonk (when you can't go any further), typing click, Backspace, Console submit, error, and a gentle "nothing happened" sound.

Footsteps: walking and running, on several ground surfaces taken from the running game: default (gravel path), rocks, wood, metal, tile, grass and concrete. Each comes in variants, left and right feet sound a little different, and walking uses a heel-and-toe step while running uses a punchier one. Games play them by name, like play("footstep.walk.wood"), and get positional audio and captions like any other sound.

## Recorder

Good for streaming to YouTube or playing in a podcast, the built-in recorder records timed events, pan information and audio metadata, as well as the game's spoken phrases, so the user's gameplay can be recorded. See the accessible survival game for an existing example. No keystrokes are ever recorded, only exact time events and the data necessary to reconstruct an audio clip with NUMPY.

A working recorder already exists in the accessible survival game (recorder.py), and it gets ported into the framework rather than rewritten. How it works: while recording, every sound and every spoken sentence is logged as a tiny time-stamped event (like sheet music instead of a tape recording). When recording stops, each distinct sentence is voiced with pyttsx3's save_to_file, a spoken watermark with the game's title and artist goes first, followed by three seconds of silence, and everything is mixed into one stereo 32-bit float WAV. Speech placement copies the live voice: sentences queue, and an interrupt or Control cuts the current one and drops the queue. It already handles macOS writing AIFF instead of WAV, by reading both formats by hand.

Changes needed when porting it into the framework:

The mixer hooks into the recorder directly. Since the framework owns the mixer and the Speaker, every game gets recording for free, with no game code needed.

Sounds get explicit names from the mixer. The current version finds names by looking through the sound bank's attributes and matching arrays by their memory id. That works for one game, but the framework's sound registry already knows each sound's name, so the recorder uses that instead.

Sound events need more than a start. Right now a sound event stores when it started, its pan and its gain. The framework mixer has handles that can stop a sound early, loop it, and move it while it plays (a monster walking past). The recorder needs stop events, loop info, and pan and volume changes over time, or the recording won't match what the player heard. Sound variants need logging too, so the recording uses the same footstep the player heard.

The game passes in its title, artist and recordings folder. The current version reads pyproject.toml and uses a hardcoded Documents folder and default artist. pyproject.toml usually isn't included when a package is installed from PyPI, so the framework takes these as settings from the game instead.

Render in chunks instead of all at once. The current version builds the whole track in memory first. A 15-minute game at 44.1 kHz in stereo 32-bit float is about 320 MB, and an hour is about 1.3 GB, which is a problem on the Raspberry Pi. Mixing and writing a few seconds at a time keeps memory small no matter how long the recording is.

Smooth the peak limiter. The current limiter turns each 1024-sample block down by its own amount, so the volume can jump at block edges, which can sound like crackle or pumping when speech and loud sounds overlap. A gain that glides smoothly between blocks fixes this.

Decide what pausing does. With the new pause menu, the recorder should either skip the paused time or keep it. Skipping is probably nicer for YouTube.

Speech settings: if the player changes speech rate or voice mid-recording, the export uses whatever the setting is at the end. The recorder should log rate and voice changes as events too.

Idea for later: since spoken lines and sound captions are both time-stamped events, the recorder could also write a subtitle file next to the WAV, so a YouTube upload gets accurate captions for free.

## Keys and input

The framework defines its own key names (like up, down, enter, escape, space, letters and numbers) so games never see pygame key codes. A central keymap lets players rebind keys later.

## Settings and saving

A framework-level settings.json file stores speech rate, volume, bus volumes, verbosity, caption view and sound caption settings, and text-only mode, shared across every game built on the framework so players set them once. Games can also store their own settings.json and save data through a simple helper.

## Testing and working with Claude Code

Headless mode runs with a dummy video driver and a silent test speaker that records every spoken string. Tests can then simulate key presses and assert exactly what was said, for example "pressing down twice on the main menu speaks Options, 2 of 3". In headless mode the mixer also records which sounds played by name, so tests can check, for example, that wrapping in a menu played "ui.menu.wrap".

The repo should include a short guide written for Claude Code explaining the rules (never import pygame in game code, always build from accessible objects, register sounds instead of loading them), so future Claude sessions build games the right way.

Human note: whenever testing speech, make a dummy pygame window that does nothing except speak each key the user types, in a sentence like "you pressed the E key." This is good for testing PYTTSX3 without having to build the entire game at once.

## Rough roadmap

Phase one: Engine, screen stack, key events and the Speaker using pyttsx3's external loop. Learning item before starting: a deep dive on pyttsx3's events (started-utterance, started-word, finished-utterance and error), then test finished-utterance with interrupts on macOS, Windows and the Pi using a dummy pygame window as described above for human testing.

Phase two: the Mixer with WAV and NumPy support, buses and panning, plus the Sound Kit's Synth, sound registry and built-in interface sounds. This moved earlier in 0.6 so that menus have their sounds from the very first day.

Phase three: AccessibleObject and the Menu, enough to build a playable main menu, with sound.

Phase four: the GameArea, positional audio, the built-in footsteps and the automatic sound tutorial, then port a small existing game (like the accessible runner) as the real-world test.

Phase five: Dialog and all its controls. Smoke test: a small dice game.

Phase six: the HelpReader and settings persistence.

Phase seven: the Console, which reuses the TextBox from phase five and the reader from phase six. Real-world test: Audible Adventure.

Phase eight: a sample card game built only from menus and dialogs, to prove the "no pygame" promise.

Phase nine: port the Recorder from the accessible survival game, with the changes listed in the Recorder section.

## Open questions summary

Everything from the first brainstorm round, including the name Soundstage Games, has been decided. These are new in 0.6.

Open question: should typing a letter while reading the Console's output jump straight back to the command line and start typing, or should only Tab go back? Jumping back is quicker, but it makes letter keys unavailable for reading shortcuts in the output later.

Open question: should Escape on a Console's command line clear a half-typed command first, the way many terminals do, and only open the pause menu when the line is already empty?

Open question: how long should the Console's output and command history get before old lines are dropped?

Open question: rendering every sound at startup could take a few seconds on a Raspberry Pi, especially long ambient loops. Should rendered sounds be cached to disk after the first run, or should long sounds be rendered the first time they're played?

Open question: should the built-in sounds come in more than one style, like a "soft" set and a "bright" set, that players pick in settings?
