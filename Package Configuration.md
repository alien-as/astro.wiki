`Astro.toml` is a config file found in the root of every particular Astro package, written in TOML.

**Content**

* [Basic template](#basic-template)
* [Source spec.](#source-spec)
* [](#)
* [](#)
* [](#)

# Basic template

Basic generated template:

```toml
[package]
name = 'hello-world'
version = '0.1.0'

[[bin]]
include = ['src/*']
```

A particular `bin` table captures sources to produce bytecode/SWF, and a unnamed-package `main` function
is used as the entry code.
`lib` tables are also supported.

# Source spec.



# 



# 