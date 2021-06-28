In Elixir we can define multiple functions with the same name.<br />
To achieve that, we define them with different parameters. For example:
```
defmodule Cards do

    def shuffle(deck) do
        Enum.shuffle(deck)
    end

    def shuffle(deck1, deck2) do
        Enum.shuffle(deck1++deck2)
    end
end
```

Functions in Elixir are identified by both their name and their arity:
* shuffle/1
* shuffle/2

The arity of a function describes the number of arguments that the function takes.