To create a new project:
```
mix new <project_name>
```

By default the application name and module name will be retrieved from the path. For example:

* `mix new hello_world` will generate the module `HelloWorld`
* `mix new kv` will generate the module `Kv`

To give a different name, use `--module`. For exemple:

```
mix new kv --module KV
```

To run the project:
```
iex -S mix
```

After creating a new iex session with the previous command, it's possible to call defined functions. For example:
```
iex> KV.hello()
```

To load updated code without the need to create a new iex session, use the following command:
```
iex> recompile
```