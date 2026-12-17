# wst ast

**English** | [Русский](README.ru.md)

A tree for representing programs. Build this tree in your
compiler, dump it in the format below, and walk it to emit code.
That is the whole deal.

> [!NOTE]
> The tree comes in levels, called Level 0 through Level 4.
> Level 0 is the smallest useful version. Each level adds a few
> nodes and never removes any, so read top to bottom and stop
> at the level you want. A cheat sheet with all levels is at
> the very end.

## Pick a starting point

Three common situations. Open the one that matches what you
already have, then rejoin the levels below.

<details>
<summary>I already have a binary tree</summary>

Keep your node struct. Read `left` as first child and `right`
as next sibling, or keep a children vector if your tree already
generalizes. The dump in the examples is the same recursive
walk you would write for binary trees, extended to sibling
lists. The node table in Level 0 is the part to copy.

</details>

<details>
<summary>I have a lexer and parser skeleton</summary>

You need four pieces: node allocation, a way to append
children, a way to keep name text, and a dump walk. The table of ten
nodes in Level 0 is the contract. The build steps after it
are one concrete way to fill those four pieces in, and can
be skipped if your skeleton already has them.

</details>

<details>
<summary>I only need the interchange format</summary>

Read the file dump section and the cheat sheet at the end.
The level marker on the first line decides which tree shapes
a reader must accept. The example graphs show what those
trees look like when drawn.

</details>

## Level 0 — straight-line programs

Ten nodes. No types: every value is one kind of integer.
Functions take any number of arguments. That is already enough
for arithmetic, helper functions and calling between them.

### What a node holds

Every node answers three questions: what construct is this,
what are its children in order, and what extra data belongs
only to this construct. Those three answers are the whole spec.
How you store them in code is your own choice. The extra data
slot is called the payload from here on.

| field | job |
| ----- | --- |
| `kind` | Which construct this is. The parser sets it, later passes switch on it. Values are the node names in the table below, `program` at the root to `number` at the leaves. It decides what the payload means and which children to expect. |
| `span` | Start and end byte offset in the source. For error messages later. Optional at this level, and file dumps drop it. |
| `children` | An ordered list. One common encoding is `first`/`next` pointers, the left/right pair from binary trees repurposed so a node can hold any number of children. An array works too. Only the order is fixed by this spec. |
| `value` | Extra data for this kind only. `op` holds which operator, `name` holds the name text, `number` holds the integer. Other kinds leave it unused. How you hold these in code is your choice. |

![func params graph](examples/params.svg "params — parameters inline in func")

The graph shows a `func` with its name and two `param`
children side by side, in order. Names show as their text
here and in the dumps below.

### The ten nodes

| node | children | payload |
| ---- | -------- | ------- |
| `program` | declarations | |
| `func` | name, param*, block | |
| `param` | name | |
| `block` | var decls and statements, in order. The wrapper makes a body exactly one child of its func or if | |
| `var` | name, initializer | |
| `ret` | value, or nothing for a bare return | |
| `call` | callee, expr* | |
| `op` | one for unary ops, two for binary | which operator: `+ - * / % =` and unary `-` at this level |
| `name` | | the name text |
| `number` | | integer |

`param` nodes sit directly under `func`, and call arguments
sit directly under `call`. Lists have no wrapper node.
Segment boundaries come from child kinds and their order.

### Building it

Five steps:

1. Read the whole file into memory. Spans point into it.
2. Write a `next_token` that skips whitespace and comments and
   returns a kind plus the text slice it came from.
3. One parse function per shape. Each returns a node with its
   children appended in order.
4. Allocate nodes from a growable list, or plain `malloc` while
   learning. Keep each name as the text slice it came from, or
   as a copy of that text. The text is the `name` payload.
5. Dump by walking the tree: print kind and payload, then each
   child in order.

### Questions you might hit

<details>
<summary>I know binary trees. Is this that with new names?</summary>

Physically it can be: first-child/next-sibling pointers are
the left/right pair reused so a node can hold any number of
children. Logically it is simpler than that. The spec fixes
ordered children per kind. Storage encoding is not part of
the spec.

</details>

<details>
<summary>Where do variable values live?</summary>

Not in the tree. The tree is the shape of the program text.
A `var` node says a variable with this name starts as this
expression. Which slot it gets is a decision for whatever
emits code, and the name text ties all mentions of the
variable together until then.

</details>

### Example

Source spellings in the examples are illustrations. Your
language may spell these constructs differently. The tree
underneath is the point.

```zig
fn add(a, b) {
    return a + b;
}
```

```text
(program (func add (param a) (param b) (block (ret (+ a b)))))
```

```text
(program
  (func add
    (param a)
    (param b)
    (block
      (ret
        (+ a b)
      )
    )
  )
)
```

![straight graph](examples/straight.svg "straight — one function at level 0")

