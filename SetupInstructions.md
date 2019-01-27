## Linting

### Install

#### From the package repo

Warning: the version of nodejs in some package repos is not recent enough to run the linter. You can try this, but if it doesn't work then you'll need to fall back on installing from their site.

On Linux Mint (or, I think, Ubuntu and other Debian-based systems):

* `apt install nodejs nodejs-legacy npm`

(`nodejs-legacy` is just a symlink so `node` points to nodejs -- there was a namespace conflict between two packages, probably best not to think too hard about it.)

If you get an error like the following, it means your nodejs is too old and you need to install from their website instead.

```
> @ lint /path/to/wat
> eslint src/**/*.js || true

/path/to/wat/node_modules/eslint/lib/cli-engine.js:612
            const { result, config } = processFile(fileInfo.filename, configHelper, options, this.linter);

SyntaxError: Unexpected token {
    at exports.runInThisContext (vm.js:53:16)
    at Module._compile (module.js:374:25)
    at Object.Module._extensions..js (module.js:417:10)
    at Module.load (module.js:344:32)
    at Function.Module._load (module.js:301:12)
    at Module.require (module.js:354:17)
    at require (internal/module.js:12:17)
    at Object.<anonymous> (/path/to/wat/node_modules/eslint/lib/cli.js:21:17)
    at Module._compile (module.js:410:26)
    at Object.Module._extensions..js (module.js:417:10)
```

#### From the nodejs website

Following is how Greg did this (Linux Mint 18.1 Serena):

* Go to https://nodejs.org/en/download/
* Download the x64 Linux Binaries (LTS)
* If you don't already have a `~/.local/`, then create that directory.
* Merge the contents of `bin/` `include/` `lib/` and `share/` into the corresponding directories in `~/.local`. Hopefully there shouldn't be any name collisions here.
  * If any of those directories doesn't already exist, you can just copy the whole directory from the nodejs archive into `~/.local`
* I already have `~/.local/bin` on my PATH. If you don't, then you'll need to add it as well. Add the following to `~/.profile`:
  ```
  export PATH="$HOME/.local/bin:$PATH"
  ```
  * Note that (I think) modifications to your `~/.profile` won't take effect until you next logout and log back in. Until then, you can re-`source` it in each terminal if you need the PATH changes.
* Verify that `which npm` points to `~/.local/bin/npm`.

### Set up linter for your checkout of the repo

* cd into the root of your checkout
* `npm install`

### Run the linter

* cd into the root of your checkout
* `npm run lint`