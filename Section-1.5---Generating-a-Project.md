To create a new project:
```
mix new <project_name>
```

By default the application name and module name will be retrieved from the path. For example:

* `mix new hello_world` will generate the module `HelloWorld`
* `mix new kv` will generate the module `Kv`

If you need a different name, you can use `--module`. For exemple:

```
mix new kv --module KV
```