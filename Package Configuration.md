`Astro.toml` is a config file found in the root of every particular Astro package, written in TOML.

**Content**

* [Basic template](#basic-template)
* [Source spec.](#source-spec)
  * [Main code](#main-code)
  * [Conditional sources](#conditional-sources)
* [](#)
* [](#)
* [](#)

# Basic template

Config generated through `astro new hello-world`:

```toml
[package]
name = 'hello-world'
version = '0.1.0'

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

# 



# 