Reading the dump: headed nodes print in parentheses, leaves
print bare. `program` holds one `func`. Down at the bottom, `+`
holds `a` and `b`. The graph draws the same tree.

## Level 1 — branches and loops

Three nodes arrive, plus comparisons, logic and bit operations.

| node | children |
| ---- | -------- |
| `if` | condition, then body, else body if present |
| `while` | condition, body |
| `break` | none |

A condition is any expression. `0` means false, everything else
true, so there is no boolean node anywhere. Operators grow by
`== != < <= > >=`, by `&&` and `||`, by `| ^ & << >>`, and unary
`!` and `~`.

<details>
<summary>Why does `break` not name its loop?</summary>

Nesting already names it. The innermost enclosing `while` in
the tree is the target, the same way braces decide which block
a variable belongs to. A walk that tracks the current loop on
a stack resolves it on entry and forgets it on exit.

</details>

<details>
<summary>Why is a missing else absent instead of an empty block?</summary>

Absent means unwritten. An empty block means somebody wrote
`{ }`. An `if` with no else has two children, so the count
tells the cases apart.

</details>

```zig
fn add(a, b) {
    return a + b;
}


fn main() {
    add(19, 23);
}
```

```text
(program (func add (param a) (param b) (block (ret (+ a b)))) (func main (block (call add 19 23))))
```

```text
(program
  (func add
    (param a)
    (param b)
    (block
      (ret
        (+ a b)
      )
    )
  )
  (func main
    (block
      (call add 19 23)
    )
  )
)
```

![add graph](examples/add.svg "add — two functions, one calling the other")

```zig
fn count(n) {
    var i = 0;
    var sum = 0;

    while (i < n) {
        i = i + 1;

        if (i == 3) {
            break;
        }

        sum = sum + i;
    }

    return sum;
}
```

```text
(program (func count (param n) (block (var i 0) (var sum 0) (while (< i n) (block (= i (+ i 1)) (if (== i 3) (block (break))) (= sum (+ sum i)))) (ret sum))))
```

```text
(program
  (func count
    (param n)
    (block
      (var i 0)
      (var sum 0)
      (while
        (< i n)
        (block
          (= i
            (+ i 1)
          )
          (if
            (== i 3)
            (block
              (break)
            )
          )
          (= sum
            (+ sum i)
          )
        )
      )
      (ret sum)
    )
  )
)
```

![loop graph](examples/loop.svg "loop — counting with a break")

## Level 2 — types and floats

Types arrive, and with them the last big shape change.

- `type_ident` is the one new node. Its payload is a builtin
  type: `u8 i8 u16 i16 u32 i32 u64 i64 f32 f64`.
- `var`, `param` and `func` gain a type child. `var` becomes
  name, type, initializer. `param` becomes name, type. `func`
  becomes name, param*, type, block.
- `number` payloads widen to floats and single-byte chars,
  written `'a'` or `'\n'` in source.

That gained child is also how void functions appear. A `func`
with no type child is void: its `ret` nodes are bare, and a call
to it produces no value, so it only appears as a statement. A
typed func's `ret` nodes carry values. Below this level there
were no types, so the distinction could not arise.

A frontend may fill the type in itself. One such frontend reads
a missing type as `i64`, so its dumps are level 2 shaped even
for tiny programs. The shapes above are how the bare levels
look on their own terms.

```zig
fn scale(x: f64): f64 {
    return x * 1.5;
}


fn main() {
    var c: i32 = 'a';
    var f: f64 = scale(2.0);

    c;
    f;
}
```

```text
(program (func scale (param x f64) f64 (block (ret (* x 1.5)))) (func main (block (var c i32 'a') (var f f64 (call scale 2.0)) c f)))
```

```text
(program
  (func scale
    (param x f64)
    f64
    (block
      (ret
        (* x 1.5)
      )
    )
  )
  (func main
    (block
      (var c i32 'a')
      (var f f64
        (call scale 2.0)
      )
      c
      f
    )
  )
)
```

![float graph](examples/float.svg "float — typed call and a char")

## Level 3 — pointers, access and strings

Six nodes about getting at memory and text:

| node | children | notes |
| ---- | -------- | ----- |
| `ptr` | type | pointer to a type |
| `array` | size expr, elem type | size first, then the element type |
| `cast` | type, expr | type first, value second |
| `field` | expr, name | also name[, name] in type position |
| `index` | expr, expr | base, then index |
| `string` | — | the string text |

`field` is one node for every dot: struct fields, qualified
globals and calls like `Geometry.length(p)`, and qualified types
like `Geometry.Vec3`. Which reading applies comes from where the
node sits and what its names resolve to, never from the parser.
Unary `&` (address of) and `.*` (dereference) arrive here too,
since they only make sense once pointers exist. Binary `&` is
bit-and from level 1, and the child count tells them apart.
Strings wait until here because a string's implied type is a
pointer to a byte.

```zig
fn show(s: *u8): i32 {
    return s[0]:i32;
}


fn main() {
    show("hi");
}
```

