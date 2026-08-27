# Types & Operators

Quack is dynamically typed: you never write a type name yourself. The
interpreter figures out the type from the value, and — for things like
user input via `gin` — from what the input actually looks like.

## The four types

| Type     | Example         | Notes                                      |
|----------|-----------------|---------------------------------------------|
| `int`    | `42`            | whole numbers                                |
| `float`  | `3.14`          | a `.` followed by a digit makes it a float   |
| `string` | `"hello"`       | text in double quotes                        |
| `bool`   | `true`, `false` | these are reserved words — can't be variable names |

```
let hp = 100;
let speed = 5.5;
let name = "GoldDuck";
let isAlive = true;
```

## Mixing int and float

**Concept:** if either side of a math operation is a `float`, the whole
result becomes a `float`. This is called *promotion* — Quack widens the
`int` to a `float` before doing the math, rather than truncating the
float down to an `int`.

```
let a = 10;
let b = 3.0;
quack(a / b);
```

## String concatenation

**Concept:** `+` on two strings joins them together, rather than doing
arithmetic. Quack picks this behavior based on the types of both sides.

```
let greeting = "Hello, " + "GoldDuck!";
quack(greeting);
```

## Operators

### Arithmetic

| Operator | Meaning        |
|----------|----------------|
| `+`      | addition (or string concatenation) |
| `-`      | subtraction    |
| `*`      | multiplication |
| `/`      | division       |

### Comparison

**Concept:** these always produce a `bool` (`true` or `false`), which is
what `if` and `for` conditions check.

| Operator | Meaning               |
|----------|-----------------------|
| `==`     | equal to              |
| `<`      | less than             |
| `>`      | greater than          |
| `<=`     | less than or equal    |
| `>=`     | greater than or equal |

```
let isReady = (health > 0);
```

### Compound assignment

**Concept:** these are shorthand — `x += 5` means the same thing as
`x = x + 5`. Quack rewrites the shorthand into the full form internally.

| Operator | Equivalent to |
|----------|---------------|
| `+=`     | `x = x + y`   |
| `-=`     | `x = x - y`   |
| `*=`     | `x = x * y`   |
| `/=`     | `x = x / y`   |

```
let score = 10;
score += 5;   // 15
score -= 2;   // 13
score *= 2;   // 26
score /= 2;   // 13
```

## Truthiness

**Concept:** `if` and `for` conditions accept more than just `bool`
values. Any non-zero number also counts as "true", and zero counts as
"false".

```
let lives = 3;

if (lives) {
    quack("Still in the game.\n");
}
```

---

For how these types are used inside `let`, `if`, `for`, and functions,
see the [Language Reference](Language-Reference).
