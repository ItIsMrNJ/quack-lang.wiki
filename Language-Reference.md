# Language Reference

Each statement below follows Quack's philosophy: understand the concept
first, then see it in action.

## let — declaring variables

**Concept:** `let` creates a variable and gives it a starting value.
Quack is dynamically typed — you never write the type yourself, it's
figured out from the value.

```
let health = 100;
let name = "Hero";
let speed = 5.5;
let isAlive = true;
```

## quack — printing output

**Concept:** `quack(...)` is how a Quack program talks to the outside
world. It takes one value and prints it. It does **not** add a line
break automatically — use `\n` inside the string when you want one.

```
quack("Hello, world!\n");
```

## gin — reading input

**Concept:** `gin(varName)` pauses the program, reads one line typed by
the user, and stores it into a variable that must already exist
(created with `let` first). Quack guesses the type for you: it tries
int, then float, then true/false, and falls back to a plain string.

```
let age = 0;
gin(age);
quack("You are " + age + " years old.\n");
```

## if / else — conditionals

**Concept:** Runs one block of code or another, based on whether a
condition is true. Any non-zero number, or `true`, counts as "true".

```
if (health <= 0) {
    quack("Game over.\n");
} else {
    quack("Still standing.\n");
}
```

## for — loops

**Concept:** Repeats a block of code. It has three parts, separated by
semicolons: a starting statement, a condition checked before each
loop, and a step that runs after each loop.

```
for (let i = 0; i < 5; i += 1) {
    quack(i);
    quack("\n");
}
```

## fun / return — functions

**Concept:** `fun` groups reusable code under a name. `return` sends a
value back to whoever called the function — without it, a function can
only produce side effects (like printing), not hand back a result.
`return` can also appear early, inside an `if`, to exit the function
right away.

```
fun classify(hp) {
    if (hp <= 0) {
        return "dead";
    }
    return "alive";
}

quack(classify(50));
```

## Comments

**Concept:** Anything after `//` on a line is ignored — it's there for
humans reading the code, not for the program.

```
// this line does nothing when the program runs
let x = 5; // this comment is ignored too
```

## Operators

**Concept:** Quack supports the arithmetic and comparison operators
you'd expect from a C-like language, plus shorthand assignment.

| Category    | Operators                          |
|-------------|-------------------------------------|
| Arithmetic  | `+`  `-`  `*`  `/`                  |
| Comparison  | `==`  `<`  `>`  `<=`  `>=`          |
| Assignment  | `=`  `+=`  `-=`  `*=`  `/=`         |

Strings can be joined with `+`:

```
quack("Hello, " + "GoldDuck!");
```

---

For the full list of types (`int`, `float`, `string`, `bool`) and how
they interact, see [Types & Operators](Types-and-Operators).
