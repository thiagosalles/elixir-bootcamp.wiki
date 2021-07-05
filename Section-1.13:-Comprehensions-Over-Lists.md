List Comprehension is a map in function.

Example:

```elixir
prefix = "pre_"
items = ["test", "build", "deploy"]
for item <- items do
    prefix <> item
end
```

Nested comprehensions may not work as expected.<br />
Let's consider that we want to combine items from two list:

```elixir
values = ["Ace", "Two", "Three", "Four", "Five"]
suits = ["Spades", "Clubs", "Hearts", "Diamonds"]

for suit <- suits do
    for value <- values do
    "#{value} of #{suit}"
    end
end
```

We'll get a list of lists, not exactly what we wanted.<br />
To get just a single list with all the combinations:

```elixir
for suit <- suits, value <- values do
    "#{value} of #{suit}"
end
```

Or:
```elixir
for suit <- suits, value <- values, do: "#{value} of #{suit}"
```