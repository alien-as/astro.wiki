## Node.js

For the alpha versions, Astro depends in Node.js.

* [Official download page](https://nodejs.org/en/download).
* Under Android, use Termux and run `pkg install nodejs`.
  If you wish to compile, beware AS3 compiler will only run under Ubuntu meanwhile, so you may rather want the UserLAnd app. However, Adobe AIR tools won't run there (e.g. `adt`).

## Astro

Clone the repo and run `npm link` on it as follows:

```sh
$ git clone https://github.com/alien-as/astro
$ cd astro
$ npm link
```