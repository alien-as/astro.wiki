Astro manages compilers, including SDKs.

General commands:

* Manage compilers with `astro bc help`.
* Install one with `astro bc install <which?>`, as shown in [Installation](Installation).
* Use it by running `astro bc default <which?>` once or prefix build commands with `astro back use <which?> command`.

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