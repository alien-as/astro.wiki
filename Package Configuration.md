`Astro.toml` is a config file found in the root of every particular Astro package, written in TOML.

**Content**

* [Basic template](#basic-template)
* [Source spec.](#source-spec)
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
`include` and `exclude` arrays are supported:

```toml
[lib]
name = ''

[[test]]
perf-measure

[[test]]
```

### Main code

`bin` sources produce final bytecode. requiring at least the following:

```actionscript
package {
    import flash.display.*

    public function main(sprite: Sprite): void {
        // Main code
    }
}
```



```toml

```

# 



# 