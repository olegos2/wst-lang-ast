# wst ast

the tree, basically. every wst-ish compiler grows one of these.
this is the shared part. one node type, children are a sibling list,
that's most of it.

- `span` -- byte range in the source. errors, carets and asm
  comments hang off it. file dumps drop it since it only means
  something next to the source. (kihap hasn't got one and misses it.)
- `aux` -- spare int, zero unless you put something there.
  slot, depth, flags, up to you. we don't touch it.
- missing children are absent in memory. dumps write `NIL` so the
  fixed slots line up.
- the parser resolves nothing. `name` is just an intern id until
  somebody downstream cares.

## levels

higher level, more nodes, and every level keeps the ones below it.
a level 2 tree never uses a level 3 node. that is the whole rule.
readers are expected to refuse levels they do not know.
| level | adds |
| ----- | ---- |
| L0 | straight-line ints. one type `i64`, no branches, no loops. 12 nodes |
| L1 | the int core. `if`, `while`, `break`, comparisons, logic and bit ops. 15 nodes |
| L2 | float and char numbers, the other builtin types. no new nodes, `number` and `type_ident` payloads widen |
| L3 | pointers, arrays, casts, field and index access, strings |
| L4 | struct types and literals, containers, includes |

## nodes

children lists are the same at every level. `?` marks a child that
may simply not be there.

| node | level | children | payload |
| ---- | ----- | -------- | ------- |
| program | 0 | decl* | |
| func | 0 | name params type block | |
| type_ident | 0 | | builtin type id. only `i64` until L2 |
| ret | 0 | expr | |
| call | 0 | expr args | |
| params | 0 | param* | |
| param | 0 | name type | |
| block | 0 | (var\|stmt)* | |
| var | 0 | name type expr | |
| op | 0 | expr (unary), expr expr (binary) | which op (below) |
| name | 0 | | intern id |
| number | 0 | | i64. f64 and char arrive at L2 |
| if | 1 | expr stmt stmt? | |
| while | 1 | expr stmt | |
| break | 1 | | |
| number | 2 | | i64 \| f64 \| char |
| ptr | 3 | type | |
| array | 3 | expr type | size first, then element |
| cast | 3 | type expr | |
| field | 3 | expr name | name name in type position, same node |
| index | 3 | expr expr | |
| string | 3 | | names-table id |
| type | 4 | name fields | |
| fields | 4 | fielddecl* | |
| fielddecl | 4 | name type | |
| arraylit | 4 | expr* | |
| container | 4 | name decl* | |
| include | 4 | string | |

## ops

`op` by level. assigning is an op too: `=`, children are target, value.

| level | binary | unary |
| ----- | ------ | ----- |
| L0 | `+ - * / %` and `=` | `-` |
| L1 | `== != < <= > >= \|\| && \| ^ & << >>` | `! ~` |
| L3 | | `& .*` |

binary `&` is bit and, unary `&` is address of. arity tells them apart.

builtin types for `type_ident`:

| level | types |
| ----- | ----- |
| L0 | `i64` |
| L2 | `u8 i8 u16 i16 u32 i32 u64 f32 f64` |

plain list of all of it also sits in [nodes.txt](nodes.txt).

## file dump

this is the form meant to travel between compilers. ours on stdout
is close but keeps source spellings and spans locally.

```text
# wst-ast 2
(names (0 "add") (1 "a") ...)
(program (func add (params ...) i64 (block ...)) ...) $
```

- first line says the level. `# wst-ast 2` and so on.
- no spans in the file. payload and shape only.
- numbers come from the payload. ints print decimal and floats
  print round-trip. chars print quoted, like `'a'` or `'\n'`.
  `0xff` in source becomes `255` in a file.
- `NIL` sits in every empty fixed slot. there are three such slots
  in the whole tree. func return type, if else body, ret value.
- `aux` rides along as one trailing int when it is not zero.
  no trailing int means zero.
- names come in two ways for now. text way prints them bare, which
  is what stdout dumps do, and needs no header. id way puts the
  `(names ...)` header up front and prints `(name 3)` instead.
  strings print quoted either way. both are fine for now and one
  of them wins later, no plan which.
- `$` ends the file.

## examples

### L1 — ints

#### add calls

![add graph](examples/add.svg)

```zig
fn add(a: i64, b: i64): i64 {
    return a + b;
}


fn main() {
    add(19, 23);
}
```

```text
(program (func add (params (param a i64) (param b i64)) i64 (block (ret (+ a b)))) (func main (params) NIL (block (call add (args 19 23)))))
```

#### loop, branch, break

![loop graph](examples/loop.svg)

```zig
fn count(n: i64): i64 {
    var i: i64 = 0;
    var sum: i64 = 0;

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
(program (func count (params (param n i64)) i64 (block (var i i64 0) (var sum i64 0) (while (< i n) (block (= i (+ i 1)) (if (== i 3) (block (break)) NIL) (= sum (+ sum i)))) (ret sum))))
```

### L2 — float and char numbers

#### a float call and a char

![float graph](examples/float.svg)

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
(program (func scale (params (param x f64)) f64 (block (ret (* x 1.5)))) (func main (params) NIL (block (var c i32 'a') (var f f64 (call scale (args 2.0))) c f)))
```

### L3 — pointers and access

#### pointer, index, cast, string

![ptr graph](examples/ptr.svg)

```zig
fn show(s: *u8): i32 {
    return s[0]:i32;
}


fn main() {
    show("hi");
}
```

```text
(program (func show (params (param s (ptr u8))) i32 (block (ret (cast i32 (index s 0))))) (func main (params) NIL (block (call show (args "hi")))))
```

---

### L4 — structs and modules

#### struct type, array, cast, literal

![vec graph](examples/vec.svg)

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
(program (type V (fields (fielddecl x i64) (fielddecl y i64))) (func main (params) NIL (block (var v (field V) (arraylit 1 2)) (var buf (array 4 u8) (arraylit 0)) (= (field v x) (+ (cast i64 (index buf 0)) (field v y))))))
```

#### a container file

![math graph](examples/math.svg)

```zig
Math {
    fn sq(x: i64): i64 {
        return x * x;
    }


    var TWO: i64 = 2;
}
```

```text
(program (container Math (func sq (params (param x i64)) i64 (block (ret (* x x)))) (var TWO i64 2)))
```

---

no code here on purpose. wst-lang has the compiler, this is just the shape.
