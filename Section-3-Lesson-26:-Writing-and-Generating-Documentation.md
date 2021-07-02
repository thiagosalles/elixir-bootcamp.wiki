First, install [ex_doc](https://hex.pm/packages/ex_doc) as a dependency of the project.

For module, add the following at the beginning:
```
  @moduledoc """
    Module description goes here
  """
```

For functions, add the following before it:
```
  @doc """
    Function description goes here

  ## Examples

      iex> YourModule.your_function()
      "the result"

  """
```

Now you just need to run `mix docs` to generate doc files"