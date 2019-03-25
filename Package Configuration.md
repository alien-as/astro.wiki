`Astro.toml` is a config file found in the root of every particular Astro package, written in TOML.

**Content**

* [Basic template](#basic-template)
* [Source spec.](#source-spec)
  * [Main code](#main-code)
  * [Conditional sources](#conditional-sources)
* [Compiler options](#compiler-options)
* [Dependencies](#dependencies)

# Basic template

Config generated through `astro new hello-world`:

```toml
[package]
name = 'hello-world'
version = '0.1.0'
authors = ['user <e-mail>']

[bin]
include = ['src/*']
```

# Source spec.

Sources are specified within `bin`, `lib` and multiple `test` tables.
`include` and `exclude` file patterns are noth supported.

```toml
# Both bin and lib can be specified.
[bin]
include = 'src/ama-bin/*'
# lib is implicitly loaded

[lib]
include = 'src/ama-lib/*'

# Without a lib, this package isn't allowed
# as a dependency.

[[test]]
label = 'Perf measure'
include = 'testsuite/perf/*'

[[test]]
label = 'Answer accuracy'
include = 'testsuite/accuracy/*'
```

## Main code

`bin` sources produce final bytecode, requiring at least the following
in a `x.as` file:

```actionscript
package {
    import flash.display.*

    public function main(sprite: Sprite): void {
        // Main code
    }
}
```

## Conditional sources

Example:

```toml
[bin]
include = 'src/no_air/*'

[bin.'Cfg(api = "air"))']
include = 'src/*'
exclude = [
    'src/no_air/*',
    'src/os/*'
]

[bin.'Cfg(api = "air"))'.'Cfg(os = "win")']
include = 'src/os/win/*'
```

`Cfg` entries (e.g. `api`, `os`...) are provided by
Astro.

* `api` is _by default_ provided to match the
  backend compiler.
* `os` is only valid depending on the backend
  and its value depends in given command options.

# Compiler options

```toml
[compiler]
# Disable warnings
allow = [
    'conditional-assignment'
]
```

# Dependencies

Overview:

```toml
[dependencies]
some-lib = '0' # (alpha)
nom = '1.7'

# Patch component defaults to latest
# when downloading dependency.

# One cannot have different versions of the
# same dependency.
some-lib = '1.24'

# However, if major number is compatible, it'll
# work. We had nom 1.7 above.

nom = '1.9'

# nom 1.9 is preferred over 1.7.

# Packages above belong to registry,
# so they're local.

# You can also use GitHub and file-local packages,
# known as external packages.

unicode-gc = { git = 'https://github.com/hydroper/unicode-gc' }
```