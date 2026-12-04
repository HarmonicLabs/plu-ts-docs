---
sidebar_position: 11
---

# Control Flow Statements

Pebble supports a variety of control-flow mechanisms, inspired by both functional and imperative styles.  
They allow expressing branching logic, looping, and pattern matching directly in contracts.


## If / Else

Standard conditional branching:

```ts
if( amount > minReceiveAmount ) {
    trace("Valid amount");
} else {
    fail "Amount too low";
}
```
Internally, this compiles to conditional UPLC expressions.

The body of an `if` or of an `else` can be one statement without braces, with its `;`
(an assignment, a `fail` with a message and a `trace` needed the braces before 0.6.2):

```ts
function sign( n: int ): int {
    let s = 0;
    if( n > 0 ) s = 1; else s = -1;
    return s;
}
```

## Match / Case

Pattern matching is a core feature in Pebble, especially for Cardano-specific types like `Credential`, `Optional`, or `Datum`.

`match` is a **statement**: every arm starts with `when`, and an `else:` arm covers everything the
named arms do not.

```ts
function signed( tx: Tx, owner: Credential ): void {
    match owner {
        when PubKey{ hash }: {
            assert tx.requiredSigners.includes( hash ) else "unsigned";
        }
        when Script{ hash }: {
            assert tx.inputs.some(({ resolved }) => resolved.address.payment.hash() == hash) else "bad input";
        }
    }
}
```

`case` is the **expression** form: arms are `is <pattern> => <expression>`, an `else` arm is
optional, and the value of the matching arm is the value of the `case`.

```ts
struct Shape {
    Circle { r: int }
    Rect { w: int, h: int }
}

function area( s: Shape ): int {
    return case s
        is Circle{ r } => 3 * r * r
        is Rect{ w, h } => w * h;
}
```

An arm's body is one statement or a block, in `match`: `when Some{ value }: return value;`,
`when None{}: fail "missing";`, `when 0: total = total + 1;`.

- `Some{}`, binding no field, is a valid pattern: `is Some{} => …` matches any present value.
- An arm's expression can be a conditional: `is Circle{ r } => c ? r : 0`, followed by another
  arm. (Before 0.6.0 the next arm was taken as part of the conditional: "Statement expected".)
- The `else` arm of a `case` **expression** is type-checked like the other arms, and it can read a
  variable or call a function.
- A variable narrowed by `is` (in an arm, or in `if( o is Some )`) is still a value of its type:
  it can be passed to a function, compared, converted to data, and returned.

### Matching an integer

*Since 0.6.2.* On an `int`, the arms are **integer literals**:

```ts
function daysIn( month: int ): int {
    match month {
        when 2: return 28;
        when 4: return 30;
        when 6: return 30;
        when 9: return 30;
        when 11: return 30;
        else return 31;
    }
}

function price( tier: int ): int {
    return case tier
        is 0 => 100
        is 1 => 250
        is 2 => 900
        else fail;
}
```

- A literal is decimal, `0x…`, `0b…` or `0o…`, and can be negative (`when -1:`). A name is not a
  pattern, not even the name of a `const`: write the integer.
- No list of literals covers every integer, so the **`else` arm is required** (error `30217`).
  Write `else fail` when the other integers must not come.
- Each integer is named at most once (error `30216`).

Arms on integers close to each other compile to **one** UPLC `case` on the integer, a table of
branches: the cost is the same whatever the integer is, where a chain of `if( n == … )` pays one
comparison for every arm it goes through. Sixteen arms returning a constant cost 96,100 CPU steps
and 700 memory units for any of them; the same sixteen as `if` statements cost 1,236,433 and 7,501
for the first, 2,981,428 and 13,516 for the last.

- With `else fail` the table is all there is: `case` fails for an integer that has no branch.
- An `else` arm that does something costs one check of the range, and is written once in the
  script however many integers run it.
- A table does not need to start at `0`: `is 48 => … is 57 =>` is indexed by the distance from
  the lowest integer, and so is one with negative integers.
- Integers far apart (`when 0:`, `when 1000:`) are compared one by one, in the order of the arms.

### `fail` as an arm

*Since 0.6.2.* An arm of a `case` expression, and either branch of `? :`, can be `fail`. Such an
arm has no value, so it takes no part in the type of the expression:

```ts
function amountOf( maybeDatum: Optional<int> ): int {
    return case maybeDatum
        is Some{ value } => value
        else fail;
}

function positive( n: int ): int {
    return n > 0 ? n : fail;
}
```

## Narrowing with `is`

`is` is also a boolean operator, usable outside `case`:

```ts
function keep( o: Optional<int> ): Optional<int> {
    if( o is Some ) { return o; }
    return o is Some ? o : Some{ value: 0 };
}
```

## For Loops

Pebble allows imperative `for` loops.
They are compiled into functional recursion under the hood.

```ts
for( let i = 0; i < tx.inputs.length(); i = i + 1 ) {
    trace(tx.inputs[i]);
}
```

## While Loops

Pebble also supports `while` loops are also supported

```ts
let i = 0;
while( i < tx.outputs.length() ) {
    trace(tx.outputs[i]);
    i = i + 1;
}
```


:::tip

On-chain, both `for` and `while` are _bounded by transaction data size_.

They cannot introduce unbounded computation, as UPLC enforces resource limits.

:::

