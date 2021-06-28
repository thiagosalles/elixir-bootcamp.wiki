Some reserved words:
* `defmodule` define a single module of code to organize the project
* `def` define a single function inside a module

We can suppress the parenthesis while calling a function if we are not providing any argument.<br />
Calling `Cards.hello` is the same as `Cards.hello()`

Elixir has the implicit return. The last value of the function will be automatically returned.<br />
You can use `return <value>`, but it's not needed.<br />
Example:
```
def hello do
    "Hello, World"
end
```