```text
(program (func show (param s (ptr u8)) i32 (block (ret (cast i32 (index s 0))))) (func main (block (call show "hi"))))
```

```text
(program
  (func show
    (param s
      (ptr u8)
    )
    i32
    (block
      (ret
        (cast i32
          (index s 0)
        )
      )
    )
  )
  (func main
    (block
      (call show "hi")
    )
  )
)
```

![ptr graph](examples/ptr.svg "ptr — pointer, index and cast")

## Level 4 — structs and modules

The last level adds aggregates and splitting a program across
files:

| node | children | notes |
| ---- | -------- | ----- |
| `type` | name, fielddecl* | a struct declaration |
| `fielddecl` | name, type | one struct field |
| `initlist` | expr* | `{ … }` literal, array or struct by context |
| `container` | name, decl* | wraps a whole file |
| `include` | string | pulls another file's container in |

An `initlist` does not say which of the two it is. The declared
type of the variable it initializes decides, positionally, with
a missing tail read as zeros. A `container` publishes a file's
declarations under one name, and `include` is how another file
gains access to that name. Qualified access then goes through
`field` nodes, exactly as in level 3.

```zig
type V {
    x: i64,
    y: i64
}


fn main() {
    var v: V = { 1, 2 };
    var buf: [4]u8 = { 0 };

    v.x = buf[0]:i64 + v.y;
}
```

```text
(program (type V (fielddecl x i64) (fielddecl y i64)) (func main (block (var v (field V) (initlist 1 2)) (var buf (array 4 u8) (initlist 0)) (= (field v x) (+ (cast i64 (index buf 0)) (field v y))))))
```

```text
(program
  (type V
    (fielddecl x i64)
    (fielddecl y i64)
  )
  (func main
    (block
      (var v
        (field V)
        (initlist 1 2)
      )
      (var buf
        (array 4 u8)
        (initlist 0)
      )
      (=
        (field v x)
        (+
          (cast i64
            (index buf 0)
          )
          (field v y)
        )
      )
    )
  )
)
```

![vec graph](examples/vec.svg "vec — struct, array and literal")

```zig
Math {
    fn sq(x: i64): i64 {
        return x * x;
    }


    var TWO: i64 = 2;
}
```

```text
(program (container Math (func sq (param x i64) i64 (block (ret (* x x)))) (var TWO i64 2)))
```

```text
(program
  (container Math
    (func sq
      (param x i64)
      i64
      (block
        (ret
          (* x x)
        )
      )
    )
    (var TWO i64 2)
  )
)
```

![math graph](examples/math.svg "math — a container file")

## File dump

If your compiler should hand trees to another compiler, this is
the form to use. It is the same tree as the dumps above, with
these rules applied:

```text
# wst-ast 2
(names (0 "scale") (1 "x") ...)
(program (func scale (param x f64) f64 (block ...)) ...) $
```

- The first line says the level. A reader refuses levels it
  does not know instead of guessing.
- Spans are not in the file. Payload and shape only.
- Numbers come from the payload. Ints print in decimal, so
  `0xff` in source becomes `255` in a file. Floats print
  round-trip accurate, and chars print quoted.
- An absent child prints nothing. A void func has no type
  child, an if with no else has two children and a bare ret
  has none.
- `$` ends the file, so a reader knows it has everything.

Pretty form is the same tree with newlines added: two spaces
per level, closing paren on its own line, and a node whose
children are all leaves stays on one line. A dump in either
form is the same dump, so a reader may accept both.

Names have two forms for now, and one wins later:

```text
text way:   (call add 19 23)       bare names, no header needed
id way:     (call (name 3) 19 23)  header carries the texts
strings:    quoted either way
```

Reading a dump: parenthesized nodes are headed by their kind or
their operator, leaves print bare, and children always appear
in order. The graphs in this file draw exactly that tree, with
each node as a box and each child as an arrow from its parent.

## Cheat sheet

| level | adds | nodes |
| ----- | ---- | ----- |
| Level 0 | `program func param block var ret call op name number` | 10 |
| Level 1 | `if while break`, comparison/logic/bit ops | 13 |
| Level 2 | `type_ident`, float and char numbers, type children | 14 |
| Level 3 | `ptr array cast field index string`, unary `&` and `.*` | 20 |
| Level 4 | `type fielddecl initlist container include` | 25 |

| level | binary ops | unary ops |
| ----- | ---------- | --------- |
| Level 0 | `+ - * / %` and `=` | `-` |
| Level 1 | `== != < <= > >= \|\| && \| ^ & << >>` | `! ~` |
| Level 3 | | `& .*` |

| level | types available |
| ----- | --------------- |
| Level 0–1 | none. values are plain integers |
| Level 2 | `u8 i8 u16 i16 u32 i32 u64 f32 f64` |

---

No code here on purpose. The tree is the spec. The rest is your
compiler.
