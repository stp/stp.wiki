This document tracks a proposed redesign for the STP C API for STP 3.0.

## Expr Building

A node of any Expr type can be created by a constructor function of the same
name. This allows constructing Expr trees using a very natural prefix notation:

```c
  Expr ModusTollens = Implies(
    And(Implies(P, Q), Not(Q)),
    Not(P)
  );
```

### No Context

Expr graphs should be definable without referring to any context object. In the
previous API, every call required a validity checker instance. The new API
removes this constraint.

### Bitvector Size

Where possible, the user does not need to provide a bitvector size. This
information can be inferred from the Expr objects.

### Variadic Constructors

Expr types which can have a variable number of operands can be created using
variadic constructor functions. These constructor functions can be checked at
compile time by requiring a minimum number of fixed parameters.

```c
Expr And(Expr, Expr, ...);
Expr Or(Expr, Expr, ...);
Expr Add(Expr, Expr, ...);
```

### Naming

Expr constructor functions start with an uppercase letter and are named in a
natural, readable, and predictable way. Prefer verbose names like
`GreaterThanOrEqual` to abbreviated forms like `GTE`. The user can create
macros if they prefer another shorthand.

### Namespacing

To allow for the most natural invocation, the API is not prefixed. However,
simple names like `Expr` and `Add` may conflict with other code.

C does not support namespacing. However, we may be able to take advantage of
preprocessor macros to allow the user to specify a prefix, e.g.,

```c
#define STP_API_PREFIX STP_
#include <stp.h>
```

### Signedness Specifier

For bitvector functions that have signed and unsigned variants, there should be
a common way to specify signedness. Possibilities:

1. Prefix unsigned variants with `U` and signed variants with `S`.
2. Do not prefix unsigned variants, prefix signed variants.
3. The above, with suffixes and instead of prefixes.
4. Pass in a signedness flag as the first argument. Provide an enum declaring
   `Signed` and `Unsigned`.

### Memory Management

**Problem area.** Ideally, we could use a reference counting method. Creating an Expr would initialize it with a reference count of 1; releasing it would decrement the reference count and destroy the underlying object if the reference count reaches 0.

However, suppose we have `Z = Or(Not(P), Q)`. When we construct the Expr `Not(P)`, it would reasonably start with a reference count of 1. But then when we create the `Or()` Expr, we would increment `Not(P)`'s reference count to 2, even though there is really only one surviving reference to it. If we release `Z`, then `Not(P)` will not be deallocated as we want.

So then we might start every Expr with a reference count of zero. This solves the case for the operands but the outermost Expr will remain with a reference count of zero. Maybe that's desirable? Should there be a `Retain()` function to increment the reference count? In what cases would it be used?

## Solvers

### Naming

Functions related to solvers will start with the `Solver` prefix.

### Example

```c
Solver s = SolverCreate();
SolverSetTimeout(s, 2.0);
SolverSetFlag(s, "division_total", true); // for boolean settings
SolverAssert(s, Not(p));
```

### Querying

```c
Answer a = SolverQuery(s, False);
```


## Documentation

The C header will be marked up using Doxygen. The documentation will be hosted on Read the Docs (#283).


## Compatibility

We can provide a compatibility header that provides some of the legacy C interface. However, this is a low priority goal. Users are encouraged to move to the new C API as soon as possible.