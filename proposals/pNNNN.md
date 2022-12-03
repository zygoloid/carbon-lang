# Code generation

<!--
Part of the Carbon Language project, under the Apache License v2.0 with LLVM
Exceptions. See /LICENSE for license information.
SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
-->

[Pull request](https://github.com/carbon-language/carbon-lang/pull/####)

<!-- toc -->

## Table of contents

-   [TODO: Initial proposal setup](#todo-initial-proposal-setup)
-   [Abstract](#abstract)
-   [Problem](#problem)
-   [Background](#background)
-   [Proposal](#proposal)
-   [Details](#details)
-   [Rationale](#rationale)
-   [Alternatives considered](#alternatives-considered)

<!-- tocstop -->

## TODO: Initial proposal setup

> TIP: Run `./new_proposal.py "TITLE"` to do new proposal setup.

1. Copy this template to `new.md`, and create a commit.
2. Create a GitHub pull request, to get a pull request number.
    - Add the `proposal draft` label to the pull request.
3. Rename `new.md` to `/proposals/p####.md`, where `####` should be the pull
   request number.
4. Update the title of the proposal (the `TODO` on line 1).
5. Update the link to the pull request (the `####` on line 11).
6. Delete this section.

TODOs indicate where content should be updated for a proposal. See
[Carbon Governance and Evolution](/docs/project/evolution.md) for more details.

## Abstract

This proposal adds a mechanism to procedurally generate Carbon code during
compilation based on code snippets provided by the developer. Unlike macros in
C++, this mechanism is hygienic and code is composed out of semantically
meaningful pieces rather than forming and interpreting a sequence of tokens.

## Problem

In order to express code without excessive redundancy, it is sometimes
desirable to write meta-programs, which compute the desired code rather than
expressing it directly. One way to do this in Carbon is with the generics
system: checked generics and template generics give mechanisms to support
writing code that, through monomorphization, generates the desired program
instead of expressing each variation of a class or function directly.

Generics only solve this problem when there is sufficient uniformity in the
desired output. They also introduce an abstraction penalty, because the only
way to pass a block of code as a parameter is to wrap it in a function and
capture any state that is shared between the code block and its environment.

## Background

-   Macros in C and C++ are sometimes used for code generation purposes.
    However, they suffer from severe problems:
    -   Macros produce a token sequence that is interpreted afresh in each
        context in which the macro is expanded. This leads to the expansion
        often having an unintended semantic interpretation. For example, names
        are bound to unintended targets and parentheses must be used carefully
        to avoid precedence issues after expansion.
    -   Macros take tokens as input, and operate with no semantic understanding
        of those tokens. Passing `map<int, int>` to a macro often fails in C++
        because the macro doesn't realize that the `,` is not terminating the
        macro argument.
    -   Macros have very little computational power, making it hard to express
        many desired code generation patterns with them.

-   The GHC Haskell compiler has an extension named
    [Template Haskell](https://wiki.haskell.org/Template_Haskell) whose syntax
    and semantics directly inspired this proposal.

## Proposal

The main idea of this proposal is to represent code fragments -- pieces of
Carbon AST -- as values in a Carbon program that can be created and, in limited
ways, manipulated at compile time. Code fragments are created by writing code
within code fragment literals. The only supported use of a code fragment is
_injecting_ it into a context where it "fits" -- statements into a statement
context, and expressions of type `T` into a context where an expression of type
`T` can appear.

We add new expressions to Carbon to capture and inject code fragments:

-   The syntax `{| statement1; statement2; |}` is a _block literal_, which is a
    value of type `Core.CodeBlock`.
-   The syntax `(| expression |)` is an _expression literal_, which is a value
    of type `Core.Expression(T)`, where `T` is the type of the expression.
-   The syntax `${expression}` performs code block injection. `${ {| stmt; |}
    }` is equivalent to `stmt;`.
-   The syntax `$(expression)` performs expression injection. `$( (| expression
    |) )` is equivalent to `expression`, except that it is never an lvalue
    expression.

Under this proposal, the following operators would no longer be available for
use for other purposes:

-   `|` as a prefix or postfix operator.
-   `$` as a prefix operator.

While this proposal treads on similar ground to reflection, this is _not_ a
reflection proposal, and no mechanism is provided to introspect or transform
code fragment literals.

## Details

### Name resolution

Unqualified names are looked up where they appear. When code is injected, if
the entity named by an unqualified name is not usable at the point of
injection, the injection is invalid. This can happen in two ways:

-   The named entity is not in scope.
    ```
    fn F(template e:! Core.Expression(i32)) -> i32 {
      var v: i32 = 3;
      return $(e);
    }
    fn G() -> i32 {
      var v: i32 = 5;
      // Error: in instantiation of `F`,
      // `v` from previous line is not in scope.
      return F((|v|));
    }
    ```

-   The named entity is in scope but is not usable.
    ```
    fn F() {
      var n: i32 = 0;
      class C {
        fn G() -> i32 {
          template let expr:! auto = (| n |);
          // Error: `n` is not usable from here.
          // Same as error for `return n;`.
          return $(expr);
        }
      }
    }
    ```

### Access control

Access checks in captured code are performed from the context in which the
capture was written, not from the point of injection.

```
class A {
  fn Access(a: Core.Expression(A)) -> Core.Expression(i32) {
    return (| $(a).n |);
  }
  fn Make() -> Self { return {.n = 5}; }
  private var n: i32;
}
fn F() -> i32 {
  var a: A = A.Make();
  // OK, expands to `return a.n;`
  return $( A.Access(a) );
}
```

### Evaluation of code literals

Evaluation of a code literal creates a new AST fragment whose contents are
specified by the literal. Any `$(...)` injections within a code literal are
performed when the literal is evaluated. For example, in the previous example,
the `$(a)` injection is performed when evaluating the `(| $(a).n |)` literal,
not when injecting it into `F`.

The argument to `$(...)` or `${...}` is required to be a constant phase
expression, and therefore cannot depend on any generic or runtime parameters,
except when it appears inside a code literal.

We currently don't have a mechanism to prevent code literals from appearing in
code that can be evaluated at runtime.  As a consequence, it is not an error to
evaluate a code literal at runtime, but there is no value in doing so, because
it is not possible to inject a code literal formed at runtime. Any errors that
would normally result from injection failing, such as because the injected code
references a variable that is not in scope, are not produced if a code literal
is evaluated at runtime. If we add a mechanism paralleling C++'s `consteval` to
Carbon, we should consider using it to restrict code literals so they can only
appear in compile time evaluations.

### Type checking of code literals

Code literals are fully type-checked when they are encountered. However, they
may contain injections that depend on an enclosing template parameter, and if
so, type-checking for those portions of the code literal will be delayed as
usual.

### `break` and `continue`

If a code block literal contains `break` or `continue` outside of a loop, uses
of those keywords will break out of or continue the innermost enclosing loop
where the code block is injected.

The standard libary provides a mechanism to specify what happens when these
control flow keywords are encountered. This can be expressed directly in
Carbon:

```
private fn Increment(n: i32*) -> i32 { ++*n; return *n; }
fn (Core.CodeBlock).OnLoopExit[me: Self](cont: Core.CodeBlock,
                                         brk: Core.CodeBlock,
                                         other: Core.CodeBlock) {
  return {|
    var state: i32 = 0;
    while (Increment(&state) == 1) {
      ${me}
      ++state;
    }
    match (state) {
      case 1 => { ${brk} }
      case 2 => { ${cont} }
      case 3 => { ${other} }
      default => { Unreachable(); }
    }
  |};
}
```

... but would generate better code if implemented as built-in functionality.

### `return`

Like `break` and `continue`, `return` is interpreted in the context in which
the code is injected.

### `for` desugaring

The interface `Core.For` is provided to customize `for` loops:

```
interface For {
  let Element:! Type;
  fn Visit(template range:! Core.Expression(Self),
           template body:! FnTy(Core.Expression(Element), Core.CodeBlock)) -> Core.CodeBlock;
}
```

A `for` loop of the form

```
for (PATTERN in RANGE) { BODY }
```

is rewritten as

```
fn MakeBody(template value:! Core.Expression(typeof(RANGE).(For.Element))) -> Core.CodeBlock {
  return {|
    let PATTERN = $(value);
    BODY;
  |};
}
// The lifetime of range ends at the end of the loop.
let range: auto = RANGE;
${ typeof(RANGE).(For.Visit)((|range|), MakeBody) }
```

For example, given:

```
class Vec {
  var arr: Array(i32, 5);
  impl as For where .Element = i32 {
    fn Visit[me: Self](template range:! Core.Expression(Self),
                       template body:! FnTy(Core.Expression(Element), Core.CodeBlock)) -> Core.CodeBlock {
      return {|
        var index: i32 = 0;
        while (index != 5) {
          ${ body( (| $(range).arr[index] |) ) }
          ++index;
        }
      |};
    }
  }
}

fn F(vec: Vec) -> i32 {
  for (v: i32 in vec) {
    Print("{0}", v);
  }
  return 0;
}
```

`F` is rewritten to:

```
fn F(vec: Vec) -> i32 {
  fn MakeBody(template value:! Core.Expression(i32)) -> Core.CodeBlock {
    return {|
      let v: i32 = $(value);
      Print("{0}", v);
    |};
  }
  let range: auto = vec;
  ${ Vec.(For.Visit)((|range|), MakeBody) }
  // Lifetime of `range` ends here.
  return 0;
}
```

... which, after code injection, produces this:

```
fn F(vec: Vec) -> i32 {
  let range: auto = vec;
  var index: i32 = 0;
  while (index != 5) {
    let v: i32 = range.arr[index];
    Print("{0}", v);
    ++index;
  }
  // Lifetime of `index` ends here.
  // Lifetime of `range` ends here.
  return 0;
}
```

### `match` desugaring

As described in
[#2187](https://github.com/carbon-language/carbon-lang/pull/2187), `match` on a
user-defined type is performed by synthesizing an implementation of a
user-defined continuation interface. Under this proposal, instead of a
continuation interface, user-defined types would be supplied a code generation
interface.

Under #2187, `Optional` might be implemented as:

```
class Optional(T:! Type) {
  // Factory functions
  fn Some(value: T) -> Self;
  let None:! Self;

  private var has_value: bool;
  private var value: T;

  external impl as Match {
    interface Continuation {
      extends Match.BaseContinuation;
      fn Some[addr me: Self*](value: T) -> ReturnType;
      fn None[addr me: Self*]() -> ReturnType;
    }
    fn Op[me: Self, C:! Continuation](continuation: C*) -> C.ReturnType {
      if (me.has_value) {
        return continuation->Some(me.value);
      } else {
        return continuation->None();
      }
    }
  }

  // Operations like destruction, copying, assignment, and comparison are
  // omitted for brevity.
}
```

... and pattern matching an `Optional(T)` would involve multiple function calls
and inversion of control, with the body of each arm of the `match` emitted in a
separate function from its lexically enclosing context.

In this proposal, they could instead be implemented as:

```
class Optional(T:! Type) {
  // Factory functions
  fn Some(value: T) -> Self;
  let None:! Self;

  private var has_value: bool;
  private var value: T;

  external impl as Match {
    interface Continuation {
      fn Some(value: Expression(T)) -> CodeBlock;
      fn None() -> CodeBlock;
    }
    fn Op[C:! Continuation](scrutinee: Expression(Self), continuation: C*) -> CodeBlock {
      return {|
        if ($(scrutinee).has_value) {
          return $(continuation->Some((|$(scrutinee).value|)));
        } else {
          return $(continuation->None());
        }
      };
    }
  }

  // Operations like destruction, copying, assignment, and comparison are
  // omitted for brevity.
}
```

... and pattern matching an `Optional(T)` would generate code within the same
function that directly decomposes the optional.

### `if constexpr`

This proposal supports functionality equivalent to the C++17 `if constexpr` feature:

```
template<typename T> void CallFoo() {
  if constexpr (T::HasMemberFoo) {
    T::Foo();
  } else {
    Foo<T>();
  }
}
```

can be expressed with this proposal as:

```
fn CallFoo[template T:! Type]() {
  ${
    if T.HasMemberFoo then {|
      T.Foo();
    |} else {|
      Foo(T);
    |}
  }
}
```

## Rationale

TODO: How does this proposal effectively advance Carbon's goals? Rather than
re-stating the full motivation, this should connect that motivation back to
Carbon's stated goals and principles. This may evolve during review. Use links
to appropriate sections of [`/docs/project/goals.md`](/docs/project/goals.md),
and/or to documents in [`/docs/project/principles`](/docs/project/principles).
For example:

-   [Community and culture](/docs/project/goals.md#community-and-culture)
-   [Language tools and ecosystem](/docs/project/goals.md#language-tools-and-ecosystem)
-   [Performance-critical software](/docs/project/goals.md#performance-critical-software)
-   [Software and language evolution](/docs/project/goals.md#software-and-language-evolution)
-   [Code that is easy to read, understand, and write](/docs/project/goals.md#code-that-is-easy-to-read-understand-and-write)
-   [Practical safety and testing mechanisms](/docs/project/goals.md#practical-safety-and-testing-mechanisms)
-   [Fast and scalable development](/docs/project/goals.md#fast-and-scalable-development)
-   [Modern OS platforms, hardware architectures, and environments](/docs/project/goals.md#modern-os-platforms-hardware-architectures-and-environments)
-   [Interoperability with and migration from existing C++ code](/docs/project/goals.md#interoperability-with-and-migration-from-existing-c-code)

## Alternatives considered

### Richer types for code fragments

We could extend the types used for code fragments to describe more about what
the code fragment does. For example, we could give code blocks different types
depending on whether they use `continue` or `break`. This would make it
possible to state in the type system whether a code generation mechanism
intends to support being given a code block that uses these facilities.

However, this would introduce additional complexity into the type system,
especially if we wanted to track all kinds of information about which code
blocks are supported and which are not. For example, we'd presumably also need
to track whether the code block returns and what return types are used, and if
we add coroutines support, we'd likely also need to track whether the code
block suspends.

The only use for a code fragment is injection, which is a constant phase
operation, so we don't get much diagnostic benefit from expressing these kinds
of constraints in the type system. If it's important for code generation
facilities to be able to reject code blocks with certain properties, we can
provide library utilities to query those properties instead of modeling them in
the type system.

We make an exception for tracking the type of an expression, because this
permits type-checking of type literals prior to performing any injections.

### Injecting lvalue expressions

We could provide a mechanism for expressing lvalue expression literals and for
injecting them. Instead, we currently only support capture and injetion of
rvalues. In cases where an lvalue is desired, an expression of pointer type
must be used instead.

## Future work

### Programmatically generating declarations

This proposal does not provide direct support for programmatically generating a
declaration, such as a class or function, except when such constructs appear
within a code block. This seems like useful functionality that a future
proposal should consider.

### Programmatically generating identifiers

When generating code that becomes part of an interface, it can be useful to be
able to programmatically generate an identifier from a string and to be able to
inject that identifier into a context where an identifier is desired.

```
fn MakeThing(template name:! String) -> Type {
  class C {
    // Hypothetical syntax for identifier injection: $#(expr)
    var $#(name): i32;
    fn $#("Get" + name.ToUpperCamelCase())[me: Self]() -> i32 {
      return me.$#(name);
    }
  }
  return C;
}

alias Counter = MakeThing("count");
var n: Counter = {.count = 1};
var m: i32 = n.GetCount();
```
