# Name lookup

<!--
Part of the Carbon Language project, under the Apache License v2.0 with LLVM
Exceptions. See /LICENSE for license information.
SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
-->

<!-- toc -->

## Table of contents

-   [Overview](#overview)
    -   [Name introduction](#name-introduction)
    -   [Scopes](#scopes)
        -   [Package scope](#package-scope)
        -   [Namespace scope](#namespace-scope)
        -   [Type scope](#type-scope)
        -   [Local scope](#local-scope)
    -   [Same name](#same-name)
    -   [Scope search](#scope-search)
    -   [Unqualified name lookup](#unqualified-name-lookup)
        -   [Shadowing](#shadowing)
        -   [Alternatives](#alternatives)
    -   [Name lookup for common, standard types](#name-lookup-for-common-standard-types)

<!-- tocstop -->

## Overview

Names are always [introduced](#name-introduction) into some [scope](#scopes)
which defines where they can be [referenced](#scope-search).

### Name introduction

Within each scope, names accumulate top-down within a file. Names are introduced
by either:

-   An unqualified declaration of a name, which introduces or redeclares the
    specified name in the innermost enclosing scope.
-   A qualified declaration of a name, which introduces or redeclares the
    specified name in the specified scope.
-   An [import](code_and_name_organization/README.md#imports), which introduces
    all of the names exported from the specified library into their
    corresponding scopes.
    -   An import is also an unqualified declaration of its package name, and as
        such, it introduces the package name into the scope of the importing
        file.

A declaration using an unqualified name is introduced into the innermost
enclosing scope. A declaration using a qualified name is introduced into the
named scope, which is required to be the same as, or nested within, the
innermost enclosing scope.

### Scopes

Carbon has several different kinds of scope:

-   A [package scope](#package-scope) is the scope of the top level of every
    file in a package.
-   A [namespace scope](#namespace-scope) is the scope of a named namespace.
-   A [type scope](#type-scope) is the scope associated with a type.
-   A [local scope](#local-scope) is the scope of a function invocation or a
    braced block of code, where state such as local variables resides.

Many of these scopes are themselves named. Carbon has a special facility for
introducing a dedicated named scope just like C++, but we traverse nested names
in a uniform way with `.`-separated names:

```
namespace Foo;
namespace Foo.Bar;
alias Foo.Bar.MyInt = i32;

fn F(x: Foo.Bar.MyInt);
fn Foo.G(y: Bar.MyInt);
```

Scopes nest, but are not entirely lexical: an entity can be declared outside its
scope by using a qualified name, and within the declaration, after the name of
the entity, the scopes of the entity are re-entered.

```
namespace MyThings;

// Enters the scope of namespace `MyThings` and declares
// the name `Widget` there.
class MyThings.Widget {
  // Declares the name `HexagonalPart` in the type scope
  // of class `Widget`.
  class HexagonalPart {}
  // ✅ Finds name `HexagonalPart` in current scope `Widget`.
  var hex_part: HexagonalPart;
  // ✅ Finds name `Widget` in enclosing namespace scope `MyThing`.
  fn Make() -> Widget;
}

// Re-enters the scope of namespace `MyThings` and the scope
// of class `Widget` and defines the member function `Make`.
// ✅ Finds the name `Widget` in the enclosing scope `MyThings`.
fn MyThings.Widget.Make() -> Widget {
  // ✅ Finds the name `HexagonalPart` in the enclosing scope
  // of class `Widget`.
  return {.hex_part = {} as HexagonalPart};
}

// ❌ No name `Widget` declared in this scope.
var w: Widget;
```

#### Package scope

Carbon packages are named scopes, so to get to an imported name from the
`Abseil` package you would write `Abseil.Foo`. The "top-level" file scope is
that of the Carbon package containing the file, meaning that there is no
"global" scope. Dedicated namespaces can be reopened within a package, but there
is no way to reopen a package without being a library and file _within_ that
package.

Note that libraries (unlike packages) do **not** introduce a scope; instead,
they share the scope of their package. This is based on the observation that in
practice, a fairly coarse scoping tends to work best, with some degree of global
registry to establish a unique package name.

#### Namespace scope

Unlike in C++, there is no block syntax for namespaces. Instead, a namespace
scope contains all entities that are named with a qualified name specifying the
namespace. Unlike in C++, no prior unqualified declaration within the namespace
is required.

#### Type scope

A type scope is the scope of a type. For a [class](classes.md),
[interface](generics/overview.md#interfaces),
[impl](generics/overview.md#implementing-interfaces),
[constraint](generics/overview.md#named-constraints), or
[adapter](generics/overview.md#adapting-types), this scope includes the lexical
contents of the type definition and contains the names introduced into that
scope, including any members inherited from extended
[base classes](classes.md#inheritance) or
[constraints](generics/overview.md#requiring-or-extending-another-interface) and
any members of
[internally implemented constraints](generics/overview.md#implementing-interfaces).
For [struct types](classes.md#struct-types), which don't have a definition, the
scope contains the fields and nothing else. [Tuple types](tuples.md) have an
empty scope.

```
// Scope of `Base` contains `v` and `F`.
base class Base {
  var v: i32;
  fn F[me: Self]() -> ;
}
// Scope of `Derived` contains `w`, plus `v` and `F` inherited from `Base`.
class Derived extends Base {
  var w: i32;
}
```

**TODO**: Decide on how we want to deal with hiding in inheritance situations.
See [discussion elsewhere](classes.md#overloaded-methods). We may want to keep
the derived and base class scopes separate to facilitate this, and instead
specify that searching a derived class scope also looks in base class scopes.

The complete set of members of a type is fixed at the point where a type becomes
complete. Any attempt to add new members after that point is an error.

```
class MemberAddedLate {
  fn F();
}

// ❌ Cannot add members to a class after it becomes complete.
fn MemberAddedLate.G() {}

// ❌ Cannot add members to a struct type.
fn {.a: i32}.H() {}
```

Each instance of a type has a separate copy of any variables (fields) in the
type scope.

#### Local scope

Local scopes represent transient execution state. Each execution of a local
scope has a separate copy of any variables (local variables) in that scope.

Local scopes are formed by:

-   Braced blocks of code. `{` ... `}`
-   Parameter lists, including any deduced parameters or `me` parameters.
    -   The scope of a parameter list in a declaration of a function, class,
        etc. contains the entire declaration, including the definition if
        present.
-   [For statements](control_flow/loops.md#for), including their _var
    declaration_.
    -   Unlike in C++, under the [shadowing](#shadowing) rules described below,
        a variable with the same name as the loop variable may be introduced in
        the loop body, but any attempt to use that name would be ambiguous.

### Same name

Two _word_\s represent the _same name_ if they are identical after conversion
into
[Unicode Normalization Form C](https://unicode.org/reports/tr15/#Norm_Forms)
("NFC"). Carbon does not distinguish between words that represent the same name.
For ABI purposes, the NFC version of the name is used, for compatibility with
C++'s requirement that
[identifiers are expressed in NFC](https://eel.is/c++draft/lex.name#1).

Two _word_\s represent _similar names_ if they are
[confusable](http://www.unicode.org/reports/tr39/#Confusable_Detection), that
is, they have the same skeleton as defined in Unicode UAX #39. Note that words
that represent the same name also represent similar names.

Any search of a scope for a name looks for not only declarations of the same
name being queried, but also for similar names. If any search finds a name that
is similar to that being looked up, but not the same, the program is invalid.

```
// The name of this function contains a single code point:
// U+00C5 LATIN CAPITAL LETTER A WITH RING ABOVE
fn Å() {}

// The name of this function contains two code points:
// U+00E5 LATIN CAPITAL LETTER A
// U+030A COMBINING RING ABOVE
// ... which normalize in NFC to U+00C5.
// This redeclares the function declared above.
fn Å() {}

class X {
  // The name of this function contains two code points:
  // U+0410 CYRILLIC CAPITAL LETTER A
  // U+030A COMBINING RING ABOVE
  // ... which are unchanged by normalization into NFC.
  // This name is similar to that of the previous functions, but not the same.
  fn А̊() {}

  fn B() {
    // This is U+00C5. However, this call is invalid because name lookup
    // searches the scope of class `X` which contains the similar name
    // U+0410 U+030A.
    Å();
  }
}
```

### Scope search

Error if confusable. Error if later introduced.

### Unqualified name lookup

Unqualified name lookup in Carbon will always find a file-local result, other
than the implicit "prelude" of importing and aliasing the fundamentals of the
standard library. There will be an explicit mention of the name in the file that
declares the name in the current or enclosing scope, which must also precede the
reference.

#### Shadowing

#### Alternatives

This implies that other names within your own package but not declared within
the file must be found by way of the package name. It isn't clear if this is the
desirable end state. We need to consider alternatives where names from the same
library or any library in the same package are made immediately visible within
the package scope for unqualified name lookup.

### Name lookup for common, standard types

The Carbon standard library is in the `Carbon` package. A very small subset of
this standard library is provided implicitly in every file's scope. This is
called the "prelude" package.

Names in the prelude package will be available without scoping names. For
example, `Bool` will be the commonly used name in code, even though the
underlying type may be `Carbon::Bool`. Also, no `import` will be necessary to
use `Bool`.
