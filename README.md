# bake (cli tool)

`bake` is a cli build tool to replace most simple use cases of GNU
`make`. It was not build with things like cache, speed, etc in mind. It was
created to simplify `Makefile` systems with a lot of `bash` conditional
statements. Most of the complex functions of a `Makefile` are deferred to the
shell, therefore it should be capable of the same things `make` can do.

[PyPI Website](https://pypi.org/project/bakery-build/)

[GitHub Website](https://github.com/Breadleaf/bake-cli)

If you run your editor with `TY_UV="scripts"` or export it in your shell you can
get autocomplete in your editor without needing to install a whole project for a
build system. You then will want to run `touch Bakery.py` then
`uv add --script Bakery.py bakery-build` to init the script. When you want to run
it, you can then use `uv run Bakery.py [target]`.

## Features

```
b = bake.Bakery()

b.shell() # returns a bake.Result

b.shell_pass() # returns empty string if error else output

b.shell_strict() # exits program if error else returns output
```

All `shell` methods have accept the keyword arguments: `quiet: bool = False` and
`interactive: bool = False`.

- quiet=True` will make `bake` not print the `$ command` line or the captured `stdout`
  for that command.
- `interactive=True` will hand the child process your terminal's `stdin`, `stdout`,
and `stderr` rather a
PTY. Use this for prompts and full-screen programs like
`git clean -i` or `vim`. Output is not captured, thus
returned output is empty.
