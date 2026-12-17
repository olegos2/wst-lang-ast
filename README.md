# wst ast

the tree, basically. every wst-ish compiler grows one of these.
this is the shared part. one node type, kids are a sibling list,
that's most of it.

- `span` -- byte range in the source. errors, carets and asm
  comments hang off it. (kihap hasn't got one and misses it.)
- `aux` -- spare int, zero unless you put something there.
  slot, depth, flags, up to you. we don't touch it.
- missing kids are absent in memory. a dump writes `NIL` so the
  fixed slots line up.
- the parser resolves nothing. `name` is just an intern id until
  somebody downstream cares.

## the split

two piles. ● is fixed for everyone. ○ is fair game.

| ● core (15) | ○ extensions (13) |
| ----------- | ----------------- |
| `program` `func` `params` `param` `block` `var` `if` `while` `break` `ret` `call` `args` `op` `name` `number` | `container` `include` `type` `fields` `fielddecl` `cast` `field` `index` `arraylit` `ptr` `array` `type_ident` `string` |

if your compiler has the ● pile we can trade dumps. the ○ pile is
wst-lang territory and the examples below say so where it counts.

## ● core — fixed

these 15, same kids and same payloads everywhere. lowercase names
on purpose so dumps read like the source.

| node     | kids              | payload          |
| -------- | ----------------- | ---------------- |
| program  | decl*             |                  |
| func     | name params type? block |            |
| params   | param*            |                  |
| param    | name type         |                  |
| block    | (var\|stmt)*      |                  |
| var      | name type expr    |                  |
| if       | expr stmt stmt?   |                  |
| while    | expr stmt         |                  |
| break    |                   |                  |
| ret      | expr?             |                  |
| call     | expr args         |                  |
| args     | expr*             |                  |
| op       | expr / expr expr  | which op (below) |
| name     |                   | intern id        |
| number   |                   | i64, f64, char   |

`op` binary: `|| && == != < <= > >= | ^ & << >> + - * / %`
`op` unary: `- ! ~ & .*` assigning is an op too: `=`, kids are target, value.

---

## ○ extensions — wst extras

below this line is wst territory. none of it is required to call
your tree wst ast. wst-lang grows all of these and somebody else
will grow their own instead next to core.

| node       | kids                  | payload        |
| ---------- | --------------------- | -------------- |
| container  | name decl*            |                |
| include    | string                |                |
| type       | name fields           |                |
| fields     | fielddecl*            |                |
| fielddecl  | name type             |                |
| cast       | type expr             |                |
| field      | expr name             | name, name in type position |
| index      | expr expr             |                |
| arraylit   | expr*                 |                |
| ptr        | type                  |                |
| array      | expr type             | size, then element |
| type_ident |                       | builtin type id |
| string     |                       | names-table id |

plain list of all of it also sits in [nodes.txt](nodes.txt).

## dump sketch

ours is one line on stdout. file form, roughly:

```text
(names (0 "add") (1 "a") ...)
(program (func add (params ...) i64 (block ...)) ...) $
```

`NIL` = kid not there (func with no return type, bare `ret;`, no else).
`$` ends the file. numbers print from the payload, not the source,
so a dump can be read back without the source file.

## examples

### ● core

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
(program (func add (params (param a i64) (param b i64)) i64 (block (ret (+ a b)))) (func main (params) (block (call add (args 19 23)))))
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

---

### ○ extensions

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
(program (type V (fields (fielddecl x i64) (fielddecl y i64))) (func main (params) (block (var v (field V) (arraylit 1 2)) (var buf (array 4 u8) (arraylit 0)) (= (field v x) (+ (cast i64 (index buf 0)) (field v y))))))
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
