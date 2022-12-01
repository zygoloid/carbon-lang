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

TODO: Template Haskell

## Proposal

Add new expressions to Carbon to capture and inject code fragments:

-   The syntax `{| statement1; statement2; |}` is a _block literal_, which is a
    value of type `Core.CodeBlock`.
-   The syntax `(| expression |)` is an _expression literal_, which is a value
    of type `Core.Expression(T)`, where `T` is the type of the expression.
-   The syntax `${expression}` performs code block injection. `${ {| stmt; |}
    }` is equivalent to `stmt;`.
-   The syntax `$(expression)` performs expression injection. `$( (| expression
    |) )` is equivalent to `expression`.

Under this proposal, the following operators would no longer be available for
use for other purposes:

-   `|` as a prefix or postfix operator.
-   `$` as a prefix operator.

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

If a code block literal contains `break` or `continue`, the type of the literal
is `Core.LoopBody` rather than `Core.CodeBlock`. `CodeBlock` implicitly
converts to `LoopBody`, but there is no conversion in the other direction. A
`LoopBody` can only be injected into a context where `break` and `continue` can
appear.

### `return`

TODO

### `for` desugaring

The interface `Core.For` is provided to customize `for` loops:

```
interface For {
  let Element:! Type;
  fn Visit(template range:! Core.Expression(Self),
           template body:! FnTy(Core.Expression(Element), Core.LoopBody)) -> Core.CodeBlock;
}
```

A `for` loop of the form

```
for (PATTERN in RANGE) { BODY }
```

is rewritten as

```
fn MakeBody(template value:! Core.Expression(typeof(RANGE).(For.Element))) -> Core.LoopBody {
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
                       template body:! FnTy(Core.Expression(Element), Core.LoopBody)) -> Core.CodeBlock {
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
  fn MakeBody(template value:! Core.Expression(i32)) -> Core.LoopBody {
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

TODO: What alternative solutions have you considered?

## Future work

### Programmatically generating identifiers
