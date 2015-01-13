You can do unbounded tail recursion with lambdak without worrying about
hitting Python's maximum recursion limit. The trick is to make the
actual recursive call in the final argument (the continuation) of the
lambdak, instead of in one of its other arguments. This takes advantage
of lambdak's built-in trampoline that internally converts recursion into
iteration.

## Tail Recursion in Normal Python

Let me show you an example. Here is a tail recursive function in normal
Python:

```python
def factorial(n, acc = 1):
  if n <= 1: return acc
  return factorial(n - 1, n * acc)
```

As I mentioned above, the reason this won't work in Python (for large
_n,_ e.g. _n_ = 1,000) is that Python doesn't optimise tail calls
automatically, and so you'll soon hit the maximum recursion limit.

## Tail Recursion in Lambdak, First Attempt

If we express this function in terms of the lambdak combinators:

```python
factorial = given(lambda n, acc = 1:
  if_(n <= 1,
    lambda: acc,
    lambda: factorial.k(n - 1, n * acc)))
```

First, if you're wondering why the second and third arguments of the
`if_` function call are lambda expressions, it's to let the `if_`
function do short-circuiting just like the Python `if` statement does.
You can read more about this in the `if_` function reference.

Note that in the recursive case, we're actually calling the function
contained inside the lambdak variable named `factorial`, i.e. the
function expression that starts with `lambda n, acc = 1: ...`. Lambdaks
always store their continuation functions in the member variable `k`.

We're not calling `factorial` itself because that would be a method call
to `factorial.__call__` and would start a new trampoline, which we don't
want.

This version still hits the recursion limit for large _n_ because we're
still making recursive calls inside the 'else' clause of the `if_`
function, and not giving the trampoline a chance to kick in.

## Tail Recursion in Lambdak, Second Attempt

To give the trampoline a chance to kick in, remember how the lambdak
functions are defined. They generally look like this:

```python
def something_(..., k = None): ...
```

This means that the function takes some arguments and does something
with them, _and then it optionally takes a continuation and arranges for
it to be called._ The continuation function `k` is the key to the
trampoline. If you can make any recursive calls inside `k`, you can
bounce on the trampoline and evade the recursion limit. The call should
look something like:

```python
something_(
  ...,
  lambda x: recursive_call())
```

But once you're inside the lambda expression (`lambda x: ...`), how do
you know whether you should make a recursive call or not? After all, you
don't always want to make a recursive call. There should be a base case
when you just simply return a value. For that matter, to do recursion,
you'll _definitely_ need to use one of the conditional expression
functions (`if_` or `cond_`) to decide between the base case and the
recursive case. As you saw above, we've already decided to
use `if_`.

The answer is to wrap up both branching expressions, the base case and
the recursive case, inside lambda expressions, and pass those out of the
`if_` function into its continuation function `k`. The function returned
from the 'then' clause will return the final result, while the function
returned from the 'else' clause will actually make the recursive call:

```python
factorial = given(lambda n, acc = 1:
  if_(n <= 1,

    # 'Then' clause.
    lambda: lambda: acc,

    # 'Else' clause.
    lambda: lambda: factorial.k(n - 1, n * acc),

  # The 'return' continuation, k:
  lambda x: x()))
```

Remember, we were already starting the two clauses with `lambda` to
enable short-circuiting; and now we need another `lambda` because we're
now returning an instruction on what to do rather than doing it
ourselves and returning the value. Essentially, we are building the
continuation functions inside the branches of the `if_` function, and
then sending one of the the continuation functions onward to be called.

So using lambdak, you can write tail-recursive code that bypasses
Python's recursion limitations.

## Bonus Level

You may have noticed a function named `call_` in the module. This
function takes a function, calls it, and returns the result. So if you
want to shorten the last part of the `factorial` definition above, you
could write it as:

```python
factorial = given_(lambda n, acc = 1:
  if_(n <= 1,

    # Set up base case.
    lambda: lambda: acc,

    # Set up recursive case.
    lambda: lambda: factorial.k(n - 1, n * acc),

  # Call whichever case we got.
  call_))
```
