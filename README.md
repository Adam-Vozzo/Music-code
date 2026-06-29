# Music Code

A personal repository of music code files written for [**Strudel**](https://strudel.cc) — a live coding environment for making music in the browser.

## What is Strudel?

[Strudel](https://strudel.cc) is a JavaScript-based port of [TidalCycles](https://tidalcycles.org/), the popular live coding language for algorithmic music. It runs entirely in the browser — no installation required — and lets you create rhythmic and melodic patterns using concise, composable code.

New to Strudel? Start with the official [**Getting Started workshop**](https://strudel.cc/workshop/getting-started/).

## What's this repo for?

This is a place to **store, version, and organize** the Strudel patterns I write — so they're not lost in browser tabs. Each file is a self-contained piece of music code (a pattern, sketch, or full track) that can be copied into the Strudel REPL and played.

Think of it as a notebook of musical ideas, riffs, and experiments kept under version control.

## How to use these files

1. Open the [Strudel REPL](https://strudel.cc/).
2. Open any file from this repo and copy its contents.
3. Paste the code into the REPL editor.
4. Press **Ctrl + Enter** (or **Cmd + Enter**) to play, and **Ctrl + .** to stop.

> 💡 Tip: You can also share a pattern directly from the REPL via its URL, but keeping the code here means it's searchable, diffable, and backed up.

## Repository structure

Patterns are kept as plain `.js` text files. As the collection grows, files may be grouped into folders by theme — for example:

```
.
├── README.md
├── beats/        # drum patterns and rhythms
├── melodies/     # melodic and harmonic sketches
└── tracks/       # longer, more complete pieces
```

(Folders are created as content is added.)

## A quick example

A minimal Strudel pattern looks like this:

```javascript
// a simple four-on-the-floor beat with a bassline
stack(
  sound("bd*4"),
  sound("hh*8").gain(0.4),
  note("c2 c2 g1 c2").sound("sawtooth").lpf(400)
).cpm(120)
```

Paste it into the [REPL](https://strudel.cc/) and hit play.

## Useful links

- [Strudel REPL](https://strudel.cc/)
- [Getting Started Workshop](https://strudel.cc/workshop/getting-started/)
- [Strudel Documentation](https://strudel.cc/learn/)
- [Function Reference](https://strudel.cc/learn/getting-started/)
- [TidalCycles](https://tidalcycles.org/) (the original inspiration)
