# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Smooth is a shell for Windows 11, written in Rust. It replaces the taskbar with a floating bar of glass islands and a pill that grows into panels. It builds and runs only on Windows.

## Documents to read

- `docs/DESIGN.md` holds the rules, the architecture, and the reasons that the code does not show. Before you change a feature, read its section. The sections have the names of the features (Glass, Keys, Taskbar, Hiding, Search, Updating).
- `CONTRIBUTING.md` holds the format of the language files and the steps of a release. Read it before you add a language or make a release.
- `film/README.md` holds the build of the promotional film. The film is separate from the program.

## Commands

```
cargo build -p smooth-shell --profile fast            daily build, gives target\fast\smooth.exe
cargo fmt --all --check
cargo clippy --workspace --all-targets
cargo test --workspace
cargo test -p smooth-core calc::                      tests of one module
cargo test -p smooth-core calc::tests::works          one test
cargo run -p smooth-platform --example probe -- <part>    print what the platform layer sees
```

CI treats all warnings as errors. A `RUSTFLAGS` variable replaces the flags in `.cargo/config.toml`, so it must also contain `-Ctarget-feature=+crt-static`.

Tests with `#[ignore]` measure or change the real computer. Run one only when you work on its subject.

### Run the program

- Always use `target\fast\smooth.exe --try` during development. It starts beside the Windows taskbar and takes no keys.
- If the Windows taskbar stays hidden, run `smooth.exe --restore`.
- `SMOOTH_HOME=<folder>` sets the data folder. With a different folder, a second copy can run at the same time as the installed copy.
- `SMOOTH_TEST=1` stops the program from taking the focus or the clipboard.
- `SMOOTH_SCREEN=1` uses only that monitor. The count starts at 0.

### Look at a view

`smooth.exe --render <view> out.png [light] [de] [scale=1.5] [set=status.seconds=true]` paints one view with made-up data and opens no window. It also names the texts that did not fit.

After a change to a view, render it dark, light, and in `de` or `ru`, because their texts are longer. The function `pick` in `crates/shell/src/render.rs` holds the view names, and the comment on `run` holds all options.

## Architecture

The crates have strict limits:

- `motion`, `shapes`, and `compose` hold springs, colours, rectangles, and the drawing on the Windows compositor. They have the MIT or Apache-2.0 licence, and the other crates have GPL-3.0. They must not depend on the other crates.
- `core` holds every decision that does not need Windows: settings, layout, search, parsers, and translations. It contains no Windows code.
- `platform` holds one module for each Windows feature. It draws nothing and knows nothing about the interface. Its slow calls run on worker threads and report through a `Post` closure.
- `shell` holds the program: the state, the views, the input, and the event loop.

A feature often has a module with the same name in `core` (the logic) and in `platform` (the Windows calls), such as `calendars`, `gpu`, or `night`.

### Data flow in `shell`

One thread owns one mutable `App` (`app.rs`) without locks. Each pass of the loop does these steps:

1. Window procedures (`win.rs`) only put an `Ev` in a queue. Worker threads (`jobs.rs`) send a `Msg`. Timers give a `Tick`.
2. `App::event`, `App::message`, and `App::tick` change the `State` (`state.rs`) and set topic bits in `self.dirty`.
3. `App::settle` repaints each surface that uses one of these topics. Then the thread sleeps until the next event or timer.

A view (`views/`) is a function that takes `&mut Ui`. It only reads the state. In one pass it draws itself and records its clickable spots, accessible names, and moving parts. Hit tests, keyboard focus, and screen readers use this record. A click returns an `Act`, and `App::act` (`acts.rs`) does it.

`What` (`state.rs`) names everything that a piece of glass can show. A new surface needs a `What` variant, a view, and entries in `title` and `topics` in `views/mod.rs`. For `--render`, it also needs a name in `render.rs`.

If a view does not repaint after a change of the state, compare the topic that the change sets with the list in `topics`.

## Rules

- The program can end at any line, also through `taskkill /F`, and the Windows taskbar must come back. The guard process (`guard.rs`) and `taskbar.txt` make this possible. Keep this true in all code near the taskbar.
- Nothing runs when nothing happens. Use an event from Windows where one exists. Poll only while the value is on the screen. After a change to timers or animations, measure the processor time of an idle copy.
- The compositor moves things. The program sets only the target of a spring and draws no frames. To put a moving value in a place at once, use `glass::put`.
- Release builds abort on a panic and do not unwind. Give each thread a name: a panic in a named thread ends only that thread, but a panic in the main thread ends the program.
- Keep the keyboard hook in `platform/keys.rs` fast. Windows removes a slow hook without notice.
- Keep `unsafe` in `platform`, `compose`, and the window files of `shell`.
- Put logic in `core`, with a test. For a bug, write a test that fails before the correction.
- Do not change the file name `smooth.exe` in a release or the answer to `--version`. Older copies need both for an update.
- The `windows` crate has a pinned version. A new dependency needs a reason.

### Texts of the interface

- Write each text as `tr("English text")`. The English text is the key.
- Add one line for a new text to every file in `crates/core/src/lang/` except `en.txt`. The tests fail if a file does not have it.
- Write a sentence with a value as one text with `{}`, because the order of words is different in other languages.
- Arabic and Persian turn the whole layout around. Read "From right to left" in `docs/DESIGN.md` before you change positions.

## Git

When the user says "add it to main", do these steps:

1. Commit the remaining work to the current branch.
2. Merge the current branch into `main`.
3. Push `main` to `origin`.
