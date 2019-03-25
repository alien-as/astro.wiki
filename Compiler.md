Astro manages compilers and SDKs, called _backend_ compilers. 

General commands:

* Manage compilers with `astro back --help`.
* Install one with `astro back install <which?>`, as shown in [Installation](Installation.md).
* Use it by running `astro back default <which?>` once or prefix build commands with `astro back use <which?> command`.

# Compatibility

Due to using different compilers, sources mayn't run fine.

* Red Tamarin adhoc-ly hides the ad-hoc `Vector.<>` class. Note:

```actionscript
// Fails at eval-time:

new Vector.<*>
new Vector.<uint>
Vector.<uint>()

// Works:

new <*>[]
new <uint>[]
```

* That's it for now.