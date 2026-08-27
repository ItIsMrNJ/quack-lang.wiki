# Getting Started

Quack's philosophy: **the duck likes to understand concepts, then act.**
Before jumping into code, this page explains *why* each piece works the
way it does — then shows you how to use it.

## Get the code

```bash
git clone https://github.com/ItIsMrNJ/quack-lang.git
cd quack-lang/src
```

## Compile it

You need a C++17 compiler. On most systems:

```bash
g++ -std=c++17 -o quack quack.cpp
```

On Windows, if you want a `.exe` with no external DLL dependencies:

```bash
g++ -std=c++17 -static -static-libgcc -static-libstdc++ -o quack.exe quack.cpp
```

## Your first script

A Quack script is just a plain text file — the `.gde` extension is a
convention, not a requirement.

Create a file called `hello.gde`:

```
let name = "GoldDuck";
quack("Hello, " + name + "!\n");
```

Run it:

```bash
quack hello.gde
```

You should see:

```
Hello, GoldDuck!
```

## Why it works this way

- `let` creates a variable. Quack figures out the type (int, float,
  string, bool) from the value you give it — you never declare a type
  yourself.
- `quack(...)` is how Quack prints something to the screen. Think of it
  as the "voice" of the language.
- The `\n` inside the string is what moves output to a new line — Quack
  does **not** add line breaks automatically, so you're always in
  control of formatting.

For the full list of statements and how each one works, see the
[Language Reference](Language-Reference).
