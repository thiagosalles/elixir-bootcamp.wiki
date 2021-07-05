In Elixir, when we have a list of tuples and the first item of the tuple (i.e. the key) is an atom, we call it a keyword list:
```elixir
iex> list = [{:a, 1}, {:b, 2}]
[a: 1, b: 2]
iex> list == [a: 1, b: 2]
true
```

Note that `[a: 1, b: 2]` is the same as `[{:a, 1}, {:b, 2}]`

Since keyword lists are lists, we can use all operations available to lists.

Values added to the front are the ones fetched on lookup:

```elixir
iex> new_list = [a: 0, a: 1, b: 2]
iex> new_list[:a]
0
```

Keyword lists are the default mechanism for passing options to functions in Elixir.<br />
In general, when the keyword list is the last argument of a function, the square brackets are optional.<br />
Example:
```elixir
iex> if false, do: :this, else: :that
:that
```

The `do:` and `else:` pairs form a keyword list! So, the call above is equivalent to:

```elixir
iex> if(false, [do: :this, else: :that])
:that
```

Which, as we have seen above, is the same as:
```elixir
iex> if(false, [{:do, :this}, {:else, :that}])
:that
```