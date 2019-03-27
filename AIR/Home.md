Adobe AIR is a app development platform. It can be installed with `$ astro bc install adobe-air`; see [Compiler](../Compiler).

## Configuration

Every package can contain an `air.toml` file.

```toml
[application]
name = 'App name'
id = 'vendor.app'

# Specify ANEs (AIR Native Extensions)
extensions = []
```