You can do unbounded tail recursion with lambdak without worrying about
hitting Python's maximum recursion limit. The trick is to wrap the
actual recursive call inside the continuation lambdak, instead of making
it anywhere else in the function. This takes advantage of lambdak's
built-in trampoline that internally converts recursion into iteration.

## Tail Recursion in Normal Python

Let me show you an example. Here is a tail recursive function in normal
Python:

```python
def factorial(n, acc = 1):
  return (
    acc if n <= 1
    else factorial(n - 1, n * acc))
```

This won't work in Python (for large _n,_ e.g. _n_ = 1,000) because
Python doesn't optimise tail calls automatically, and so you'll soon hit
the maximum recursion limit.

## Tail Recursion in Lambdak, First Attempt

If we express this function in terms of the lambdak combinators:

```python
factorial = given_(lambda n, acc = 1:
  acc if n <= 1
  else factorial.k(n - 1, n * acc))
```

Note that in the recursive case, we're actually calling the function
contained inside the lambdak variable named `factorial`, i.e. the
function expression that starts with `lambda n, acc = 1: ...`. Lambdaks
always store their continuation functions in the member variable `k`.

We're not calling `factorial` itself because that would be a method call
to `factorial.__call__` and would start a new trampoline, which we don't
want.

This version still hits the recursion limit for large _n_ because we're
still making recursive calls inside the 'else' clause of the `if`
expression, and not giving the trampoline a chance to kick in.

## Tail Recursion in Lambdak, Second Attempt

To give the trampoline a chance to kick in, remember how the lambdak
creator functions are defined. They generally look like this:

```python
def something_(..., k = None): ...
```

This means that the function takes some arguments and does something
with them, _and then it optionally takes a continuation function._ The
continuation function (`k`) must return one of two things:

  - A value of type `lambdak`, which means the computation should keep
    going;

  - Literally any other value, which means the computation should stop
    and return whatever value has been calculated.

So if we want to keep the recursion going, we need to do something like:

```python
factorial = given_(lambda n, acc = 1:
  acc if n <= 1
  else some_value_of_type_lambdak()
```

The `given_` function takes only a single argument, the `k` function
(here the expression `lambda n, acc = 1: ...`), which you can see above
is returning either a final value to stop the computation or a value of
type `lambdak` to continue the computation.

So, what should `some_value_of_type_lambdak()` be? It should obviously
be a lambdak value, and it should also contain the recursive call
inside. So a lambdak value with an instruction inside it to make a
single function call. If you look in the lambdak function reference,
you'll see there's only a single function which takes a function and
returns a lambdak value: `given_`. So we need to use `given_` to specify
the recursive call:

```python
factorial = given(lambda n, acc = 1:
  acc if n <= 1
  else given_(lambda: factorial.k(n - 1, n * acc)))
```

Remember, the function that `given_` takes as its `k` argument doesn't
necessarily need to take any arguments. So passing in a simple `lambda:
...` expression is fine. Or, if you like using the `functools` module,
you could have also said:

```python
given_(functools.partial(factorial.k, n - 1, n * acc))
```

Matter of preference.

So as you can see, a nice property of the lambdak system is that you can
easily use it to write unlimited tail-recursive functions.

