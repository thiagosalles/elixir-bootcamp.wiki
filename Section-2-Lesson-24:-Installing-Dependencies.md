You can use [Hex Package Manager website](https://hex.pm/) to find libraries you can use inside your project.

Let's say we want to install [ex_doc](https://hex.pm/packages/ex_doc), somewhere in the page you'll find the current version and the code you need to put in your project. As we are coding Elixir, we are going to use the mix.exs version:
```
{:ex_doc, "~> 0.24.2"}
```

Now, open your mix.exs file, find the definition of the list of deps (dependencies) and include the above tuple as a new item.<br />
For example:
```
defp deps do
  [
    {:ex_doc, "~> 0.24.2"}
  ]
end
```

Now you just need to go to the terminal and run the following code to download all listed dependencies:
```
mix deps.get
```